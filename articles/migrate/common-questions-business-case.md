---
title: Questions about Business case in Azure Catalyst
description: Get answers to common questions about Business case in Azure Catalyst.
ms.topic: concept-article
ms.service: azure-migrate
ms.reviewer: v-gajeronika
ms.date: 11/09/2026
ms.update-cycle: 365-days
ms.custom: references_regions, engagement-fy23
# Customer intent: As a cloud architect, I want to understand how to create and export a business case in Azure Catalyst, so that I can effectively analyze on-premises costs and determine potential savings for my organization's cloud migration strategy.
---

# Business case (preview) - Common questions

This article answers common questions about the Business case in Azure Catalyst. If you have other questions, check these resources:

- [General questions](resources-faq.md) about Azure Catalyst.
- Questions about the [Azure Catalyst appliance](common-questions-appliance.md).

## General

### How can I export the business case?

Select **Export** in the business case to export it as an .xlsx file. If **Export** is disabled, recalculate the business case by changing any assumption and selecting **Save**. For example:

1. Go to a business case and select **Edit assumptions** to open **Cost assumptions**.
1. Select **Reset** next to the **Performance history duration date range is outdated** warning. You can also change any other setting.
1. Select **Save**.

This action recalculates the business case with the updated assumptions and enables **Export**.

The export includes every migration path and its Azure Value Uplift.

### What is the difference between an assessment and a business case?

An assessment helps you understand the readiness, sizing, and Azure cost estimates (compute and storage) for a particular source and target. It's useful in understanding *how to migrate to Azure*.

A business case helps you understand on-premises cost estimates, Azure cost estimates, potential savings (TCO and year over year), and Azure Value Uplift across migration paths. It helps you understand *why Azure*, the quick wins, and unique Azure benefits.

### Why is my business case in computing status?

A business case creates assessments in the background, which can take some time depending on the number of servers, databases, and web apps in your project. It can take from 15 minutes to 3 hours for the business case to be computed. If it's still in computing status after that time, create a support request.

## Build business case

### How do I build a business case?

Currently, you can create a business case for servers and workloads that you discover by using a lightweight Azure Catalyst appliance in your VMware, Hyper-V, and physical or bare-metal environment. You can also create a business case for servers that you discover by importing a .csv or RVTools .xlsx file. The appliance discovers on-premises servers and workloads. It sends server metadata and performance data to Azure Catalyst.

### Why can't I build a business case from my project?

You can't create a business case if your project is in one of these project regions:

Germany West Central and Sweden Central

To verify the region of an existing project:

1. You can use the https://portal.azure.com/ URL to get started
2. In Azure Catalyst, go to **Servers, databases and webapps** > **Migration goals**.
3. On the **Azure Catalyst: Discovery and assessment** tool, select **Overview**.
4. Under Project details, select **Properties**.
5. Check the Project location.
6. The Business case feature isn't supported in the following regions:

### What are migration paths, and how do I choose one?

A business case compares several migration paths side by side in the **Overview** report, such as a modernization path that prefers platform as a service (PaaS) targets, a lift-and-shift path to Azure VMs, and a lift-and-shift path to Azure VMware Solution. Each path shows its Azure cost, savings, Azure Value Uplift, emissions, and migration time estimate.

