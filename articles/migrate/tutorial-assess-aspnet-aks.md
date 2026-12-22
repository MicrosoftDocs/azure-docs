---
title: Assess ASP.NET/Java web apps for migration to Azure Kubernetes Service
description: Assessments of ASP.NET web apps to Azure Kubernetes Service using Azure Catalyst
ms.service: azure-migrate
ms.reviewer: v-gajeronika
ms.topic: tutorial
ms.date: 12/22/2026
ai-usage: ai-assisted
zone_pivot_groups: web-apps-assessment-aks
ms.custom:
  - template-tutorial
  - devx-track-extended-java
  - sfi-image-nochange
# Customer intent: As a web application developer, I want to assess my ASP.NET or Java web apps for migration to a container orchestration service, so that I can understand their readiness, optimal resource requirements, and estimated hosting costs for effective deployment on a cloud infrastructure.
---

# Assess web apps for migration to Azure Kubernetes Service (preview)

::: zone pivot="asp-net"

This article shows you how to assess ASP.NET web apps for migration to [Azure Kubernetes Service (AKS)](/azure/aks/intro-kubernetes) using Azure Catalyst. Create an assessment for your ASP.NET web app to provide key insights such as **app-readiness**, **target right-sizing** and **cost** to host and run these apps month over month.

::: zone-end

::: zone pivot="java"

This article shows you how to assess Java web apps for migration to [Azure Kubernetes Service (AKS)](/azure/aks/intro-kubernetes) using Azure Catalyst. Create an assessment for your Java web app to provide key insights such as **app-readiness**, **target right-sizing** and **cost** to host and run these apps month over month.

::: zone-end

In this tutorial, you learn how to:

::: zone pivot="asp-net"
> [!div class="checklist"]
> * Choose a set of discovered ASP.NET web apps to assess for migration to AKS.
> * Provide assessment configurations such as Azure Reserved Instances, target region etc.
> * Get insights about the migration readiness of their assessed apps.
> * Get insights on the AKS Node SKUs that can optimally host and run these apps.
> * Get the estimated cost of running these apps on AKS.
::: zone-end

::: zone pivot="java"
> [!div class="checklist"]
> * Choose a set of discovered Java web apps to assess for migration to AKS.
> * Provide assessment configurations such as Azure Reserved Instances, target region etc.
> * Get insights about the migration readiness of their assessed apps.
> * Get insights on the AKS Node SKUs that can optimally host and run these apps.
> * Get the estimated cost of running these apps on AKS.
::: zone-end

> [!NOTE]
> Tutorials show you the simplest deployment path for a scenario so that you can quickly set up a proof-of-concept. Tutorials use default options where possible and don't show all possible settings and paths.

## Prerequisites

