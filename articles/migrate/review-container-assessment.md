---
title: Review a container assessment - Azure Catalyst
description: Review container assessments in Azure Catalyst to compare readiness, right-sized AKS and Azure Red Hat OpenShift recommendations, and estimated migration costs.
author: Swatidevgan
ms.author: swatidevgan
ms.service: azure-migrate
ms.topic: concept-article
ms.reviewer: ankitsurkar
ms.date: 12/28/2026
ai-usage: ai-assisted
ms.custom: subject-cost-optimization
ms.update-cycle: 1825-days
# Customer intent: As a migration planner, I want to review a container assessment so that I can compare migration paths, resolve readiness issues, and plan costs for my container workloads.
---

# Review a container assessment

This article explains how to review a container assessment in Azure Catalyst, from the assessment summary to the recommendations for the workloads in scope. Use the report to review migration readiness, right-sized target configurations, and estimated costs for [Azure Kubernetes Service (AKS)](/azure/aks/what-is-aks) and [Azure Red Hat OpenShift](/azure/openshift/intro-openshift).

## Overview

Azure Catalyst discovers container clusters and provides visibility into the container workloads that make up those clusters. Discovery also includes standalone container instances that aren't managed by a container cluster orchestration layer.

Source environment | What to review
--- | ---
**Vanilla Kubernetes** | The discovered clusters and their constituent container workloads.
**Docker Swarm** | The discovered clusters and their constituent container workloads.
**Tanzu Kubernetes** | The discovered clusters and their constituent container workloads.
**OpenShift** | The discovered clusters and their constituent container workloads.
**Standalone container instances** | The discovered containers that run without an attached container cluster orchestration layer.

The assessment recommends AKS and Azure Red Hat OpenShift, with right-sizing logic built into the recommendations. Review the recommended configuration rather than assuming that the source cluster configuration is reproduced unchanged in Azure.

> [!NOTE]
> Assessments are point-in-time snapshots. Recalculate after discovery data, assessment settings, or the source environment changes.

## Review an assessment

To review a container assessment, follow these steps:

1. On the Azure Catalyst project **Overview** page, under **Decide and Plan**, select **Assessments**.
1. Use the **Workloads** filter to search for the assessment, and then select it.
1. Review the **Overview** page for the assessment scope, readiness summary, target recommendations, and estimated costs.
1. Confirm that the intended clusters, their container workloads, and any standalone container instances are included.

For guidance on defining the scope, see [Create a container assessment](create-container-assessment.md).

### Toolbar actions

Use the available toolbar actions to review and maintain the assessment:

Action | Description
--- | ---
**View settings** | Review the workload scope, target location, sizing settings, and pricing assumptions used for the assessment.
**Recalculate** | Rerun the assessment against the latest discovery data, or after you change the settings.
**Download** | Download the assessment report for offline review and stakeholder sharing.
**Columns** | Add or remove columns from the list views.
**Refresh** | Reload the current view.

### Assessment summary

Use the **Overview** page to understand what was assessed and when the results were calculated.

Element | Description
--- | ---
**Assessed workloads** | Review the container clusters, constituent workloads, and standalone container instances included in the assessment.
**Last calculated on** | The date and time the results were produced. Recalculate the assessment if the source environment has changed since then.
**Target recommendations** | The AKS and Azure Red Hat OpenShift recommendations returned for the assessed workloads.
**Assessment settings** | The target region, pricing assumptions, and available sizing settings used to produce the results.

> [!NOTE]
> A cluster and its constituent workloads represent different levels of the source environment. Check the scope behind each count or recommendation rather than treating cluster counts and container counts as interchangeable.

## Migration scenarios

Review the target recommendations returned for the workloads in scope. The container assessment recommends the following Azure services:

Path | What it represents
--- | ---
**Azure Kubernetes Service (AKS)** | A managed Kubernetes target, with readiness findings, right-sized configuration recommendations, and estimated costs.
**Azure Red Hat OpenShift** | A managed OpenShift target on Azure, with readiness findings, right-sized configuration recommendations, and estimated costs.

Compare the available recommendations using the same workload scope and assessment assumptions.

Measure | Description
--- | ---
**Workload scope** | The clusters, constituent workloads, or standalone instances covered by the recommendation.
**Azure readiness** | The readiness findings and issues that affect migration to the target.
**Right-sized target configuration** | The target configuration recommended by the assessment's sizing logic.
**Estimated monthly cost** | The estimate in the assessment's selected currency, based on the recommended configuration and pricing assumptions.
**Sizing basis** | The discovery data and available sizing settings behind the recommendation.

> [!NOTE]
> A lower estimate isn't automatically the better migration option. Compare workload coverage, readiness findings, target configuration, and pricing assumptions before comparing costs.

### Recommended path

Use the recommended target as a starting point for migration planning. Review the readiness findings, right-sized configuration, and estimated costs, and then compare them with your operational requirements.

You can use this path to:

- Understand which assessed workloads the recommendation covers.
- Review the recommended AKS or Azure Red Hat OpenShift configuration.
- Identify readiness issues and warnings to address before migration.
- Review the sizing basis and pricing assumptions behind the estimate.

> [!NOTE]
> Review the recommendations returned for your assessment. Don't assume that every source workload receives both target recommendations, or that a source platform name alone determines the target.

### Review the AKS recommendation

For an AKS recommendation, review the source workloads, readiness findings, recommended target configuration, and estimated monthly cost.

Check that the recommendation covers the intended cluster-based workloads or standalone container instances. Review the right-sized configuration rather than treating the source cluster size or number of standalone instances as the required Azure configuration.

