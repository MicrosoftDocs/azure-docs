---
title: Create an Azure VM assessment with Azure Catalyst | Microsoft Docs
description: Learn how to assess discovered servers for migration to Azure VMs using the same workload-based workflow across VMware, Hyper-V, physical, AWS, and GCP sources.
author: rashi-ms
ms.author: v-gajeronika
ms.manager: abhemraj
ms.service: azure-migrate
ms.topic: how-to
ms.date: 12/22/2026
ai-usage: ai-assisted
ms.update-cycle: 1095-days
ms.custom:
  - engagement-fy23
  - sfi-image-nochange
# Customer intent: As an IT administrator, I want to create an Azure VM assessment using the Azure Catalyst tool, so that I can evaluate the readiness, cost, and migration strategies for my on-premises servers to ensure a smooth transition to the cloud.
---

# Create an Azure VM assessment

> [!NOTE]
> We recommend [creating an application assessment](create-application-assessment.md) rather than a VM-only assessment. An application assessment evaluates related workloads together and provides migration and modernization recommendations.
>
> As a best practice, [define your applications](define-manage-applications.md#add-applications) before creating assessments, so you can assess the servers, databases, and web apps that make up each application together.

This article explains how to create an Azure VM assessment in Azure Catalyst. The assessment workflow is the same for discovered servers from VMware, Hyper-V, physical environments, Amazon Web Services (AWS), and Google Cloud Platform (GCP). The source environment determines how you discover servers, not a separate assessment type.

Create an Azure VM assessment to check readiness, recommend target sizes, and estimate the cost of migrating servers to Azure VMs. Select workloads directly from inventory. For general concepts, see [Assessment overview](concepts-assessment-overview.md).

> [!Note]
> All assessments you create with Azure Catalyst are a point-in-time snapshot of data. The assessment results are subject to change based on aggregated server performance data collected or change in the source configuration.  

## Prerequisites 

Before you create an assessment, discover the servers you want to assess and verify that they appear in **Explore inventory** > **All inventory** or **Infrastructure**. For more information, see [Prerequisites for assessments](assessment-prerequisites.md).

Use the discovery method appropriate for your source:

- Appliance discovery for [VMware](tutorial-discover-vmware.md), [Hyper-V](tutorial-discover-hyper-v.md), or [physical servers and other clouds](tutorial-discover-physical.md).
- [Import server inventory](tutorial-discover-import.md).

After you discover your servers, identify if you want to create an As-is on-premises assessment or Performance-based assessment. Check [Performance vs. As-is on-premises assessments](target-right-sizing.md) for more details.  

For performance-based sizing, collect performance data for the history period you intend to use. Check performance coverage before relying on the recommendations.

## Create an assessment 

To create an assessment, follow these steps:

1. In your Azure Catalyst project, open **Infrastructure** or **Explore inventory** > **All inventory**.
1. Use column or tag filters to find the servers you want to assess. Select the servers, and then select **Create assessment**.
1. Enter a name for the assessment. Review the selected workloads and their count. To include more servers before creating the assessment, select **Add workloads** and add them from inventory.
1. After reviewing the scope, select **Next**.
1. On the **General** tab, configure the target region, environment, pricing, savings, and sizing settings. For their effects and supported workload overrides, see [General assessment properties](assessment-properties.md).
1. Select **Next** to open the **Advanced** tab, and select **Edit defaults** for the server workload.
1. Review the Azure VM settings, including target VM series, target storage disks, and VM security options. Select the disk types to consider. Performance-based sizing uses disk IOPS and throughput to select a suitable disk from the allowed types. See [VM assessment properties](vm-assessment-properties.md).
1. Select **Save** if you changed the workload-specific defaults, and then continue to **Review + create assessment**.
1. Review the settings and workload scope, and select **Create assessment**.
1. Open **Plan** > **Assessments** > **Workloads** to find the assessment.

> [!NOTE]
> You can't change an existing assessment's scope. To assess a different set of workloads, create a new assessment. Changing settings or recalculating an assessment doesn't add workloads to its scope.

## Next steps

- [Review an Azure VM assessment](review-assessment.md).
- [Learn more](concepts-assessment-calculation.md) about how assessments are calculated.