- Deploy and configure the Azure Catalyst appliance in your [VMware](./tutorial-discover-vmware.md), [Hyper-V](./tutorial-discover-hyper-v.md) or [physical environment](./tutorial-discover-physical.md).
- Check the [appliance requirements](./migrate-appliance.md#appliance---vmware) and [URL access](./migrate-appliance.md#url-access) to be provided.
::: zone pivot="asp-net"
- Follow [these steps](./how-to-discover-sql-existing-project.md) to discover ASP.NET web apps running on your environment.
::: zone-end
::: zone pivot="java"
- Follow [these steps](./how-to-discover-sql-existing-project.md) to discover Java web apps running on your environment.
::: zone-end

## Create an assessment

Follow [Create a workload assessment for web apps](create-web-app-assessment.md#create-a-workload-assessment-for-web-apps). This procedure is independent of the source environment.

Select your discovered ASP.NET or Java web apps through **Add workloads**. Configure shared pricing and sizing on the **General settings** tab. On the **Advanced settings** tab, select **Edit defaults** for web apps to review target-specific settings. A single assessment evaluates Azure App Service, AKS, and Azure Container Apps together.

Review the AKS node category, pricing tier, and consolidation settings in the [shared web app assessment guide](create-web-app-assessment.md), then review the scope and create the assessment.

## View assessment insights

The assessment can take around 10 minutes to complete.

1. In your project, open **Plan** > **Assessments** > **Workloads**.
1. On the **Assessments** page, select a desired assessment name to view from the list of assessments.

2. Use the search bar to filter for your assessment. It should be in the **Ready** state. 

    :::image type="content" source="./media/tutorial-assess-aspnet-aks/assessment-list.png" alt-text="Screenshot of filtering for the created assessment.":::

    | Assessment State | Definition |
    | --- | --- |
    | Creating | The assessment creation is in progress. It takes around 10 minutes to complete. |
    | Ready | The assessment has successfully been created. |
    | Invalid | There was an error in the assessment computation. |

### Assessment overview

::: zone pivot="asp-net"
:::image type="content" source="./media/tutorial-assess-aspnet-aks/assessment-overview.png" alt-text="Screenshot of the assessment overview.":::
::: zone-end

::: zone pivot="java"
:::image type="content" source="./media/tutorial-assess-aspnet-aks/assessment-overview-java.png" alt-text="Screenshot of the assessment overview for Java.":::
::: zone-end

On the **Overview** page, you're provided with the following details:

1. **Assessed entities**: This section provides the count of servers, web servers and web apps that are part of this assessment.

2. **Migration readiness**: The assessed web apps will have one of the following statuses:

    | Status | Definition |
    | --- | --- |
    | *Ready* | The web app is ready to be migrated |
    | *Ready with conditions* | The web app needs minor changes to be ready for migration |
    | *Not ready* | The web app needs major/breaking changes to be ready for migration |
    | *Unknown* | The web app discovery data was either incomplete or corrupt to calculate readiness |

> [!NOTE]
> Web apps that are either *Ready* or *Ready with conditions* are recommended for migration.

3. **Monthly cost estimate**: This section provides the month over month cost projection of running your migration-ready web apps on AKS.

You can update the **Settings** of the assessment after it's created. This triggers a recalculation.

Selecting the **Export assessment** option exports the entire assessment to an Excel spreadsheet.

### Assessment details

#### Readiness

On the **Readiness** tab, you see the list of web apps assessed. For each web app, you see the readiness status, the cluster and the recommended AKS Node SKU.

:::image type="content" source="./media/tutorial-assess-aspnet-aks/assessment-readiness-list.png" alt-text="Screenshot of the readiness tab in the assessment details page.":::

Select the readiness condition of an app to see the migration warnings or issues. For apps that are *Ready with conditions*, you'll only see warnings. For apps that are *Not ready*, you'll see errors and potentially warnings.

For each issue or warning, you're provided the description, cause and mitigation steps along with useful documentation/blogs for reference.

:::image type="content" source="./media/tutorial-assess-aspnet-aks/assessment-readiness-errors.png" alt-text="Screenshot of the readiness errors and warnings for a web app.":::

Selecting the recommended cluster for the app opens the **Cluster details** page. This page surfaces details such as the number of system and user node pools, the SKU for each node pool and the web apps recommended for this cluster. Typically, an assessment will only generate a single cluster. The number of clusters increases when the web apps in the assessment start hitting AKS cluster limits.

:::image type="content" source="./media/tutorial-assess-aspnet-aks/assessment-cluster.png" alt-text="Screenshot of the recommended cluster page.":::

#### Cost details

On the **Cost details** tab, you see the breakdown of the monthly cost estimate distributed across AKS node pools. AKS pricing is intrinsically dependent on the node pool costs.

For each node pool, you see the associated node SKU, node count and the number of web apps recommended to be scheduled, along with the cost. By default, there will be at least 2 node pools:

1. *System*: Used to host critical system pods such as `CoreDNS`.
2. *User*: As ASP.NET framework apps need a Windows node to run, the assessment recommends at least one additional Windows-based node pool.

:::image type="content" source="./media/tutorial-assess-aspnet-aks/assessment-cost-details.png" alt-text="Screenshot of the cost breakup of the assessment.":::

## Next steps

- [Modernize](./tutorial-modernize-asp-net-aks.md) your ASP.NET web apps at-scale to Azure Kubernetes Service.
- Optimize [Windows Dockerfiles](/virtualization/windowscontainers/manage-docker/optimize-windows-dockerfile?context=/azure/aks/context/aks-context).
- [Review and implement best practices](/azure/aks/best-practices) to build and manage apps on AKS.
