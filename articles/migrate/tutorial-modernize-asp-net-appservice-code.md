---
title: Modernize ASP.NET web apps to Azure App Service code
description: At-scale migration of ASP.NET web apps to Azure App Service using Azure Catalyst
author: ankitsurkar06
ms.author: ankitsurkar
ms.service: azure-migrate
ms.reviewer: v-gajeronika
ms.topic: tutorial
ms.date: 02/07/2025
ms.update-cycle: 365-days
ms.custom:
  - template-tutorial
  - sfi-image-nochange
# Customer intent: As a web application developer, I want to migrate my ASP.NET web apps to a cloud-based platform, so that I can leverage managed services for better scalability and maintenance.
---

# Modernize ASP.NET web apps to Azure App Service code

This article shows you how to migrate ASP.NET web apps to [Azure App Service](https://azure.microsoft.com/services/app-service/) using Azure Catalyst.

If you don't have an Azure subscription, create a [free account](https://azure.microsoft.com/pricing/free-trial/) before you begin.

## Prerequisites

Before you begin this tutorial, you should:

1. [Complete the first tutorial](./tutorial-discover-vmware.md) to discover web apps running in your VMware environment.
2. [Complete the second tutorial](./tutorial-assess-webapps.md) to assess web apps to determine their readiness status for migration to [Azure App Service](https://azure.microsoft.com/services/app-service/).
3. Go to the existing project or [create a new project](./create-manage-projects.md).

## Migrate with GitHub Copilot modernization

[GitHub Copilot modernization for .NET](/dotnet/azure/migration/appmod/overview) provides an agentic workflow for assessing application readiness, planning and applying code changes, validating the result, preparing Azure resources, and deploying to Azure.

For .NET Framework web apps that depend on Windows features or operating system-level customization, use [Managed Instance on Azure App Service](/azure/app-service/overview-managed-instance) as the migration target. Managed Instance supports configuration scripts, registry adapters, storage mounts, private networking, and other capabilities that can reduce the refactoring required to move infrastructure-dependent applications to App Service.

In Visual Studio Code, set the assessment target to `AppServiceManagedInstance.Windows` to receive target-specific findings and recommendations. To start the workflow, see [Assess and migrate a .NET project](/dotnet/azure/migration/appmod/quickstart). For more information, see [Work with application assessments](/dotnet/azure/migration/appmod/working-with-assessment) and [Deploy a migrated project to Azure](/dotnet/azure/migration/appmod/deploy).

## App Service migration tools and resources

__App Service migration assistant PowerShell scripts are governed by the terms and conditions in the EULA.pdf packaged with the respective tools.__

|Migration tools| Description | Documentation |
|-----------|-------------|---------------|
|[GitHub Copilot modernization for .NET](/dotnet/azure/migration/appmod/overview)|Assess, remediate, validate, and deploy .NET applications to Azure. Use `AppServiceManagedInstance.Windows` to target Managed Instance for Windows applications that require operating system-level customization.|[Assess and migrate a .NET project](/dotnet/azure/migration/appmod/quickstart)<br>[Work with application assessments](/dotnet/azure/migration/appmod/working-with-assessment)<br>[Deploy a project to Azure](/dotnet/azure/migration/appmod/deploy)|
|[App Service Migration Assistant PowerShell scripts](https://aka.ms/AppServiceMigrationAssistantScripts)|Download PowerShell scripts for discovering and assessing all Microsoft Internet Information Services (IIS) web apps on a single server in bulk and migrating .NET web apps from Windows OS to App Service.|[App Service Migration Assistant PowerShell documentation](https://github.com/Azure/App-Service-Migration-Assistant/wiki/PowerShell-Scripts)<br>[SHA256 Identifier](https://github.com/Azure/App-Service-Migration-Assistant/wiki/Release-Notes)|

## Post-migration steps

Once you have successfully completed migration, you may explore the following steps based on web app specific requirement(s): 

- [Map existing custom DNS name](../app-service/app-service-web-tutorial-custom-domain.md).
- [Secure a custom DNS with a TLS/SSL binding](../app-service/configure-ssl-bindings.md).
- [Securely connect to Azure resources](../app-service/tutorial-connect-overview.md)
- [Deployment best practices](../app-service/deploy-best-practices.md).
- [Security recommendations](../app-service/security-recommendations.md).
- [Networking features](../app-service/networking-features.md).
- [Monitor App Service with Azure Monitor](../app-service/monitor-app-service.md).
- [Configure Microsoft Entra authentication](../app-service/configure-authentication-provider-aad.md).


## Next steps

- Investigate the [cloud migration journey](/azure/architecture/cloud-adoption/getting-started/migrate) in the Azure Cloud Adoption Framework.
- [Review best practices](../app-service/deploy-best-practices.md) for deploying to Azure App service.
