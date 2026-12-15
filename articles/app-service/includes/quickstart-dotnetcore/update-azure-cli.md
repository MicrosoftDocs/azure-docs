---
author: btardif
ms.author: byvinyal
ms.topic: include
ms.date: 12/11/2026
ms.service: azure-app-service
---

1. In the local directory, find *Components/Pages/Home.razor* and replace everything with the following code: 

   ```html
   @page "/"
   
   <PageTitle>Home</PageTitle>

   <h1>.NET 💜 Azure</h1>
   
   Example .NET app to Azure App Service.
   ```

1. Save your changes, then publish and redeploy the updated app:

   ```azurecli
   dotnet publish --configuration Release --output publish
   ```

   Re-create *app.zip* from the contents of *publish* as described in [Publish your web app](#publish-your-web-app), then run:

   ```azurecli
   az webapp deploy --resource-group myResourceGroup --name <app-name> --src-path app.zip --type zip
   ```

   Replace `<app-name>` with the name you used when you created the web app.

1. After deployment finishes, switch back to the browser window that you opened in the **Browse to the app** step, and refresh.

   You see the updated ASP.NET Core 10.0 web app displayed in the page.

   :::image type="content" source="../../media/quickstart-dotnetcore/updated-azure-web-app-net.png" lightbox="../../media/quickstart-dotnetcore/updated-azure-web-app-net.png" border="true" alt-text="Screenshot of the CLI - Updated ASP.NET Core 10.0 web app in Azure.":::
