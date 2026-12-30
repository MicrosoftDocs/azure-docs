---
title: Create a container assessment - Azure Catalyst
description: Assess container clusters and standalone containers with Azure Catalyst to evaluate migration readiness and right-sized targets on AKS and Azure Red Hat OpenShift.
author: Swatidevgan
ms.author: swatidevgan
ms.service: azure-migrate
ms.topic: concept-article
ms.reviewer: ankitsurkar
ms.date: 12/28/2026
ai-usage: ai-assisted
ms.update-cycle: 365-days
# Customer intent: As a cloud architect, I want to create a container assessment so that I can evaluate migration readiness, target configurations, and costs for my container workloads.
---

# Create a container assessment

A container assessment in Azure Catalyst helps you evaluate migration readiness, right-sized target configurations, and estimated costs for your container environment. Azure Catalyst discovers container clusters and the container workloads that make up those clusters. It also discovers standalone container instances that aren't managed by a container cluster orchestration layer.

The assessment recommends [Azure Kubernetes Service (AKS)](/azure/aks/intro-kubernetes) and [Azure Red Hat OpenShift](/azure/openshift/intro-openshift), with right-sizing logic built into the recommendations.

This article explains how to create an assessment for the following discovered environments:

Source environment | Assessment scope
--- | ---
**Vanilla Kubernetes** | Container clusters and the container workloads that make up each cluster.
**Docker Swarm** | Container clusters and the container workloads that make up each cluster.
**Tanzu Kubernetes** | Container clusters and the container workloads that make up each cluster.
**OpenShift** | Container clusters and the container workloads that make up each cluster.
**Standalone container instances** | Containers that run without an attached container cluster orchestration layer.

> [!NOTE]
> Assessments are point-in-time snapshots. Recalculate an assessment after discovery data or the source environment changes.

For general assessment concepts, see [Assessment overview](concepts-assessment-overview.md).

## Prerequisites

Before you create a container assessment, ensure that:

- Your Azure Catalyst project contains the discovered container clusters or standalone container instances that you want to assess.
- For cluster-based workloads, discovery provides visibility into the container workloads that make up the clusters.
- You can identify the clusters, their container workloads, and any standalone container instances in your project's inventory across the **All Inventory** and **Infrastructure** blades.
- Discovery has populated the workload data needed for the assessment.

For more information about prerequisites, see [Prerequisites for assessments](assessment-prerequisites.md).

Right-sizing is part of the assessment, rather than a separate step. Review the discovered workload data and the sizing options available for the selected workloads before creating the assessment. The recommendations help you plan target configurations instead of assuming that the source cluster configuration must be reproduced unchanged in Azure.

For general sizing concepts, see [Target right-sizing](target-right-sizing.md).

## Create an assessment

The following sections explain how to select workloads, configure assessment settings, create the assessment, and view the results.

### Select the container workloads to assess

1. In your **Azure Catalyst** project, select **Explore Inventory** > **All Inventory**. Alternatively, select **Explore Inventory** > **Infrastructure** > **Containers** to access the container inventory.
1. In **All Inventory**, apply the **Category** filter and set it to **Container** to locate the container clusters and standalone container instances you want to assess.
1. (Optional) Add and filter optional columns such as **Container Clusters** and **Container Namespace** to narrow the scope.
1. Select the container workloads you want to assess. For cluster-based environments, review the cluster and its constituent workloads when defining the scope. Include standalone container instances as needed.
1. Select **Create assessment**.
1. On the **Basics** tab, enter a friendly name for the assessment.
1. Review the workloads in scope. Confirm that the intended cluster-based workloads and standalone container instances are included. To add more, select **Add workloads**.
1. Select **Next**.

> [!NOTE]
> Standalone container instances don't require an orchestration layer to be included in discovery and assessment. Keep the distinction between cluster-based workloads and standalone instances clear when reviewing the assessment scope.

### Set target, pricing, and sizing options

The **General** tab controls where the workloads land, how they're priced, and how they're sized.

#### Target and pricing

