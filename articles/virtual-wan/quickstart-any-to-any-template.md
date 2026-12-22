---
title: 'Quickstart: Create an any-to-any configuration using an ARM template'
titleSuffix: Azure Virtual WAN
description: Learn how to create an any-to-any configuration using an Azure Resource Manager template (ARM template).
author: diberry
ms.service: azure-virtual-wan
ms.topic: quickstart
ms.date: 03/27/2025
ms.author: diberry
ms.custom:
  - subject-armqs
  - mode-arm
  - devx-track-arm-template
  - sfi-image-nochange
---

# Quickstart: Create an any-to-any configuration using an ARM template

This quickstart describes how to use an Azure Resource Manager template (ARM template) to create an any-to-any scenario where any spoke can reach another spoke.

[!INCLUDE [About Azure Resource Manager](~/reusable-content/ce-skilling/azure/includes/resource-manager-quickstart-introduction.md)]

If your environment meets the prerequisites and you're familiar with using ARM templates, select the **Deploy to Azure** button. The template will open in the Azure portal.

:::image type="content" source="~/reusable-content/ce-skilling/azure/media/template-deployments/deploy-to-azure-button.svg" alt-text="Button to deploy the Resource Manager template to Azure." border="false" link="https://portal.azure.com/#create/Microsoft.Template/uri/https%3a%2f%2fraw.githubusercontent.com%2fAzure%2fazure-quickstart-templates%2fmaster%2fquickstarts%2fmicrosoft.network%2fvirtual-wan-with-all-gateways%2fazuredeploy.json":::

## Prerequisites

