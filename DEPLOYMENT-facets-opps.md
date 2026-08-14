# Deployment Notes — facets-opps (Template 19: Private Network Agent + Tools)

This documents **our actual deployment** of the Foundry sample *19-private-network-agent-tools*
(Standard Agent, E2E network isolation, MCP tool behind the VNet). It records the parameter
choices, the deviations we had to make, and the exact steps to reproduce, validate, and clean up.

## Summary

| Item | Value |
| --- | --- |
| Subscription | `MCAPS-Hybrid-REQ-50886-2023-ahmedbham` (`ff7334d0-eb34-46ca-88de-b9f88f7687c4`) |
| Resource group | `rg-facets-opps-agent2` |
| Primary region | `eastus2` |
| Unique suffix | `efsb` |
| Foundry account | `facetsoppsefsb` (publicNetworkAccess **Disabled**) |
| Foundry project | `facetsprojefsb` |
| Project endpoint | `https://facetsoppsefsb.services.ai.azure.com/api/projects/facetsprojefsb` |
| Model deployment | `gpt-4o-mini` (GlobalStandard, capacity 30) |
| Cosmos DB | `facetsoppsefsbcosmosdb` (private endpoint) |
| Storage | `facetsoppsefsbstorage` (private endpoint) |
| AI Search | `facetsoppssearchwus3` in **westus3** (see note) |
| Template ACR | `acrefsb` (Premium + private endpoint) |
| App Insights / LAW | `appi-tracing-efsb` / `law-tracing-efsb` |
| Primary VNet | `agent-vnet` `192.168.0.0/16` — subnets: `agent-subnet` .0/24, `pe-subnet` .1/24, `mcp-subnet` .2/24 |

## Parameter choices (`main.bicepparam`)

- `location = 'eastus2'`
- `aiServices = 'facetsopps'`, `firstProjectName`/display = `facetsproj`
- `modelName = 'gpt-4o-mini'`, `modelCapacity = 30`
- VNet `192.168.0.0/16` with three /24 subnets (agent / pe / mcp)
- `enableContainerRegistry = true`
- `existingAiSearchResourceId` = the **westus3** Search ARM ID; `deployAiSearch = true`

## Deviations from the vanilla template (and why)

### 1. AI Search moved to westus3
`eastus2` returned `InsufficientResourcesAvailable` for Azure AI Search. We added a
`deployAiSearch` flag (threaded through `main.bicep`,
`standard-dependent-resources.bicep`, `private-endpoint-and-dns.bicep`,
`ai-project-identity.bicep`) so Search can be omitted **or** referenced as an existing
resource. We created Search in **westus3** and pointed `existingAiSearchResourceId` at it.

> **Constraint discovered:** the Standard Agent capability host is **all-or-nothing**. It
> rejects a partial connection set with *"All connections must be provided, else omitted."*
> So you cannot keep BYO Cosmos + Storage but drop the vector store — AI Search is effectively
> mandatory for a BYO Standard Agent. `deployAiSearch=false` fails at the caphost; only viable
> path was an existing Search in a region with capacity.

### 2. Capability host created manually (connection long-poll hang)
The project connection resources (`.../projects/connections`) get **created within seconds**,
but the ARM deployment engine long-polls the PUT and frequently hangs ~1 hr, blocking the
`aiProject` module → role assignments → caphost. **Reliable pattern:**
run bicep until the connection resources exist, then create the caphost + role assignments
manually. Project caphost body used:

```json
{
  "capabilityHostKind": "Agents",
  "storageConnections":       ["facetsoppsefsbstorage"],
  "threadStorageConnections": ["facetsoppsefsbcosmosdb"],
  "vectorStoreConnections":   ["facetsoppssearchwus3"]
}
```

Role assignments created manually (all `ServicePrincipal`, project MI
`dc49706c-0e5a-4b01-8132-576946c56f5f`):
- **Pre-caphost:** Cosmos DB Operator (on Cosmos), Storage Blob Data Contributor (on Storage),
  Search Index Data Contributor + Search Service Contributor (on Search).
- **Post-caphost:** Storage Blob Data Owner with ABAC condition (containers start with the
  workspace GUID `c636fdd6-6e84-430b-87ab-07d60a063c30` **and** name like `*-azureml-agent`),
  condition version 2.0; Cosmos SQL data-plane role `00000000-0000-0000-0000-000000000002`
  scoped to `/`.

### 3. MCP tool env in a peered VNet (Container Apps capacity)
`eastus2` returned `ManagedEnvironmentCapacityHeavyUsageError` for a VNet-integrated
(internal) Container Apps environment. Since a managed environment must be **co-located** with
its subnet, we could not simply change region on `mcp-subnet`. To preserve full network
isolation we:

1. Created a second VNet **`mcp-vnet` `10.100.0.0/16`** in **westus3** with subnet
   `aca-subnet` `10.100.0.0/23` delegated to `Microsoft.App/environments`.
2. Established **cross-region (global) VNet peering** both ways
   (`agent-to-mcp` / `mcp-to-agent`, allow-vnet-access + allow-forwarded-traffic).
3. Created the **internal** Container Apps env `mcp-env` in westus3 (static IP `10.100.1.216`,
   default domain `proudsky-f0f2f63f.westus3.azurecontainerapps.io`).
4. Deployed the MCP container app `mcp-http-server` (image imported into a **Basic** public ACR
   `mcpacrfacetsefsb`, pulled via user-assigned identity `mcp-identity` with AcrPull).
5. Created a **private DNS zone** for the env default domain, **linked it to BOTH VNets**, and
   added a wildcard `A` record → `10.100.1.216`, so the eastus2 agent-subnet resolves and
   reaches the private MCP endpoint over the peering.

