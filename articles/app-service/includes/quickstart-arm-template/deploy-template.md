---
author: btardif
ms.author: byvinyal
ms.topic: include
ms.date: 03/18/2025
ms.service: azure-app-service
---

::: zone pivot="platform-windows"
Run the following commands to deploy a .NET Framework app on Windows.

```azurecli-interactive
az group create --name myResourceGroup --location "southcentralus"

az deployment group create --resource-group myResourceGroup \
--parameters language=".net" helloWorld="true" webAppName="<app-name>" \
sku="P0v3" \
--template-uri "https://raw.githubusercontent.com/Azure/azure-quickstart-templates/master/quickstarts/microsoft.web/app-service-docs-windows/azuredeploy.json"
```

> [!NOTE]
> To use the Free tier instead, replace `sku="P0v3"` with `sku="F1"` in the deployment command.

::: zone-end

::: zone pivot="platform-linux"
Run the following commands to create a Python app on Linux:

```azurecli-interactive
az group create --name myResourceGroup --location "southcentralus"

az deployment group create --resource-group myResourceGroup --parameters webAppName="<app-name>" sku="P0v3" linuxFxVersion="PYTHON|3.14" \
--template-uri "https://raw.githubusercontent.com/Azure/azure-quickstart-templates/master/quickstarts/microsoft.web/app-service-docs-linux/azuredeploy.json"
```

> [!NOTE]
> To use the Free tier instead, replace `sku="P0v3"` with `sku="F1"` in the deployment command.

To deploy a different language stack, update `linuxFxVersion` with appropriate values. Samples are shown in the following table. To show current versions, run the following command in the Cloud Shell:

```azurecli-interactive
az webapp list-runtimes --os-type linux --support active --output table
```

| Language    | Example                                                                            |
|-------------|------------------------------------------------------------------------------------|
| **.NET**    | linuxFxVersion="DOTNETCORE&#124;10.0"                                               |
| **Java SE** | linuxFxVersion="JAVA&#124;21-java21" |
| **Tomcat**  | linuxFxVersion="TOMCAT&#124;11.0-java21" |
| **JBoss EAP** | linuxFxVersion="JBOSSEAP&#124;8-java21" |
| **Node.js** | linuxFxVersion="NODE&#124;24-lts"                                                   |
| **Python**  | linuxFxVersion="PYTHON&#124;3.14"                                                   |
| **PHP**     | linuxFxVersion="PHP&#124;8.4"                                                      |

---
::: zone-end

::: zone pivot="platform-windows-container"
Run the following commands to deploy a [.NET app](https://mcr.microsoft.com/product/dotnet/samples/tags) on a Windows container.

Download the linked template as *azuredeploy.json*. In the `Microsoft.Web/sites` resource's `siteConfig`, set `windowsFxVersion` to `DOCKER|mcr.microsoft.com/dotnet/framework/samples:aspnetapp` to use the supported .NET Framework sample. This sample listens on port 80, so change the `PORT` app setting in `siteConfig.appSettings` from `8080` to `80`.

```azurecli-interactive
az group create --name myResourceGroup --location "southcentralus"

az deployment group create --resource-group myResourceGroup \
--parameters appServiceWebAppName="<app-name>" skuTier="P1v3" \
--template-file azuredeploy.json
```
::: zone-end
