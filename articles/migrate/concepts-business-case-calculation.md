---
title: Business Case in Azure Catalyst 
description: Learn what a business case in Azure Catalyst is, what reports it contains, and the core concepts and formulas that are used.
ms.topic: concept-article
ms.service: azure-migrate
ms.reviewer: v-gajeronika
ms.date: 11/09/2026
ms.custom: engagement-fy25
ms.update-cycle: 1825-days
# Customer intent: "As a business analyst, I want to create a business case for migrating to the cloud so that I can assess potential cost savings and identify the most suitable migration strategies for my organization."
---

# Business case in Azure Migrate - Azure Migrate | Microsoft Learn

Azure Catalyst helps you plan and execute migration and modernization to Azure through a centralized hub for discovery, assessment, and migration.

## What is a business case?

A *business case* helps you understand where Azure can bring the most value to your organization by estimating total cost of ownership (TCO), potential savings, and sustainability impact for your applications and workloads. Here are highlights:

- On‑premises versus Azure TCO and year‑over‑year cash flow.
- Current on-premises versus on-premises with Azure Arc TCO.
- Savings from Azure Hybrid Benefit, Extended Security Updates (ESUs) on Azure, and security and management with Defender for Cloud and Azure Monitor or Azure Update Manager.
- Oracle Database license and support cost in the on-premises TCO for discovered Oracle servers (preview).
- Long-term cost savings by moving from a capital expenditure model to an operating expenditure model by paying for only what you use.
- Azure Value Uplift: the economic value of moving to Azure, covering productivity, resiliency, and business agility.
- Total Economic Benefit (TEB): cost savings plus Azure Value Uplift.
- Sustainability insights (estimated emissions on‑premises versus Azure and year‑over‑year reductions).
- Discovery insights that summarize scope, utilization, OS/database support status, and quick wins for migration or modernization.

You can use this capability only to create business cases in public cloud regions. For Azure Government, you can use the existing assessment capability.

## What comprises a business case?

The experience organizes the business case into an **Overview** report and a set of per-path reports:

- **Overview**: A multi-strategy view that summarizes your scoped estate and compares the available migration paths side by side on cost, savings, and Azure Value Uplift. The recommended path is tailored to your selected migration preference.
- **Current on-premises vs. future**: A side-by-side TCO breakdown for a migration path, comparing current on-premises cost with future Azure cost across cost categories.
- **Migration strategies**: A per-path view that maps recommended targets to Gartner's 6R motions and shows cost and savings.
- **Azure value uplift**: The productivity, resiliency, and business-agility value of moving to Azure for a path. See [Total economic benefit and Azure Value Uplift](#total-economic-benefit-and-azure-value-uplift).
- **On-premises with Azure Arc**: Compares on-premises TCO with and without Azure Arc and summarizes Azure Arc savings and benefits.
- **Cost assumptions**: Inputs controlling target region, migration cadence and growth, savings options, comfort factor, Azure Value Uplift assumptions, and other modeling settings. See [Cost assumptions](#cost-assumptions).

> [!NOTE]
> The earlier standalone **Azure IaaS** and **Azure PaaS** pages are replaced by the unified **Migration strategies** page.

## Migration preferences in a business case

There are two types of migration preferences that you can choose when you build your business case.

| Migration strategy | Details | Assessment insights |
| --- | --- | --- |
| Modernize with platform as a service (PaaS) | You can get a PaaS preferred recommendation, which means that the logic identifies workloads best fit for PaaS targets. <br/><br/>General servers are recommended with a quick lift-and-shift recommendation to Azure infrastructure as a service (IaaS). | For SQL servers, sizing and cost comes from the *Recommended report with optimization strategy - Modernize to PaaS* from the Azure SQL assessment.<br/><br/> For web apps, sizing and cost comes from Azure App Service, Azure Container apps and Azure Kubernetes Service assessments. For general servers, sizing and cost comes from Azure virtual machine (VM) assessment.<br/><br/> All the recommendations are aggregated by using the heterogenous assessments.
| Migrate to all IaaS | You can get a quick lift-and-shift recommendation to Azure IaaS. | For SQL servers, sizing and cost comes from the *Instance to SQL Server on Azure VM* report. <br/><br/>For general servers and servers that host web apps, sizing and cost comes from an Azure VM assessment. <br/><br/> All the recommendations are aggregated by using the heterogenous assessments. |

A business case picks Azure recommendations from heterogenous assessments, and you can access the assessments directly. For more information on sizing, readiness, and Azure cost estimates, you can open the respective assessment for the applications or workloads.

> [!NOTE]
> **Oracle databases (preview)**: For discovered single-instance Oracle databases, sizing and cost come from the Oracle assessment. The PaaS path recommends Azure Database for PostgreSQL - Flexible Server where the database is ready to modernize, and the IaaS path recommends Oracle on Azure VMs. Oracle Real Application Clusters (RAC) and Oracle Exadata aren't supported in the preview. For more information, see [Oracle migration with Azure Migrate](concepts-oracle-migration.md).

> [!NOTE]
> Beyond cost, each migration strategy also shows its Azure Value Uplift, so you can weigh the broader economic benefit alongside cost and readiness. See [Total economic benefit and Azure Value Uplift](#total-economic-benefit-and-azure-value-uplift).

## Discovery sources

You can build a business case by using the following options:

- **Azure Catalyst appliance discovery or Azure Catalyst Collector-based discovery**: Use for the most accurate metadata and performance data.
- **Comma-separated value (CSV) import**: Use for a quick estimate when inventory is available as a CSV.

## Key concepts and formulas (summary)

### TCO (steady state): On-premises cost

Cost components for running on-premises servers. For TCO calculations, an annual cost is computed for the following heads.

> [!NOTE]
> The on-premises TCO is a strategy-invariant baseline. For a given estate, the tool computes the on-premises cost once. The on-premises cost is the same across every migration path, so you compare paths against a common baseline. Differences between paths come from the Azure-side cost and value, not from a changing on-premises number.

| Cost category | Category | Component | Logic |
| --- | --- | --- | --- |
| Compute | Hardware | Server hardware (host machines) | The tool calculates the total hardware acquisition cost by using a cost per core linear regression formula: Cost per core = 16.232 \* (Hyperthreaded core: memory in GB ratio) + 113.87. Hyperthreaded cores = 2 \* (cores). |
| | Software - SQL Server licensing | License cost | The tool calculates the license cost per two-core pack license pricing of 2019 Enterprise or Standard. |
| | SQL Server - ESU | License cost | The tool calculates the license cost for three years after the end of support of a SQL Server license as follows: ESU (Year 1) – 75% of the license cost.  ESU (Year 2) – 100% of the license cost.  ESU (Year 3) – 125% of the license cost. |
| | | Software Assurance | The tool calculates the Software Assurance cost per year as in settings. |
| | Software - Windows Server licensing | License cost | The tool calculates the license cost per two-core pack license pricing of Windows Server. |
| | Windows Server - ESUs | License cost | The tool calculates the license cost for three years after the end of support of a Windows Server license:  ESU (Year 1) – 75% of the license cost.  ESU (Year 2) – 100% of the license cost.  ESU (Year 3) – 125% of the license cost. |
| | | Software Assurance | The tool calculates the Software Assurance cost per year as in settings. |
| | Virtualization software for servers running in VMware environment | Virtualization software (VMware license cost) | The tool calculates the license cost based on VMware Cloud Foundation licensing. |
| | Software - Oracle Database licensing (preview) | License cost | The tool calculates the license cost for every discovered single-instance Oracle Database instance: per physical core for Enterprise Edition, and per server for Standard Edition 2. Physical cores are derived the same way as for other servers: reported cores divided by the virtual-to-physical ratio for virtual machines, and reported cores directly for physical servers. The per-core rate already includes the standard x86 core factor. Edition is taken from the instance when Oracle credentials are provided to the appliance; otherwise, Enterprise Edition is assumed. Production and non-production instances are licensed at the same rate. Shown as a separate Oracle line in the Compute breakdown. |
| | | Annual support | The tool calculates the annual support cost as a percentage of the Oracle Database license cost. |
| Storage | Storage hardware | | The tool calculates the total storage hardware acquisition cost by multiplying the total volume of storage attached to per GB cost. The default is $2 per GB. |
| | Storage maintenance | | The default is 10% of storage hardware acquisition cost. |
| | NAS / file share storage | Network-attached storage cost | For file-share workloads, the tool calculates the network-attached storage cost by using a dedicated **NAS storage cost per GB per year** setting, which you can adjust in [Cost assumptions](#cost-assumptions). |
| Network | Network hardware and software | The tool calculates the cost based on the number of cabinets and routers required. The default cost per cabinet is $906, and the default number of physical servers per cabinet is 16. | |
| | Maintenance | Maintenance | The default is 15% of network hardware and software cost. |
| Security | General servers | Server security cost | Default is $250 per year per server. This amount is multiplied with the number of servers (general servers). |
| | SQL servers | SQL protection cost | The default is $1,000 per year per server. The tool multiplies this amount by the number of servers running SQL. |
| | Oracle database servers (preview) | Database protection cost | The tool treats Oracle database servers like SQL servers. The default is $1,000 per year per server. |
| Facilities | Facilities & infrastructure | DC facilities - Lease and power | The tool calculates the facilities cost based on a colocation model, which includes space, power, and lease costs per kWh. Annual facilities cost = Total energy capacity \* Average colocation costs \* 12. (Assume that 40% of datacenter energy capacity remains unused.)  Total energy capacity = Energy consumption by current workloads/(1 - unused energy capacity). To determine energy consumption for your workloads: - Compute resources: Total physical cores \* On-premises thermal design power (TDP) (0.009 kWh per core) \* Load factor (2.00) \* On-premises power usage effectiveness (PUE) (1.80). - Storage resources: Total storage in TB \* On-premises storage power rating (10 kWh per TB) \* Conversion factor (0.0001) \* Load factor (2.00) \* On-premises PUE (1.80). |
| Labor | Labor | IT admin | DC admin cost = Number of VMs/Average number of VMs that a full-time administrator can manage \* Average hourly rate for an IT administrator \* Average yearly working hours. |
| Management | Management software licensing | System Center management software | Used for cost of the System Center management software that includes monitoring, hardware and VM provisioning, automation, backup, and configuration management capabilities. The tool adds the cost of System Center management software when it identifies the System Center agents on any of the discovered resources. This amount applies only to scenarios related to Windows Server and SQL Server and includes Software Assurance. |
| | | Other management software | This amount is the cost of the management software for partner management products. |
| | Management cost other than software | Monitoring cost | Specify costs other than monitoring software. The default is $145 per year per server. The tool multiplies this amount by the number of servers. The default used is the cost associated with a monitoring administrator. |
| | | Patch management cost | Specify costs other than patch management software. The default is $145 per year per server. The tool multiplies this amount by the number of servers. The default is the cost associated with a patch management administrator. |
| | | Backup cost | There are two components for backup cost. The default backup admin cost is $145 per server. Backup cost on-premises also includes a per-GB backup cost as $0.022 per GB. Backup costs apply only to product servers. |

### TCO (steady state): Azure cost

| Cost category | Category | Component | Logic |
| --- | --- | --- | --- |
| Compute | Compute (IaaS) | Azure VMs, SQL Server on Azure VMs | Compute cost (with Azure Hybrid Benefit) from Azure VM assessment. Compute cost (with Azure Hybrid Benefit) from Azure SQL assessment. |
| | Compute (PaaS) | Azure SQL Managed Instance or Azure SQL Database | Compute cost (with Azure Hybrid Benefit) from Azure SQL assessment. |
| | Compute (PaaS) | Azure App Service or Azure Kubernetes Service | Plan cost from Azure App Service or node pool cost from Azure Kubernetes Service. |
| | Compute (PaaS) | Azure Database for PostgreSQL - Flexible Server (Oracle modernization, preview) | Compute cost from the Oracle assessment for Oracle databases recommended for Azure Database for PostgreSQL. |
| | Compute (IaaS) | Oracle on Azure VMs (preview) | Compute cost from the Oracle assessment for Oracle databases recommended to rehost on Azure VMs. |
| Storage | Storage (IaaS) | Azure VM - Managed disks, Server on Azure VM - Managed disks | Storage cost from Azure VM assessment/Azure SQL assessment. |
| | Storage (PaaS) | Azure SQL Managed Instance or Azure SQL Database - Managed disks | Storage cost from Azure SQL assessment. |
| | Storage (file shares) | Azure NetApp Files | For network-attached storage and file-share workloads, storage cost is based on Azure NetApp Files. |
| Network | Network hardware and software | Network equipment (cabinets, switches, routers, and load balancers) and software | As an industry standard and used by sellers in business cases, it's a percentage of compute and storage cost. Default is 10% of storage and compute cost. |
| | Maintenance | Maintenance | The default is 15% of network hardware and software cost. |
| Security | Server security cost | Defender for Servers | For servers recommended for Azure VM, if they're ready to run Defender for Servers, the Defender for Servers (Plan 2) cost per server for that region is added. |
| | SQL security cost | Defender for SQL | If SQL Server instances and databases that are recommended for SQL Server on Azure VMs, Azure SQL Managed Instance, or Azure SQL Database are ready to run Defender for SQL, the Defender for SQL per SQL Server instance for that region is added. For databases recommended to Azure SQL Database, cost is rolled up at instance level. |
| | Azure App Service security cost | Defender for App Service | For web apps recommended for App Service or App Service containers, the Defender for App Service cost for that region is added. |
| Facilities | Facilities & infrastructure | DC facilities - Lease and power | Facilities cost isn't applicable for Azure cost. |
| Labor | Labor | IT admin | DC admin cost = number of VMs/average number of VMs that a full-time administrator can manage \* 730 \* 12. |
| Management | Azure management services | Azure Monitor, Azure Backup, and Azure Update Manager | Azure Monitor costs for each server are according to the listed price in the region. The costs also assume log ingestion for the guest operating system and that one custom application is enabled for the server. The total for logs data is 3 GB per month.  Azure Backup cost for each server per month is dynamically estimated based on the [Azure Backup Pricing](/en-us/azure/backup/azure-backup-pricing), which includes a protected instance fee, snapshot storage, and recovery services vault storage.  Azure Update Manager is free for Azure servers. |
| Azure Arc setting | | | For your on-premises servers, this setting assumes that you enabled all of your servers for Azure Arc at the beginning of the migration journey. It also assumes that you'll migrate them to Azure over time. Azure Arc helps you manage your Azure estate and remaining on-premises estate through a single pane during migration and post-migration. |

### TCO (steady state): On-premises with Azure Arc cost

| Cost category | Category | Component | Logic |
| --- | --- | --- | --- |
| Compute and licensing | Hardware and licenses | Server hardware (host machines) and licenses | Estimated as a sum of total server hardware acquisition cost + software cost (Windows license + SQL license + virtualization software cost) + maintenance cost.  Total hardware acquisition cost is calculated by using a cost per core linear regression formula.  SQL license cost assumes the pay-as-you-go model through Azure Arc-enabled SQL Server. The cost model also assumes payment for ESU licenses for Windows Server and SQL Server through Azure by using ESUs enabled by Azure Arc. |
| Storage | Storage hardware | | Estimated as a sum of total storage hardware acquisition cost + software maintenance cost.  Total storage hardware acquisition cost = Total volume of storage attached to VMs (across all machines) \* Cost per GB per month \* 12. You can customize the cost per GB in the assumptions, as you can for the current on-premises storage cost. |
| Network | Network hardware and software | Network equipment (such as cabinets, switches, routers, and load balancers) and software. | Estimated as a sum of total network hardware and software cost + network maintenance cost. Total network hardware and software cost defaults to 10% \* (compute and licensing + storage cost). Customize the cost in the assumptions. Network maintenance cost defaults to 15% \* (total network hardware and software cost). Customize the cost in the assumptions. Same as current on-premises networking cost. |
| Security | General servers | Server security cost | Estimated as the sum of the total protection cost for general servers and SQL workloads by using Defender for Cloud through Azure Arc. Defender for Cloud Servers Plan 2 is assumed for servers. Defender for SQL on Azure-connected databases is assumed for SQL Server. |
| Facilities | Facilities and infrastructure | DC facilities - Lease and power | The facilities cost is based on a colocation model, which includes space, power, and lease costs per kWh. Annual facilities cost = Total energy capacity \* Average colocation costs \* 12. (Assume 40% of datacenter energy capacity remains unused.)  Total energy capacity = Energy consumption by current workloads/(1 - unused energy capacity). To determine energy consumption for your workloads: - Compute resources: Total physical cores \* On-premises TDP (0.009 kWh per core) \* Load factor (2.00) \* On-premises PUE (1.80).- Storage resources: Total storage in TB \* On-premises storage power rating (10 kWh per TB) \* Conversion factor (0.0001) \* Load factor (2.00) \* On-premises PUE (1.80). |
| Labor | Labor | IT admin | Same as current on-premises labor cost. |
| Management | Management software licensing | System Center or other management software | Estimated as sum of total management cost for general servers. This amount includes monitoring and patching. The cost model assumes patching is free through Azure Update Manager because Defender for Cloud Servers Plan 2 includes it. Monitoring cost is calculated per day based on log storage and alerts and multiplied \* 365. The cost is estimated as 70% of on-premises management labor cost by default. The assumption is that 30% of labor effects could be redirected to other high-impact projects for the company because of productivity improvements. You can customize labor costs in the Azure Arc setting under Azure cost assumptions. |

### Year-over-year costs (current state): On-premises cost

| Component | Year 0 | Year 1 | Year 2 | Year 3 | Year 4 |
| --- | --- | --- | --- | --- | --- |
| Capital expense (CAPEX) | Total CAPEX (A) | Y1 CAPEX = Total CAPEX (A) \* (1+server growth rate%) | Y2 CAPEX = Y1 CAPEX (A) \* (1+server growth rate%) | Y3 CAPEX = Y2 CAPEX (A) \* (1+server growth rate%) | Y4 CAPEX = Y3 CAPEX (A) \* (1+server growth rate%) |
| OPEX | Total OPEX (B) | Y1 OPEX = Total OPEX (B) \* (1+server growth rate%) | Y2 OPEX = Y1 OPEX (B) \* (1+server growth rate%) | Y3 OPEX = Y2 OPEX (B) \* (1+server growth rate%) | Y4 OPEX = Y3 OPEX (B) \* (1+server growth rate%) |
| Status quo cash flow | Y0 cash flow = Total CAPEX (A) + Total OPEX (B) | Y1 cash flow = Y1 CAPEX+ Y1 OPEX | Y2 cash flow = Y2 CAPEX + Y2 OPEX | Y3 cash flow = Y3 CAPEX (A) + Y3 OPEX (B) | Y4 cash flow = Y4 CAPEX (A) + Y4 OPEX (B) |

#### Year over year (current state): CAPEX (A) costs

| Component | Subcomponent | Assumptions | Azure retained |
| --- | --- | --- | --- |
| Server depreciation | (Total server hardware acquisition cost)/(Depreciable life) | Depreciable life = 4 years | |
| Storage depreciation | (Total storage hardware acquisition cost)/(Depreciable life) | Depreciable life = 4 years | |
| Fit out and networking equipment | (Total network hardware acquisition cost)/(Depreciable life) | Depreciable life = 5 years | |
| License amortization | (Virtualization cost + Windows Server + SQL Server + Oracle Database + Linux OS)/(Depreciable life) | Depreciable life = 5 years | VMware licenses aren't retained. Windows, SQL, and Hyper-V management software licenses are retained based on Azure Hybrid Benefit option in Azure. |

#### Year over year (current state): OPEX (B) costs

| Component | Subcomponent | Assumptions | Azure retained |
| --- | --- | --- | --- |
| Network maintenance | Per year | | |
| Storage maintenance | Per year | Power draw per server. Average price per kW per month based on location. | |
| License support | License support cost for virtualization + Windows Server + SQL Server + Oracle Database + Linux OS + Windows Server ESU + SQL Server ESU | | VMware licenses aren't retained. Windows, SQL, and Hyper-V management software licenses are retained based on Azure Hybrid Benefit option in Azure. |
| Security | Per year | Per server, annual security/protection cost. | |
| Datacenter admin cost | Number of people \* hourly cost \* 730 hours | Cost per hour based on location. | |

## Total economic benefit and Azure Value Uplift

Azure Value Uplift captures the economic value of moving to Azure that doesn't appear on the infrastructure bill. It's calculated per application and summed to each migration path, across three pillars: productivity, resiliency, and business agility. Combined with cost savings, it gives the total economic benefit (TEB) for a path:

Total economic benefit (TEB) = Cost savings + Azure Value Uplift

Value is expressed as a risk-adjusted net present value (NPV). The rates behind each pillar are defaults that you can adjust in [Cost assumptions](#cost-assumptions).

### Value pillars

**Productivity** captures administrator efficiency, developer productivity, and operations offload. It's component-weighted across the compute and database tiers and recaptured at a configurable rate:

Productivity value = (Administrator efficiency + Developer productivity + Operations offload) x Recapture rate

Administrator efficiency and operations offload scale with the workload count and the path's uplift percentage, and developer productivity applies to modernization paths.

**Resiliency** captures downtime hours avoided and incidents avoided, valued at the application's criticality tier:

Resiliency value = (Downtime hours avoided x Criticality-tier downtime rate) + (Incidents avoided x Incident cost)

Downtime hours avoided and incidents avoided are derived from the on-premises availability baseline and the target's reduction percentage, where infrastructure and PaaS targets use different reduction rates.

**Business agility** captures earlier delivery, valued at the cost of delay:

Business agility value = Earlier delivery (months) x Criticality-tier value of delay per month

Earlier delivery varies by migration path. Business agility is recognized one time in Year 0 and amortized across the NPV horizon.

### Risk adjustment and NPV

Each pillar's value is risk-adjusted by a pillar-specific factor, then discounted to a net present value over the finance horizon at the weighted average cost of capital (WACC):

Pillar NPV = Sum over years of (Risk-adjusted pillar value in year) / (1 + WACC) ^ year

You can configure the risk-adjustment factors, WACC, and finance horizon in **Cost assumptions**.

### Criticality tiers

Resiliency and business agility scale with the application's business criticality. Each criticality tier (for example, low, medium, high, and mission critical) sets the downtime rate, the value of delay per month, the expected number of incidents, and the incident cost used in the pillar formulas. You can adjust the tier values in **Cost assumptions**.

### Per-path uplift defaults

Uplift percentages and earlier-delivery months depend on the target. The following table shows the defaults. You can adjust all of them in **Cost assumptions**.

| Target | Administrator uplift | Developer uplift | Operations uplift | Earlier delivery |
| --- | --- | --- | --- | --- |
| Rehost (Azure VMs) | 20% | – | – | 0.25 month |
| Azure App Service | 50% | 20% | 15% | 1.0 month |
| Azure Kubernetes Service | 40% | 15% | 10% | 0.8 month |
| Azure SQL Managed Instance or Azure SQL Database | 30% | 10% | 20% | 0.5 month |
| Azure Database for PostgreSQL - Flexible Server | 30% | 10% | 20% | 0.5 month |
| Azure NetApp Files and other file storage | 25% | ? | 15% | ? |

> [!NOTE]
> Developer productivity and most business agility come from modernization. Applications that only rehost to Azure VMs show little or no developer productivity uplift by design.

### Landing zone cost is an Azure cost, not a benefit

Landing zone infrastructure, such as Azure Key Vault, private endpoints, Azure Bastion, and DNS, is included in the Azure cost. It isn't counted as a benefit, and Azure Value Uplift doesn't offset or hide it inside the Azure cost. Azure Value Uplift is reported separately and added to cost savings to give the total economic benefit, so the Azure cost stays a true reflection of what you pay.

## Sustainability insights: Lower emissions with Azure

The sustainability benefits capability is now embedded in the Azure Catalyst business case. It empowers IT, finance, and sustainability teams to:

- Estimate on-premises emissions (in MtCO₂e) by using a standardized methodology considering compute, storage, power usage, and geographic carbon intensity.
- Compare against Azure emissions calculated by using the Microsoft internally validated carbon rate cards for each product and region.
- Visualize year-over-year reduction as workloads migrate from on-premises to Azure.
- Align cross-functional stakeholders by presenting both economic and environmental benefits in one unified view.

The method to calculate these emissions is explained in the following table.

| Category | Component | Logic |
| --- | --- | --- |
| On-premises emissions | Scope 1 emissions | Scope 1 includes emissions from on-premises generators that use fossil fuels.  Scope 1 emissions (MtCO₂e) = Number of generators (1) \* Average usage hours (2 hours per year) \* Fuel consumption (0.4 L/hp hour) \* Power output (1,000 hp) \* Fuel emission factor (0.002 MtCO2e/L) \* Power alignment factor. |
| | Scope 2 emissions – Compute emissions + Storage emissions | Scope 2 includes indirect emissions from the electricity used by physical servers.  Scope 2 compute emissions (MtCO2e) = Total cores count \* Hours in a year \* On-premises TDP (0.009 kWh per core) \* On-premises PUE (1.8) \* On-premises carbon intensity (based on region) \* (1-% Power from renewable sources).  Scope 2 storage emissions (MtCO2e) = Total storage capacity (TB) \* On-premises storage power rating (10 kWh/year per TB) \* On-premises PUE (1.8) \* On-premises carbon intensity (based on region) \* (1-% Power from renewable sources).  These calculations use the market view for emissions. To calculate location view, follow the same steps but skip the adjustment for renewable energy. |
| | Scope 3 emissions | Scope 3 accounts for emissions embedded in the manufacture, transport, and end of life of physical servers.  Scope 3 compute emissions (MtCO2e) – Total physical servers \* {Manufacturing share of total emissions (18.2%) + Transport share of total emissions (0.1%) + End-of-life share of total emissions (0.5%)}.  Scope 3 storage emissions (MtCO2e) – Total storage (in TB) \* {Manufacturing share of total emissions (58 MtCO2e) + Transport share of total emissions (2 MtCO2e) + End-of-life share of total emissions (1 MtCO2e)}. |
| Azure emissions | Scope 1, Scope 2, and Scope 3 | Azure emissions are powered by Microsoft's carbon rate card. For more information, see [Calculation methodology](/en-us/industry/sustainability/sustainability-data-solutions-fabric/azure-emissions-insights-calculation-methodology). The calculation methodology ensures consistency and transparency across the Microsoft sustainability offerings. |

### On-premises with Azure Arc and Azure (future state)

When you create a business case, by default, servers that remain on-premises are assumed to be Azure Arc-enabled. You can disable Azure Arc calculation by editing Azure cost assumptions.

| Component | Year 0 | Year 1 | Year 2 | Year 3 | Methodology |
| --- | --- | --- | --- | --- | --- |
| Estate migrated per year | 0% | 20% | 50% | 100% | User input |

> [!NOTE]
> Servers remaining on-premises are assumed to be Azure Arc-enabled. When you create a business case, by default, servers that remain on-premises are assumed to be Azure Arc-enabled. You can disable Azure Arc calculation by editing Azure cost assumptions.

#### Future state: CAPEX and OPEX

| Component | Methodology |
| --- | --- |
| CAPEX | Year n CAPEX = (100 - estimated migration % for the year) \* Year n CAPEX in current state. |
| OPEX | Year n OPEX = (estimated migration % for the year) \* Total Azure TCO \* (1 + infrastructure growth rate %) + (100 - estimated migration % for the year) \* Year n OPEX in current state. |
| Future state cash flow | Sum of CAPEX and OPEX per year. |
| Annual net present value (NPV) | NPV per year = (Year n cash flow) / (1 + weighted average cost of capital)^n.  Weighted average cost of capital defaults to 7%. You can customize it in the assumptions. |
| Future state NPV | Sum of annual NPV. |

## Cost assumptions

Use the Cost assumptions experience to tune the assumptions that calculate the on-premises and Azure costs in a business case. It replaces the earlier On-premises settings experience. Keep the defaults or change them to reflect your environment. Changes are shared across all migration paths and recompute every path when you save.

The experience organizes the assumptions into tabs: Compute, Storage, Network, Labor, Security, Management, Facilities, Azure Arc, Financial, and Azure Value Uplift.

:::image type="content" source="media/concepts-business-case-calculation/cost-assumptions.png" alt-text="Screenshot of the Cost assumptions pane showing the Compute tab with hardware, SQL Server, and Oracle Database licensing assumptions." lightbox="media/concepts-business-case-calculation/cost-assumptions.png":::

### On-premises and Azure cost assumptions

| Setting | Purpose |
| --- | --- |
| Target region | The Azure region used for pricing. |
| Currency | The reporting currency. |
| Azure Hybrid Benefit | Applies your existing Windows Server and SQL Server licenses to reduce Azure compute cost. |
| Extended Security Updates (ESUs) | Includes ESU cost for out-of-support Windows Server and SQL Server. |
| Savings options | Applies 1-year or 3-year reserved instance or Azure savings plan pricing to eligible compute. |
| Comfort factor | A buffer applied to utilization when sizing Azure targets, to allow headroom. |
| Growth rate | Year-over-year infrastructure growth applied to cash flow. |
| Migration cadence | The percentage of the estate assumed migrated each year. |
| Azure Arc | Whether servers that remain on-premises are modeled as Azure Arc-enabled, and the related management and labor assumptions. |
| NAS storage cost per GB per year | The rate used to cost on-premises network-attached and file-share storage. |
| Oracle Database licensing (preview) | On the **Compute** tab, under **Software - Oracle Database licensing**: **Enterprise license cost per core (USD)**, **Standard Edition 2 license cost per server (USD)**, and **Annual support cost (%)**. Default rates are based on Oracle's public licence pricing. Replace them with your negotiated pricing to reflect your contract. |
| Weighted average cost of capital (WACC) | The discount rate used for NPV. The default is 7%. |
| Finance horizon | The number of years modeled. |


### Azure Value Uplift assumptions

The **Azure Value Uplift** tab exposes the levers behind the value model:

- **Financial**: WACC, discount rate, and finance horizon.
- **Resiliency**: Downtime cost per hour, incident cost, criticality tiers, and industry overrides.
- **Productivity**: Administrator efficiency, operations offload, and developer productivity assumptions, and the recapture rate.
- **Business agility**: Earlier-delivery values and cost-of-delay assumptions.
- **Benchmark selection**: Industry benchmark overrides.

## Glossary

| Term | Details |
| --- | --- |
| Business case | A business case provides justification for a go/no go for a project. It evaluates the benefit, cost, and risk of alternative options and provides a rationale for the preferred solution. |
| Total cost of ownership | TCO is a financial estimate to help companies precisely calculate the economic impact during the whole life cycle of IT projects. |
| Total economic benefit (TEB) | The sum of cost savings and Azure Value Uplift for a migration path. |
| Azure Value Uplift | The economic value of moving to Azure that doesn't appear on the infrastructure bill, quantified across productivity, resiliency, and business agility as a risk-adjusted net present value. |
| Landing zone | The Azure platform infrastructure, such as Key Vault, private endpoints, Azure Bastion, and DNS, needed to run migrated workloads. It's modeled as an Azure cost, not a benefit. |
| Comfort factor | A buffer applied to observed utilization when sizing Azure targets, to allow headroom. |
| Return on investment (ROI) | A project's expected return in percentage terms. ROI is calculated by dividing net benefits (benefits less costs) by costs. |
| Cash flow statement | It explains how much cash went out and in the door for a business. |
| Net cash flow | It's the difference between the money coming in and the money coming out of your business for a specific period. |
| Net present value | The present or current value of (discounted) future net cash flows given an interest rate (the discount rate). A positive project NPV normally indicates that the investment should be made unless other projects have higher NPVs. |
| Payback period | The break-even point for an investment. It's the point in time at which net benefits (benefits minus costs) equal initial investment or cost. |
| Capital expense (CAPEX) | Upfront investments in assets that are capitalized and put into the balance sheet. |
| Operating expense (OPEX) | Running expenses of a business. |
| Defender for Cloud | To learn more about Defender for Cloud, see [Microsoft Defender for Cloud](https://www.microsoft.com/security/business/cloud-security/microsoft-defender-cloud). |

## Next steps

- [Build a business case](how-to-build-a-business-case.md)
- [Review a business case](how-to-view-a-business-case.md)
- [Business case FAQ](common-questions-business-case.md).