MCP endpoint (private): `https://mcp-http-server.proudsky-f0f2f63f.westus3.azurecontainerapps.io/noauth/mcp`

## Reproduce the MCP tool (behind VNet)

```bash
RG=rg-facets-opps-agent2

# 1. Basic ACR + import prebuilt multi-auth MCP image
az acr create -n mcpacrfacetsefsb -g $RG --sku Basic -l eastus2
az acr import -n mcpacrfacetsefsb \
  --source retrievaltestacr.azurecr.io/multi-auth-mcp/api-multi-auth-mcp-env:latest \
  --image multi-auth-mcp:latest

# 2. Pull identity + AcrPull
az identity create -n mcp-identity -g $RG -l eastus2
PRINC=$(az identity show -n mcp-identity -g $RG --query principalId -o tsv)
az role assignment create --assignee-object-id $PRINC --assignee-principal-type ServicePrincipal \
  --role AcrPull --scope $(az acr show -n mcpacrfacetsefsb --query id -o tsv)

# 3. Peered VNet in a region with Container Apps capacity (westus3)
az network vnet create -g $RG -n mcp-vnet -l westus3 \
  --address-prefixes 10.100.0.0/16 --subnet-name aca-subnet --subnet-prefixes 10.100.0.0/23
az network vnet subnet update -g $RG --vnet-name mcp-vnet -n aca-subnet \
  --delegations Microsoft.App/environments
AGENT=$(az network vnet show -g $RG -n agent-vnet --query id -o tsv)
MCPV=$(az network vnet show -g $RG -n mcp-vnet --query id -o tsv)
az network vnet peering create -g $RG -n agent-to-mcp --vnet-name agent-vnet --remote-vnet $MCPV \
  --allow-vnet-access --allow-forwarded-traffic
az network vnet peering create -g $RG -n mcp-to-agent --vnet-name mcp-vnet --remote-vnet $AGENT \
  --allow-vnet-access --allow-forwarded-traffic

# 4. Internal Container Apps env + app
SUB=$(az network vnet subnet show -g $RG --vnet-name mcp-vnet -n aca-subnet --query id -o tsv)
az containerapp env create -g $RG -n mcp-env -l westus3 \
  --infrastructure-subnet-resource-id $SUB --internal-only true
IDID=$(az identity show -n mcp-identity -g $RG --query id -o tsv)
az containerapp create -g $RG -n mcp-http-server --environment mcp-env \
  --image mcpacrfacetsefsb.azurecr.io/multi-auth-mcp:latest --target-port 8080 \
  --ingress external --min-replicas 1 --user-assigned $IDID \
  --registry-server mcpacrfacetsefsb.azurecr.io --registry-identity $IDID

# 5. Private DNS for the env default domain, linked to BOTH VNets
DOMAIN=$(az containerapp env show -g $RG -n mcp-env --query properties.defaultDomain -o tsv)
IP=$(az containerapp env show -g $RG -n mcp-env --query properties.staticIp -o tsv)
az network private-dns zone create -g $RG -n $DOMAIN
az network private-dns link vnet create -g $RG -z $DOMAIN -n mcp-vnet-link   -v $MCPV  --registration-enabled false
az network private-dns link vnet create -g $RG -z $DOMAIN -n agent-vnet-link -v $AGENT --registration-enabled false
az network private-dns record-set a add-record -g $RG -z $DOMAIN -n "*" -a $IP
```

## Access model (private)

`facetsoppsefsb` has **publicNetworkAccess Disabled**. The project endpoint and the private MCP
endpoint are only reachable from inside the VNet (or a peered VNet). To run the SDK tests you
need a VNet-connected client. Two options:

- **VNet-connected client (what we used):** a small VM in a `test-subnet` of `agent-vnet` with a
  system-assigned identity granted **Azure AI Developer** + **Cognitive Services User** on the
  account; ran the test with `DefaultAzureCredential` (IMDS). Deleted afterwards.
- **Temporary public access (dev only):** flip `publicNetworkAccess: 'Enabled'` and
  `defaultAction: 'Allow'` in `modules-network-secured/ai-account-identity.bicep`, redeploy, run
  tests from anywhere, then revert. Backend resources stay private regardless.

## Validation (passed)

Run from a VNet-connected client:

```bash
export PROJECT_ENDPOINT='https://facetsoppsefsb.services.ai.azure.com/api/projects/facetsprojefsb'
export MODEL_NAME='gpt-4o-mini'
export MCP_SERVER_PRIVATE='https://mcp-http-server.proudsky-f0f2f63f.westus3.azurecontainerapps.io/noauth/mcp'
python3 tests/test_mcp_tools_agents_v2.py --test private --retry 3
```

Result: **ALL TESTS PASSED** — direct MCP session flow (init → list 4 tools → call `add`=6) and
agent-via-private-MCP (agent invoked the tool: *"The result of 1 + 2 is 3."*).

## Cleanup / teardown order (IMPORTANT)

Deleting the account without purging leaves the injected subnet locked. Order:

1. Delete **project** capability host, then **account** capability host.
2. Delete the MCP layer: `mcp-http-server`, `mcp-env`, private DNS zone + links, VNet peerings,
   `mcp-vnet`, `mcpacrfacetsefsb`, `mcp-identity`.
3. Delete remaining resources / the resource group.
4. **Purge** the soft-deleted Foundry account before reusing names/subnets:
   `az cognitiveservices account purge -g <rg> -n facetsoppsefsb -l eastus2`.
5. Note the westus3 Search (`facetsoppssearchwus3`) lives in the same RG and is removed with it.
