---
title: Build a Business Case with Azure Catalyst | Microsoft Docs
description: This article describes how to build a business case with Azure Catalyst.
ms.service: azure-migrate
ms.topic: how-to
ms.date: 11/09/2026
ms.reviewer: v-gajeronika
ms.update-cycle: 1825-days
ms.custom:
  - engagement-fy23
  - sfi-image-nochange

# Customer intent: "As a cloud architect, I want to build a business case by using Azure Catalyst so that I can assess the cost and benefits of migrating on-premises workloads to Azure for effective decision-making."
---

# Build a business case with Azure Migrate - Azure Migrate | Microsoft Learn

This article describes how to build a business case for on-premises servers and workloads in your datacenter with the Azure Catalyst Discovery and Assessment tool.

[Azure Catalyst](migrate-services-overview.md) helps you to plan and execute migration and modernization projects to Azure. Azure Catalyst provides a centralized hub to track discovery, assessment, and migration of on-premises infrastructure, applications, and data to Azure. The hub provides Azure tools for assessment and migration, and non-Microsoft software development company offerings.

## Prerequisites

- Make sure that you [created](./create-manage-projects.md) an Azure Catalyst project. You can also reuse an existing project to use this capability.
- After you create a project, the Azure Catalyst Discovery and Assessment tool is automatically added to the project.
- Before you build the business case, you need to first discover your IT estate. You can choose one of the two [discovery sources](./concepts-business-case-calculation.md#discovery-sources) based on your use case.

## Business case overview

A business case helps you understand where Azure can bring the most value to your organization by estimating total cost of ownership (TCO), potential savings, and sustainability impact for your applications and workloads. Highlights include:

- On‑premises versus Azure (including Azure VMware Solution) TCO and year‑over‑year (YoY) cash flow.
- Current on-premises versus on-premises with Azure Arc TCO.
- Savings from Azure Hybrid Benefit, Extended Security Updates (ESUs) on Azure, and security and management with Microsoft Defender for Cloud and Azure Monitor or Azure Update Manager.
- Long-term cost savings by moving from a capital expenditure model to an operating expenditure model by paying for only what you use.
- Azure Value Uplift: the economic value of moving to Azure, covering productivity, resiliency, and business agility.
- Total Economic Benefit (TEB): cost savings plus Azure Value Uplift.
- Sustainability insights (estimated emissions on‑premises versus Azure and YoY reductions).
- Discovery insights that summarize scope, utilization, OS/DB support status, and quick wins for migration or modernization.
- Oracle Database license and support cost in the on-premises TCO for discovered Oracle servers (preview).


A business case compares several migration paths side by side, so you don't have to build a separate business case for each strategy:

| Migration path | Details | Assessment insights |
| --- | --- | --- |
| **PaaS preferred** | Maximum readiness coverage with a preference for platform as a service (PaaS) targets. Workloads that aren't ready for PaaS fall back to infrastructure as a service (IaaS). | For SQL servers, sizing and cost come from the Azure SQL assessment with a preference for Azure SQL Managed Instance or Azure SQL Database. For web apps, sizing and cost come from Azure App Service and Azure Kubernetes Service assessments. For Oracle databases (preview), sizing and cost come from the Oracle assessment for Azure Database for PostgreSQL - Flexible Server. For general servers, sizing and cost come from the Azure VM assessment. |
| **Lift and shift to Azure** | A quick lift-and-shift migration of all workloads to Azure VMs. | For SQL servers, sizing and cost come from the *Instance to SQL Server on Azure VM* report. For Oracle databases (preview), sizing and cost come from the Oracle assessment for Oracle on Azure VMs. For general servers and servers that host web apps, sizing and cost come from the Azure VM assessment. |
| **Migrate to Azure VMware Solution** | A quick lift-and-shift migration of VMware workloads to Azure VMware Solution. | Sizing and cost come from the Azure VMware Solution assessment. Only reserved instances are available as a savings option for Azure VMware Solution. |

The **Migration preference** that you set when you build the business case decides which path is marked **Recommended**: **Modernize** recommends the PaaS preferred path, **Migrate to Azure VMs** recommends the lift-and-shift path, and **Migrate to Azure VMware Solution** recommends the Azure VMware Solution path. You can still review every path, and change the selected path later.

A business case picks Azure recommendations from heterogeneous assessments, and you can open the assessments directly. For more information on sizing, readiness, and Azure cost estimates, open the respective assessment for the applications or workloads.


> [!NOTE]
> Beyond cost, each migration path also shows its Azure Value Uplift and total economic benefit, so you can weigh the broader economic benefit alongside cost and readiness. See [Azure Value Uplift](concepts-business-case-calculation.md#total-economic-benefit-and-azure-value-uplift).

> [!NOTE]
> **Oracle databases (preview)**: If your scope includes discovered single-instance Oracle databases, the on-premises cost includes Oracle Database license and support. To discover Oracle databases, see [Discover Oracle databases](how-to-discover-oracle.md).

## Build a business case

You can define the business case configuration from scratch, or reuse the scope and settings of an existing assessment.

1. In your Azure Migrate project, under **Decide**, select **Business case**, and then select **Create business case**. You can also select **Build business case** on the **Business case** card on the project **Overview** page.

    > [!NOTE]
    > Wait at least a day after you start discovery before you build a business case. This period allows for adequate performance and resource utilization data collection. Also, review the **Action center** to identify any discovery-related issues. This check ensures a more accurate representation of your datacenter's IT estate, which makes the business case recommendations more valuable.

1. In **Name**, enter a name for the business case. The name must be unique within the project.
1. In **Configuration**, choose how to configure the business case:
    - **Define configuration**: Provide the scope and settings for the business case yourself. Continue with the next step.
    - **Use configuration from an existing assessment**: Build the business case by using the scope and settings of an existing assessment. Select the assessment, and then go to the last step.

    :::image type="content" source="media/how-to-build-a-business-case/create-business-case.png" alt-text="Screenshot of the Create business case pane with the Define configuration option selected." lightbox="media/how-to-build-a-business-case/create-business-case.png":::

1. Under **Business case details**, select **Define configuration**. The **Business case details** pane opens with the **Basics**, **General**, and **Advanced** tabs.
1. On the **Basics** tab, select the **Scope**:
    - **Entire data center**: The business case covers every server, database, web app, and file share discovered in the project. The scope is captured when the business case is created, so workloads discovered later aren't included.
    - **Select workloads or applications**: Select the applications and workloads to include. You can filter and select based on tags and other criteria.

    :::image type="content" source="media/how-to-build-a-business-case/define-configuration-scope.png" alt-text="Screenshot of the Basics tab of the Business case details pane, showing the scope options." lightbox="media/how-to-build-a-business-case/define-configuration-scope.png":::

1. Select **Next**. On the **General** tab, review the settings, and change them as needed:

    | Section | Setting | Details |
    | --- | --- | --- |
    | Target and pricing | Default target location | The Azure region that you want to migrate to. Azure size and cost recommendations are based on this location. |
    | Target and pricing | Default environment | **Production** or **Dev/Test**, to apply the appropriate pricing. |
    | Target and pricing | Migration preference | **Modernize** prioritizes PaaS modernization wherever workloads are ready for PaaS. **Migrate to Azure VMs** prioritizes a quick lift-and-shift migration to Azure VMs. **Migrate to Azure VMware Solution** prioritizes a lift-and-shift migration of VMware workloads to Azure VMware Solution. The preference decides which migration path is recommended. |
    | Target and pricing | Currency | The currency to use for the business case. |
    | Target and pricing | Program/offer | The Microsoft licensing program or Azure offer. The default is pay-as-you-go. |
    | Target and pricing | Default savings option | **None**, **1 year reserved**, **3 years reserved**, **1 year savings plan or 1 year reservation**, or **3 year savings plan or 3 year reservation**, as applicable to each target. |
    | Target and pricing | Discount (%) | Any subscription-specific discount that you receive on top of the Azure offer. |
    | Landing zones | Include platform and application landing zone recommendations | Includes the cost of Azure landing zone infrastructure in the Azure cost. Landing zone cost is an Azure cost, not a benefit. |
    | Assessment criteria | Sizing criteria, Performance history, Percentile utilization, Comfort factor | How Azure targets are sized from the collected performance data. |
    | Azure hybrid benefit | Windows Server license, Enterprise Linux subscriptions | Whether to apply Azure Hybrid Benefit for your existing licenses and subscriptions. |
    | Security | Include Microsoft Defender for Cloud | Whether to include Microsoft Defender for Cloud in the Azure cost. |

    :::image type="content" source="media/how-to-build-a-business-case/define-configuration-general.png" alt-text="Screenshot of the General tab of the Business case details pane, showing target, pricing, and landing zone settings." lightbox="media/how-to-build-a-business-case/define-configuration-general.png":::

1. Select **Next**. On the **Advanced** tab, you can optionally customize workload-specific settings. Select **Edit defaults** for a workload type, such as **Server (Machine)**, **File shares**, **SQL Server**, **PostgreSQL**, **MySQL**, **MongoDB**, **Oracle**, **Web application (Java/ASP.NET)**, or **Application**. You can proceed without customizing advanced settings, and update them later.

    :::image type="content" source="media/how-to-build-a-business-case/define-configuration-advanced.png" alt-text="Screenshot of the Advanced tab of the Business case details pane, showing workload-specific settings." lightbox="media/how-to-build-a-business-case/define-configuration-advanced.png":::

1. Select **Save** to return to the **Create business case** pane.
1. Select **Create business case**.

The business case takes some time to compute. After it's built, you can refine the modeling inputs in [Cost assumptions](concepts-business-case-calculation.md#cost-assumptions). Cost assumptions include the **Azure Value Uplift** tab, where you can adjust the rates behind the productivity, resiliency, and business agility pillars, and the **Compute** tab, where you can adjust the Oracle Database licence rates. Changes apply to every migration path.

## Next steps

- [Review a business case](how-to-view-a-business-case.md)
- [Learn how business case costs and Azure Value Uplift are calculated](concepts-business-case-calculation.md).
- [Business case FAQ](common-questions-business-case.md).
