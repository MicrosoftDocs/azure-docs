---
title: Enable Stateful Mode for Stateless Built-in Connectors
description: Enable stateless built-in connectors to run in stateful mode for Standard workflows in Azure Logic Apps.
services: logic-apps
ms.suite: integration
ms.reviewer: estfan, edwardhe, azla
ms.topic: how-to
ms.update-cycle: 1095-days
ms.date: 07/10/2026
ms.custom:
  - devx-track-azurepowershell
  - sfi-image-nochange
---

# Enable stateful mode for stateless built-in connectors in Azure Logic Apps

[!INCLUDE [logic-apps-sku-standard](../../includes/logic-apps-sku-standard.md)]

In Standard logic app workflows, the following built-in, service provider-based connectors are stateless, by default:

- Azure Service Bus
- SAP
- IBM MQ
- NMS

To run these connector operations in stateful mode, you must enable this capability. This how-to guide shows how to enable stateful mode for these connectors.

## Prerequisites

- An Azure account and subscription. If you don't have a subscription, [sign up for a free Azure account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).

- The Standard logic app resource where you plan to create the workflow that uses the stateful mode-enabled connector operations. If you don't have this resource, [create your Standard logic app resource now](/azure/logic-apps/create-single-tenant-workflows-azure-portal).

- An Azure virtual network with a subnet to integrate with your logic app. If you don't have these items, see the following documentation:

  - [Quickstart: Create a virtual network with the Azure portal](/azure/virtual-network/quick-create-portal)
  - [Add, change, or delete a virtual network subnet](/azure/virtual-network/virtual-network-manage-subnet?tabs=azure-portal)

## Enable stateful mode in the Azure portal

