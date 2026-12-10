---
title: Get started with Azure Enclave
description: Get started with Azure Enclave by registering the required resource providers and configuring permissions.
author: aserfass-msft
ms.author: aserfass
ai-usage: ai-assisted
ms.topic: how-to
ms.service: azure-enclave
ms.date: 12/03/2026
---

# Get started with Azure Enclave

Use this article to onboard to Azure Enclave by registering the required resource providers and preparing the permissions needed to manage Azure Enclave resources in your subscription.

## Prerequisites

- You must already have an Azure tenant and subscription. If you don't already have one, create a [free account](https://azure.microsoft.com/free/), and then sign in to the [Azure portal](https://portal.azure.com).
- You must be an [Owner of an existing Azure subscription](/azure/role-based-access-control/role-assignments-list-portal#list-owners-of-a-subscription).

## Register Azure Enclave resource providers and configure `NetworkWatcherRG` access

### [Option 1: PowerShell](#tab/powershell)

PowerShell is the fastest way to register the resource providers required by Azure Enclave itself.

1. Sign in to your Azure tenant and open the subscription.
1. In the Azure portal, select the `Cloud Shell` icon at the top of the window.

   :::image type="content" source="./media/portal-cloud-shell-link.png" alt-text="Screenshot showing the location of the Cloud Shell icon in the portal." border="true" lightbox="./media/portal-cloud-shell-link.png":::

1. Set the Azure context for your subscription. For example, run `Set-AzContext -Subscription <subscription-id>`.
1. Copy and paste this code into Cloud Shell, and then press Enter.

   ```powershell
   # Register the Azure Enclave resource providers
    
   $resourceProviders = @(
      "Microsoft.Mission",
      "Microsoft.Network",
      "Microsoft.Storage",
      "Microsoft.Authorization",
      "Microsoft.KeyVault",
      "Microsoft.OperationalInsights",
      "Microsoft.Insights",
      "Microsoft.ManagedIdentity",
      "Microsoft.Resources"
   )
    
   $resourceProviders | foreach {Register-AzResourceProvider -ProviderNamespace $_ -Verbose}
    
   ```

### Conditional resource providers

Register these resource providers only when you use the corresponding workload:

- `Microsoft.SecurityInsights` for Microsoft Sentinel.
- `Microsoft.Logic` for Logic Apps.
- `Microsoft.Compute` for virtual machines.
- `Microsoft.DesktopVirtualization` for Azure Virtual Desktop.
- `Microsoft.SqlVirtualMachine` for SQL virtual machines.

For example, run the following PowerShell code for the workloads that you use:

```powershell
$conditionalResourceProviders = @(
   "Microsoft.SecurityInsights",
   "Microsoft.Logic",
   "Microsoft.Compute",
   "Microsoft.DesktopVirtualization",
   "Microsoft.SqlVirtualMachine"
)

$conditionalResourceProviders | ForEach-Object {
   Register-AzResourceProvider -ProviderNamespace $_ -Verbose
}
```

### Optional resource providers for mission platform templates

If you plan to use the broader [service catalog](./what-service-catalog.md) templates, register this optional superset:

- `Microsoft.Automation`
- `Microsoft.Cache`
- `Microsoft.CognitiveServices`
- `Microsoft.Compute`
- `Microsoft.ContainerInstance`
- `Microsoft.ContainerRegistry`
- `Microsoft.ContainerService`
- `Microsoft.DataFactory`
- `Microsoft.DBforPostgreSQL`
- `Microsoft.DesktopVirtualization`
- `Microsoft.DocumentDB`
- `Microsoft.EventGrid`
- `Microsoft.EventHub`
- `Microsoft.Kusto`
- `Microsoft.MachineLearningServices`
- `Microsoft.NetApp`
- `Microsoft.OperationsManagement`
- `Microsoft.RecoveryServices`
- `Microsoft.Search`
- `Microsoft.Security`
- `Microsoft.SecurityInsights`
- `Microsoft.ServiceBus`
- `Microsoft.Sql`
- `Microsoft.SqlVirtualMachine`
- `Microsoft.Synapse`
- `Microsoft.Web`

For example:

```powershell
$optionalTemplateResourceProviders = @(
   "Microsoft.Automation",
   "Microsoft.Cache",
   "Microsoft.CognitiveServices",
   "Microsoft.Compute",
   "Microsoft.ContainerInstance",
   "Microsoft.ContainerRegistry",
   "Microsoft.ContainerService",
   "Microsoft.DataFactory",
   "Microsoft.DBforPostgreSQL",
   "Microsoft.DesktopVirtualization",
   "Microsoft.DocumentDB",
   "Microsoft.EventGrid",
   "Microsoft.EventHub",
   "Microsoft.Kusto",
   "Microsoft.MachineLearningServices",
   "Microsoft.NetApp",
   "Microsoft.OperationsManagement",
   "Microsoft.RecoveryServices",
   "Microsoft.Search",
   "Microsoft.Security",
   "Microsoft.SecurityInsights",
   "Microsoft.ServiceBus",
   "Microsoft.Sql",
   "Microsoft.SqlVirtualMachine",
   "Microsoft.Synapse",
   "Microsoft.Web"
)

$optionalTemplateResourceProviders | ForEach-Object {
   Register-AzResourceProvider -ProviderNamespace $_ -Verbose
}
```

1. (Optional) Enable the `EncryptionAtHost` feature.

   The [EncryptionAtHost](/azure/virtual-machines/linux/disks-enable-host-based-encryption-cli) feature enables encryption at the compute host level.

   ```azurecli
   # Register the feature
   az feature register --namespace Microsoft.Compute --name EncryptionAtHost

   # Check registration status (may take 10-15 minutes)
   az feature show --namespace Microsoft.Compute --name EncryptionAtHost

   # Once registered, refresh the provider
   az provider register --namespace Microsoft.Compute
   ```

1. After the update is complete, proceed to [Azure setup](./best-practices.md#azure-setup) or [next steps](#next-steps).

### [Option 2: Azure portal](#tab/portal)

1. Sign in to your Azure tenant and open the subscription.
1. Under `Settings`, select `Resource providers`.
1. Register the resource providers listed in the **Option 1: PowerShell** tab for the subscription. Register the conditional providers only when you use the corresponding workloads. 

1. Search for and select `Microsoft.Mission`, and then select `Register`.

   :::image type="content" source="./media/onboard-mission-registered.png" alt-text="Screenshot showing the Microsoft.Mission resource provider registered successfully." border="true" lightbox="./media/onboard-mission-registered.png":::

1. Proceed to [Azure setup](./best-practices.md#azure-setup) or [next steps](#next-steps).

For reference, you can also review the generic instructions for enabling a [preview feature](/azure/azure-resource-manager/management/preview-features).

> [!NOTE]
> 
> After you complete resource provider onboarding, review [Azure Enclave in Azure sovereign clouds](/azure/azure-sovereign-clouds/public/azure-enclave) for guidance about deployment considerations across cloud environments.

---

### Configure `NetworkWatcherRG` access

To avoid potential problems with [virtual network flow log](/azure/network-watcher/vnet-flow-logs-overview) creation, ensure the `NetworkWatcherRG` resource group exists in each subscription and that the `Mission Enclave` app has the `Network Contributor` role on that group before you create your first enclave. If the network watcher instance is automatically created (for example, through an existing Azure resource deployment in that region), review the role assignment on your [list of network watcher instances](/azure/network-watcher/network-watcher-create?tabs=portal#list-network-watcher-instances). Learn more about [Network Watcher](/azure/network-watcher/network-watcher-overview).

> [!IMPORTANT]
> If `NetworkWatcherRG` doesn't exist or the `Mission Enclave` app doesn't have the `Network Contributor` role on it, enclave deployments might fail when attempting to create virtual network flow logs. The `Owner` or `Contributor` roles also work but grant more permissions than required.

1. Select the `NetworkWatcherRG` resource group, select `Access control (IAM)`, then select `Add` and `Add role assignment`.

   :::image type="content" source="./media/onboard-network-watcher-add-role.png" alt-text="Screenshot showing role assignment selection in the NetworkWatcherRG resource group." border="true" lightbox="./media/onboard-network-watcher-add-role.png":::

1. Type `Network Contributor`, select `Network Contributor`, and then select `Next`.

   :::image type="content" source="./media/onboard-add-role-select-network-contributor.png" alt-text="Screenshot showing Network Contributor role selection in the role assignment wizard." border="true" lightbox="./media/onboard-add-role-select-network-contributor.png":::

1. Select `Select members`, type `Mission Enclave` in the search box, select the `Mission Enclave` app, and then select `Select` and `Next`, then `Review + assign`.

   :::image type="content" source="./media/onboard-select-mission-enclave-app.png" alt-text="Screenshot showing Mission Enclave app selection in the members picker." border="true" lightbox="./media/onboard-select-mission-enclave-app.png":::

1. Once the update is complete, you can start deploying Azure Enclave resources.

When a community or enclave is created, Azure Enclave attempts the following steps:
1. Check if the `NetworkWatcherRG` resource group exists. If not, attempt to create that resource group in the same location as the community.
1. Check if the `Mission Enclave` app already has an `Owner`, `Contributor`, or `Network Contributor` role assignment on `NetworkWatcherRG`. If any of these roles is already present — including a pre-existing `Owner` assignment — Azure Enclave leaves it in place rather than creating an additional assignment. If none of these roles is present, Azure Enclave attempts to assign the `Mission Enclave` app the `Contributor` role on `NetworkWatcherRG`. This elevation is delegated on behalf of the signed-in caller, so it requires the deploying identity to hold sufficient permission (for example, User Access Administrator) to grant the role.
1. If any step fails, enclave deployments might fail when attempting to create virtual network flow logs.

## Transition steps for existing preview customers

Existing preview customers must re-register the Azure Enclave resource provider so their subscriptions can use the latest Azure Enclave API and service updates.

Complete these steps to use the latest Azure Enclave API:

1. In the Azure portal, navigate to your subscription.
1. Under **Settings**, select **Resource providers**.
1. Search for and select **Microsoft.Mission**, and then select **Re-register**.
1. Repeat these steps for any additional subscriptions.

## Next steps

After registering the Azure Enclave resource provider, you can start deploying Azure Enclave resources into your subscription.

- Start building your Azure Enclave community:

  - [Create a community](./create-community-portal.md)
  - [Create an enclave](./create-enclave-portal.md)
  - [Create a workload](./create-workload-portal.md)

- Establish network connectivity within your community:

  - [Create an enclave endpoint](./create-enclave-endpoint-portal.md)
  - [Create an enclave connection](./create-enclave-connection-portal.md)
  - [Create a transit hub](./create-transit-hub-portal.md)
  - [Create a community endpoint](./create-community-endpoint-portal.md)

  - Create resources within your workloads to meet your objectives:
    - Create resources from the [service catalog](./list-service-catalog-templates.md)
    - Create resources with a [template](/azure/azure-resource-manager/templates/deploy-to-resource-group) or [bicep template](/azure/azure-resource-manager/bicep/deploy-to-resource-group) from [these examples](https://github.com/Azure/azure-quickstart-templates/tree/master/quickstarts)
