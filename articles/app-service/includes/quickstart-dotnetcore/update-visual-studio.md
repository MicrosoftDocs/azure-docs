---
author: btardif
ms.author: byvinyal
ms.topic: include
ms.date: 12/11/2026
ms.service: azure-app-service
---

1. In **Solution Explorer**, find the default page in your project and replace the content as follows:

   ### [.NET 10](#tab/net10)

   In *Components/Pages/Home.razor*, replace everything with the following code: 

   ```html
   @page "/"
   
   <PageTitle>Home</PageTitle>

   <h1>.NET 💜 Azure</h1>
   
   Example .NET app to Azure App Service.
   ```

   ### [.NET Framework 4.8](#tab/netframework48)

   In *Views/Home/Index.cshtml*, replace the first `<div>` element with the following code: 

   ```html
   <div class="jumbotron">
       <h1>.NET 💜 Azure</h1>
       <p class="lead">Example .NET app to Azure App Service.</p>
   </div>
   ```
   -----

    > [!TIP]
    > With GitHub Copilot enabled in Visual Studio, try the following steps:
    >
    > 1. Type <kbd>Alt</kbd>+<kbd>/</kbd>.
    > 1. Ask Copilot, "Change to a Bootstrap card that says .NET 💜 Azure."

    Save your changes.

1. To redeploy to Azure, right-click the **MyFirstAzureWebApp** project in **Solution Explorer** and select **Publish**.
1. In the **Publish** summary page, select **Publish**.

   When publishing completes, Visual Studio launches a browser to the URL of the web app.

   ### [.NET 10](#tab/net10)

   You see the updated ASP.NET Core 10.0 web app displayed in the page.

   :::image type="content" source="../../media/quickstart-dotnetcore/updated-azure-web-app-net.png" lightbox="../../media/quickstart-dotnetcore/updated-azure-web-app-net.png" border="true" alt-text="Screenshot of Visual Studio - Updated ASP.NET Core 10.0 web app in Azure.":::

   ### [.NET Framework 4.8](#tab/netframework48)

   You see the updated ASP.NET Framework 4.8 web app displayed in the page.

   :::image type="content" source="../../media/quickstart-dotnetcore/vs-updated-azure-web-app-net-48.png" lightbox="../../media/quickstart-dotnetcore/vs-updated-azure-web-app-net-48.png" border="true" alt-text="Screenshot of Visual Studio - Updated ASP.NET Framework 4.8 web app in Azure.":::
   -----
