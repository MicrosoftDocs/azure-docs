---
author: btardif
ms.author: byvinyal
ms.topic: include
ms.date: 12/11/2026
ms.service: azure-app-service
---

1. Browse to your GitHub fork of the sample code.

1. On your repo page, create a codespace by selecting **Code** > **Create codespace on main**.

   ### [.NET 10](#tab/net10)

   :::image type="content" source="../../media/quickstart-dotnetcore/github-forked-dotnetcore-docs-hello-world-repo-create-codespace.png" alt-text="Screenshot showing how to create a codespace in the forked dotnetcore-docs-hello-world GitHub repo.":::

   ### [.NET Framework 4.8](#tab/netframework48)

   :::image type="content" source="../../media/quickstart-dotnetcore/github-forked-app-service-web-dotnet-get-started-repo-create-codespace.png" alt-text="Screenshot showing how to create a codespace in the forked app-service-web-dotnet-get-started GitHub repo.":::
   -----

1. In **Solution Explorer**, find the default page in your project and replace the content as follows:

   ### [.NET 10](#tab/net10)

   In *Components/Pages/Home.razor*, replace everything with the following code. The changes are saved automatically. 

   ```html
   @page "/"
   
   <PageTitle>Home</PageTitle>

   <h1>.NET 💜 Azure</h1>
   
   Example .NET app to Azure App Service.
   ```

   ### [.NET Framework 4.8](#tab/netframework48)

   In *Views/Home/Index.cshtml*, replace the first `<div>` element with the following code. The changes are saved automatically.

   ```html
   <div class="jumbotron">
       <h1>.NET 💜 Azure</h1>
       <p class="lead">Example .NET app to Azure App Service.</p>
   </div>
   ```
   -----

    > [!TIP]
    > Try this approach with GitHub Copilot:
    >
    > 1. Select all the content and select :::image type="icon" source="../../media/quickstart-dotnetcore/github-copilot-in-editor.png" border="false":::.
    > 1. Ask Copilot, "Change to a Bootstrap card that says .NET 💜 Azure."

1. From the **Source Control** menu, enter a commit message such as `Modify homepage`. Then, select **Commit** and confirm staging the changes by selecting **Yes**.

   ### [.NET 10](#tab/net10)

   :::image type="content" source="../../media/quickstart-dotnetcore/visual-studio-code-in-browser-commit-push-dotnetcore.png" alt-text="Screenshot of Visual Studio Code in the browser, Source Control panel with a commit message of 'We love Azure' and the Commit and Push button highlighted.":::

   ### [.NET Framework 4.8](#tab/netframework48)

   :::image type="content" source="../../media/quickstart-dotnetcore/visual-studio-code-in-browser-commit-push-dotnet-framework.png" alt-text="Screenshot of Visual Studio Code in the browser, Source Control panel with a commit message of 'We love Azure' and the Commit and Push button highlighted.":::
   -----

    > [!TIP]
    > Let GitHub Copilot create a commit message for you by selecting :::image type="icon" source="../../media/quickstart-dotnetcore/github-copilot-in-editor.png" border="false"::: in the message box.

1. Select **Sync changes 1**, then confirm by selecting **OK**.

1. It takes a few minutes for the deployment to run. To view the progress, go to `https://github.com/<your-github-alias>/dotnetcore-docs-hello-world/actions`.

1. Return to the browser window that opened during the **Browse to the app** step, and refresh the page.

   ### [.NET 10](#tab/net10)

   You see the updated ASP.NET Core 10.0 web app displayed in the page.

   :::image type="content" source="../../media/quickstart-dotnetcore/updated-azure-web-app-net.png" lightbox="../../media/quickstart-dotnetcore/updated-azure-web-app-net.png" border="true" alt-text="Screenshot of the CLI - Updated ASP.NET Core 10.0 web app in Azure.":::

   ### [.NET Framework 4.8](#tab/netframework48)

   You see the updated ASP.NET Framework 4.8 web app displayed in the page.

   :::image type="content" source="../../media/quickstart-dotnet/updated-azure-webapp-net-48.png" lightbox="../../media/quickstart-dotnet/updated-azure-webapp-net-48.png" border="true" alt-text="Screenshot of the CLI - Updated ASP.NET Framework 4.8 web app in Azure.":::
   -----
