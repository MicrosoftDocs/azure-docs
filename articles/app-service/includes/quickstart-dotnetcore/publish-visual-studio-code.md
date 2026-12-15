---
author: btardif
ms.author: byvinyal
ms.topic: include
ms.date: 12/11/2026
ms.service: azure-app-service
---

<!-- :::image type="content" source="../../media/quickstart-dotnet/vscode-sign-in-to-Azure.png" alt-text="Screenshot of Visual Studio Code - Sign in to Azure." border="true"::: -->

1. Open Visual Studio Code from your project's root directory.

   ```terminal
   code .
   ```

1. If prompted, select **Yes, I trust the authors.**

   > [!TIP]
   > If you have a GitHub Copilot account, try [getting GitHub Copilot features for Visual Studio Code](https://code.visualstudio.com/docs/copilot/overview).

1. In Visual Studio Code, select **View** > **Command Palette** to open the [Command Palette](https://code.visualstudio.com/docs/getstarted/userinterface#_command-palette).
1. Search for and select *Azure App Service: Create New Web App (Advanced)*.
1. Respond to the prompts as follows:

   1. If prompted, sign in to your Azure account.
   1. Select your **Subscription**.
   1. Select a location near you.
   1. Select **Secure unique default hostname**.
   1. Select **Create new resource group** and provide a name like `myResourceGroup`.
   1. Enter a name for the new web app.
   1. When prompted to **Select a runtime stack**, select **.NET 10 (LTS)**.
   1. Select an operating system (Windows or Linux).
   1. Select **Create new App Service plan**, provide a name, and select the **P0v3 (Premium v3)** [pricing tier](https://azure.microsoft.com/pricing/details/app-service/?ref=microsoft.com&utm_source=microsoft.com&utm_medium=docs&utm_campaign=visualstudio). To use the Free tier instead, select **F1 (Free)**.
   1. For the Application Insights resource, select **Skip for now**.

    Wait for Visual Studio to finish creating the Azure resources.

1. In Visual Studio Code, select **View** > **Command Palette** again.
1. Search for and select *Azure App Service: Deploy to Web App*.
   1. Select *MyFirstAzureWebApp* as the folder to deploy.
   1. Select **Add Config** when prompted.
   1. Select your **Subscription**.
   1. Select your web app.
   1. When prompted, select **Deploy**.

1. In the dialog **Always deploy the workspace "MyFirstAzureWebApp" to \<app-name>"**, select **Yes** so that Visual Studio Code deploys to the same App Service app every time you're in that workspace.
1. When publishing completes, select **Browse Website** in the notification.

   You see the Blazor web app displayed in the page.

   :::image type="content" source="../../media/quickstart-dotnetcore/web-app-net-10.png" lightbox="../../media/quickstart-dotnetcore/web-app-net-10.png" border="true" alt-text="Screenshot of Visual Studio Code - ASP.NET Core 10.0 web app in Azure.":::
