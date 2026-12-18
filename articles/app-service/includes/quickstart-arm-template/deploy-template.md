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
--template-uri "https://raw.githubusercontent.com/Azure/azure-quickstart-templates/master/quickstarts/microsoft.web/app-service-docs-windows/azuredeploy.json"
```

> [!NOTE]
> To use the Free tier instead, add `sku="F1"` to the `--parameters` list in the deployment command.

::: zone-end

::: zone pivot="platform-linux"
Run the following commands to create a Python app on Linux:

```azurecli-interactive
az group create --name myResourceGroup --location "southcentralus"

az deployment group create --resource-group myResourceGroup \
--parameters webAppName="<app-name>" linuxFxVersion="PYTHON|3.14" \
--template-uri "https://raw.githubusercontent.com/Azure/azure-quickstart-templates/master/quickstarts/microsoft.web/app-service-docs-linux/azuredeploy.json"
```

> [!NOTE]
> To use the Free tier instead, add `sku="F1"` to the `--parameters` list in the deployment command.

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
Run the following commands to deploy a [.NET Framework sample app](https://github.com/microsoft/dotnet-framework-docker/blob/main/README.samples.md#container-sample-run-a-web-application) in a Windows container.

```azurecli-interactive
az group create --name myResourceGroup --location "southcentralus"

az deployment group create --resource-group myResourceGroup \
--parameters appServiceWebAppName="<app-name>" \
--template-uri "https://raw.githubusercontent.com/Azure/azure-quickstart-templates/master/quickstarts/microsoft.web/app-service-docs-windows-container/azuredeploy.json"
```

> [!NOTE]
> The template uses the `P1v3` SKU by default. The Free (`F1`) tier doesn't support Windows containers.

::: zone-end
