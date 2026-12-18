---
author: btardif
ms.author: byvinyal
ms.topic: include
ms.date: 03/18/2025
ms.service: azure-app-service
---

::: zone pivot="platform-windows"
If you're familiar with using ARM templates, you can skip to the end by selecting this :::image type="content" source="~/reusable-content/ce-skilling/azure/media/template-deployments/deploy-to-azure-button.svg" alt-text="Button to deploy the Resource Manager template to Azure." border="false" link="https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2Fazure-quickstart-templates%2Fmaster%2Fquickstarts%2Fmicrosoft.web%2Fapp-service-docs-windows%2Fazuredeploy.json"::: button. This button opens the ARM template in the Azure portal.

In the Azure portal, select **Create new** to create a new resource group, and then select **Review + create** to deploy the app.

> [!NOTE]
> To use the Free tier instead, enter `F1` in the **Sku** field before selecting **Review + create**.

::: zone-end

::: zone pivot="platform-linux"
If you're familiar with using ARM templates, you can skip to the end by selecting this :::image type="content" source="~/reusable-content/ce-skilling/azure/media/template-deployments/deploy-to-azure-button.svg" alt-text="Button to deploy the Resource Manager template to Azure." border="false" link="https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2Fazure-quickstart-templates%2Fmaster%2Fquickstarts%2Fmicrosoft.web%2Fapp-service-docs-linux%2Fazuredeploy.json"::: button. This button opens the ARM template in the Azure portal.

In the Azure portal, select **Create new** to create a new resource group. Set **Linux Fx Version** to `PYTHON|3.14`, and then select **Review + create** to deploy the app.

> [!NOTE]
> To use the Free tier instead, enter `F1` in the **Sku** field before selecting **Review + create**.

::: zone-end

::: zone pivot="platform-windows-container"
If you're familiar with using ARM templates, you can skip to the end by selecting this :::image type="content" source="~/reusable-content/ce-skilling/azure/media/template-deployments/deploy-to-azure-button.svg" alt-text="Button to deploy the Resource Manager template to Azure." border="false" link="https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2Fazure-quickstart-templates%2Fmaster%2Fquickstarts%2Fmicrosoft.web%2Fapp-service-docs-windows-container%2Fazuredeploy.json"::: button. This button opens the ARM template in the Azure portal.

In the Azure portal, select **Create new** to create a new resource group, and then select **Review + create** to deploy the app with the default `P1v3` SKU.

> [!NOTE]
> The Free (`F1`) tier doesn't support Windows containers.

::: zone-end