Setting | Description
--- | ---
**Default target location** | The Azure region used for target recommendations and cost estimates. Review the availability of the recommended container service in this region.
**Default environment** | The environment the workloads represent, for example Production.
**Currency** | The currency used for all cost estimates.
**Program/offer** | The pricing program applied, for example Pay-As-You-Go.
**Default savings option** | The available commitment-based savings assumption to apply to the estimate, where applicable to the recommended target.
**Discount (%)** | Any organization-specific discount to apply on top of the retail price.
**Subscription** | The subscription whose pricing is applied, where applicable.
**Uptime** | The expected days per month and hours per day that the workloads run.

#### Assessment criteria

Setting | Description
--- | ---
**Sizing criteria** | Review the sizing basis offered for the selected container workloads. Azure Catalyst applies right-sizing logic to recommend target configurations.
**Performance history** | Where available, the period of discovered performance data used for sizing.
**Percentile utilization** | Where available, the percentile of the performance data used for sizing.
**Comfort factor** | Where available, the headroom applied to the sizing basis to account for workload growth or variation.

> [!NOTE]
> Use the sizing controls available for your selected container workloads. Review the underlying discovery data and sizing assumptions before relying on a recommendation.

Select **Next** to continue to the **Advanced** tab.

### Choose target services and container settings

On the **Advanced** tab, review the target options and assessment settings available for your container workloads.

#### Target services

Azure Catalyst recommends the following Azure container services, with right-sized target configurations:

Target service | Notes
--- | ---
**Azure Kubernetes Service (AKS)** | Azure's managed Kubernetes service. Review the recommended configuration and sizing for the assessed workloads.
**Azure Red Hat OpenShift** | A managed OpenShift service on Azure. Review the recommended configuration and sizing for the assessed workloads.

#### Workload scope

Check the source context before you finalize the target settings:

Workload type | What to review
--- | ---
**Cluster-based workloads** | The source platform, cluster, and container workloads that make up the cluster.
**Standalone container instances** | The discovered containers that aren't associated with a container cluster orchestration layer.

#### Target configuration and right-sizing

Review area | What to check
--- | ---
**Target service** | The AKS or Azure Red Hat OpenShift recommendation for the assessed workloads.
**Target region** | The location selected for deployment planning and cost estimation.
**Right-sized configuration** | The target configuration recommended by the assessment's sizing logic.
**Assessment assumptions** | The workload scope, sizing basis, and pricing assumptions used to produce the recommendation.

Save any changes to the available target settings, and then select **Next**.

### Review and create

1. On the **Review + create assessment** tab, confirm the assessment name, workload scope, target location, pricing assumptions, and available sizing settings.
1. Review the container target services and confirm that the intended cluster-based workloads and standalone container instances are included.
1. Select **Create assessment** to run the assessment.

After the assessment finishes, review its readiness results, right-sized target recommendations, and estimated costs.

## View the assessment

1. In the project, select **Decide and plan** > **Assessments** > **Workloads**.
1. Use the workload filter to find the assessment, and then select it.
1. Review the recommended AKS and Azure Red Hat OpenShift target configurations, readiness findings, and estimated costs for the workloads in scope.

For guidance on interpreting the report, see [Review a container assessment](review-container-assessment.md).

## Things to know

- Assessments are point-in-time. Rerun or recalculate an assessment after a new discovery cycle to pick up changes in the source environment.
- Discovery covers vanilla Kubernetes, Docker Swarm, Tanzu Kubernetes, and OpenShift clusters, including visibility into the container workloads that make up those clusters.
- Discovery and assessment also cover standalone container instances without a container cluster orchestration layer.
- Azure Catalyst recommends AKS and Azure Red Hat OpenShift with built-in right-sizing logic. Review readiness and the recommended configuration rather than assuming a like-for-like copy of the source environment.
- An assessment supports migration planning. Creating an assessment doesn't deploy an Azure cluster or migrate container workloads.
- Recalculate after changing assessment settings so that the results reflect the updated assumptions.

## Next steps

- [Review a container assessment](review-container-assessment.md).
- [Learn more](concepts-assessment-calculation.md) about how assessments are calculated.
