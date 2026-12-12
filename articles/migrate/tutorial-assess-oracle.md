---
title: Assess Oracle databases for migration to Azure (preview)
description: Learn how to assess discovered Oracle databases with Azure Migrate for migration to Azure Database for PostgreSQL - Flexible Server or Oracle on Azure Virtual Machines.
author: jyothisuri
ms.author: ajaypar
ms.service: azure-migrate
ms.topic: tutorial
ms.date: 10/30/2026
ms.custom: engagement-fy27
# Customer intent: As a migration planner, I want to assess my on-premises Oracle databases with Azure Migrate, so that I can understand their readiness, recommended Azure target, size, and cost.
---

# Tutorial: Assess Oracle databases for migration to Azure (preview)

This tutorial shows you how to assess discovered Oracle databases with Azure Migrate. An Oracle assessment evaluates each database for two Azure targets, checks readiness, recommends a size, and estimates the monthly cost.

> [!IMPORTANT]
> Oracle support in Azure Migrate is currently in preview. For legal terms that apply to Azure features that are in beta, in preview, or otherwise not yet released into general availability, see the [Supplemental Terms of Use for Microsoft Azure Previews](https://azure.microsoft.com/support/legal/preview-supplemental-terms/).

In this tutorial, you learn how to:

> [!div class="checklist"]
> - Understand how Oracle databases are sized and which target is recommended.
> - Create an Oracle assessment.
> - Configure assessment settings for Azure Database for PostgreSQL and Azure Virtual Machines.

## Prerequisites

- An Azure subscription. If you don't have one, [create a free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- An Azure Migrate project in which you discovered your Oracle databases. See [Discover Oracle databases](how-to-discover-oracle.md).
- For the most accurate sizing and a complete readiness evaluation, provide Oracle database credentials during discovery and let discovery collect performance data for at least the performance history period you plan to use.

## Assessment targets

An Oracle assessment evaluates each standalone Oracle database for both of these targets:

| Target | Strategy | What the assessment calculates |
| --- | --- | --- |
| Azure Database for PostgreSQL - Flexible Server | Modernize | Readiness against the [Oracle assessment rules](assessment-rules-for-oracle.md), a recommended service tier and compute size, storage, and monthly cost. |
| Oracle on Azure Virtual Machines | Migrate (rehost) | Readiness, a recommended VM size and managed disk configuration, and monthly cost. |

### How the recommended target is chosen

The assessment recommends one target for each database:

- If your migration preference is **Modernize** and the database is ready, or ready with conditions, for Azure Database for PostgreSQL, the assessment recommends Azure Database for PostgreSQL - Flexible Server.
- If your migration preference is **Migrate**, or the database isn't ready for Azure Database for PostgreSQL, the assessment recommends Oracle on Azure Virtual Machines.

You can review readiness and cost for both targets in the assessment report, whichever target is recommended.

## Sizing

### Database-level and server-level sizing

When Azure Migrate has database-level data, it sizes the target from the resources the Oracle database uses, such as CPU used by the database, memory (SGA and PGA), storage, IOPS, throughput, and connections. When database-level data isn't available, for example because Oracle credentials weren't provided, the target is sized from the host server's CPU, memory, and storage. If the server runs other workloads, this recommendation might be oversized, and the assessment flags it.

### Sizing criteria

| Sizing criteria | Details |
| --- | --- |
| **Performance-based** | Sizes the target from collected utilization data at the percentile you choose, multiplied by the comfort factor. Recommended when you have enough performance history. |
| **As on-premises** | Sizes the target from the allocated configuration, without performance-based optimization. Use it when performance data isn't available yet. |

For example, if a database uses 100 IOPS at the 95th percentile and you set a comfort factor of 1.2, the target is sized for 120 IOPS.

### Azure Database for PostgreSQL - Flexible Server sizing

The assessment calculates the vCores, memory, storage, IOPS, and connections that the database needs, including PostgreSQL working memory for shared buffers and per-connection memory. It then finds the compute sizes that meet all of these requirements and picks the one with the smallest combination of vCores and memory.

- The assessment prefers **General Purpose**. It uses **Memory Optimized** if General Purpose can't meet the requirements.
- The assessment doesn't recommend **Burstable** for production workloads.
- The assessment checks storage and IOPS separately, because a compute size can cap the IOPS available from storage.

### Oracle on Azure Virtual Machines sizing

Oracle VM sizing is workload-aware. The assessment calculates the vCPUs, memory, IOPS, throughput, and database size the workload needs. It considers only VM series suited to Oracle, such as D-series, E-series, Ebsv5 and Ebdsv5, and M-series. Where they meet the requirements, it prefers constrained-vCPU sizes, which can lower Oracle licensing cost on Azure.

The VM cost includes the Oracle Database license cost for the recommended size.

The assessment evaluates managed disk options (Premium SSD, Premium SSD v2, and Ultra Disk) and recommends the lowest-priced combination of VM size and disks that meets all requirements. If prices are similar, it prefers fewer disks and simpler layouts.

| Workload size | Characteristics (any of) | Preferred VM series |
| --- | --- | --- |
| Small or medium | Database smaller than 10 TB, up to 32 vCPUs, up to 256 GB of memory, or up to 900 MBps | D-series or E-series |
| Large | Database 10–20 TB, 33–96 vCPUs, 256 GB–1 TB of memory, or 900–2,000 MBps | Ebsv5 or Ebdsv5, Edsv5, or smaller M-series sizes |
| Very large | Database larger than 20 TB, more than 96 vCPUs, more than 1 TB of memory, or more than 2,000 MBps | M-series, or the largest Eb-series sizes |

## Create an assessment

1. In your Azure Migrate project, on the **Overview** page, select **Create assessment** on the **Assessments** card. The **Create assessment** wizard has the **Basics**, **General**, **Advanced**, and **Review + Create assessment** tabs.
1. On the **Basics** tab, enter an **Assessment name**.
1. Select **Add workloads** to select Oracle instances, or **Add applications** to select the applications that contain them. In **Select workloads**, search or filter for the Oracle instances, select them, and then select **Add selection**. Turn on **Show associated workloads** to see each Oracle instance under the server that hosts it.

1. Select **Next**. On the **General** tab, keep the default settings or change them, and then select **Next**.

    | Section | Setting | Details |
    | --- | --- | --- |
    | Target and pricing | Default target location | The Azure region you want to migrate to. Size and cost recommendations are based on this location. The default is your project's region. |
    | Target and pricing | Default environment | **Production** or **Dev/Test**, to apply the appropriate pricing. |
    | Target and pricing | Migration preference | **Modernize** or **Migrate**. The preference decides which target is recommended for each Oracle instance. |
    | Target and pricing | Currency | The billing currency. |
    | Target and pricing | Program/offer | The Microsoft licensing program or Azure offer. The default is pay-as-you-go. |
    | Target and pricing | Default savings option | **None**, **1 year reserved**, **3 years reserved**, **1 year savings plan or 1 year reservation**, or **3 year savings plan or 3 year reservation**, as applicable to each target. Azure savings plans don't apply to Azure Database for PostgreSQL. |
    | Target and pricing | Discount (%) | Any subscription-specific discount on top of the Azure offer. The default is 0%. |
    | Assessment criteria | Sizing criteria | **Performance-based** or **As on-premises**. |
    | Assessment criteria | Performance history | The duration of performance data to use: 1 day, 1 week, or 1 month. The default is 1 week. |
    | Assessment criteria | Percentile utilization | The percentile of performance samples to use: 50th, 90th, 95th, or 99th. The default is the 95th percentile. |
    | Assessment criteria | Comfort factor | A buffer from 1.0x to 2.0x applied to utilization to allow for seasonal peaks, short performance history, and growth. The default is 1.0x. |
    | Azure hybrid benefit | Windows Server license, Enterprise Linux subscriptions | Whether to apply Azure Hybrid Benefit for the operating system when Oracle on Azure VM is recommended. |

1. On the **Advanced** tab, under **Database settings**, select **Edit defaults** next to **Oracle** to configure the Azure Database for PostgreSQL sizing settings, and then select **Save**. You can proceed without customizing advanced settings, and update them later.

    | Setting | Details |
    | --- | --- |
    | Service tier | The service tiers to consider. The default is **General purpose** and **Memory Optimized**. You can also add **Burstable**, which isn't recommended for production. |
    | Instance series | **Single instance**. |
    | Storage type | The storage types to consider. The default is **Premium SSD** and **Premium SSD v2**. |

    :::image type="content" source="media/tutorial-assess-oracle/postgresql-settings.png" alt-text="Screenshot of the PostgreSQL Database settings pane for an Oracle assessment, showing service tier, instance series, and storage type." lightbox="media/tutorial-assess-oracle/postgresql-settings.png":::

1. Select **Review + Create assessment**, review the settings, and then select **Create**.
1. To view the report, on the project **Overview** page, select **View all** on the **Assessments** card, or under **Decide**, select **Assessments**, and then select the assessment.

The assessment takes a few minutes to compute. When it's ready, [review the assessment report](tutorial-review-oracle-report.md).

## Next steps

- [Review an Oracle assessment](tutorial-review-oracle-report.md)
- [Oracle assessment rules](assessment-rules-for-oracle.md)
- [Build a business case](how-to-build-a-business-case.md)
