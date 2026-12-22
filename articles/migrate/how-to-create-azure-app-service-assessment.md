---
title: Create an Azure App Service assessment
description: Learn how to assess web apps for migration to Azure App Service
ms.topic: tutorial
ms.service: azure-migrate
ms.date: 12/22/2026
ai-usage: ai-assisted
ms.reviewer: v-gajeronika
ms.custom: engagement-fy23
# Customer intent: "As a cloud architect, I want to assess my ASP.NET/Java web apps for migration to Azure App Service, so that I can determine their cloud readiness, estimate costs, and identify potential migration risks."
---

# Create an Azure App Service assessment

As part of your migration journey to Azure, you assess your on-premises workloads to measure cloud readiness, identify risks, and estimate costs and complexity.
This article shows you how to assess discovered ASP.NET/Java web apps for migration to Azure App Service, using the Azure Catalyst: Discovery and assessment tool.

> [!Note]
> Discovery and assessment of ASP.NET/Java web apps is now in preview. If you want to try out this feature in an existing project, please ensure that you have completed the [prerequisites](how-to-discover-sql-existing-project.md) in this article.

## Before you start

- Make sure you've [created](./create-manage-projects.md) an Azure Catalyst project and have the Azure Catalyst: Discovery and assessment tool added.
- To create an assessment, you need to set up an Azure Catalyst appliance. The [appliance](migrate-appliance.md) discovers on-premises servers, and sends metadata and performance data to Azure Catalyst. The same appliance discovers ASP.NET/Java web apps running in your environment.

## Azure App Service assessment overview

An Azure App Service assessment evaluates migration readiness, recommends a target size, and estimates hosting costs. For the supported sizing criteria and performance data collection, see [Target right-sizing for web apps](create-web-app-assessment.md#target-right-sizing-for-web-apps).

[Learn more](concepts-azure-webapps-assessment-calculation.md) about Azure App Service assessments.

## Run an assessment

Follow [Create a workload assessment for web apps](create-web-app-assessment.md#create-a-workload-assessment-for-web-apps). The assessment workflow is the same across supported discovery environments.

Select web apps directly through **Add workloads**. Configure shared pricing and sizing on the **General settings** tab. On the **Advanced settings** tab, select **Edit defaults** for web apps to review target-specific settings. A single assessment evaluates Azure App Service, AKS, and Azure Container Apps together.

## Review an assessment

**To view an assessment**:

1. Open **Plan** > **Assessments** > **Workloads**.
2. Select the assessment name that you wish to view.
      :::image type="content" source="./media/tutorial-assess-webapps/assessment-webapps-summary.png" alt-text="App Service assessment overview":::
3. Review the assessment summary. You can also edit the assessment properties or recalculate the assessment.

#### Azure App Service readiness

This card indicates the distribution of assessed web apps. You can drill down to understand details around migration issues/warnings that you can remediate before migration to Azure App Service. [Learn More](concepts-azure-webapps-assessment-calculation.md)
You can also review the recommended App Service SKU for migrating to Azure App Service.

#### Azure App Service cost details

An [App Service plan](../app-service/overview-hosting-plans.md) carries a [charge](https://azure.microsoft.com/pricing/details/app-service/windows/) on the compute resources it uses.

### Review readiness

1. Select **Azure App Service readiness**.
    :::image type="content" source="./media/tutorial-assess-webapps/assessment-webapps-readiness.png" alt-text="Azure App Service readiness details":::
1. Review Azure App Service readiness column in table, for the assessed web apps:
    1. If there are no compatibility issues found, the readiness is marked as **Ready** for the target deployment type.
    1. If there are non-critical compatibility issues, such as degraded or unsupported features that do not block the migration to a specific target deployment type, the readiness is marked as **Ready with conditions** (hyperlinked) with **warning** details and recommended remediation guidance.
    1. If there are any compatibility issues that may block the migration to a specific target deployment type, the readiness is marked as **Not ready** with **issue** details and recommended remediation guidance.
    1. If the discovery is still in progress or there are any discovery issues for a web app, the readiness is marked as **Unknown** as the assessment couldn't compute the readiness for that web app.
1. Review the recommended SKU for the web apps that is determined as per the matrix below:

**Isolation required** | **Reserved instance** | **App Service plan/ SKU**
--- | --- | ---
Yes  | Yes | I1
Yes  | No  | I1
No  | Yes | P1v3
No  | No | P1v2

**Azure App Service readiness** | **Determine App Service SKU** | **Determine Cost estimates**
--- | --- | ---
Ready  | Yes | Yes
Ready with conditions  | Yes  | Yes
Not ready  | No | No
Unknown  | No | No

1. Select the App Service plan hyperlink in table to see the App Service plan details such as compute resources, and other web apps that are part of the same plan.

### Review cost estimates

The assessment summary shows the estimated monthly costs for hosting you web apps in App Service. In App Service, you pay charges per App Service plan and not per web app. One or more apps can be configured to run on the same computing resources (or in the same App Service plan). Whatever apps you put into this App Service plan run on these compute resources as defined by your App Service plan.
To optimize cost, Azure Catalyst assessment allocates multiple web apps to each recommended App Service plan. Number of web apps allocated to each plan instance is as per the table below:

**App Service plan** | **Web apps per App Service plan**
--- | ---
I1  | 8
P1v2  | 8
P1v3  | 16

   :::image type="content" source="./media/tutorial-assess-webapps/assessment-webapps-cost.png" alt-text="Cost details":::

## Next steps

- [Learn more](concepts-azure-webapps-assessment-calculation.md) about how Azure App Service assessments are calculated.
