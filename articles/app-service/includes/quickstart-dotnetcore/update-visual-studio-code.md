---
author: btardif
ms.author: byvinyal
ms.topic: include
ms.date: 12/11/2026
ms.service: azure-app-service
---

1. In your workspace, find *Components/Pages/Home.razor* and replace everything with the following code: 

   ```html
   @page "/"
   
   <PageTitle>Home</PageTitle>

   <h1>.NET 💜 Azure</h1>
   
   Example .NET app to Azure App Service.
   ```

   > [!TIP]
   > Try this approach with GitHub Copilot:
   >
   > 1. Select the content and select :::image type="icon" source="../../media/quickstart-dotnetcore/github-copilot-in-editor.png" border="false":::.
   > 1. Select **Modify**.
   > 1. Enter "*Change to a Bootstrap card that says .NET 💜 Azure.*"

   Save your changes.

1. In Visual Studio Code, select **View** > **Command Palette** again.
1. Search for and select *Azure App Service: Deploy to Web App*.
1. Select the subscription and the web app you used earlier.
1. When prompted, select **Deploy**.
1. When publishing completes, select **Browse Website** in the notification.

   You see the updated ASP.NET Core 10.0 web app displayed in the page.

   :::image type="content" source="../../media/quickstart-dotnetcore/updated-azure-web-app-net.png" lightbox="../../media/quickstart-dotnetcore/updated-azure-web-app-net.png" border="true" alt-text="Screenshot of Visual Studio Code - Updated ASP.NET Core 10.0 web app in Azure.":::
