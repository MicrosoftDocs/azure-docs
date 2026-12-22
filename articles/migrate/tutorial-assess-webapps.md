---
title: Tutorial to assess web apps for migration to Azure App Service
description: Learn how to create assessment for Azure App Service in Azure Catalyst
ms.topic: tutorial
ms.date: 12/22/2026
ai-usage: ai-assisted
ms.service: azure-migrate
ms.reviewer: v-gajeronika
zone_pivot_groups: web-apps-assessment-app-service
ms.custom:
  - engagement-fy24
  - devx-track-extended-java
  - sfi-image-nochange
::: moniker range="migrate"
# Customer intent: As an IT administrator managing on-premises web apps, I want to assess their readiness for migration to a cloud environment, so that I can identify risks and estimate costs involved in moving to a cloud-based application service.
---


# Tutorial: Assess web apps for migration to Azure App Service


::: zone pivot="asp-net"

As part of your migration journey to Azure, assess your on-premises workloads to measure cloud readiness, identify risks, and estimate costs and complexity.

This article shows you how to assess discovered ASP.NET web apps running on IIS web servers in preparation for migration to Azure App Service Code and Azure App Service Containers, using the Azure Catalyst: Discovery and assessment tool. [Learn more](../app-service/overview.md) about Azure App Service.

::: zone-end

::: zone pivot="java"

As part of your migration journey to Azure, assess your on-premises workloads to measure cloud readiness, identify risks, and estimate costs and complexity.

This article shows you how to assess discovered Java web apps running on Tomcat servers in preparation for migration to Azure App Service Code and Azure App Service Containers, using the Azure Catalyst: Discovery and assessment tool. [Learn more](../app-service/overview.md) about Azure App Service.

::: zone-end

In this tutorial, you learn how to: 

> [!div class="checklist"]
> * Create a workload assessment for discovered web apps.
> * Review an Azure App Service assessment.

> [!NOTE]
> Tutorials show the quickest path for trying out a scenario and use default options where possible. 

## Prerequisites

- If you don't have an Azure subscription, create a [free account](https://azure.microsoft.com/pricing/free-trial/) before you begin.
- Before you follow this tutorial to assess your web apps for migration to Azure App Service, make sure you've discovered the web apps you want to assess using the Azure Catalyst appliance for [VMware](tutorial-discover-vmware.md), [Hyper-V](tutorial-discover-hyper-v.md), or [Physical servers](tutorial-discover-physical.md).
- If you want to try out this feature in an existing project, ensure that you have completed the [prerequisites](how-to-discover-sql-existing-project.md) in this article.

## Run an assessment

Follow [Create a workload assessment for web apps](create-web-app-assessment.md#create-a-workload-assessment-for-web-apps). The same procedure applies to discovered web apps regardless of their source environment.

Select web apps directly through **Add workloads**. Configure shared pricing and sizing on the **General settings** tab. On the **Advanced settings** tab, select **Edit defaults** for web apps to review target-specific settings. A single assessment evaluates Azure App Service, AKS, and Azure Container Apps together.

After creation, open **Plan** > **Assessments** > **Workloads**, and select the assessment. See [Review a web app assessment](review-web-app-assessment.md) for readiness and cost details.


## Next steps

- Learn how to [perform at-scale agentless migration of ASP.NET web apps to Azure App Service](./tutorial-modernize-asp-net-appservice-code.md).
- [Learn more](concepts-azure-webapps-assessment-calculation.md) about how Azure App Service assessments are calculated.
