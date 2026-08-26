---
description: This set of templates demonstrates how to set up Foundry Agent Service with virtual network isolation, private network links, and tools behind VNet.
page_type: sample
products:
- azure
- azure-resource-manager
urlFragment: network-secured-agent-tools
languages:
- bicep
- json
---

# Microsoft Foundry: Standard Agent Setup with E2E Network Isolation with Tools behind VNET

> **Manual deployment:** This README contains an end-to-end Azure CLI walkthrough. GitHub Copilot is not required. The commands are written for Bash and can be run from Azure Cloud Shell or a local Bash terminal with Azure CLI installed.

> **IMPORTANT**
> When testing all the Agent tools behind a VNET, please use the [TESTING-GUIDE.md](tests/TESTING-GUIDE.md) file in this repository to ensure your tools are set-up correctly. Currently supported Agent tools behind a VNET include: private MCP, OpenAPI, A2A, Azure Functions, AI Search, Fabric Data Agent. More tools behind a VNET support is coming soon!

---
## Overview
This infrastructure-as-code (IaC) solution deploys a network-secured agent environment with private networking, role-based access control (RBAC), and support for tools behind the VNet (MCP servers, OpenAPI tools, Azure Functions, A2A).

Standard setup supports private network isolation through utilizing **Bring Your Own Virtual Network (BYO VNet)** approach, also known as **custom VNet support with subnet delegation.**

This implementation gives you full control over the inbound and outbound communication paths for your agent. You can restrict access to only the resources explicitly required by your agent, such as storage accounts, databases, or APIs, while blocking all other traffic by default. This approach ensures that your agent operates within a tightly scoped network boundary, reducing the risk of data leakage or unauthorized access. By default, this setup simplifies security configuration while enforcing strong isolation guarantees, ensuring that each agent deployment remains secure, compliant, and aligned with enterprise networking policies.

