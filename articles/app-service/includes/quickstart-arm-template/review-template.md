---
author: btardif
ms.author: byvinyal
ms.topic: include
ms.date: 03/18/2025
ms.service: azure-app-service
---

::: zone pivot="platform-windows"
The template used in this quickstart is from [Azure Quickstart Templates](https://azure.microsoft.com/resources/templates/app-service-docs-windows). It deploys an App Service plan and an App Service app on Windows with a .NET Framework or static HTML sample. For Java, see [Create Java app](../../quickstart-java.md).

:::code language="json" source="~/quickstart-templates/quickstarts/microsoft.web/app-service-docs-windows/azuredeploy.json":::

Two Azure resources are defined in the template:

* [**Microsoft.Web/serverfarms**](/azure/templates/microsoft.web/serverfarms): create an App Service plan.
* [**Microsoft.Web/sites**](/azure/templates/microsoft.web/sites): create an App Service app.

The linked template defaults to F1. Override `sku` with `P0v3` as shown in the deployment command. Use the following parameter values for this quickstart:

| Parameters | Type    | Value for this quickstart    | Description |
|------------|---------|------------------------------|-------------|
| webAppName | string  | `webApp-<uniqueString>` | App name based on a [unique string value](../../../azure-resource-manager/templates/template-functions-string.md#uniquestring) |
| location   | string  | `[resourceGroup().location]` | [App region](../../../azure-resource-manager/templates/template-functions-resource.md#resourcegroup) |
| sku        | string  | `P0v3`                         | Instance size |
| language   | string  | `.net`                       | Programming language stack (.net or html) |
| helloWorld | boolean | `False`                        | True = Deploy "Hello World" app |
| repoUrl    | string  | ` `                          | External Git repo (optional) |
::: zone-end

::: zone pivot="platform-linux"
The template used in this quickstart is from [Azure Quickstart Templates](https://azure.microsoft.com/resources/templates/app-service-docs-linux). It deploys an App Service plan and an App Service app on Linux. It's compatible with all supported programming languages on App Service.

:::code language="json" source="~/quickstart-templates/quickstarts/microsoft.web/app-service-docs-linux/azuredeploy.json":::

Two Azure resources are defined in the template:

* [**Microsoft.Web/serverfarms**](/azure/templates/microsoft.web/serverfarms): create an App Service plan.
* [**Microsoft.Web/sites**](/azure/templates/microsoft.web/sites): create an App Service app.

The linked template defaults to F1 and might specify an EOL runtime. Override `sku` and `linuxFxVersion` as shown in the deployment command. Use the following parameter values for this quickstart:

| Parameters | Type    | Value for this quickstart    | Description |
|------------|---------|------------------------------|-------------|
| webAppName | string  | `webApp-<uniqueString>` | App name based on a [unique string value](../../../azure-resource-manager/templates/template-functions-string.md#uniquestring) |
| location   | string  | `[resourceGroup().location]` | [App region](../../../azure-resource-manager/templates/template-functions-resource.md#resourcegroup)
| sku        | string  | `P0v3`                         | Instance size |
| linuxFxVersion   | string  | `PYTHON`&#124;`3.14`        | Programming language stack and version |
| repoUrl    | string  | ` `                          | External Git repo (optional) |

---
::: zone-end

::: zone pivot="platform-windows-container"
The template used in this quickstart is from [Azure Quickstart Templates](/samples/azure/azure-quickstart-templates/app-service-docs-windows-container/). It deploys an App Service plan and an App Service app on a Windows container.

:::code language="json" source="~/quickstart-templates/quickstarts/microsoft.web/app-service-docs-windows-container/azuredeploy.json":::

Two Azure resources are defined in the template:

* [**Microsoft.Web/serverfarms**](/azure/templates/microsoft.web/serverfarms): create an App Service plan.
* [**Microsoft.Web/sites**](/azure/templates/microsoft.web/sites): create an App Service app.

This template contains several parameters that are predefined for your convenience. See the following table for parameter defaults and descriptions:

| Parameters | Type    | Default value                | Description |
|------------|---------|------------------------------|-------------|
| appServiceWebAppName | string | `webApp-<uniqueString>` | App name based on a [unique string value](../../../azure-resource-manager/templates/template-functions-string.md#uniquestring) |
| appServicePlanName | string | `webApp-<uniqueString>` | App Service plan name |
| location   | string  | `[resourceGroup().location]`| [App region](../../../azure-resource-manager/templates/template-functions-resource.md#resourcegroup) |
| skuTier        | string  | `P1v3`                         | Instance size |

The template's `windowsFxVersion` and `PORT` app setting are resource properties, not parameters. Set `windowsFxVersion` to `DOCKER|mcr.microsoft.com/dotnet/framework/samples:aspnetapp` and `PORT` to `80` as described in the deployment steps.

::: zone-end
