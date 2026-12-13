---
title: "Quickstart: Deploy an ASP.NET web app"
description: Learn how to run web apps in Azure App Service by deploying your first ASP.NET app.
ms.assetid: b1e6bd58-48d1-4007-9d6c-53fd6db061e3
ms.topic: quickstart
ms.date: 12/15/2025
ms.update-cycle: 180-days
zone_pivot_groups: app-service-ide
adobe-target: true
adobe-target-activity: DocsExp–386541–A/B–Enhanced-Readability-Quickstarts–2.19.2021
adobe-target-experience: Experience B
adobe-target-content: ./quickstart-dotnetcore-uiex
author: btardif
ms.author: byvinyal
ai-usage: ai-assisted
ms.collection: ce-skilling-ai-copilot
#customer intent: As a .NET developer, I want to deploy a web app to Azure App Services by using my preferred development process.
ms.service: azure-app-service
ms.custom:
  - devx-track-csharp
  - mvc
  - devcenter
  - vs-azure
  - devdivchpfy22
  - devx-track-azurepowershell
  - devx-track-dotnet
  - ai-video-demo
  - devx-track-extended-azdevcli
  - sfi-image-nochange
---

<!-- NOTES:

I'm a .NET developer who wants to deploy my web app to App Service. I might develop apps with
Visual Studio, Visual Studio Code, or the .NET SDK/CLI. This article
should be able to guide .NET devs, whether they're app is .NET Core, .NET, or .NET Framework.

As a .NET developer, when choosing an IDE and .NET TFM - you map to various OS requirements.
For example, if you choose Visual Studio - you're developing the app on Windows, but you can still
target cross-platform with .NET 10.0.

| .NET / IDE         | Visual Studio | Visual Studio Code | Command line   |
|--------------------|---------------|--------------------|----------------|
| .NET 10.0          | Windows       | Cross-platform     | Cross-platform |
| .NET Framework 4.8 | Windows       | Windows            | Windows        |

-->

# Quickstart: Deploy an ASP.NET web app

In this quickstart, you learn how to create and deploy your first ASP.NET web app to [Azure App Service](overview.md). App Service supports various versions of .NET apps. It provides a highly scalable, self-patching web hosting service. ASP.NET web apps are cross-platform and can be hosted on Linux or Windows. When you're finished, you have an Azure resource group that includes an App Service hosting plan and an App Service with a deployed web application.

Alternatively, you can deploy an ASP.NET web app as part of a [Windows or Linux container in App Service](quickstart-custom-container.md).

> [!TIP]
> Find GitHub Copilot tips in the Visual Studio, Visual Studio Code, and Azure portal steps.

## Prerequisites

:::zone target="docs" pivot="development-environment-vs"

[!INCLUDE [prerequisites-visual-studio](includes/quickstart-dotnetcore/prerequisites-visual-studio.md)]

:::zone-end

:::zone target="docs" pivot="development-environment-vscode"

[!INCLUDE [prerequisites-visual-studio-code](includes/quickstart-dotnetcore/prerequisites-visual-studio-code.md)]

:::zone-end

<!-- markdownlint-disable MD044 -->
:::zone target="docs" pivot="development-environment-cli"
<!-- markdownlint-enable MD044 -->

[!INCLUDE [prerequisites-azure-cli](includes/quickstart-dotnetcore/prerequisites-azure-cli.md)]

