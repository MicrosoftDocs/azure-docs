---
author: btardif
ms.author: byvinyal
ms.topic: include
ms.date: 12/11/2026
ms.service: azure-app-service
---

1. In the [Azure portal](https://portal.azure.com), type **app services** in the search. Under **Services**, select **App Services**.

   :::image type="content" source="../../media/quickstart-dotnetcore/portal-search.png" alt-text="Screenshot of portal search in the Azure portal." lightbox="../../media/quickstart-dotnetcore/portal-search.png":::

1. In **App Services**, select **Create** > **Web App**.

1. In the **Basics** tab:

   ### [.NET 10](#tab/net10)

   - Under **Resource group**, select **Create new**. Enter *myResourceGroup* for the name.
   - Under **Name**, enter a name for your web app.
   - Under **Publish**, select *Code*.
   - Under **Runtime stack** select *.NET 10 (LTS)*.
   - Under **Operating System**, select **Windows**. If you select **Linux**, you can't configure GitHub deployment in the next step, but you can still do it after you create the app in the **Deployment Center** page.
   - Select a **Region** you want to serve your app from.
   - Under **App Service Plan**, select **Create new** and type *myAppServicePlan* for the name.
   - Under **Pricing plan**, select **Premium v3 P0v3**.

   :::image type="content" source="../../media/quickstart-dotnetcore/app-service-details-net-10.png" lightbox="../../media/quickstart-dotnetcore/app-service-details-net-10.png" alt-text="Screenshot of the Create Web App Basics tab in the Azure portal, showing the unique default hostname format for a new .NET 10 web app.":::

   ### [.NET Framework 4.8](#tab/netframework48)

   - Under **Resource group**, select **Create new**. Enter *myResourceGroup* for the name.
   - Under **Name**, enter a name for your web app.
   - Under **Publish**, select *Code*.
   - Under **Runtime stack** select *ASP.NET V4.8*.
   - Select an **Operating System**, and a **Region** you want to serve your app from.
   - Under **App Service Plan**, select **Create new** and type *myAppServicePlan* for the name.
   - Under **Pricing plan**, select **Premium v3 P0v3**.

   :::image type="content" source="../../media/quickstart-dotnetcore/app-service-details-net-48.png" lightbox="../../media/quickstart-dotnetcore/app-service-details-net-48.png" alt-text="Screenshot of the Create Web App Basics tab in the Azure portal, showing the unique default hostname format for a new .NET Framework 4.8 web app.":::
   -----

   > [!NOTE]
   > To use the Free tier instead, select **Free F1** under **Pricing plan**.

   > [!NOTE]
   > New App Service resources created in the Azure portal use a secure unique default hostname in the format `<AppName>-<Hash>.<Region>.azurewebsites.net`. This hostname is generated automatically to help prevent subdomain takeover. To learn more, see [Prevent subdomain takeovers in Azure App Service](../../reference-dangling-subdomain-prevention.md).

1. Select the **Deployment** tab at the top of the page

1. Under **GitHub Actions settings**, set **Continuous deployment** to *Enable*.

1. Under **GitHub Actions details**, authenticate with your GitHub account, and select the following options:

   ### [.NET 10](#tab/net10)

   - For **Organization**, select the organization where you forked the demo project.
   - For **Repository**, select the *dotnetcore-docs-hello-world* project.
   - For **Branch**, select *main*.

   :::image type="content" source="../../media/quickstart-dotnetcore/app-service-deploy-10.png" lightbox="../../media/quickstart-dotnetcore/app-service-deploy-10.png" border="true" alt-text="Screenshot of the deployment options for an app using the .NET 10 runtime.":::

   ### [.NET Framework 4.8](#tab/netframework48)

   - For **Organization**, select the organization where you forked the demo project.
   - For **Repository**, select the *app-service-web-dotnet-get-started* project.
   - For **Branch**, select *main*.

   :::image type="content" source="../../media/quickstart-dotnet/app-service-deploy-48.png" lightbox="../../media/quickstart-dotnet/app-service-deploy-48.png" border="true" alt-text="Screenshot of the deployment options for an app using the .NET Framework 4.8 runtime.":::
   -----

   > [!NOTE]
   > By default, the resource creation [disables basic authentication](../../configure-basic-auth-disable.md). It creates the GitHub Actions deployment by using a [user-assigned identity](../../deploy-continuous-deployment.md#what-does-the-user-assigned-identity-option-do-for-github-actions). If you get a permissions error during resource creation, your Azure account might not have [enough permissions](../../deploy-continuous-deployment.md#why-do-i-see-the-error-you-do-not-have-sufficient-permissions-on-this-app-to-assign-role-based-access-to-a-managed-identity-and-configure-federated-credentials). You can [configure GitHub Actions deployment later](../../deploy-continuous-deployment.md) with an identity generated for you by an Azure administrator, or you can enable basic authentication instead.

1. Select **Review + create** at the bottom of the page.

1. After validation runs, select **Create** at the bottom of the page.

1. After deployment is complete, select **Go to resource**.

   :::image type="content" source="../../media/quickstart-dotnet/next-steps.png" alt-text="Screenshot of the next step of going to the resource.":::

1. To browse to the created app, select the **default domain** in the **Overview** page. If you see the message *Your web app is running and waiting for your content*, GitHub deployment is still running. Wait a couple of minutes and refresh the page.

   ### [.NET 10](#tab/net10)

   :::image type="content" source="../../media/quickstart-dotnetcore/web-app-net-10.png" lightbox="../../media/quickstart-dotnetcore/web-app-net-10.png" border="true" alt-text="Screenshot of the deployed .NET 10.0 sample app.":::

   ### [.NET Framework 4.8](#tab/netframework48)

   :::image type="content" source="../../media/quickstart-dotnet/browse-dotnet-48.png" lightbox="../../media/quickstart-dotnet/browse-dotnet-48.png" border="true" alt-text="Screenshot of the deployed .NET Framework 4.8 sample app.":::
   -----
