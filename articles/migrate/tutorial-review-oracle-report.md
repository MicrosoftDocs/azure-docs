---
title: Review an Oracle assessment in Azure Migrate (preview)
description: Learn how to review an Oracle assessment in Azure Migrate, including readiness, recommended targets, sizing, migration issues, and monthly cost.
author: jyothisuri
ms.author: ajaypar
ms.service: azure-migrate
ms.topic: tutorial
ms.date: 10/30/2026
ms.custom: engagement-fy27
# Customer intent: As a migration planner, I want to review my Oracle assessment results, so that I can decide which Azure target to migrate each Oracle database to and what to fix first.
---

# Tutorial: Review an Oracle assessment (preview)

This tutorial shows you how to review an Oracle assessment in Azure Migrate: readiness for each Azure target, the recommended target and size, migration issues and warnings, and monthly cost.

> [!IMPORTANT]
> Oracle support in Azure Migrate is currently in preview. For legal terms that apply to Azure features that are in beta, in preview, or otherwise not yet released into general availability, see the [Supplemental Terms of Use for Microsoft Azure Previews](https://azure.microsoft.com/support/legal/preview-supplemental-terms/).

## Prerequisites

- [Create an Oracle assessment](tutorial-assess-oracle.md).

## View an assessment

1. In your Azure Migrate project, on the **Overview** page, select **View all** on the **Assessments** card, or under **Decide**, select **Assessments**.
1. Select the Oracle assessment you want to view.
1. Review the summary. Use **Settings** to change the assessment settings, or **Recalculate** to recalculate the assessment.

The report has four tabs: **Overview**, **Recommended strategy**, **Instances to Azure Database for PostgreSQL**, and **Servers to Oracle Database on Azure VM**.

:::image type="content" source="media/tutorial-review-oracle-report/assessment-overview.png" alt-text="Screenshot of the Overview tab of an Oracle assessment, showing assessed workloads, readiness, and estimated monthly cost for the recommended scenario." lightbox="media/tutorial-review-oracle-report/assessment-overview.png":::

## Assessed workloads

This section summarizes the scope of the assessment:

- **Servers**: The number of servers that host the assessed Oracle instances.
- **Oracle instances** and **Databases**: The number of Oracle instances and databases assessed.
- **Out of support**: The number of instances that run an Oracle version that's out of support.
- **Discovery success**: The percentage of instances for which database-level discovery succeeded. Select **View issues** to see the discovery errors. Instances without database-level data are sized from their host server and have incomplete readiness.

## Migration scenarios

The **Overview** tab shows readiness and cost for each migration scenario:

- **Recommended**: For each Oracle instance, the target that best matches the **Migration preference** (**Modernize** or **Migrate**) and the instance's readiness. See [How the recommended target is chosen](tutorial-assess-oracle.md#how-the-recommended-target-is-chosen). You can change the migration preference on this tab.
- **All instances to Azure Database for PostgreSQL**: Readiness and cost if every instance moves to Azure Database for PostgreSQL - Flexible Server.
- **All servers to Oracle Database on Azure VM**: Readiness and cost if every server that hosts Oracle is rehosted to an Azure VM. This scenario gives right-sized recommendations even when Oracle credentials weren't provided.

Each scenario shows a **Readiness** chart, **Sources ready to migrate**, and the **Estimated monthly cost**, split into compute, security, storage, and network. Select **Generate wave plan** to plan migration waves for the instances in the scenario.

## Review readiness

1. Select the tab for a scenario, such as **Instances to Azure Database for PostgreSQL**, and then select the row in the workload mapping table to open the readiness report.
1. Review the summary cards: the number of instances ready for the target, **Discovery success**, **Out of support instances**, **Readiness**, **Estimated monthly cost**, and the top recommended configurations.
1. Review the readiness status of each Oracle instance:

    | Status | Meaning |
    | --- | --- |
    | **Ready** | The instance can move to the target without migration issues. |
    | **Ready with conditions** | The instance has migration issues or warnings to resolve, convert, or test before migration. Select the status to view them and the recommended actions. |
    | **Not ready** | No target configuration meets the instance's requirements, or the instance has a blocking issue. Select the status to view the issues and recommended actions. |
    | **Unknown** | Azure Migrate couldn't evaluate readiness, usually because database-level discovery didn't complete. Fix the discovery errors, wait for discovery to refresh, and recalculate the assessment. |

    :::image type="content" source="media/tutorial-review-oracle-report/readiness-postgresql.png" alt-text="Screenshot of the Oracle Instances to Azure Database for PostgreSQL readiness report, with readiness, monthly cost, and per-instance details." lightbox="media/tutorial-review-oracle-report/readiness-postgresql.png":::

1. To review the findings for an instance, select its readiness status. The **Migration issues/warnings** pane has two tabs:
    - **Migration issues**: Critical changes that you need to make to unblock the migration.
    - **Migration warnings**: Non-critical changes that might be needed to run the applications that depend on the instance.

    Each finding shows its impact, the affected instance or database, recommendations, and links to more information. Findings are shown at the instance level and the user database level. After you resolve issues and warnings, recalculate the assessment to review the impact. For the full list of findings, see [Oracle assessment rules](assessment-rules-for-oracle.md).

    :::image type="content" source="media/tutorial-review-oracle-report/migration-issues.png" alt-text="Screenshot of the Migration issues/warnings pane for an Oracle instance, showing an issue with its impact and recommendations." lightbox="media/tutorial-review-oracle-report/migration-issues.png":::

> [!IMPORTANT]
> If Oracle credentials weren't provided, or the appliance couldn't connect to the database, Azure Migrate can't check database-level rules such as stored code, character set, collation, authentication, TLS, tablespaces, or Oracle-specific features. The size is based on the host server's configuration. Don't treat these databases as ready to migrate until database-level discovery succeeds and you recalculate the assessment.

## Review schema complexity

For databases with database-level data, the assessment classifies schema complexity based on the number and type of schema objects. Larger and more complex schemas need more conversion effort for Azure Database for PostgreSQL.

Use the classification to plan conversion effort and migration waves. To estimate the effort accurately, run a trial schema conversion. For more information, see [Oracle to Azure Database for PostgreSQL migration](/azure/postgresql/migrate/concepts-oracle-migration).

## Review sizing and cost

1. Select a database to view its details:
    - The recommended target configuration: the service tier and compute size for Azure Database for PostgreSQL, or the VM size and managed disks for Azure Virtual Machines.
    - Whether the recommendation is based on database-level or server-level data.
    - **Total monthly cost**, split into **compute** and **storage** cost.
1. Review the cost distribution across recommended configurations.

Cost is calculated by using the target region, offer, savings options, and discount in the assessment settings. For Oracle on Azure Virtual Machines, the monthly cost includes Azure compute and storage and the Oracle Database license cost for the recommended VM size.

## Use the assessment in a business case and migration planning

- **Business case**: When you build a business case that includes Oracle databases, Azure costs come from the Oracle assessment, and the on-premises cost includes Oracle Database license and support. See [Build a business case](how-to-build-a-business-case.md).
- **Wave planning**: Add Oracle databases, and the applications that depend on them, to migration waves. Keep databases connected by database links in the same wave.
- **Export**: Export the assessment to an .xlsx file to share it or analyze it offline.

## Related content

- [Oracle assessment rules](assessment-rules-for-oracle.md)
- [Discover Oracle databases](how-to-discover-oracle.md)
- [Common questions about Oracle in Azure Migrate](common-questions-oracle.md)