If you use a network security group (NSG) on the integration subnet, allow TCP and UDP traffic on [ports 20,000 to 30,000](/azure/app-service/overview-vnet-integration#private-ports) in both directions. App Service uses this range to route private-port traffic between instances. This requirement doesn't make your app generally accessible to inbound traffic.

1. In the [Azure portal](https://portal.azure.com), open the Standard logic app resource where you want to enable stateful mode for these connector operations.

1. To enable virtual network integration for your logic app, and add your logic app to the previously created subnet, follow these steps:

   1. On the logic app menu resource, under **Settings**, select **Networking**.

   1. In the **Outbound traffic configuration** section, next to **Virtual network integration**, select **Not configured** > **Add virtual network integration**.

   1. On the **Add virtual network integration** pane that opens, select your Azure subscription and your virtual network.

   1. From the **Subnet** list, select the subnet where you want to add your logic app.

   1. When you're done, select **Connect**, and return to the **Networking** page.

      The **Virtual network integration** property is now set to the selected virtual network and subnet, for example:

      :::image type="content" source="media/enable-stateful-affinity-built-in-connectors/enable-virtual-network-integration.png" alt-text="Screenshot shows Azure portal, Standard logic app resource, Networking page with selected virtual network and subnet.":::

   For general information about enabling virtual network integration with your app, see [Enable virtual network integration in Azure App Service](/azure/app-service/configure-vnet-integration-enable).

1. Next, update your logic app's underlying website configuration (**<*logic-app-name*>.azurewebsites.net**) by using either of the following tools:

## Update website configuration for logic app

After you enable virtual network integration for your logic app, update your logic app's underlying website configuration (**<*logic-app-name*>.azurewebsites.net**) by using one of the following methods:

- [Azure portal](#azure-portal)
- [Azure CLI](#azure-cli)
- [Azure PowerShell](#azure-powershell)

### Azure portal

To configure virtual network private ports using the Azure portal, follow these steps:

1. In the [Azure portal](https://portal.azure.com), find and open your Standard logic app resource.

1. On the logic app menu, under **Settings**, select **Configuration**.

1. On the **Configuration** page, select **General settings**.

   :::image type="content" source="media/enable-stateful-affinity-built-in-connectors/general-settings.png" alt-text="Screenshot shows Azure portal, Standard logic app menu, Settings, and Configuration with general settings tab selected.":::

1. Under **Platform settings**, in the **VNet Private Ports** box, specify the number of private ports to assign. This value is a count, not a list or range of port numbers. For example, `2` assigns two ports dynamically at runtime.

   :::image type="content" source="media/enable-stateful-affinity-built-in-connectors/vnet-private-ports.png" alt-text="Screenshot shows Azure portal, Standard logic app menu, Settings, and Configuration with general settings tab selected, and highlighted property named VNet Private Ports.":::

### Azure CLI

To update the website configuration with Azure CLI, use `az rest`. The command uses your signed-in Azure CLI identity to authenticate; you don't need to retrieve or copy a bearer token.

1. Sign in to Azure CLI and select the subscription that contains your logic app:

   ```azurecli
   az login
   az account set --subscription "<Azure-subscription-ID>"
   ```

1. Run the following command, replacing the subscription ID, resource group, and website name with your values:

   ```azurecli
   az rest --method patch --url "https://management.azure.com/subscriptions/<Azure-subscription-ID>/resourceGroups/<resource-group>/providers/Microsoft.Web/sites/<website-name>/config/web?api-version=2021-02-01" --body '{"properties":{"vnetPrivatePortsCount":2}}'
   ```

   The `vnetPrivatePortsCount` value is an integer that specifies the number of ports to assign dynamically at runtime. For more information, see [Web Apps - Update Configuration](/rest/api/appservice/web-apps/update-configuration?view=rest-appservice-2021-02-01).

### Azure PowerShell

To update the website configuration with Azure PowerShell, use `Invoke-AzRestMethod`. The cmdlet uses your signed-in Azure PowerShell context to authenticate; you don't need to retrieve or copy a bearer token.

1. Sign in to Azure PowerShell and set the subscription context:

   ```powershell
   Connect-AzAccount
   Set-AzContext -Subscription "<Azure-subscription-ID>"
   ```

1. Run the following command, replacing the subscription ID, resource group, and website name with your values:

   ```powershell
   $resourcePath = "/subscriptions/<Azure-subscription-ID>/resourceGroups/<resource-group>/providers/Microsoft.Web/sites/<website-name>/config/web"
   $payload = '{"properties":{"vnetPrivatePortsCount":2}}'
   Invoke-AzRestMethod -Path "${resourcePath}?api-version=2021-02-01" -Method PATCH -Payload $payload
   ```

   The `vnetPrivatePortsCount` value is an integer that specifies the number of ports to assign dynamically at runtime. For more information, see [Invoke-AzRestMethod](/powershell/module/az.accounts/invoke-azrestmethod).

#### Troubleshoot errors

##### Error: Reserved instance count is invalid

Use this workaround only if you get the **Reserved instance count is invalid** error. Before changing the configuration, inspect and record both values. The workaround copies `reservedInstanceCount` to `preWarmedInstanceCount` and clears `reservedInstanceCount`; if `preWarmedInstanceCount` already has a value, confirm that replacing it is appropriate before proceeding.

```powershell
$resourcePath = "/subscriptions/<Azure-subscription-ID>/resourceGroups/<resource-group>/providers/Microsoft.Web/sites/<website-name>/config/web"
$webConfig = Get-AzResource -ResourceId $resourcePath
$webConfig.Properties | Select-Object reservedInstanceCount, preWarmedInstanceCount
```

After reviewing the values and confirming the change, run:

```powershell
$webConfig.Properties.preWarmedInstanceCount = $webConfig.Properties.reservedInstanceCount
$webConfig.Properties.reservedInstanceCount = $null
$webConfig | Set-AzResource -ResourceId $resourcePath
```

Error example:

```powershell
Set-AzResource :
{
   "Code":"BadRequest",
   "Message":"siteConfig.ReservedInstanceCount is invalid. Please use the new property siteConfig.PreWarmedInstanceCount.",
   "Target": null,
   "Details":
   [
      {
         "Message":"siteConfig.ReservedInstanceCount is invalid. Please use the new property siteConfig.PreWarmedInstanceCount."
      },
      {
         "Code":"BadRequest"
      },
      {
         "ErrorEntity":
         {
            "ExtendedCode":"51021",
            "MessageTemplate":"{0} is invalid. {1}",
            "Parameters":
            [
               "siteConfig.ReservedInstanceCount", "Please use the new property siteConfig.PreWarmedInstanceCount."
            ],
            "Code":"BadRequest",
            "Message":"siteConfig.ReservedInstanceCount is invalid. Please use the new property siteConfig.PreWarmedInstanceCount."
         }
      }
   ],
   "Innererror": null
}
```

## Prevent context loss during resource scale-in events

Resource scale-in events might cause the loss of context for built-in connectors with stateful mode enabled. To reduce this risk, you can configure the minimum number of instances available for your logic app resource. This setting can reduce scale-in, but it doesn't guarantee that scale-in events won't occur.

**Always Ready Instances** sets a minimum instance count. Setting it to match the maximum scale-out limit and maximum burst can keep that capacity allocated even when demand is low, which can increase costs. Use this mitigation only when the capacity and cost are acceptable, and verify that your hosting plan supports the scale settings described here.

> [!NOTE]
>
> For logic apps that doesn't use the App Service Environment v3 hosting option,
> Azure Logic Apps waits up to 5 minutes before taking down a virtual machine during 
> scale-in events. Built-in connectors might experience issues. For example,
> Azure Service Bus can't complete messages during platform upgrades.

1. On your logic app resource menu, under **Settings**, select **Scale out (App Service plan)**.

1. On the **Scale out (App Service plan)** page, in the **App Scale out** section, follow these steps:

   1. Set **Enforce Scale Out Limit** to **Yes**, which shows the **Maximum Scale Out Limit** property.

   1. Set **Always Ready Instances** to the same number as **Maximum Scale Out Limit** and **Maximum Burst**, which appears in the **Plan Scale out** section, for example:

      :::image type="content" source="media/enable-stateful-affinity-built-in-connectors/scale-in-settings.png" alt-text="Screenshot shows Azure portal, Standard logic app resource, Scale out page, and Always Ready Instances number set to match Maximum Burst and Maximum Scale Out Limit.":::

1. When you're done, on the **Scale out** toolbar, select **Save**.

## Related content

- [Connect to Azure Service Bus](/azure/connectors/connectors-create-api-servicebus)
- [Connect to SAP](/azure/logic-apps/connectors/sap)
- [Connect to IBM MQ](/azure/connectors/connectors-create-api-mq)