By default, the Foundry resource itself also has **public network access disabled**, but this can be switched to public access if needed (see [Switching Between Private and Public Access](#switching-between-private-and-public-access)).

---

## When to Use This Template

Use this template when you need:
- **Full end-to-end network isolation** — All resources behind private endpoints with no public internet access
- **BYO VNet control** — You manage your own virtual network, subnets, and network security groups
- **Standard agent setup with BYO resources** — Customer-managed Storage, Cosmos DB, and AI Search for data residency and compliance
- **Tools behind VNet** — MCP servers, OpenAPI tools, Azure Functions, or A2A agents deployed on the private VNet
- **System Assigned Managed Identity** — Simplified identity management with platform-managed credentials

### Template Decision Guide

Use the table below to choose the right infrastructure template for your scenario:

| Template | Agent Type | Networking | Identity | Key Use Case |
|----------|-----------|------------|----------|-------------|
| [**15**](../15-private-network-standard-agent-setup/) | Standard (BYO resources) | BYO VNet + Private Endpoints | System Assigned MI | E2E network isolation with full agent capabilities |
| [**19** (this template)](../19-private-network-agent-tools/) | Standard (BYO resources) | BYO VNet + Private Endpoints | System Assigned MI | Same as 15 **plus** tools behind VNet (MCP, OpenAPI, Functions, A2A) |
| [**17**](../17-private-network-standard-user-assigned-identity-agent-setup/) | Standard (BYO resources) | BYO VNet + Private Endpoints | **User Assigned MI** | Same as 15 but with user-managed identity |
| [**16**](../16-private-network-standard-agent-apim-setup-preview/) | Standard (BYO resources) | BYO VNet + Private Endpoints | System Assigned MI | Same as 15 **plus** private APIM integration (preview) |
| [**18**](../18-managed-virtual-network-preview/) | Standard (BYO resources) | **Managed VNet** (Microsoft-managed) | System Assigned MI | Network isolation without managing your own VNet (preview) |
| [**15a**](../15a-private-network-evaluation-only-setup/) | Evaluation only | BYO VNet + Private Endpoints | System Assigned MI | Minimal setup for evaluation — no Cosmos DB, AI Search, or capability host |
| [**11**](../11-private-network-basic-vnet/) | **Basic** (platform-managed) | BYO VNet injection | System Assigned MI | Basic agents with VNet isolation — no BYO resources needed |
| [**41**](../41-standard-agent-setup/) | Standard (BYO resources) | **Public** (no VNet) | System Assigned MI | Standard agents without network isolation |
| [**40**](../40-basic-agent-setup/) | **Basic** (platform-managed) | **Public** (no VNet) | System Assigned MI | Simplest setup — no BYO resources, no private networking |

### Key Features

| Feature | This Template (19) — Private (default) | This Template (19) — Public | Fully Private (15) |
|---------|----------------------------------------|-----------------------------|-----------------------|
| AI Services public access | ❌ Disabled | ✅ Enabled | ❌ Disabled |
| Portal access | Via VPN/ExpressRoute/Bastion | ✅ Works directly | Via VPN/ExpressRoute/Bastion |
| Backend resources | 🔒 Private | 🔒 Private | 🔒 Private |
| Data Proxy | ✅ Configured | ✅ Configured | ✅ Configured |
| Tools behind VNet (MCP, OpenAPI, Functions, A2A) | ✅ Supported | ✅ Supported | ❌ Not supported |
| Secure connection required | ✅ Yes | ❌ No | ✅ Yes |

---

## Deployment options

For a repeatable deployment that can be reviewed with `what-if`, follow [Manual deployment with Azure CLI](#manual-deployment-with-azure-cli). The portal option below is available when you prefer a guided form.

[![Deploy To Azure](https://raw.githubusercontent.com/Azure/azure-quickstart-templates/master/1-CONTRIBUTION-GUIDE/images/deploytoazure.svg?sanitize=true)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fazure-ai-foundry%2Ffoundry-samples%2Frefs%2Fheads%2Fmain%2Finfrastructure%2Finfrastructure-setup-bicep%2F19-private-network-agent-tools%2Fazuredeploy.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fazure-ai-foundry%2Ffoundry-samples%2Frefs%2Fheads%2Fmain%2Finfrastructure%2Finfrastructure-setup-bicep%2F19-private-network-agent-tools%2FcreateUiDefinition.json)

> The "Deploy to Azure" button uses [`createUiDefinition.json`](./createUiDefinition.json) to render a guided wizard in the Azure Portal: real VNet/subnet pickers, resource pickers for AI Search / Cosmos / Storage, and per-field validation \u2014 instead of the default flat list of 27 text boxes.


---

## Prerequisites

1. **Active Azure subscription with appropriate permissions**
  - **Foundry Account Owner**: Needed to create the Microsoft Foundry account and project.
  - **Owner or Role Based Access Administrator**: Needed to assign RBAC on the Azure resources used by this template.
  - **Foundry User**: Needed to create and use agents, projects, or evaluation workloads after deployment.

1. **Register Resource Providers**

   Make sure you have an active Azure subscription that allows registering resource providers. For example, subnet delegation requires the Microsoft.App provider to be registered in your subscription. If it's not already registered, run the commands below:

   ```bash
   az provider register --namespace 'Microsoft.KeyVault'
   az provider register --namespace 'Microsoft.CognitiveServices'
   az provider register --namespace 'Microsoft.Storage'
   az provider register --namespace 'Microsoft.Search'
   az provider register --namespace 'Microsoft.Network'
   az provider register --namespace 'Microsoft.App'
   az provider register --namespace 'Microsoft.ContainerService'
   ```

1. Network administrator permissions (if operating in a restricted or enterprise environment)

1. Sufficient quota for all resources required by this template in the target Azure region, including model deployment quota.
    * If no parameters are passed in, this template creates an Microsoft Foundry resource, Foundry project, Azure Cosmos DB for NoSQL, Azure AI Search, and Azure Storage account
1. Azure CLI installed and configured on your local workstation or deployment pipeline server

> **💡 Recommended**: Run the [preflight check](../deployment-tools/preflight/README.md) before deploying to catch common misconfigurations (provider registration, subnet conflicts, soft-deleted accounts) before they surface as cryptic ARM errors mid-deploy.

---

## Pre-Deployment Steps

### Networking Requirements
1. Review network requirements and plan Virtual Network address space (e.g., 192.168.0.0/16 or an alternative non-overlapping address space)

2. Three subnets are needed:
    - **Agent Subnet** (e.g., 192.168.0.0/24): Hosts Agent client for Agent workloads, delegated to Microsoft.App/environments. The recommended size should be /24 for this delegated subnet.
    - **Private endpoint Subnet** (e.g., 192.168.1.0/24): Hosts private endpoints
    - **MCP Subnet** (e.g., 192.168.2.0/24): Hosts MCP servers, OpenAPI tools, Azure Functions, and A2A agents on the VNet
    - Ensure that the address spaces for the used VNET does not overlap with any existing networks in your Azure environment or reserved IP ranges like the following: 169.254.0.0/16,172.30.0.0/16,172.31.0.0/16,192.0.2.0/24,0.0.0.0/8,127.0.0.0/8,100.100.0.0/17,100.100.192.0/19,100.100.224.0/19,100.64.0.0/11.
    This includes all address space(s) you have in your VNET if you have more than one, and peered VNETs.

  > **Notes:**
  - If you do not provide an existing virtual network, the template will create a new virtual network with the default address spaces and subnets described above. If you use an existing virtual network, make sure it already contains three subnets (Agent, Private Endpoint, and MCP) before deploying the template.
  - You must ensure the Foundry account was successfully created so that underlying caphost has also succeeded. Then proceed to deploying the project caphost bicep.
  - You must ensure the agent subnet is exclusively delegated to __Microsoft.App/environments__ and cannot be used by any other Azure resources.

### Limitations / Known Issues

1. The delegated agent subnet must be exclusively used by a single Foundry account. It cannot be shared across accounts.
2. The Foundry resource and the virtual network must be in the same Azure region. BYO resources (Storage, Cosmos DB, AI Search) may be in different regions.
3. For the virtual network IP range, you may use any Private Class A, B or C IP range. Private Class A IP address ranges (10.x.x.x) are only supported in the following regions: **Australia East, Brazil South, Canada East, East US, East US 2, France Central, Germany West Central, Italy North, Japan East, South Africa North, South Central US, South India, Spain Central, Sweden Central, UAE North, UK South, West US, West US 3.** Use Class B (172.16.x.x) or C (192.168.x.x) ranges for other regions. You may not use any other IP range that overlaps to the list above or uses public IP ranges.
4. There is no upgrade path from BYO VNet (this template) to Managed Virtual Network (template 18). A Foundry resource redeployment is required.
5. All projects within the same Foundry account share model deployments. Per-project model isolation is not supported.
6. Cosmos DB is deployed as single-region. Multi-region replication must be configured manually post-deployment.

### Switching Between Private and Public Access

The Foundry resource has **public network access disabled by default**. You can switch between the two modes by modifying the Bicep template.

#### To enable public access

In [modules-network-secured/ai-account-identity.bicep](modules-network-secured/ai-account-identity.bicep), change:

```bicep
// Change from:
publicNetworkAccess: 'Disabled'
// To:
publicNetworkAccess: 'Enabled'

// Also change:
defaultAction: 'Deny'
// To:
defaultAction: 'Allow'
```

This makes the Foundry resource accessible from the internet (e.g., for portal-based development without VPN).

#### To disable public access (default)

Revert the changes above, setting `publicNetworkAccess: 'Disabled'` and `defaultAction: 'Deny'`.

### Account Deletion Prerequisites and Cleanup Guidance

Before deleting an **Account** resource, it is essential to first delete the associated **Account Capability Host**. Failure to do so may result in residual dependencies—such as subnets and other provisioned resources (e.g., ACA applications)—remaining linked to the capability host. This can lead to errors such as **"Subnet already in use"** when attempting to reuse the same subnet in a different account deployment.

**Cleanup Options**

**1. Full Account Removal**: To completely remove an account, you must delete and purge the account. Simply deleting the account is not sufficient, you must purge so that deletion of the associated capability host is triggered. The service will automatically handle the removal of the capability host and any linked resources in the background. To purge the account, use the following [link](https://learn.microsoft.com/en-us/azure/ai-services/recover-purge-resources?tabs=azure-portal#purge-a-deleted-resource). Please allow approximately max of 20 minutes for all resources to be fully unlinked from the account.

**2. Retain Account, Remove Capability Host**: If you intend to retain the account but remove the capability host, execute the script `deleteCapHost.sh` located in this folder. After deletion, allow approximately max of 20 minutes for all resources to be fully unlinked from the account. To recreate the capability host for the account, use the script `createCapHost.sh` located in the same folder.

> **Important**: Before deleting the account capability host, ensure that the **project capability host** is deleted.

### Template Customization

Note: If not provided, the following resources will be created automatically for you:
- VNet and three subnets (Agent, PE, MCP)
- Azure Cosmos DB for NoSQL
- Azure AI Search
- Azure Storage
- Azure Container Registry (Premium SKU) with private endpoint *(when `enableContainerRegistry=true`)*

#### Parameters

> **⚠️ Important: Cosmos DB Connection Requirements**
>
> If you are creating the Cosmos DB connection manually (e.g., via REST API or ARM), ensure the following:
> - The `authType` **must** be set to `AAD`. This is the only supported authentication type for the Cosmos DB connection used by the Agent Service.
> - The `metadata` section **must** include the `ResourceId` property, set to the full Azure Resource ID of your Cosmos DB account. The Agent Service relies on this property to correctly identify and connect to your Cosmos DB resource. Omitting `ResourceId` from the metadata will cause the connection to fail.
>
> Example connection properties:
> ```json
> {
>   "category": "CosmosDB",
>   "authType": "AAD",
>   "metadata": {
>     "ApiType": "Azure",
>     "ResourceId": "/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.DocumentDB/databaseAccounts/{cosmosDbAccountName}",
>     "location": "{region}"
>   }
> }
> ```

| Parameter | Description | Default | Required |
|-----------|-------------|---------|----------|
| `location` | Azure region for deployment | `eastus2` | Yes |
| `aiServices` | Base name for the AI Services resource (2-40 lowercase chars) | `contoso` | No |
| `firstProjectName` | Name for the Foundry project | `project` | No |
| `modelName` | Model to deploy | `gpt-4o-mini` | No |
| `modelFormat` | Model provider | `OpenAI` | No |
| `modelVersion` | Model version | `2024-07-18` | No |
| `modelSkuName` | Model deployment SKU | `GlobalStandard` | No |
| `modelCapacity` | Tokens per minute (TPM) capacity | `30` | No |
| `vnetName` | Virtual Network name (ignored when `existingVnetResourceId` is set) | `agent-vnet` | No |
| `agentSubnetName` | Agent subnet name (ignored when `existingAgentSubnetResourceId` is set) | `agent-subnet` | No |
| `agentSubnetPrefix` | Address prefix for agent subnet | `''` (auto) | No |
| `peSubnetName` | Private endpoint subnet name (ignored when `existingPeSubnetResourceId` is set) | `pe-subnet` | No |
| `peSubnetPrefix` | Address prefix for PE subnet | `''` (auto) | No |
| `mcpSubnetName` | MCP subnet name (ignored when `existingMcpSubnetResourceId` is set) | `mcp-subnet` | No |
| `mcpSubnetPrefix` | Address prefix for MCP subnet | `''` (auto) | No |
| `existingVnetResourceId` | Full ARM Resource ID of an existing VNet | `''` (creates new) | No |
| `existingAgentSubnetResourceId` | Full ARM ID of an existing agent subnet to reuse as-is | `''` (creates) | No |
| `existingPeSubnetResourceId` | Full ARM ID of an existing PE subnet to reuse as-is | `''` (creates) | No |
| `existingMcpSubnetResourceId` | Full ARM ID of an existing MCP subnet to reuse as-is | `''` (creates) | No |
| `vnetAddressPrefix` | Address space for new VNet | `''` | No |
| `existingAiSearchResourceId` | ARM Resource ID of existing AI Search. Use this when the deployment region has no Search capacity. | `''` (creates new) | No |
| `existingAzureStorageAccountResourceId` | ARM Resource ID of existing Storage account | `''` (creates new) | No |
| `existingAzureCosmosDBAccountResourceId` | ARM Resource ID of existing Cosmos DB | `''` (creates new) | No |
| `existingFabricWorkspaceResourceId` | ARM Resource ID of existing Fabric workspace | `''` | No |
| `existingDnsZones` | Map of `'<zoneFqdn>': { subscriptionId, resourceGroup }` — see [Use existing Private DNS zones](#5-use-existing-private-dns-zones-cross-rg--cross-subscription) | All `{ subscriptionId: '', resourceGroup: '' }` (creates new) | No |
| `enableContainerRegistry` | When `true`, creates an Azure Container Registry (Premium SKU) with a private endpoint in the PE subnet, a `privatelink.azurecr.io` DNS zone, and an AcrPull role assignment for the project managed identity. | `true` | No |
| `developerIpCidr` | Developer IP CIDR to allowlist for ACR push access (e.g., `203.0.113.0/26`). When set, enables public network access with a deny-all default + an IP allowlist rule so developers can push images. When empty, public access remains fully disabled. | `''` | No |

> **Standard Agent connection requirement:** Keep `deployAiSearch = true` for the BYO Standard Agent setup documented here. A production deployment using this template rejected a partial Cosmos DB + Storage connection set with `All connections must be provided, else omitted`. If AI Search cannot be created in the primary region, create it in a region with capacity and set `existingAiSearchResourceId` instead of disabling Search.

> **Naming change (May 2026):** `aiSearchResourceId`, `azureStorageAccountResourceId`, `azureCosmosDBAccountResourceId`, and `fabricWorkspaceResourceId` were renamed to `existingAiSearchResourceId`, `existingAzureStorageAccountResourceId`, `existingAzureCosmosDBAccountResourceId`, and `existingFabricWorkspaceResourceId` for consistency with the `existing*ResourceId` pattern used by VNet and subnet params. Update existing parameter files accordingly.

#### BYO Resource Details

1. **Use Existing Virtual Network and Subnets**

To use an existing VNet and subnets, set the `existingVnetResourceId` parameter to the full ARM ID of the target VNet. Provide the names (or, recommended, the full ARM IDs) of the three subnets you want to use.

There are two levels of "existing" support:

* **Existing VNet, let the template manage subnets** — set only `existingVnetResourceId` and the per-subnet `*Name` / `*Prefix` params. The template will look up the VNet and create/update the three subnets inside it.
* **Existing VNet AND existing subnets (recommended for shared / production VNets)** — also set `existingAgentSubnetResourceId`, `existingPeSubnetResourceId`, and/or `existingMcpSubnetResourceId` to the full ARM IDs of subnets you already have. When set, those subnets are referenced as-is and **not created or modified** — preserving their existing NSGs, route tables, and delegations.

Example:

```bicep
param existingVnetResourceId        = '/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.Network/virtualNetworks/<vnet>'
param existingAgentSubnetResourceId = '/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.Network/virtualNetworks/<vnet>/subnets/agent-subnet'
param existingPeSubnetResourceId    = '/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.Network/virtualNetworks/<vnet>/subnets/pe-subnet'
param existingMcpSubnetResourceId   = '/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.Network/virtualNetworks/<vnet>/subnets/mcp-subnet'
param existingDnsZones = {
  'privatelink.services.ai.azure.com': { subscriptionId: '', resourceGroup: 'shared-dns-rg' }   // existing zone, same sub, different RG
  'privatelink.openai.azure.com':      { subscriptionId: '', resourceGroup: '' }                // create a new zone in this deployment’s RG
  // ... etc
}
```

💡 **When to use which**:
* If the VNet is yours and the subnets are empty/unused → just set `existingVnetResourceId`.
* If the VNet is shared with other workloads → always set the `existing*SubnetResourceId` params too. Otherwise, the template will issue subnet PUTs that can fail with `AnotherOperationInProgress` or, worse, succeed and overwrite settings managed by another team.

💡 If subnets information is provided then make sure it exist within the specified VNet to avoid deployment errors. If subnet information is not provided, the template will create subnets with the default address space.


2. **Use an existing Azure Cosmos DB for NoSQL**

To use an existing Cosmos DB for NoSQL resource, set `existingAzureCosmosDBAccountResourceId` to the full Azure Resource ID of the target Cosmos DB.
- `param existingAzureCosmosDBAccountResourceId = '/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.DocumentDB/databaseAccounts/{cosmosDbAccountName}'`


3. **Use an existing Azure AI Search resource**

To use an existing Azure AI Search resource, set `existingAiSearchResourceId` to the full ARM ID of the target search service.
 - `param existingAiSearchResourceId = '/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Search/searchServices/{searchServiceName}'`

> **AI Search → AI Services connectivity**: This template configures AI Services with `networkAcls.bypass: AzureServices`, which allows Azure AI Search to reach AI Services through the trusted-services bypass. This works for most scenarios. If your security policy requires removing the bypass (setting it to `None`), deploy [Shared Private Links](../deployment-tools/networking/README.md) from AI Search to AI Services instead — this creates a private endpoint from AI Search's managed infrastructure directly into AI Services via Private Link.


4. **Use an existing Azure Storage account**

To use an existing Azure Storage account, set `existingAzureStorageAccountResourceId` to the full ARM ID of the target storage account.
- `param existingAzureStorageAccountResourceId = '/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Storage/storageAccounts/{storageAccountName}'`

5. **Use existing Private DNS zones (cross-RG / cross-subscription)**

The `existingDnsZones` parameter controls, **per zone**, whether the template creates a new private DNS zone in this deployment’s resource group or references an existing one (optionally in another resource group and/or subscription).

Each map value is an object with two optional properties:

| Property | Meaning |
|---|---|
| `resourceGroup` | RG holding the existing zone. **Empty `''` → create a new zone in this deployment’s RG.** Non-empty → reference the existing zone in that RG. |
| `subscriptionId` | Subscription holding the existing zone. Empty `''` defaults to the current subscription. Only used when `resourceGroup` is non-empty. |

Three usage modes:

```bicep
param existingDnsZones = {
  // (a) Create a new zone in this deployment's RG (default behavior)
  'privatelink.blob.core.windows.net':       { subscriptionId: '', resourceGroup: '' }

  // (b) Reference an existing zone in another RG, SAME subscription
  'privatelink.openai.azure.com':            { subscriptionId: '', resourceGroup: 'shared-dns-rg' }

  // (c) Reference an existing zone in another RG and ANOTHER subscription
  'privatelink.search.windows.net':          { subscriptionId: '11111111-2222-3333-4444-555555555555', resourceGroup: 'hub-dns-rg' }
}
```

> ⚠️ **You must pre-link the VNet to any referenced zone.** When the template references an existing zone (modes b and c), it intentionally **does not create the `virtualNetworkLinks` resource** — the deployment identity may not have write rights in the zone’s RG/subscription. Ensure the zone is already linked to the VNet hosting the private endpoints, otherwise name resolution will fail even though the deployment succeeds.

> ⚠️ **Cross-subscription RBAC.** The deployment principal needs `Private DNS Zone Contributor` (or at least `reader` + permission to write zone groups) on each referenced zone’s scope. For mode (c), grant this in the target subscription.

> 💡 **Migrating from the old string format.** Earlier versions accepted `'<zone>': '<rgName>'`. Replace each value with `{ subscriptionId: '', resourceGroup: '<rgName>' }` (or `{ subscriptionId: '', resourceGroup: '' }` to create new).

---

## Manual deployment with Azure CLI

The following procedure starts with an empty resource group, deploys the private Foundry account and project, verifies the result, and then deploys a private MCP server. It also includes the recovery paths that were required during a successful real-world deployment.

Run all commands from the `19-private-network-agent-tools` directory. The examples use Bash in Azure Cloud Shell.

### Step 1: Sign in and select the subscription

```bash
az login

export SUBSCRIPTION_ID="<subscription-guid>"
export RESOURCE_GROUP="<new-resource-group-name>"
export LOCATION="eastus2"
export DEPLOYMENT_NAME="foundry-private-agent-tools"
export PARAMETER_FILE="main.local.bicepparam"

az account set --subscription "$SUBSCRIPTION_ID"
az account show --query '{subscription:name, subscriptionId:id, tenantId:tenantId}' -o table
```

The deployment identity needs permission to create all resources and role assignments. Use **Owner**, or **Contributor** together with **Role Based Access Control Administrator**, at the target scope.

### Step 2: Install tools and register resource providers

```bash
az version
az bicep version
az extension add --name containerapp --upgrade

for provider in \
  Microsoft.KeyVault \
  Microsoft.CognitiveServices \
  Microsoft.Storage \
  Microsoft.DocumentDB \
  Microsoft.Search \
  Microsoft.Network \
  Microsoft.App \
  Microsoft.ContainerRegistry \
  Microsoft.Insights \
  Microsoft.OperationalInsights; do
  az provider register --namespace "$provider"
done

az provider list \
  --query "[?namespace=='Microsoft.CognitiveServices' || namespace=='Microsoft.Storage' || namespace=='Microsoft.DocumentDB' || namespace=='Microsoft.Search' || namespace=='Microsoft.Network' || namespace=='Microsoft.App'].{Provider:namespace,State:registrationState}" \
  -o table
```

Do not continue until each provider in the table reports `Registered`.

### Step 3: Create the resource group

```bash
az group create --name "$RESOURCE_GROUP" --location "$LOCATION"
```

The Foundry account and VNet must use the same region. Before choosing the region, confirm that it has quota for the selected model and capacity for Azure AI Search and a VNet-integrated Container Apps environment.

### Step 4: Create a deployment parameter file

Create a local copy so your environment values are not mixed with the checked-in example:

```bash
cp main.bicepparam "$PARAMETER_FILE"
```

Open `main.local.bicepparam` and review every value. At minimum, set:

1. `location`, `aiServices`, `firstProjectName`, and `displayName`.
2. The model name, version, SKU, and capacity available in your subscription.
3. Non-overlapping VNet and subnet CIDRs. The agent subnet and MCP subnet must be delegated exclusively to `Microsoft.App/environments`.
4. All `existing*ResourceId` values. Leave them empty to create resources, or replace them with IDs from your subscription.
5. `existingDnsZones`. Referenced zones must already be linked to the deployment VNet.
6. `enableContainerRegistry` and, when needed, `developerIpCidr`.

> **Important:** The checked-in `main.bicepparam` records a previously tested environment and contains a concrete `existingAiSearchResourceId`. Replace that value with your own Search resource ID or set it to `''` to create a new Search service. Do not deploy with another subscription's resource ID.

For a new VNet and new backing resources, the relevant values should resemble:

```bicep
param location = 'eastus2'
param aiServices = '<globally-unique-prefix>'
param firstProjectName = 'project'

param vnetAddressPrefix = '192.168.0.0/16'
param agentSubnetPrefix = '192.168.0.0/24'
param peSubnetPrefix = '192.168.1.0/24'
param mcpSubnetPrefix = '192.168.2.0/24'

param existingVnetResourceId = ''
param existingAgentSubnetResourceId = ''
param existingPeSubnetResourceId = ''
param existingMcpSubnetResourceId = ''
param existingAiSearchResourceId = ''
param existingAzureStorageAccountResourceId = ''
param existingAzureCosmosDBAccountResourceId = ''
param deployAiSearch = true
```

If you use existing subnets, specify their full ARM IDs so the template references them without overwriting existing NSGs, route tables, or delegations.

### Step 5: Handle AI Search regional capacity when necessary

First try the primary region. If the deployment returns `InsufficientResourcesAvailable` for Azure AI Search, create a Standard Search service in another supported region and use its resource ID:

```bash
export SEARCH_LOCATION="westus3"
export SEARCH_NAME="<globally-unique-search-name>"

az search service create \
  --name "$SEARCH_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --location "$SEARCH_LOCATION" \
  --sku standard \
  --partition-count 1 \
  --replica-count 1

az search service show \
  --name "$SEARCH_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --query id -o tsv
```

Put the returned ID in `existingAiSearchResourceId` and keep `deployAiSearch = true`. The Foundry account and VNet still remain in the primary region; only Search is in the alternate region.

### Step 6: Validate before deployment

```bash
az bicep build --file main.bicep

az deployment group what-if \
  --name "$DEPLOYMENT_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --template-file main.bicep \
  --parameters "$PARAMETER_FILE"
```

Review the `what-if` output for unexpected deletes, existing-subnet modifications, policy denials, invalid regions, and naming conflicts. Resolve those issues before continuing.

### Step 7: Deploy the template

```bash
az deployment group create \
  --name "$DEPLOYMENT_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --template-file main.bicep \
  --parameters "$PARAMETER_FILE"
```

Check the final state and inspect failed operations if necessary:

```bash
az deployment group show \
  --name "$DEPLOYMENT_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --query 'properties.{state:provisioningState,error:error}'

az deployment operation group list \
  --name "$DEPLOYMENT_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --query "[?properties.provisioningState=='Failed'].{resource:properties.targetResource.resourceName,error:properties.statusMessage.error}" \
  -o jsonc
```

The deployment can take a long time while capability hosts and private endpoints are provisioned. Do not start a second deployment while the first is still running.

### Step 8: Discover the generated resource names

The template appends a deterministic four-character suffix to account and project names. Discover the generated values instead of guessing them:

```bash
export ACCOUNT_ID=$(az cognitiveservices account list \
  --resource-group "$RESOURCE_GROUP" \
  --query "[?kind=='AIServices'] | [0].id" -o tsv)
export ACCOUNT_NAME="${ACCOUNT_ID##*/}"

export PROJECT_ID=$(az rest --method get \
  --url "${ACCOUNT_ID}/projects?api-version=2025-04-01-preview" \
  --query 'value[0].id' -o tsv)
export PROJECT_NAME="${PROJECT_ID##*/}"
export PROJECT_ENDPOINT="https://${ACCOUNT_NAME}.services.ai.azure.com/api/projects/${PROJECT_NAME}"

export STORAGE_NAME=$(az storage account list -g "$RESOURCE_GROUP" --query '[0].name' -o tsv)
export COSMOS_NAME=$(az cosmosdb list -g "$RESOURCE_GROUP" --query '[0].name' -o tsv)
export SEARCH_NAME=$(az search service list -g "$RESOURCE_GROUP" --query '[0].name' -o tsv)

printf 'Account:  %s\nProject:  %s\nEndpoint: %s\nStorage:  %s\nCosmos:   %s\nSearch:   %s\n' \
  "$ACCOUNT_NAME" "$PROJECT_NAME" "$PROJECT_ENDPOINT" "$STORAGE_NAME" "$COSMOS_NAME" "$SEARCH_NAME"
```

If Search is in another resource group, set `SEARCH_NAME` to that service name manually for the remaining checks.

### Step 9: Verify networking and security

```bash
# Confirm the deployment completed.
az deployment group show -g "$RESOURCE_GROUP" -n "$DEPLOYMENT_NAME" \
  --query properties.provisioningState -o tsv

# Confirm all expected private endpoints exist and are approved.
az network private-endpoint list -g "$RESOURCE_GROUP" \
  --query '[].{name:name,state:privateLinkServiceConnections[0].privateLinkServiceConnectionState.status,subnet:subnet.id}' \
  -o table

# Confirm the Foundry account is private.
az cognitiveservices account show -g "$RESOURCE_GROUP" -n "$ACCOUNT_NAME" \
  --query 'properties.{publicNetworkAccess:publicNetworkAccess,defaultAction:networkAcls.defaultAction}' \
  -o table

# Confirm agent subnet delegation.
az network vnet subnet show -g "$RESOURCE_GROUP" --vnet-name agent-vnet --name agent-subnet \
  --query '{prefix:addressPrefix,delegations:delegations[].serviceName}' -o jsonc
```

Run the DNS checks from a VM, VPN-connected workstation, ExpressRoute-connected network, or Bastion jump box that can use the VNet's private DNS links:

```bash
nslookup "${ACCOUNT_NAME}.services.ai.azure.com"
nslookup "${STORAGE_NAME}.blob.core.windows.net"
nslookup "${COSMOS_NAME}.documents.azure.com"
nslookup "${SEARCH_NAME}.search.windows.net"
```

Each service should resolve through its `privatelink` name to a private IP address. The Foundry portal and project endpoint are not reachable from a normal internet connection while public network access is disabled.

### Step 10: Deploy and test a private MCP server

Continue with [MCP server deployment](#mcp-server-deployment), then run the test in [Testing agents with private resources](#testing-agents-with-private-resources).

### Recovery: project connection deployment hangs

In one production-like deployment, the project connection resources were created within seconds but ARM continued polling their `PUT` operations for about an hour. That blocked the role assignments and project capability host.

Before using the recovery procedure, confirm that the deployment has failed or been cancelled and that all three project connections exist:

```bash
az rest --method get \
  --url "${PROJECT_ID}/connections?api-version=2025-04-01-preview" \
  --query 'value[].{name:name,state:properties.provisioningState}' -o table
```

If Storage, Cosmos DB, and Search connections are present, complete the pre-capability-host RBAC assignments and create the project capability host manually:

```bash
export PROJECT_PRINCIPAL_ID=$(az rest --method get \
  --url "${PROJECT_ID}?api-version=2025-04-01-preview" \
  --query identity.principalId -o tsv)
export STORAGE_ID=$(az storage account show -g "$RESOURCE_GROUP" -n "$STORAGE_NAME" --query id -o tsv)
export COSMOS_ID=$(az cosmosdb show -g "$RESOURCE_GROUP" -n "$COSMOS_NAME" --query id -o tsv)
export SEARCH_ID=$(az search service list \
  --query "[?name=='${SEARCH_NAME}'] | [0].id" -o tsv)

az role assignment create --assignee-object-id "$PROJECT_PRINCIPAL_ID" --assignee-principal-type ServicePrincipal \
  --role "Storage Blob Data Contributor" --scope "$STORAGE_ID"
az role assignment create --assignee-object-id "$PROJECT_PRINCIPAL_ID" --assignee-principal-type ServicePrincipal \
  --role "Cosmos DB Operator" --scope "$COSMOS_ID"
az role assignment create --assignee-object-id "$PROJECT_PRINCIPAL_ID" --assignee-principal-type ServicePrincipal \
  --role "Search Index Data Contributor" --scope "$SEARCH_ID"
az role assignment create --assignee-object-id "$PROJECT_PRINCIPAL_ID" --assignee-principal-type ServicePrincipal \
  --role "Search Service Contributor" --scope "$SEARCH_ID"

az rest --method put \
  --url "${PROJECT_ID}/capabilityHosts/caphostproj?api-version=2025-04-01-preview" \
  --body "{
    \"properties\": {
      \"capabilityHostKind\": \"Agents\",
      \"storageConnections\": [\"${STORAGE_NAME}\"],
      \"threadStorageConnections\": [\"${COSMOS_NAME}\"],
      \"vectorStoreConnections\": [\"${SEARCH_NAME}\"]
    }
  }"
```

The post-capability-host assignments are also required. Format the project's internal workspace ID, add the constrained Storage Blob Data Owner assignment, and add the Cosmos DB SQL data-plane role:

```bash
export RAW_WORKSPACE_ID=$(az rest --method get \
  --url "${PROJECT_ID}?api-version=2025-04-01-preview" \
  --query properties.internalId -o tsv)
export WORKSPACE_ID="${RAW_WORKSPACE_ID:0:8}-${RAW_WORKSPACE_ID:8:4}-${RAW_WORKSPACE_ID:12:4}-${RAW_WORKSPACE_ID:16:4}-${RAW_WORKSPACE_ID:20:12}"

export STORAGE_CONDITION="((!(ActionMatches{'Microsoft.Storage/storageAccounts/blobServices/containers/blobs/tags/read'}) AND !(ActionMatches{'Microsoft.Storage/storageAccounts/blobServices/containers/blobs/filter/action'}) AND !(ActionMatches{'Microsoft.Storage/storageAccounts/blobServices/containers/blobs/tags/write'})) OR (@Resource[Microsoft.Storage/storageAccounts/blobServices/containers:name] StringStartsWithIgnoreCase '${WORKSPACE_ID}' AND @Resource[Microsoft.Storage/storageAccounts/blobServices/containers:name] StringLikeIgnoreCase '*-azureml-agent'))"

az role assignment create --assignee-object-id "$PROJECT_PRINCIPAL_ID" --assignee-principal-type ServicePrincipal \
  --role "Storage Blob Data Owner" --scope "$STORAGE_ID" \
  --condition "$STORAGE_CONDITION" --condition-version 2.0

az cosmosdb sql role assignment create \
  --account-name "$COSMOS_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --scope "/" \
  --principal-id "$PROJECT_PRINCIPAL_ID" \
  --role-definition-id "00000000-0000-0000-0000-000000000002"
```

List the assignments and verify the capability host before testing:

```bash
az role assignment list --assignee "$PROJECT_PRINCIPAL_ID" --all -o table
az rest --method get \
  --url "${PROJECT_ID}/capabilityHosts/caphostproj?api-version=2025-04-01-preview" \
  --query '{name:name,state:properties.provisioningState}' -o jsonc
```

### Cleanup

Delete capability hosts before deleting or purging the Foundry account. Otherwise, the service association can keep the delegated subnet locked.

```bash
# Delete the project capability host.
az rest --method delete \
  --url "${PROJECT_ID}/capabilityHosts/caphostproj?api-version=2025-04-01-preview"

# Delete any account-level capability hosts returned by the service.
for capability_host_id in $(az rest --method get \
  --url "${ACCOUNT_ID}/capabilityHosts?api-version=2025-04-01-preview" \
  --query 'value[].id' -o tsv); do
  az rest --method delete --url "${capability_host_id}?api-version=2025-04-01-preview"
done

# Delete the MCP application before its environment and network resources.
az containerapp delete -g "$RESOURCE_GROUP" -n mcp-http-server --yes 2>/dev/null || true
az containerapp env delete -g "$RESOURCE_GROUP" -n mcp-env --yes 2>/dev/null || true

# Preserve these values for the purge command, then delete the resource group.
export ACCOUNT_TO_PURGE="$ACCOUNT_NAME"
export ACCOUNT_LOCATION="$LOCATION"
az group delete --name "$RESOURCE_GROUP" --yes

# Purge the soft-deleted Foundry account before reusing its name or subnet.
az cognitiveservices account purge \
  --resource-group "$RESOURCE_GROUP" \
  --name "$ACCOUNT_TO_PURGE" \
  --location "$ACCOUNT_LOCATION"
```

Allow up to approximately 20 minutes for capability-host resources and subnet service associations to unlink. If a retry fails with `Subnet already in use`, wait for unlinking to finish or deploy with a new VNet and subnet.

For automated teardown, the repository cleanup tool described in [deployment-tools/cleanup](../deployment-tools/cleanup/README.md) performs the required project capability host, account capability host, purge, and service-association-link sequence.

---

## Network Secured Agent Project Architecture Deep Dive

```
┌─────────────────────────────────────────────────────────────────────┐
│  Secure Access (VPN Gateway / ExpressRoute / Azure Bastion)         │
└──────────────────────────────────┬──────────────────────────────────┘
                                   │
                    ┌──────────────▼──────────────┐
                    │   Microsoft Foundry          │
                    │   (publicNetworkAccess:      │
                    │        DISABLED)             │
                    │                              │
                    │  ┌────────────────────────┐  │
                    │  │   Foundry Project       │  │
                    │  │   (Agent Workspace)     │  │
                    │  └───────────┬────────────┘  │
                    └──────────────┼──────────────┘
                                   │ Subnet Delegation
                    ┌──────────────▼──────────────┐
                    │   BYO Virtual Network        │
                    │   (192.168.0.0/16)           │
                    │                              │
                    │  ┌──────────────────────┐    │
                    │  │ Agent Subnet          │   │
                    │  │ (192.168.0.0/24)      │   │  ◄── Delegated to
                    │  │ Microsoft.App/envs    │   │      Microsoft.App/environments
                    │  └──────────────────────┘    │
                    │                              │
                    │  ┌──────────────────────┐    │
                    │  │ PE Subnet             │   │
                    │  │ (192.168.1.0/24)      │   │
                    │  │                       │   │
                    │  │ ┌────────┐ ┌────────┐ │   │
                    │  │ │Storage │ │Cosmos  │ │   │  ◄── Private endpoints
                    │  │ └────────┘ └────────┘ │   │      (no public access)
                    │  │ ┌────────┐ ┌────────┐ │   │
                    │  │ │Search  │ │Foundry │ │   │
                    │  │ └────────┘ └────────┘ │   │
                    │  └──────────────────────┘    │
                    │                              │
                    │  ┌──────────────────────┐    │
                    │  │ MCP Subnet            │   │
                    │  │ (192.168.2.0/24)      │   │
                    │  │                       │   │
                    │  │ ┌────────┐ ┌────────┐ │   │
                    │  │ │  MCP   │ │OpenAPI │ │   │  ◄── Tools behind VNet
                    │  │ │Servers │ │ Tools  │ │   │
                    │  │ └────────┘ └────────┘ │   │
                    │  │ ┌────────┐ ┌────────┐ │   │
                    │  │ │Azure   │ │  A2A   │ │   │
                    │  │ │Funcs   │ │Agents  │ │   │
                    │  │ └────────┘ └────────┘ │   │
                    │  └──────────────────────┘    │
                    └──────────────────────────────┘
```

> **Tip:** For detailed layer-by-layer deployment diagrams, see the `diagrams/` folder.

### Core Components

**Microsoft Foundry** resource
- Central orchestration point
- Manages service connections
- Set networking and policy configurations

**Foundry** project
- Defines the workspace configuration
- Service integration
- Agents are created within a specific project, and each project acts as an isolated workspace. This means:
  - All agents in the same project share access to the same file storage, thread storage (conversation history), and search indexes.
  - Data is isolated between projects. Agents in one project cannot access resources from another. Projects are currently the unit of sharing and isolation in Foundry. See the what is AI foundry article for more information on Foundry projects.

**Bring Your Own (BYO) Azure Resources**: ensures all sensitive data remains under customer control. All agents created using our service are stateful, meaning they retain information across interactions. With this setup, agent states are automatically stored in customer-managed, single-tenant resources. The required Bring Your Own Resources include:
- BYO File Storage: All files uploaded by developers (during agent configuration) or end-users (during interactions) are stored directly in the customer's Azure Storage account.
- BYO Search: All vector stores created by the agent leverage the customer's Azure AI Search resource.
- BYO Thread Storage: All customer messages and conversation history will be stored in the customer's own Azure Cosmos DB account.

By bundling these BYO features (file storage, search, and thread storage), the standard setup guarantees that your deployment is secure by default. All data processed by Microsoft Foundry Agent Service is automatically stored at rest in your own Azure resources, helping you meet internal policies, compliance requirements, and enterprise security standards.

### Azure Resources Created

Microsoft Foundry (Cognitive Services)
- Type: Microsoft.CognitiveServices/accounts
- API version: 2025-04-01-preview
- Kind: AIServices
- SKU: S0
- Identity: System-assigned
- Features:
  - Custom subdomain name
  - Disabled public network access
  - Network ACLs with Azure Services bypass

AI Model Deployment
- Type: Microsoft.CognitiveServices/accounts/deployments
- API version: 2025-04-01-preview
- SKU: Based on modelSkuName parameter, capacity set by modelCapacity
- Model properties:
  - Name: From modelName parameter
  - Format: From modelFormat parameter
  - Version: From modelVersion parameter

Azure AI Search
- Type: Microsoft.Search/searchServices
- API version: 2024-06-01-preview
- SKU: standard
- Partition Count: 1
- Replica Count: 1
- Hosting Mode: default
- Semantic Search: disabled
- Features:
  -  Disabled public network access
  -  AAD auth with HTTP 401 challenge
  -  System-assigned managed identity

Storage Account
- Type: Microsoft.Storage/storageAccounts
- API version: 2023-05-0
- Kind: StorageV2
- SKU: ZRS or GRS (region dependent; use Standard_GRS if ZRS not available)
- Features:
  - Blob service, Queue service (if Azure Function Tool supported)
  - Minimum TLS Version: 1.2
  - Block public blob access
  - Disabled public network access
  - Force Azure AD authentication (SharedKey access disabled)

Cosmos DB Account
- Type: Microsoft.DocumentDB/databaseAccounts
- API version: 2024-11-15
- Kind: GlobalDocumentDB (SQL API)
- Consistency Level: Session
- Database Account Offer Type: Standard
- Features:
  - Disabled public network access
  - Disabled local auth
  - Single region deployment

Azure Monitor (Application Insights & Log Analytics)
- Log Analytics Workspace: Microsoft.OperationalInsights/workspaces
  - SKU: PerGB2018
  - Retention: 30 days
- Application Insights: Microsoft.Insights/components
  - Kind: web
  - Linked to Log Analytics workspace
  - Public ingestion disabled (reached privately via AMPLS)
- Azure Monitor Private Link Scope (AMPLS): microsoft.insights/privateLinkScopes
  - Access mode: PrivateOnly ingestion, Open query
  - Scoped resources: Application Insights + Log Analytics
  - Enables hosted agents to export telemetry via private network

### Network Security Design
This implementation utilizes a BYO VNet (Bring Your Own Virtual Network) approach, also known as custom VNet support with subnet delegation. Within your existing virtual network, delegated subnets will be created.

Network Security
- Public network access disabled
- Private endpoints for all services
- Network ACLs with deny by default

**Network Infrastructure**
- A Virtual Network (192.168.0.0/16) is created (if existing isn't passed in)
- Agent Subnet (192.168.0.0/24): Hosts Agent client
- Private endpoint Subnet (192.168.1.0/24): Hosts private endpoints
- MCP Subnet (192.168.2.0/24): Hosts MCP servers, OpenAPI tools, Azure Functions, and A2A agents

**Private Endpoints**
Private endpoints ensure secure, internal-only connectivity. Private endpoints are created for the following:
- Microsoft Foundry
- Azure AI Search
- Azure Storage
- Azure Cosmos DB
- Azure Monitor Private Link Scope (AMPLS) — enables telemetry export from hosted agents

**Private DNS Zones**
| Private Link Resource Type | Sub Resource | Private DNS Zone Name | Public DNS Zone Forwarders |
|----------------------------|--------------|------------------------|-----------------------------|
| **Microsoft Foundry**       | account      | `privatelink.cognitiveservices.azure.com`<br>`privatelink.openai.azure.com`<br>`privatelink.services.ai.azure.com` | `cognitiveservices.azure.com`<br>`openai.azure.com`<br>`services.ai.azure.com` |
| **Azure AI Search**        | searchService| `privatelink.search.windows.net` | `search.windows.net` |
| **Azure Cosmos DB**        | Sql          | `privatelink.documents.azure.com` | `documents.azure.com` |
| **Azure Storage**          | blob         | `privatelink.blob.core.windows.net` | `blob.core.windows.net` |
| **Azure Monitor (AMPLS)**  | azuremonitor | `privatelink.monitor.azure.com`<br>`privatelink.oms.opinsights.azure.com`<br>`privatelink.ods.opinsights.azure.com`<br>`privatelink.agentsvc.azure-automation.net` | `monitor.azure.com`<br>`oms.opinsights.azure.com`<br>`ods.opinsights.azure.com`<br>`agentsvc.azure-automation.net` |

### Authentication & Authorization

- **Managed Identity**
  - Zero-trust security model
  - No credential storage
  - Platform-managed rotation

  This template uses System Managed Identity, but User Assigned Managed Identity is also supported.

- **Role Assignments**
  - **Azure AI Search**
    - Search Index Data Contributor (`8ebe5a00-799e-43f5-93ac-243d3dce84a7`)
    - Search Service Contributor (`7ca78c08-252a-4471-8644-bb5ff32d4ba0`)
  - **Azure Storage Account**
    - Storage Blob Data Owner (`b7e6dc6d-f1e8-4753-8033-0f276bb0955b`)
    - Storage Queue Data Contributor (`974c5e8b-45b9-4653-ba55-5f855dd0fb88`) (if Azure Function tool enabled)
    - Two containers will automatically be provisioned during the project create capability host process:
      - Azure Blob Storage Container: `<workspaceId>-azureml-blobstore`
        - Storage Blob Data Contributor
      - Azure Blob Storage Container: `<workspaceId>-agents-blobstore`
        - Storage Blob Data Owner
  - **Cosmos DB for NoSQL**
    - Cosmos DB Operator (`230815da-be43-4aae-9cb4-875f7bd000aa`)
    - Cosmos DB Built-in Data Contributor
    - Three containers will automatically be provisioned during the create capability host process:
      - Cosmos DB for NoSQL container: `<${projectWorkspaceId}>-thread-message-store`
      - Cosmos DB for NoSQL container: `<${projectWorkspaceId}>-system-thread-message-store`
      - Cosmos DB for NoSQL container: `<${projectWorkspaceId}>-agent-entity-store`

---

## Connecting to a Private Foundry Resource

When public network access is disabled (the default), you need a secure connection to reach the Foundry resource. Azure provides three methods:

1. **Azure VPN Gateway** — Connect from your local network to the Azure VNet over an encrypted tunnel.
2. **Azure ExpressRoute** — Use a private, dedicated connection from your on-premises infrastructure to Azure.
3. **Azure Bastion** — Use a jump box VM on the VNet, accessed securely through the Azure portal.

For detailed setup instructions, see: [Securely connect to Azure AI Foundry](https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/configure-private-link?view=foundry#securely-connect-to-foundry).

---

## Testing Agents with Private Resources

### Option 1: Portal Testing

If the Foundry resource has **public network access enabled**, you can test directly in the portal:

1. Navigate to [Azure AI Foundry portal](https://ai.azure.com)
2. Select your project
3. Create an agent with AI Search tool
4. Test that the agent can query the private AI Search index

If the Foundry resource has **public network access disabled** (default), you need to connect via VPN Gateway, ExpressRoute, or Azure Bastion before accessing the portal. See [Connecting to a Private Foundry Resource](#connecting-to-a-private-foundry-resource).

### Option 2: SDK Testing

Run this test from a VNet-connected client after completing [MCP server deployment](#mcp-server-deployment). The signed-in identity, or the VM's managed identity, needs **Azure AI Developer** and **Cognitive Services User** on the Foundry account.

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install --upgrade azure-ai-projects azure-identity openai

export PROJECT_ENDPOINT="https://${ACCOUNT_NAME}.services.ai.azure.com/api/projects/${PROJECT_NAME}"
export MODEL_NAME="gpt-4o-mini"
export MCP_SERVER_PRIVATE="https://${MCP_FQDN}/noauth/mcp"

python3 tests/test_mcp_tools_agents_v2.py --test private --retry 3
```

A successful run reports both `connectivity: PASSED` and `agent_private: PASSED`, followed by `ALL TESTS PASSED`. This validates the direct MCP session flow and an agent invocation through the private MCP endpoint. The test uses `DefaultAzureCredential`; do not put credentials in the README or source files.

See [tests/TESTING-GUIDE.md](tests/TESTING-GUIDE.md) for AI Search, OpenAPI, Azure Functions, A2A, and Fabric Data Agent testing.

---

## MCP Server Deployment

The following steps deploy the same prebuilt Streamable HTTP MCP server used by the repository tests. The Container App has external ingress within an **internal-only** Container Apps environment, so its FQDN is reachable from the VNet but not from the public internet.

### 1. Create a registry and pull identity

The template can create a private Premium ACR for production images. For this reproducible sample, create a separate Basic registry and import the public test image through the ACR service. Choose a globally unique registry name.

```bash
export MCP_ACR_NAME="<globally-unique-acr-name>"
export MCP_IDENTITY_NAME="mcp-identity"

az acr create -g "$RESOURCE_GROUP" -n "$MCP_ACR_NAME" --sku Basic -l "$LOCATION"
az acr import -n "$MCP_ACR_NAME" \
  --source retrievaltestacr.azurecr.io/multi-auth-mcp/api-multi-auth-mcp-env:latest \
  --image multi-auth-mcp:latest

az identity create -g "$RESOURCE_GROUP" -n "$MCP_IDENTITY_NAME" -l "$LOCATION"
export MCP_IDENTITY_ID=$(az identity show -g "$RESOURCE_GROUP" -n "$MCP_IDENTITY_NAME" --query id -o tsv)
export MCP_IDENTITY_PRINCIPAL=$(az identity show -g "$RESOURCE_GROUP" -n "$MCP_IDENTITY_NAME" --query principalId -o tsv)
export MCP_ACR_ID=$(az acr show -g "$RESOURCE_GROUP" -n "$MCP_ACR_NAME" --query id -o tsv)

az role assignment create \
  --assignee-object-id "$MCP_IDENTITY_PRINCIPAL" \
  --assignee-principal-type ServicePrincipal \
  --role AcrPull \
  --scope "$MCP_ACR_ID"
```

### 2. Create an internal Container Apps environment

```bash
export MCP_SUBNET_ID=$(az network vnet subnet show \
  -g "$RESOURCE_GROUP" --vnet-name agent-vnet -n mcp-subnet --query id -o tsv)

az containerapp env create \
  --resource-group "$RESOURCE_GROUP" \
  --name mcp-env \
  --location "$LOCATION" \
  --infrastructure-subnet-resource-id "$MCP_SUBNET_ID" \
  --internal-only true
```

If this returns `ManagedEnvironmentCapacityHeavyUsageError`, do not remove network isolation. Follow [Container Apps regional capacity fallback](#container-apps-regional-capacity-fallback) to use an internal environment in a peered VNet in another region.

### 3. Deploy the MCP container app

```bash
az containerapp create \
  --resource-group "$RESOURCE_GROUP" \
  --name mcp-http-server \
  --environment mcp-env \
  --image "${MCP_ACR_NAME}.azurecr.io/multi-auth-mcp:latest" \
  --target-port 8080 \
  --ingress external \
  --min-replicas 1 \
  --user-assigned "$MCP_IDENTITY_ID" \
  --registry-server "${MCP_ACR_NAME}.azurecr.io" \
  --registry-identity "$MCP_IDENTITY_ID"
```

### 4. Configure private DNS

```bash
export MCP_DOMAIN=$(az containerapp env show -g "$RESOURCE_GROUP" -n mcp-env --query properties.defaultDomain -o tsv)
export MCP_STATIC_IP=$(az containerapp env show -g "$RESOURCE_GROUP" -n mcp-env --query properties.staticIp -o tsv)
export AGENT_VNET_ID=$(az network vnet show -g "$RESOURCE_GROUP" -n agent-vnet --query id -o tsv)

az network private-dns zone create -g "$RESOURCE_GROUP" -n "$MCP_DOMAIN"
az network private-dns link vnet create \
  -g "$RESOURCE_GROUP" -z "$MCP_DOMAIN" -n mcp-environment-link \
  -v "$AGENT_VNET_ID" --registration-enabled false
az network private-dns record-set a add-record \
  -g "$RESOURCE_GROUP" -z "$MCP_DOMAIN" -n "*" -a "$MCP_STATIC_IP"

export MCP_FQDN=$(az containerapp show -g "$RESOURCE_GROUP" -n mcp-http-server \
  --query properties.configuration.ingress.fqdn -o tsv)
export MCP_SERVER_PRIVATE="https://${MCP_FQDN}/noauth/mcp"
echo "$MCP_SERVER_PRIVATE"
```

From a VNet-connected client, `nslookup "$MCP_FQDN"` must return `MCP_STATIC_IP`.

### Container Apps regional capacity fallback

An internal Container Apps environment must be in the same region as its infrastructure subnet. If the primary region has no capacity, create a delegated subnet in an alternate-region VNet and peer it with the agent VNet:

```bash
export MCP_LOCATION="westus3"
export MCP_VNET_NAME="mcp-vnet"

az network vnet create -g "$RESOURCE_GROUP" -n "$MCP_VNET_NAME" -l "$MCP_LOCATION" \
  --address-prefixes 10.100.0.0/16 \
  --subnet-name aca-subnet \
  --subnet-prefixes 10.100.0.0/23
az network vnet subnet update -g "$RESOURCE_GROUP" --vnet-name "$MCP_VNET_NAME" -n aca-subnet \
  --delegations Microsoft.App/environments

export AGENT_VNET_ID=$(az network vnet show -g "$RESOURCE_GROUP" -n agent-vnet --query id -o tsv)
export MCP_VNET_ID=$(az network vnet show -g "$RESOURCE_GROUP" -n "$MCP_VNET_NAME" --query id -o tsv)

az network vnet peering create -g "$RESOURCE_GROUP" -n agent-to-mcp \
  --vnet-name agent-vnet --remote-vnet "$MCP_VNET_ID" \
  --allow-vnet-access --allow-forwarded-traffic
az network vnet peering create -g "$RESOURCE_GROUP" -n mcp-to-agent \
  --vnet-name "$MCP_VNET_NAME" --remote-vnet "$AGENT_VNET_ID" \
  --allow-vnet-access --allow-forwarded-traffic

export MCP_SUBNET_ID=$(az network vnet subnet show -g "$RESOURCE_GROUP" \
  --vnet-name "$MCP_VNET_NAME" -n aca-subnet --query id -o tsv)

az containerapp env create -g "$RESOURCE_GROUP" -n mcp-env -l "$MCP_LOCATION" \
  --infrastructure-subnet-resource-id "$MCP_SUBNET_ID" --internal-only true

az containerapp create -g "$RESOURCE_GROUP" -n mcp-http-server --environment mcp-env \
  --image "${MCP_ACR_NAME}.azurecr.io/multi-auth-mcp:latest" \
  --target-port 8080 --ingress external --min-replicas 1 \
  --user-assigned "$MCP_IDENTITY_ID" \
  --registry-server "${MCP_ACR_NAME}.azurecr.io" \
  --registry-identity "$MCP_IDENTITY_ID"
```

Create the environment private DNS zone, link it to **both** VNets, and add the wildcard record:

```bash
export MCP_DOMAIN=$(az containerapp env show -g "$RESOURCE_GROUP" -n mcp-env --query properties.defaultDomain -o tsv)
export MCP_STATIC_IP=$(az containerapp env show -g "$RESOURCE_GROUP" -n mcp-env --query properties.staticIp -o tsv)

az network private-dns zone create -g "$RESOURCE_GROUP" -n "$MCP_DOMAIN"
az network private-dns link vnet create -g "$RESOURCE_GROUP" -z "$MCP_DOMAIN" \
  -n mcp-vnet-link -v "$MCP_VNET_ID" --registration-enabled false
az network private-dns link vnet create -g "$RESOURCE_GROUP" -z "$MCP_DOMAIN" \
  -n agent-vnet-link -v "$AGENT_VNET_ID" --registration-enabled false
az network private-dns record-set a add-record \
  -g "$RESOURCE_GROUP" -z "$MCP_DOMAIN" -n "*" -a "$MCP_STATIC_IP"
```

This preserves private MCP connectivity across global VNet peering without exposing the MCP endpoint to the internet.

  - **Azure Monitor (Application Insights)**
    - Log Analytics Reader (`73c42c96-874c-492b-b04d-ab87d138a893`) — read the agent trace/telemetry data
    - Privileged Monitoring Data Reader (`dbc9c667-e97f-4491-aee6-90b9cf960190`) — required to read GenAI prompt/response content

---

## Module Structure

```text
modules-network-secured/
├── add-project-capability-host.bicep               # Configuring the project's capability host
├── ai-account-identity.bicep                       # Microsoft Foundry deployment and configuration
├── ai-project-identity.bicep                       # Foundry project deployment and connection configuration
├── ai-project-identity-unique.bicep                # Modified project module with unique connection names
├── ai-search-role-assignments.bicep                # AI Search RBAC configuration
├── application-insights.bicep                      # Workspace-based Application Insights for agent tracing
├── application-insights-role-assignment.bicep     # Application Insights RBAC (project MI trace/GenAI read access)
├── azure-storage-account-role-assignment.bicep     # Storage Account RBAC configuration
├── blob-storage-container-role-assignments.bicep   # Blob Storage Container RBAC configuration
├── blob-storage-container-role-assignments-unique.bicep # Modified storage role assignment module
├── cosmos-container-role-assignments.bicep         # CosmosDB container Account RBAC configuration
├── cosmosdb-account-role-assignment.bicep          # CosmosDB Account RBAC configuration
├── existing-vnet.bicep                             # Bring your existing virtual network to template deployment
├── format-project-workspace-id.bicep               # Formatting the project workspace ID
├── monitor-private-link-scope.bicep                # Azure Monitor Private Link Scope (AMPLS) for private telemetry ingestion
├── network-agent-vnet.bicep                        # Logic for routing virtual network set-up if existing virtual network is selected
├── private-endpoint-and-dns.bicep                  # Creating virtual networks and DNS zones.
├── standard-dependent-resources.bicep              # Deploying CosmosDB, Storage, and Search
├── subnet.bicep                                    # Setting the subnet for Agent network injection
├── validate-existing-resources.bicep               # Validate existing CosmosDB, Storage, and Search to template deployment
└── vnet.bicep                                      # Deploying a new virtual network
```

## Maintenance

### Regular Tasks

1. Review role assignments
2. Monitor network security
3. Check service health
4. Update configurations as needed

### Troubleshooting

1. Verify private endpoint connectivity
2. Check DNS resolution
3. Validate role assignments
4. Review network security groups

---

## References

- [Microsoft Foundry Networking Documentation](https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/configure-private-link?tabs=azure-portal&pivots=fdp-project)
- [Microsoft Foundry RBAC Documentation](https://learn.microsoft.com/en-us/azure/ai-foundry/concepts/rbac-azure-ai-foundry?pivots=fdp-project)
- [Private Endpoint Documentation](https://learn.microsoft.com/en-us/azure/private-link/)
- [RBAC Documentation](https://learn.microsoft.com/en-us/azure/role-based-access-control/)
- [Network Security Best Practices](https://learn.microsoft.com/en-us/azure/security/fundamentals/network-best-practices)