> [!NOTE]
> If you use an AI coding agent that supports plugins, such as GitHub Copilot CLI or Claude Code, to deploy your app to App Service on Linux, use the [App Service deployment skill](/azure/developer/azure-skills/skills/app-service-deploy). To install it, run `/plugin marketplace add microsoft/azure-skills`, then `/plugin install azure@azure-skills` in your agent. These commands install the Azure plugin, which includes the skill. For prerequisites, see the [plugin setup instructions](https://github.com/microsoft/azure-skills/blob/main/.github/plugins/azure-skills/README.md#setup).

:::zone-end

<!-- markdownlint-disable MD044 -->
:::zone target="docs" pivot="development-environment-ps"
<!-- markdownlint-enable MD044 -->

[!INCLUDE [prerequisites-azure-powershell](includes/quickstart-dotnetcore/prerequisites-azure-powershell.md)]

:::zone-end

:::zone target="docs" pivot="development-environment-azure-portal"

[!INCLUDE [prerequisites-azure-portal](includes/quickstart-dotnetcore/prerequisites-azure-portal.md)]

:::zone-end

:::zone target="docs" pivot="development-environment-vs, development-environment-azure-portal, development-environment-ps, development-environment-vscode, development-environment-cli"

## Skip to the end

You can quickly deploy the ASP.NET Core sample app in this tutorial using Azure Developer CLI and see it running in Azure. Just run the following commands in the [Azure Cloud Shell](https://shell.azure.com), and follow the prompt:

```bash
mkdir dotnetcore-quickstart
cd dotnetcore-quickstart
azd init --template https://github.com/Azure-Samples/quickstart-deploy-aspnet-core-app-service.git .
azd up
```

And, to delete the resources:

```bash
azd down
```

## Create an ASP.NET web app

:::zone-end

:::zone target="docs" pivot="development-environment-vs"

[!INCLUDE [create-app-visual-studio](includes/quickstart-dotnetcore/create-app-visual-studio.md)]

:::zone-end

<!-- markdownlint-disable MD044 -->
:::zone target="docs" pivot="development-environment-vscode,development-environment-cli,development-environment-ps"
<!-- markdownlint-enable MD044 -->

[!INCLUDE [create-app-command-line](includes/quickstart-dotnetcore/create-app-command-line.md)]

:::zone-end

:::zone target="docs" pivot="development-environment-azure-portal"

[!INCLUDE [create-app-azure-portal](includes/quickstart-dotnetcore/create-app-azure-portal.md)]

:::zone-end

## Publish your web app

Follow these steps to create your App Service resources and publish your project:

All deployment paths in this quickstart use the paid **P0v3 (Premium v3)** App Service plan.

:::zone target="docs" pivot="development-environment-vs"

[!INCLUDE [publish-visual-studio](includes/quickstart-dotnetcore/publish-visual-studio.md)]

:::zone-end

:::zone target="docs" pivot="development-environment-vscode"

[!INCLUDE [publish-visual-studio-code](includes/quickstart-dotnetcore/publish-visual-studio-code.md)]

:::zone-end

<!-- markdownlint-disable MD044 -->
:::zone target="docs" pivot="development-environment-cli"
<!-- markdownlint-enable MD044 -->

[!INCLUDE [publish-azure-cli](includes/quickstart-dotnetcore/publish-azure-cli.md)]

:::zone-end

<!-- markdownlint-disable MD044 -->
:::zone target="docs" pivot="development-environment-ps"
<!-- markdownlint-enable MD044 -->

[!INCLUDE [publish-azure-powershell](includes/quickstart-dotnetcore/publish-azure-powershell.md)]

:::zone-end

:::zone target="docs" pivot="development-environment-azure-portal"

[!INCLUDE [publish-azure-portal](includes/quickstart-dotnetcore/publish-azure-portal.md)]

:::zone-end

## Update the app and redeploy

Make a change to the default page and redeploy to see the changes.

:::zone target="docs" pivot="development-environment-vs"

[!INCLUDE [update-visual-studio](includes/quickstart-dotnetcore/update-visual-studio.md)]

:::zone-end

:::zone target="docs" pivot="development-environment-vscode"

[!INCLUDE [update-visual-studio-code](includes/quickstart-dotnetcore/update-visual-studio-code.md)]

:::zone-end

<!-- markdownlint-disable MD044 -->
:::zone target="docs" pivot="development-environment-cli,development-environment-ps"

> [!TIP]
> To see how Visual Studio Code with GitHub Copilot helps improve your web development experience, see the Visual Studio Code steps.
<!-- markdownlint-enable MD044 -->

:::zone-end

<!-- markdownlint-disable MD044 -->
:::zone target="docs" pivot="development-environment-cli"
<!-- markdownlint-enable MD044 -->

[!INCLUDE [update-azure-cli](includes/quickstart-dotnetcore/update-azure-cli.md)]

:::zone-end

<!-- markdownlint-disable MD044 -->
:::zone target="docs" pivot="development-environment-ps"
<!-- markdownlint-enable MD044 -->

[!INCLUDE [update-azure-powershell](includes/quickstart-dotnetcore/update-azure-powershell.md)]

:::zone-end

:::zone target="docs" pivot="development-environment-azure-portal"

[!INCLUDE [update-azure-portal](includes/quickstart-dotnetcore/update-azure-portal.md)]

:::zone-end

## Manage the Azure app

To manage your web app, go to the [Azure portal](https://portal.azure.com), and search for and select **App Services**.

:::image type="content" source="media/quickstart-dotnetcore/app-services.png" alt-text="Screenshot of the Azure portal - Select App Services option." lightbox="media/quickstart-dotnetcore/app-services.png":::

On the **App Services** page, select the name of your web app.

:::image type="content" source="./media/quickstart-dotnetcore/select-app-service.png" alt-text="Screenshot of the Azure portal - App Services page with an example web app selected.":::

The **Overview** page for your web app contains options for basic management like browse, stop, start, restart, and delete. The left menu provides further pages for configuring your app.

:::image type="content" source="media/quickstart-dotnetcore/web-app-overview-page.png" alt-text="Screenshot of the Azure portal - App Service overview page." lightbox="media/quickstart-dotnetcore/web-app-overview-page.png":::

<!--
## Clean up resources - H2 added from the next three includes
-->
:::zone target="docs" pivot="development-environment-vs"
[!INCLUDE [Clean-up Portal web app resources](../../includes/clean-up-section-portal-web-app.md)]
:::zone-end

:::zone target="docs" pivot="development-environment-vscode"
[!INCLUDE [Clean-up Portal web app resources](../../includes/clean-up-section-portal-web-app.md)]
:::zone-end

<!-- markdownlint-disable MD044 -->
:::zone target="docs" pivot="development-environment-cli"
<!-- markdownlint-enable MD044 -->
In the preceding steps, you created Azure resources in a resource group. If you don't expect to need these resources in the future, delete the resource group by running the following command in the Cloud Shell:

```azurecli
az group delete --name myResourceGroup
```

:::zone-end

:::zone target="docs" pivot="development-environment-ps"
<!-- markdownlint-enable MD044 -->
[!INCLUDE [Clean-up PowerShell resources](../../includes/powershell-samples-clean-up.md)]
:::zone-end
<!-- markdownlint-enable MD044 -->

:::zone target="docs" pivot="development-environment-azure-portal"
<!-- markdownlint-enable MD044 -->
[!INCLUDE [Clean-up Portal web app resources](../../includes/clean-up-section-portal-web-app.md)]
:::zone-end
<!-- markdownlint-enable MD044 -->

## Next steps

### [.NET 10](#tab/net10)

Advance to the next article to learn how to create a .NET Core app and connect it to a SQL Database:

> [!div class="nextstepaction"]
> [Tutorial: ASP.NET Core app with SQL database](tutorial-dotnetcore-sqldb-app.md)

> [!div class="nextstepaction"]
> [App Template: ASP.NET Core app with SQL database and App Insights deployed using CI/CD GitHub Actions](https://github.com/Azure-Samples/app-templates-dotnet-azuresql-appservice)

> [!div class="nextstepaction"]
> [Configure ASP.NET Core app](configure-language-dotnetcore.md)

### [.NET Framework 4.8](#tab/netframework48)

Advance to the next article to learn how to create a .NET Framework app and connect it to a SQL Database:

> [!div class="nextstepaction"]
> [Tutorial: ASP.NET app with SQL database](app-service-web-tutorial-dotnet-sqldatabase.md)
>
> [!div class="nextstepaction"]
> [Configure ASP.NET Framework app](configure-language-dotnet-framework.md)

> [!div class="nextstepaction"]
> [Secure with custom domain and certificate](tutorial-secure-domain-certificate.md)

-----

