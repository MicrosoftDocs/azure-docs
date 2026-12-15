---
author: btardif
ms.author: byvinyal
ms.topic: include
ms.date: 12/11/2026
ms.service: azure-app-service
---

1. In the local directory, open *Components/Pages/Home.razor* and replace everything with the following code: 

   ```html
   @page "/"
   
   <PageTitle>Home</PageTitle>

   <h1>.NET 💜 Azure</h1>
   
   Example .NET app to Azure App Service.
   ```

1. From the application root folder, prepare your local *MyFirstAzureWebApp* application for deployment by using the [dotnet publish](/dotnet/core/tools/dotnet-publish) command:

   ```dotnetcli
   dotnet publish --configuration Release
   ```

1. Change to the release directory and create a zip file from the contents:

   ```powershell
   cd bin\Release\net10.0\publish
   Compress-Archive -Path * -DestinationPath deploy.zip -Force
   ```

1. Publish the zip file to the Azure app by using the [Publish-AzWebApp](/powershell/module/az.websites/publish-azwebapp) command:

   ```azurepowershell
   Publish-AzWebApp -ResourceGroupName myResourceGroup -Name <app-name> -ArchivePath (Get-Item .\deploy.zip).FullName -Force
   ```

   > [!NOTE]
   > `-ArchivePath` needs the full path of the zip file.

1. After deployment finishes, switch back to the browser window that you opened in the **Browse to the app** step, and refresh.

   You see the updated Blazor web app displayed in the page.

   :::image type="content" source="../../media/quickstart-dotnetcore/updated-azure-web-app-net.png" lightbox="../../media/quickstart-dotnetcore/updated-azure-web-app-net.png" border="true" alt-text="Screenshot of the CLI - Updated ASP.NET Core 10.0 web app in Azure.":::
