---
title: Tutorial to assess web apps in VMware VMs for migration to Azure App Service
description: Learn how to create assessment for Azure App Service in VMware VMs using Azure Catalyst
ms.topic: tutorial
ms.date: 12/22/2026
ai-usage: ai-assisted
ms.service: azure-migrate
ms.reviewer: v-gajeronika
ms.custom: engagement-fy24, devx-track-extended-java
zone_pivot_groups: web-apps-assessment-app-service
# Customer intent: "As a cloud migration specialist, I want to assess ASP.NET and Java web apps running on VMware VMs for migration to Azure App Service, so that I can evaluate their cloud readiness, identify risks, and estimate associated costs and complexity."
---


# Assess web apps for migration to Azure App Service for VMware VMs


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
- Before you follow this tutorial to assess your web apps for migration to Azure App Service, make sure you've discovered the web apps you want to assess using the Azure Catalyst appliance for [VMware](tutorial-discover-vmware.md).
- If you want to try out this feature in an existing project, ensure that you have completed the [prerequisites](how-to-discover-sql-existing-project.md) in this article.

## Run an assessment

Follow [Create a workload assessment for web apps](create-web-app-assessment.md#create-a-workload-assessment-for-web-apps). VMware discovery doesn't require a separate assessment procedure.

Select web apps directly through **Add workloads**. Configure shared pricing and sizing on the **General settings** tab. On the **Advanced settings** tab, select **Edit defaults** for web apps to review target-specific settings. A single assessment evaluates Azure App Service, AKS, and Azure Container Apps together.

## Review an assessment

To view an assessment, follow these steps:

1. In your project, open **Plan** > **Assessments** > **Workloads**.
1. On the **Assessments** page, select a desired assessment name to view from the list of assessments. 

   
   :::image type="content" source="./media/tutorial-assess-webapps/overview.png" alt-text="Screenshot of Overview screen.":::

   The **Overview** page contains 3 sections:  

    - **Essentials**: Review the assessment status, target location, discovery source, and selected currency.
    - **Assessed entities**: This section displays the number of servers selected for the assessments, number of Azure app services in the selected servers, and the number of distinct Sprint Boot app instances that were assessed.
    - **Migration scenario**: This section provides a pictorial representation of the number of apps that are ready, ready with conditions, and not ready. You can see two graphical representations, one for *All Web applications to App Service Code* and the other for *All Web applications to App Service Containers*. In addition, it also lists the number of apps ready to migrate and the estimated cost for the migration for the apps that are ready to migrate.  

3. Review the assessment summary. You can also edit the assessment properties or recalculate the assessment.

### Review readiness

To review the readiness for the web apps, follow these steps:

1. On **Assessments**, select the name of the assessment that you want to view. 
1. Select **View more details** to view more details about each app and instances. Review the Azure App service Code and Azure App service Container readiness column in the table for the assessed web apps:  


   :::image type="content" source="./media/tutorial-assess-webapps/code-readiness.png" alt-text="Screenshot of Azure App Service Code readiness.":::

    1. If there are no compatibility issues found, the readiness is marked as **Ready** for the target deployment type.
    1. If there are non-critical compatibility issues, such as degraded or unsupported features that don't block the migration to a specific target deployment type, the readiness is marked as **Ready with conditions** (hyperlinked) with **warning** details and recommended remediation guidance.
    1. If there are any compatibility issues that may block the migration to a specific target deployment type, the readiness is marked as **Not ready** with **issue** details and recommended remediation guidance.
    1. If the discovery is still in progress or there are any discovery issues for a web app, the readiness is marked as **Unknown** as the assessment couldn't compute the readiness for that web app.
    1. If the assessment isn't up-to-date, the status shows as **Outdated**. Select the corresponding assessment and select **Recalculate assessment**. The assessment is recalculated and the Readiness overview screen is updated with the results of the recalculated assessments.
1. Select the Readiness status to open the **Migration issues and warnings** pane with details of the cause of the issue and recommended action.  

   :::image type="content" source="./media/tutorial-assess-webapps/code-check.png" alt-text="Screenshot of recommended actions.":::


1. Review the recommended SKU for the web apps, which is determined as per the matrix below:

    **Readiness** | **Determine size estimate** | **Determine cost estimates**
    --- | --- | ---
    Ready  | Yes | Yes
    Ready with conditions  | Yes  | Yes
    Not ready  | No | No
    Unknown  | No | No

### Review cost estimates

The assessment summary shows the estimated monthly costs for hosting your web apps.  
Select the **Cost details** tab to view a monthly cost estimate depending on the SKUs. 

:::image type="content" source="./media/tutorial-assess-webapps/code-cost.png" alt-text="Screenshot of cost details.":::

## Next steps

- Learn how to [perform at-scale agentless migration of ASP.NET web apps to Azure App Service](./tutorial-modernize-asp-net-appservice-code.md).
- [Learn more](./concepts-azure-webapps-assessment-calculation.md) about how Azure App Service assessments are calculated.
