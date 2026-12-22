---
author: btardif
ms.author: byvinyal
ms.topic: include
ms.date: 12/11/2026
ms.service: azure-app-service
---

> [!NOTE]
> Use Azure PowerShell to create apps on the Windows hosting platform. To create apps on Linux, use a different tool, such as [Azure CLI](../../quickstart-dotnetcore.md?pivots=development-environment-cli).

1. Sign in to your Azure account by using the [Connect-AzAccount](/powershell/module/az.accounts/connect-azaccount) command and following the prompt:

   ```azurepowershell
   Connect-AzAccount
   ```
1. Create a resource group and a P0v3 plan, then create an app in that plan by using the [New-AzWebApp](/powershell/module/az.websites/new-azwebapp) command:

   ```azurepowershell
   New-AzResourceGroup -Name myResourceGroup -Location westeurope
   New-AzAppServicePlan -ResourceGroupName myResourceGroup -Name myAppServicePlan -Location westeurope -Tier PremiumV3 -WorkerSize ExtraSmall
   New-AzWebApp -ResourceGroupName myResourceGroup -Name <app-name> -Location westeurope -AppServicePlan myAppServicePlan
   Set-AzWebApp -ResourceGroupName myResourceGroup -Name <app-name> -NetFrameworkVersion v10.0
   ```

   - Replace `<app-name>` with a name that's unique across all of Azure. Valid characters are `a-z`, `0-9`, and `-`. A combination of your company name and an app identifier is a good pattern.
   - Replace `westeurope` with an Azure region close to you. To list available regions, run the [Get-AzLocation](/powershell/module/az.resources/get-azlocation) command.
   - To use the Free tier instead, replace `-Tier PremiumV3 -WorkerSize ExtraSmall` with `-Tier Free`.

   The commands might take a few minutes to complete. They create a resource group, an App Service plan, and the App Service resource, and set the app's runtime to .NET 10.

1. From the application root folder, run the [dotnet publish](/dotnet/core/tools/dotnet-publish) command to prepare your local *MyFirstAzureWebApp* application for deployment:

   ```dotnetcli
   dotnet publish --configuration Release
   ```

1. Change to the release directory and create a zip file from the contents:

   ```powershell
   cd bin\Release\net10.0\publish
   Compress-Archive -Path * -DestinationPath deploy.zip
   ```

1. Publish the zip file to the Azure app by using the [Publish-AzWebApp](/powershell/module/az.websites/publish-azwebapp) command:

   ```azurepowershell
   Publish-AzWebApp -ResourceGroupName myResourceGroup -Name <app-name> -ArchivePath (Get-Item .\deploy.zip).FullName -Force
   ```

   > [!NOTE]
   > `-ArchivePath` needs the full path of the zip file.

1. Open a web browser and navigate to the URL. You see the Blazor web app displayed in the page.

   :::image type="content" source="../../media/quickstart-dotnetcore/web-app-net-10.png" lightbox="../../media/quickstart-dotnetcore/web-app-net-10.png" border="true" alt-text="Screenshot of the CLI - ASP.NET Core 10.0 web app in Azure.":::
