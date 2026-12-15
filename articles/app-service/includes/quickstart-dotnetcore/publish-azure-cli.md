---
author: btardif
ms.author: byvinyal
ms.topic: include
ms.date: 12/11/2026
ms.service: azure-app-service
---

1. Sign in to your Azure account by using the [az login](/cli/azure/reference-index#az-login) command and following the prompt:

   ```azurecli
   az login
   ```

   - If the `az` command isn't recognized, ensure that you have the Azure CLI installed as described in [Prerequisites](#prerequisites).

1. Create a resource group, an App Service plan, and a web app. Replace `<app-name>` with a name that's unique across all of Azure (valid characters are `a-z`, `0-9`, and `-`). For Linux, run:

   ```azurecli
   az group create --name myResourceGroup --location eastus
   az appservice plan create --name myAppServicePlan --resource-group myResourceGroup --sku P0v3 --is-linux
   az webapp create --name <app-name> --resource-group myResourceGroup --plan myAppServicePlan --runtime "DOTNETCORE:10.0"
   ```

   For Windows, use the same commands but replace `--is-linux` with `--is-linux false` in `az appservice plan create` and use `--runtime "DOTNET:10"` with `az webapp create`. The `--sku P0v3` argument selects the paid Premium v3 [pricing tier](https://azure.microsoft.com/pricing/details/app-service/?ref=microsoft.com&utm_source=microsoft.com&utm_medium=docs&utm_campaign=visualstudio). Replace `eastus` with an available region. To list regions that support your plan's SKU, run [`az appservice list-locations`](/cli/azure/appservice#az-appservice-list-locations) with `--sku P0v3` (or `--sku F1`). For Linux plans, also add `--linux-workers-enabled`.

   > [!NOTE]
   > To use the Free tier instead, replace `--sku P0v3` with `--sku F1`.

1. From the *MyFirstAzureWebApp* directory, publish the application and create a ZIP archive of the contents of the *publish* directory (not the directory itself):

   ```dotnetcli
   dotnet publish --configuration Release --output publish
   ```

   On Linux or macOS, run `cd publish && zip -r ../app.zip . && cd ..`. On Windows, run `Compress-Archive -Path publish\* -DestinationPath app.zip` in PowerShell.

1. Deploy the archive by using [az webapp deploy](/cli/azure/webapp#az-webapp-deploy):

   ```azurecli
   az webapp deploy --resource-group myResourceGroup --name <app-name> --src-path app.zip --type zip
   ```

   Open `https://<app-name>.azurewebsites.net` in a browser. You see the ASP.NET Core 10.0 web app displayed in the page.

   :::image type="content" source="../../media/quickstart-dotnetcore/web-app-net-10.png" lightbox="../../media/quickstart-dotnetcore/web-app-net-10.png" border="true" alt-text="Screenshot of the CLI - ASP.NET Core 10.0 web app in Azure.":::
