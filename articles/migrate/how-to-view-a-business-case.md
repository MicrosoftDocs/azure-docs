---
title: Review a Business Case with Azure Catalyst | Microsoft Docs
description: This article describes how to review a business case with Azure Catalyst.
ms.topic: how-to
ms.service: azure-migrate
ms.reviewer: v-gajeronika
ms.date: 11/09/2026
ms.update-cycle: 365-days
ms.custom: engagement-fy24

# Customer intent: As a cloud solutions architect, I want to review business case reports by using a migration assessment tool so that I can effectively plan and evaluate the cost savings and operational benefits of migrating on-premises workloads to the cloud.
---

# Review a business case with Azure Migrate - Azure Migrate | Microsoft Learn

This article describes how to review the business case reports for on-premises applications and workloads in your datacenter with Azure Catalyst.

[Azure Catalyst](migrate-services-overview.md) helps you to plan and execute migration and modernization projects to Azure. Azure Catalyst provides a centralized hub to track discovery, assessment, and migration of on-premises infrastructure, applications, and data to Azure.

## Prerequisites

[Build](how-to-build-a-business-case.md) a business case if you didn't build one earlier.

## Review the business case

A business case is organized into an Overview report and a set of per-path reports.

- **Overview**: A multi-strategy view that summarizes your scoped estate and compares the available migration paths side by side on cost, savings, and Azure Value Uplift.

Select **View details** on a path in the Overview report to open its per-path reports:

- **Current on-premises vs. future**: The total cost of ownership (TCO) breakdown by cost category for the path, comparing current on-premises cost with future Azure cost.
- **Migration strategies**: Detailed Azure cost insights for the applications and workloads ready to migrate or modernize along the path, mapped to Gartner's 6R motions.
- **Azure value uplift**: The productivity, resiliency, and business-agility value of moving to Azure for the path.
- **On-premises vs. Azure Arc**: The TCO for the path's estate with and without Azure Arc.

> [!NOTE]
> The **Azure value uplift** report appears only when the business case includes applications. If the scope contains only ungrouped workloads, Azure Value Uplift shows **Not calculated, no applications in scope**.

## View a business case

1. In your Azure Migrate project, under **Decide**, select **Business case**.
2. Select a business case to open it. Multi-strategy business cases show **Multi-strategy** in the **Version** column.

You can also open the most recent business case from the **Business case** card on the project **Overview** page.

## Overview report

The Overview report is a multi-strategy view. It summarizes your scoped estate and compares the available migration paths side by side, so you can weigh cost, savings, and Azure Value Uplift for each before you commit to a strategy.

### Estate summary

The summary strip at the top of the report covers the scope of the business case:

- **Applications** and **Workloads**: The number of applications and workloads included in the business case, which define its scope. Select **View details** to explore the scope in depth: the workloads within each application, the workload types (such as databases and web apps), and their versions, distribution, and support status.
- **On-premises cost**: The estimated annual cost of running the scoped estate on-premises, calculated by using Azure Migrate benchmarks. You can override the underlying assumptions in [Cost assumptions](concepts-business-case-calculation.md#cost-assumptions).
- **Cores**, **Memory**, and **Storage**: When the scope contains only workloads, the total capacity and utilization of the scoped estate, with the used and free amounts.

### Recommended and selected path

- **Recommended path**: The path that matches the **Migration preference** set when the business case was built. For example, if you selected **Modernize**, the **PaaS preferred** path is recommended, because it prioritizes PaaS modernization wherever workloads are ready for PaaS.
- **Selected path**: The path that you're focusing on. Select **Update selected path** to change it.

:::image type="content" source="media/how-to-view-a-business-case/overview-compare-paths.png" alt-text="Screenshot of the business case Overview report comparing the PaaS preferred and Lift and shift to Azure paths, including Azure Value Uplift and total economic benefit." lightbox="media/how-to-view-a-business-case/overview-compare-paths.png":::

### Compare migration paths

The report compares the available migration paths side by side. The path that matches your selected migration preference is marked **Recommended**, and the path you're currently viewing is marked **Selected**. Each path is presented as a column, with the following rows:

- **Key highlights**: The **future cost** (estimated annual Azure cost) and the **savings** compared with on-premises for the path. Select **View details** to open the path's reports, or **View assessment** to open the underlying assessment.
- **Total economic benefit**: Savings plus Azure Value Uplift for the path.
- **Azure value uplift**: The annual value of moving to Azure for that path, split across the three pillars: productivity, resiliency, and business agility. For pillar definitions, formulas, and default rates, see [Azure Value Uplift](concepts-business-case-calculation.md#total-economic-benefit-and-azure-value-uplift).
- **Cost savings**: The savings breakdown across compute, storage, and network.
- **Azure benefits**: The savings from Azure Hybrid Benefit and Extended Security Updates (ESUs) for the path.
- **Emissions estimate**: The estimated carbon emissions for the path (in MT CO₂e), with the split across compute and storage.

## Current on-premises vs future report

This report breaks down the total cost of ownership (TCO) by cost category for the selected migration path and compares your current on-premises cost with the future Azure cost. Select **View details** on a path in the Overview report to open it. It has four summary cards at the top:

- **Potential cost savings**: The estimated on-premises cost, the estimated Azure cost (split across applications and ungrouped workloads), the savings compared with on-premises (and the maximum savings percentage), the Azure Value Uplift, and the total economic benefit.
- **YoY current vs. future state cost**: A line chart of the estimated annual infrastructure cost for the selected migration path. It compares on-premises cost, future Azure cost, and total savings across years, based on the estimated migration completed each year (by default, 0% in the current year, 20% in Year 1, 50% in Year 2, and 100% in Year 3).
- **Cost split by category**: A bar chart that compares on-premises cost with future Azure cost across categories such as compute, storage, network, security, management, labor, and facilities.
- **Potential cloud benefits**: The savings from Azure Hybrid Benefit, Extended Security Updates, and management cost, along with the potential emissions reduction.

:::image type="content" source="media/how-to-view-a-business-case/current-on-premises-versus-future.png" alt-text="Screenshot of the Current on-premises vs future report for the PaaS preferred path." lightbox="media/how-to-view-a-business-case/current-on-premises-versus-future.png":::

### Total cost of ownership

The **Total cost of ownership** table breaks down cost by category. For each category (such as compute and licensing, storage, and network), it shows the current on-premises cost, the future Azure cost, the total savings, and insights explaining the savings. Expand a category to see the split across applications and ungrouped workloads, and select **View on-premises cost split details** to see the on-premises breakdown. If your scope includes Oracle databases, the Oracle Database license and support cost appears as a separate line in the compute and licensing breakdown.

## Migration strategies report

This report provides detailed insights about the Azure costs for the applications and workloads ready to migrate or modernize to Azure. The **Ready for Migration** summary shows how many custom applications, packaged applications, and workloads are ready.

:::image type="content" source="media/how-to-view-a-business-case/migration-strategies.png" alt-text="Screenshot of the Migration Strategies report showing applications and workloads by 6R strategy and cost on Azure." lightbox="media/how-to-view-a-business-case/migration-strategies.png":::

- Azure cost details:

    - **Azure cost**: This card includes the cost and savings distribution between applications (custom and commercial off-the-shelf) and workloads ready for migration.
    - **Compute and license cost**: This card shows the comparison of compute and license cost with and without Azure Hybrid Benefit.
    - **Estimated cost by recommended offer**: This card includes the compute cost for products on Azure. We recommend that all idle servers are migrated via pay as you go. Dev/test and others (active and unknown) are migrated by using a three-year reserved instance or a three-year Azure savings plan to maximize savings.
- Cost details by migration strategy:

    - **Rehost**: Covers the costs of applications and workloads rehosted to targets such as Azure VMs or SQL Server on Azure VMs.
    - **Replatform**: Covers the costs of applications and workloads replatformed to targets such as Azure SQL Managed Instance or Azure App Service.
    - **Refactor**: Covers the costs of applications and workloads refactored to Azure native-PaaS and serverless services.
    - **Retain**: Covers the costs of Azure Arc-enabling applications and workloads retained in their current state without migration or modernization to Azure.
    - **Retire**: Covers the savings from applications and workloads that are planned for retirement in instances where the workload is decommissioned.
- Cost details by Azure target:

    - **Infrastructure cost**: This card shows the cost split of applications and workloads moving to infrastructure targets (for example, Azure VMs, Azure VMware Solution, SQL Server on Azure VMs, Oracle on Azure VMs, and network-attached or file-share storage on Azure NetApp Files).
    - **Database cost**: This card shows the cost of application workloads moving to database targets on Azure (for example, Azure SQL Database or Azure SQL Managed Instance, Azure Database for MySQL, and Azure Database for PostgreSQL - Flexible Server for modernized Oracle databases).
    - **Azure Web App cost**: This card shows the cost of application workloads moving to Azure Web App targets on Azure (for example, Azure App Service and Azure Kubernetes Service).

## Azure value uplift report

This report quantifies the Azure Value Uplift for the selected migration path. It shows the economic value of moving to Azure that doesn't appear on the infrastructure bill, across three pillars: productivity, resiliency, and business agility. Select **View details** on a path in the Overview report, and then select **Azure value uplift**. Select **Edit assumptions** to adjust the underlying rates. The report has the following cards:

- **Annual risk-adjusted value**: The total risk-adjusted annual value for the path and its four-year net present value (NPV), with a breakdown showing each pillar's share of the total uplift.
- **Productivity**: The value from administrator efficiency, developer productivity, and operations offload, component-weighted across compute and database tiers and recaptured at a default 75%. The card shows the annual value, the per-component split, the share of total uplift, and the four-year NPV.
- **Resiliency**: The value of downtime hours avoided against the on-premises availability baseline (a default 43.8 hours per year) at the Forrester-measured 15–25% reduction, valued at the criticality-tier rate, plus fewer incidents. The card shows the annual value, the split between downtime avoided and incident reduction, the share of uplift, and the four-year NPV.
- **Business agility**: The value of earlier delivery (in months) by migration path, valued at the criticality tier's value of earlier delivery per month. It's recognized one time in Year 0 and shown amortized across the four-year horizon. The card shows the annual value, the share of uplift, and the four-year NPV.

:::image type="content" source="media/how-to-view-a-business-case/azure-value-uplift.png" alt-text="Screenshot of the Azure value uplift report showing annual risk-adjusted value and the productivity, resiliency, and business agility cards." lightbox="media/how-to-view-a-business-case/azure-value-uplift.png":::

For the full pillar formulas, criticality tiers, risk adjustments, and default rates, see [Azure Value Uplift](concepts-business-case-calculation.md#total-economic-benefit-and-azure-value-uplift).

> [!NOTE]
> Azure Value Uplift is reported separately from cost savings and isn't used to offset the Azure cost. Landing zone infrastructure, such as Key Vault, private endpoints, and Azure Bastion, stays in the Azure cost.

## On-premises vs. Azure Arc report

This section contains the cost and savings estimate by enabling your on-premises estate with Azure Arc.

#### Azure Arc cost estimate

- **Compute and license cost**: The cost is estimated as a sum of the total server hardware acquisition cost on-premises, software cost (Windows license, SQL license, and virtualization software cost), and maintenance cost. The SQL license cost assumes the use of a pay-as-you-go model through Azure Arc-enabled SQL Server. You also pay for ESU licenses for Windows Server and SQL Server through Azure by using ESUs enabled by Azure Arc.
- **Security and management cost**: Security cost is estimated as the sum of the total protection cost for general servers and SQL workloads by using Defender for Cloud through Azure Arc. Management cost is estimated as the sum of the total management cost for general servers.
- **Storage, network, and facilities cost**: Storage cost is cost per GB, and you can customize it in the assumptions. The network and facilities costs are the same as the current on-premises costs.

#### Azure Arc savings

- **Estimated ESU savings**: This report includes the savings by paying ESUs monthly instead of annual licensing and deploying them seamlessly to your on-premises servers.
- **IT productivity savings**: This report includes productivity and management savings. Azure Arc improves IT productivity by reducing the time spent on routine activities.
- **Threat protection and savings by using Defender for Cloud**: This report also includes the savings by using Defender for Cloud to secure your on-premises server. You can mitigate threats 50% faster and improve your security posture by using Defender for Cloud.

[![Screenshot that shows a comparison of on-premises servers with and without Azure Arc.](media/how-to-view-a-business-case/azure-arc-inline.png)](media/how-to-view-a-business-case/azure-arc-expanded.png#lightbox)

## Next steps

- [Learn how business case costs and Azure Value Uplift are calculated](concepts-business-case-calculation.md).
- [Adjust cost assumptions](concepts-business-case-calculation.md#cost-assumptions).
- [Business case FAQ](common-questions-business-case.md).