Use the **Migration preference** selector to choose the strategy that best matches your goals. The path that matches your migration preference is marked **Recommended**. You can open any path to review its detailed reports. For more information, see [Migration preferences in a business case](concepts-business-case-calculation.md#migration-preferences-in-a-business-case).

### Where did the Azure IaaS and Azure PaaS reports go?

The unified **Migration strategies** report replaces them. Each migration path has a report. It maps the recommended targets to Gartner's 6R motions (rehost, replatform, refactor, retain, and retire) and shows cost and savings for each.

### Where did On-premises settings and Azure assumptions go?

The portal combines them into **Cost assumptions**. Tabs organize cost assumptions into Compute, Storage, Network, Labor, Security, Management, Facilities, Azure Arc, Financial, and Azure Value Uplift. Changes apply to every migration path and recalculate the business case when you save. For more information, see [Cost assumptions](concepts-business-case-calculation.md#cost-assumptions).

### Is the on-premises cost different for each migration path?

No. The portal calculates the on-premises cost once for the scoped estate. It's the same baseline for every migration path. Differences between paths come from the Azure cost and the Azure Value Uplift.

## Azure Value Uplift

### What is Azure Value Uplift?

Azure Value Uplift is the economic value of moving to Azure that doesn't appear on the infrastructure bill. The portal calculates it for each application across three pillars (productivity, resiliency, and business agility), risk-adjusts it, and expresses it as a four-year net present value (NPV) for each migration path. For formulas and default rates, see [Total economic benefit and Azure Value Uplift](concepts-business-case-calculation.md#total-economic-benefit-and-azure-value-uplift).

### What is total economic benefit (TEB)?

Total economic benefit is cost savings plus Azure Value Uplift for a migration path. Azure Value Uplift is shown separately from cost savings, so you can see the infrastructure savings on their own.

### Does Azure Value Uplift change the Azure cost, savings, or payback period?

No. Azure Value Uplift is reported separately and isn't used to offset the Azure cost. Cost savings, return on investment, and payback are calculated from cost alone. Landing zone infrastructure, such as Key Vault, private endpoints, and Azure Bastion, stays in the Azure cost and isn't counted as a benefit.

### Why does a rehost path show little or no productivity uplift?

Developer productivity and most business agility come from modernization, such as moving to Azure App Service or Azure SQL. Applications that only rehost to Azure VMs get administrator efficiency uplift, but little or no developer productivity uplift by design.

### Can I change the values that Azure Value Uplift uses?

Yes. Go to **Cost assumptions** > **Azure Value Uplift** to adjust the financial settings (WACC and finance horizon), resiliency rates (downtime cost, incident cost, and criticality tiers), productivity assumptions, business agility values, and industry benchmarks. Changes apply to every migration path.

### Why is Azure Value Uplift zero or missing for my business case?

Azure Value Uplift is calculated for each application. If no applications are in the scope of your business case, for example because it includes only ungrouped workloads, Azure Value Uplift isn't calculated. Edit the scope of the business case to add applications, and then recalculate.

## Network-attached storage

### How does the business case cost network-attached storage and file shares?

The business case uses the **NAS storage cost per GB per year** setting in Cost assumptions to calculate the cost of on-premises network-attached storage (NAS) and file shares. On Azure, the business case calculates the cost of file-share workloads on Azure NetApp Files. These costs appear in the **Infrastructure cost** card of the Migration strategies report.

## Oracle (preview)

### Does the business case include Oracle Database license cost?

Yes, in preview. For discovered single-instance Oracle Database instances, the on-premises cost includes Oracle Database license and annual support. The business case calculates the license cost per physical core for Enterprise Edition and per server for Standard Edition 2. The cost appears as a separate Oracle line in the compute breakdown.

### How is the Oracle edition determined?

The business case reads the edition from the Oracle instance when you provide Oracle credentials to the Azure Migrate appliance. If the business case can't determine the edition, it assumes Enterprise Edition.

### Can I use my negotiated Oracle pricing?

Yes. The default license and support rates are based on Oracle's public license pricing. In **Cost assumptions** > **Compute** > **Software - Oracle Database licensing**, replace the **Enterprise license cost per core**, **Standard Edition 2 license cost per server**, and **Annual support cost (%)** with your negotiated values.

### Why is my Oracle license cost higher than what I pay today?

Every Oracle instance is licensed at the full rate, including non-production instances, because Oracle doesn't provide a free development or test edition. License cost also counts only the cores of discovered Oracle servers. The business case estimates the cost of running the estate. It doesn't determine your license entitlement or compliance position. Adjust the Oracle rates in Cost assumptions to reflect your contract.

### What Azure targets does the business case recommend for Oracle databases?

The PaaS path recommends Azure Database for PostgreSQL - Flexible Server for Oracle databases that are ready to modernize. The IaaS path recommends Oracle on Azure VMs. Oracle Real Application Clusters (RAC) and Oracle Exadata aren't supported in the preview. For more information, see [Oracle migration with Azure Migrate](concepts-oracle-migration.md).

## Business case recommendation

### I can't see some servers and SQL instances

There are multiple possible causes:

- Discovery hasn't completed. Wait for discovery to complete. We recommend that you wait at least 24 hours.
- There are unresolved discovery issues. Check and resolve them.
- Discovery changed after you created the business case.

To fetch the latest discovery data, select **Recalculate**, or change the assumptions and select **Save**.

### Why are all or some of the servers marked as unknown in the utilization insights?

We couldn't collect sufficient data points to classify these servers. Wait at least a day after starting discovery so that the business case has enough utilization data points. Also, review the notifications and resolve issues blades on Azure Catalyst hub to identify any discovery related issues prior to business case computation. Reviewing issues prior to building a business case ensures that the IT estate in your datacenter is represented more accurately.

### Was the readiness taken into consideration in the recommendations?

Yes. A business case picks Azure recommendations from the underlying assessments, which include readiness. Select **View assessment** on a migration path to open the assessment and review readiness, sizing, and cost in detail.

### Why was I recommended this Azure target?

The target is the best fit for the workload on the selected migration path. To understand detailed readiness and sizing, select **View assessment** on the migration path.

### How do I get details for servers or workloads that aren't ready for Azure?

Select **View assessment** on a migration path to open the underlying assessment, which lists readiness issues and recommended remediation.

### Does the Azure SQL recommendation logic include SQL consolidation?

No, it doesn't include SQL consolidation.

## Next steps

- [Learn more](how-to-build-a-business-case.md) about how to build a business case.
- [Learn more](how-to-view-a-business-case.md) about how to review the business case reports.
- [Learn more](concepts-business-case-calculation.md) about how costs and Azure Value Uplift are calculated.
