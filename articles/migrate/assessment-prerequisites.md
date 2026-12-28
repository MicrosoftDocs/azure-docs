---
title: Assessment Prerequisites
description: This article lists the prerequisites to perform assessments in Azure Catalyst.
author: ankitsurkar06
ms.author: ankitsurkar
ms.service: azure-migrate
ms.topic: concept-article
ms.date: 12/24/2026
ai-usage: ai-assisted
ms.reviewer: v-gajeronika
ms.update-cycle: 1825-days
# Customer intent: As a cloud administrator, I want to ensure that all prerequisites for Azure Catalyst assessments are met so that I can obtain accurate readiness and sizing evaluations for our workloads before migration.
---

# Prerequisites for assessments

Azure Catalyst assessments identify the readiness and rightsized Azure targets by using the configuration and performance data collected from the source workloads. The quality of assessments depends on the quality of the data available for assessments. To get high-quality assessments, make sure that you meet all the prerequisites. Before you create the assessments, ensure that you:

- Discovered the inventory of all the workloads and applications that you intend to assess.
- Resolved any data collection issues for which your workloads were flagged.
- Have enough performance data collected before you create the assessment. You can create assessments anytime, but we recommend that you let the appliance collect the performance data for at least 24 hours.
- Confirmed that the appliances are in a connected state and performance data is flowing for better results for appliance-based discovery.
- Have access to the required subscriptions if you have an Enterprise Agreement with Microsoft and want to use the negotiated prices to identify the resource cost.

## Discovery sources

The discovery source might vary for different workloads depending on the data that's required to create the assessments. You can discover your on-premises servers by using one of the following methods:

   - [Deploy](tutorial-discover-vmware.md) a lightweight Azure Catalyst appliance to perform agentless discovery.
   - [Import](tutorial-import-vmware-using-rvtools-xlsx.md) the workload information by using predefined templates.

We recommend the Azure Catalyst appliance as the discovery source. It provides an in-depth view of your machines and ensures regular flow of configuration and performance data. It also accounts for changes in the source environment.

## What data does the appliance collect?

If you use the Azure Catalyst appliance for assessment, see the [metadata and performance data](discovered-metadata.md) that's collected as an input for the assessment.

## Tag workloads correctly

Make sure that you tag all the servers and workloads correctly for the appropriate target recommendations. Assessment uses special tags to identify the machines and workloads that operate in the dev/test environment and mark the workloads and servers for retention or retirement.

Use the reserved tag keys `AzM_Environment` and `AzM_MigrationIntent`. Assessments read these keys case-insensitively. The portal tag editor and CSV import reject other tag names that start with `azm`. Dot-form names aren't converted to underscore-form names and, if added through another method, are ignored by assessments.

For servers and workloads in a dev/test environment, set `AzM_Environment` to `Dev`. When this tag is present, values of `prod` or `production` mean Production; any other value means Dev/Test. Environment values are case-insensitive. If the tag is absent, servers and workloads are considered production workloads by default.

To retain or retire workloads and servers, set `AzM_MigrationIntent` to `Retain` or `Retire`, respectively. If the tag isn't applied, Azure Catalyst treats the server or workload as a candidate for migration or modernization. Apply the same tag consistently to servers and all associated workloads to ensure accurate recommendations. For example, if Server 1 must be retained, set `AzM_MigrationIntent` to `Retain` on the server and all hosted databases.

For portal and CSV instructions, see [Add tags to workloads](how-to-create-manage-tags.md#add-tags-to-workloads).

## Related content

- Migrate [VMware VMs](tutorial-migrate-vmware.md), [Hyper-V VMs](tutorial-migrate-hyper-v.md), and [physical servers](tutorial-migrate-physical-virtual-machines.md).