### Review the Azure Red Hat OpenShift recommendation

For an Azure Red Hat OpenShift recommendation, review the source workloads, readiness findings, recommended target configuration, and estimated monthly cost.

Check the source context and any reported compatibility or configuration issues. Review the recommendation's sizing and scope before comparing it with an AKS recommendation.

### Review cluster-based workloads

For vanilla Kubernetes, Docker Swarm, Tanzu Kubernetes, and OpenShift environments, review the discovered cluster and the container workloads that make up that cluster. Confirm that the results represent the workloads you intended to assess.

### Review standalone container instances

Review standalone container instances separately from cluster-based workloads. These instances don't have an attached container cluster orchestration layer in the source environment, but they are included in container discovery and assessment.

### Migration issues

Review the issues and warnings returned for each target recommendation:

- Confirm that discovery data is current and that the intended workloads are in scope.
- Investigate reported readiness or compatibility findings before planning the move.
- Review any missing information that prevents a complete recommendation.
- Recalculate after resolving issues or updating discovery data.

## Review path details

Open the available path details to review the source-to-target mappings behind a recommendation.

Review area | What to check
--- | ---
**Source environment** | The source container platform, cluster context, or standalone instance.
**Workloads in scope** | The container workloads represented by the mapping.
**Target service** | AKS or Azure Red Hat OpenShift, as recommended by the assessment.
**Readiness** | The findings and warnings for the mapped workloads.
**Recommended configuration** | The right-sized target configuration.
**Estimated cost** | The estimate for the mapped workloads under the selected assessment settings.

## Review a target service in detail

Open a target recommendation to review the assessed workloads, readiness findings, recommended configuration, and estimated costs.

### Readiness

Review the readiness states shown in the report. Use the findings for each target to distinguish workloads that are ready from those that require further investigation.

State | Meaning
--- | ---
**Ready** | The assessed workload meets the target's evaluated readiness requirements.
**Ready with conditions** | Review and address the reported conditions before migration.
**Not ready** | Review the reported issues that prevent readiness for this target.
**Unknown** | Readiness couldn't be determined from the available assessment data.

> [!NOTE]
> Confirm the exact readiness labels and checks available for container workloads in the current report. A readiness result isn't a guarantee that an application will run unchanged after migration.

### Cost and capacity

- Review the estimated monthly cost in the assessment's selected currency.
- Compare the right-sized AKS or Azure Red Hat OpenShift configuration with the discovered workload requirements.
- Check the target region, pricing assumptions, and available sizing settings.
- Review the readiness issues and warnings associated with the recommendation.

> [!NOTE]
> Cost estimates support planning and depend on the assessment's scope and assumptions. Compare recommendations on an equivalent basis; the estimate isn't an Azure bill.

### Workload list

Review area | What to check
--- | ---
**Workload identity** | The discovered container workload or standalone instance.
**Cluster context** | The source cluster and platform for cluster-based workloads; distinguish these from standalone instances.
**Container namespace** | The discovered namespace, where applicable to the source platform.
**Readiness** | The findings for the workload against the recommended target.
**Target configuration** | The recommended AKS or Azure Red Hat OpenShift configuration and sizing.
**Estimated cost** | The cost associated with the recommendation, where shown.
**Issues and tags** | The reported issues, warnings, and inventory tags available for the workload.

## Review an individual container

Open an assessed container workload or standalone instance to review the available details.

Review area | What to check
--- | ---
**Summary** | The source workload, readiness findings, recommended target, and available tags.
**Readiness** | The issues or conditions to address for the target recommendation.
**Source properties** | The discovered source platform, cluster association, and namespace, where applicable.
**Target recommendations** | The recommended Azure service, right-sized configuration, and estimated cost.

### Target recommendations

Use the target recommendation to review the configuration proposed by the assessment's right-sizing logic.

Field | Description
--- | ---
**Target service** | AKS or Azure Red Hat OpenShift, as recommended.
**Target region** | The Azure location used for the recommendation.
**Right-sized configuration** | The recommended target configuration for the assessed workloads.
**Sizing basis** | The discovered workload data and sizing assumptions used by the assessment.
**Pricing assumptions** | The offer, currency, and applicable savings assumptions used for the estimate.
**Estimated monthly cost** | The estimate for the recommended configuration.

> [!NOTE]
> Right-sizing is built into the assessment. Don't assume a fixed one-to-one mapping between source clusters, standalone container instances, and target resources. Review the configuration returned for the workloads in scope.

## Act on the results

- Resolve the reported readiness issues and confirm that discovery data is current.
- Compare the available AKS and Azure Red Hat OpenShift recommendations against your operational requirements.
- Review deployment and migration requirements for the recommended target before planning the move.
- Use the assessment results to inform migration sequencing and business planning.
- **Download the report** to review the results offline and share them with stakeholders.
- **Recalculate** after a new discovery cycle or after changing assessment settings, so the results reflect the current environment.

## Things to know

- Discovery covers vanilla Kubernetes, Docker Swarm, Tanzu Kubernetes, and OpenShift clusters, including visibility into the container workloads that make up the clusters.
- Discovery includes standalone container instances even when no container cluster orchestration layer is attached.
- AKS and Azure Red Hat OpenShift recommendations include built-in right-sizing logic.
- Readiness findings and target recommendations apply to the assessment's workload scope and the discovery data used when it was calculated.
- Recalculate after updating discovery data or assessment settings.
- Creating or reviewing an assessment doesn't deploy Azure clusters or migrate container workloads.
