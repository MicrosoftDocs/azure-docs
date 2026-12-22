---
title: Tutorial to assess SQL instances in VMware VMs for migration to SQL Server on Azure VM, Azure SQL Managed Instance and Azure SQL Database
description: Learn how to create assessment for Azure SQL in VMware VMs in Azure Catalyst
ms.topic: tutorial
ms.service: azure-migrate
ms.reviewer: v-gajeronika
ms.date: 12/22/2026
ai-usage: ai-assisted
ms.custom: engagement-fy24
# Customer intent: "As an IT administrator managing SQL Server instances in VMware VMs, I want to assess their readiness for migration to Azure SQL solutions, so that I can identify risks, estimate costs, and ensure a smooth transition to the cloud."
---


# Assess SQL instances in VMware VMs for migration to Azure SQL

As part of your migration journey to Azure, you assess your on-premises workloads to measure cloud readiness, identify risks, and estimate costs and complexity.
This article shows you how to assess discovered SQL Server instances and databases in preparation for migration to Azure SQL, using the Azure Catalyst: Discovery and assessment tool.



In this tutorial, you learn how to:

> [!div class="checklist"]
> * Run an assessment based on configuration and performance data.
> * Review an Azure SQL assessment.

> [!NOTE]
> Tutorials show the quickest path for trying out a scenario, and use default options where possible. 

## Prerequisites

- If you don't have an Azure subscription, create a [free account](https://azure.microsoft.com/pricing/free-trial/) before you begin.
- Before you follow this tutorial to assess your SQL Server instances for migration to Azure SQL, make sure you've discovered the SQL instances you want to assess using the Azure Catalyst appliance, [follow this tutorial](tutorial-discover-vmware.md).
- If you want to try out this feature in an existing project, ensure that you have completed the [prerequisites](how-to-discover-sql-existing-project.md) in this article.

## Decide which sizing criteria to use

Review [SQL assessment sizing criteria](concepts-azure-sql-assessment-calculation.md#sizing-criteria) to choose between as-on-premises and performance-based sizing. For performance-based sizing, follow the [SQL performance data collection guidance](concepts-azure-sql-assessment-calculation.md#how-does-the-appliance-calculate-performance-data-for-sql-instances-and-databases) before creating the assessment.

## Run an assessment

Run an assessment as follows:

VMware is a discovery source, not a separate SQL assessment workflow. You can also follow the shared [SQL assessment tutorial](tutorial-assess-sql.md).

1. In your Azure Catalyst project, select **Databases** under **Explore inventory**.
1. Select the discovered SQL Server instances to assess, and select **Create assessment**.
1. Enter an assessment name. To add more SQL instances to the assessment scope, select **Add workloads**.
1. Review the workload scope, and select **Next**.
1. On the **General** tab, configure the target, pricing, and sizing defaults. See [General assessment properties](assessment-properties.md).
1. On the **Advanced** tab, select **Edit defaults** for SQL to review target-specific settings. See [Azure SQL assessment settings](concepts-azure-sql-assessment-calculation.md#what-properties-are-used-to-create-and-customize-an-azure-sql-assessment).

1. Select **Save** if you made changes.

1. Continue to **Review + create assessment**, review the scope and settings, and select **Create assessment**.
1. Open **Plan** > **Assessments** > **Workloads**, and select the assessment.

You can't change an existing assessment's scope. To assess a different set of workloads, create a new assessment.

> [!NOTE]
> For performance-based sizing, allow discovery to collect data for the performance history you selected before creating or recalculating the assessment. Incomplete discovery can leave SQL instance readiness marked as **Unknown**.

## Review an assessment

Follow [Review a SQL assessment](review-sql-assessment.md) to review migration scenarios, support status, readiness, cost estimates, and performance coverage.


## Next steps

- [Learn more](concepts-azure-sql-assessment-calculation.md) about how Azure SQL assessments are calculated.
- Start migrating SQL instances and databases using [Azure Database Migration Service](/azure/dms/dms-overview).