* If you don't have an Azure subscription, create a [free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn) before you begin.
* Public key certificate data is required for this configuration. See [Generate and export certificates](certificates-point-to-site.md#cer) for steps to generate and export the required certificates. Sample certificate data is provided in the article only to satisfy the template requirements in order to create a P2S gateway.

## <a name="review"></a>Review the template

The template used in this quickstart is from [Azure Quickstart Templates](https://azure.microsoft.com/resources/templates/virtual-wan-with-all-gateways). The template for this article is too long to show here. To view the template, see [azuredeploy.json](https://github.com/Azure/azure-quickstart-templates/blob/master/quickstarts/microsoft.network/virtual-wan-with-all-gateways/azuredeploy.json).

In this quickstart, you'll create an Azure Virtual WAN multi-hub deployment, including all gateways and VNet connections. The list of input parameters has been purposely kept at a minimum. The IP addressing scheme can be changed by modifying the variables inside of the template. The scenario is explained further in the [Any-to-any scenario](scenario-any-to-any.md) article.

:::image type="content" source="./media/routing-scenarios/any-any/figure-1.png" alt-text="Screenshot of deployment architecture." lightbox="./media/routing-scenarios/any-any/figure-1.png":::

This template creates a fully functional Azure Virtual WAN environment with the following resources:

* Two distinct hubs in different regions
* Four Azure virtual networks (VNet)
* Two VNet connections for each VWAN hub
* One Point-to-Site (P2S) VPN gateway in each hub
* One Site-to-Site (S2S) VPN gateway in each hub
* One ExpressRoute gateway in each hub

Multiple Azure resources are defined in the template:

* [**Microsoft.Network/virtualwans**](/azure/templates/microsoft.network/virtualwans)
* [**Microsoft.Network/virtualhubs**](/azure/templates/microsoft.network/virtualhubs)
* [**Microsoft.Network/virtualnetworks**](/azure/templates/microsoft.network/virtualnetworks)
* [**Microsoft.Network/hubvirtualnetworkconnections**](/azure/templates/microsoft.network/virtualhubs/hubvirtualnetworkconnections)
* [**Microsoft.Network/p2svpngateways**](/azure/templates/microsoft.network/p2svpngateways)
* [**Microsoft.Network/vpngateways**](/azure/templates/microsoft.network/vpngateways) 
* [**Microsoft.Network/expressroutegateways**](/azure/templates/microsoft.network/expressroutegateways)
* [**Microsoft.Network/vpnserverconfigurations**](/azure/templates/microsoft.network/vpnserverconfigurations)

> [!NOTE]
> This ARM template doesn't create the customer-side resources required for hybrid connectivity. After you deploy the template, you still need to create and configure the P2S VPN clients, the VPN branches (Local Sites), and connect the ExpressRoute circuits.

To find more templates, see [Azure Quickstart Templates](https://azure.microsoft.com/resources/templates/?resourceType=Microsoft.Network&pageNumber=1&sort=Popular).

## <a name="deploy"></a>Deploy the template

To deploy this template properly, you must use **Deploy to Azure** button in the Azure portal, rather than other methods, for the following reasons:

* In order to create the P2S configuration, you need to upload the root certificate data. The data field doesn't accept the certificate data when using PowerShell or CLI.
* This template doesn't work properly using Cloud Shell due to the certificate data upload.
* Additionally, you can easily modify the template and parameters in the portal to accommodate IP address ranges and other values.

1. Click **Deploy to Azure**.

   :::image type="content" source="~/reusable-content/ce-skilling/azure/media/template-deployments/deploy-to-azure-button.svg" alt-text="Button to deploy the Resource Manager template to Azure." border="false" link="https://portal.azure.com/#create/Microsoft.Template/uri/https%3a%2f%2fraw.githubusercontent.com%2fAzure%2fazure-quickstart-templates%2fmaster%2fquickstarts%2fmicrosoft.network%2fvirtual-wan-with-all-gateways%2fazuredeploy.json":::
1. To view the template, click **Edit template**. On this page, you can adjust some of the values such as address space or the name of certain resources. **Save** to save your changes, or **Discard**.
1. On the template page, enter the values. For the **Hub_Public Certificate Data for P2S** fields, you need to input the public key certificate data from the root certificate that you want to use (as mentioned in the prerequisites). For more information, see [Generate and export certificates](certificates-point-to-site.md).
1. When you have finished entering values, select **Review + create**.
1. On the **Review + create** page, after validation passes, select **Create**.
1. It takes about 75 minutes for the deployment to complete. You can view the progress on the template **Overview** page. If you close the portal, deployment continues.
   :::image type="content" source="./media/quickstart-any-to-any-template/template.png" alt-text="Example of deployment complete":::

## <a name="validate"></a>Validate the deployment

1. Sign in to the [Azure portal](https://portal.azure.com).
1. Select **Resource groups** from the left pane.
1. Select the resource group that you created in the previous section. On the **Overview** page, you'll see something similar to this example:
   :::image type="content" source="./media/quickstart-any-to-any-template/resources.png" alt-text="Example of resources" lightbox="./media/quickstart-any-to-any-template/resources.png":::

1. Click the virtual WAN to view the hubs. On the virtual WAN page, click each hub to view connections and other hub information.

## <a name="complete"></a>Complete the hybrid configuration

The template doesn't configure all of the settings necessary for a hybrid network. Complete the following configurations and settings, depending on your requirements:

* [Configure the VPN branches - local sites](virtual-wan-site-to-site-portal.md#site)
* [Complete the P2S VPN configuration](virtual-wan-point-to-site-portal.md)
* [Connect the ExpressRoute circuits](virtual-wan-expressroute-portal.md)

## Clean up resources

When you no longer need the resources that you created, delete them. Some of the Virtual WAN resources must be deleted in a certain order due to dependencies. Deleting can take about 30 minutes to complete.

[!INCLUDE [Delete resources](../networking/includes/virtual-wan/resource-cleanup.md)]

## Next steps

> [!div class="nextstepaction"]
> [Complete the P2S VPN configuration](virtual-wan-point-to-site-portal.md)

> [!div class="nextstepaction"]
> [Configure the VPN branches - local sites](virtual-wan-site-to-site-portal.md#site)

> [!div class="nextstepaction"]
> [Connect the ExpressRoute circuits](virtual-wan-expressroute-portal.md)
