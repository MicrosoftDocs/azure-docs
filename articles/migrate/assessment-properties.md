---
title: Assessment Properties
description: Learn what Azure Catalyst assessment settings do and how to configure portal defaults or use Excel to update settings for individual workloads.
author: ankitsurkar06
ms.author: ankitsurkar
ms.service: azure-migrate
ms.topic: concept-article
ms.date: 12/22/2026
ms.reviewer: v-gajeronika
ms.update-cycle: 1825-days
ai-usage: ai-assisted
# Customer intent: As a cloud architect, I want to configure assessment properties for workload migration, so that I can ensure optimal resource allocation, cost management, and security compliance in Azure.
---

# General assessment properties 

Assessment settings are the preferences Azure Catalyst uses, together with discovered workload configuration and performance data, to evaluate migration readiness, recommend Azure configurations, and estimate costs. They describe how you want the assessment to model your workloads, not changes to make to the source workloads.

This article first explains the settings and their effects, then shows how to configure assessment-wide defaults in the Azure portal and override supported settings for individual workloads with Excel. General properties provide defaults for all workloads in an application or a cross-workload assessment. They also apply to individual workload assessments.

## Assessment settings

General assessment properties in Azure Catalyst help set key options for migration, like target region, sizing method, pricing preferences, and security settings. These apply across workloads and support accurate planning and cost estimation.

| **Setting Category**  | **Default Setting** | **Details** |                
|-------------------|---------|--------  |                                                     
| **Target settings**   | **Target location**         | The Azure region to which you want to migrate. Azure target configuration and cost recommendations are based on the location that you specify. |
| **Target settings**   | **Default Environment**      | The environment for the target deployments to apply pricing applicable to Production or Dev/Test. |
| **Right-Sizing**      | **Sizing criteria**          | This attribute is used for right-sizing the target recommendations. <br> Use as-is on-premises sizing if you don't want to right-size the targets and identify the targets according to your configuration for on-premises workloads. Use **performance-based** sizing to calculate compute recommendation based on CPU and memory utilization data. Use the storage recommendation based on the input/output operations per second (IOPS) and throughput of the on-premises disks.  |
| **Right-Sizing**              | **Performance history**      | Used with performance-based sizing. Performance history specifies the duration used when performance data is evaluated. |
|  **Right-Sizing**               | **Percentile utilization**   | Used with performance-based sizing. Percentile utilization specifies the percentile value of the performance sample used for rightsizing. Learn more about [sampling mechanism](target-right-sizing.md). |
|  **Right-Sizing**                 | **Comfort factor**           | This is the buffer applied during assessment. It's a multiplying factor used with performance metrics of CPU, RAM, disk, and network data for VMs. It accounts for issues like seasonal usage, short performance history, and likely increases in future usage. The comfort factor is applied irrespective of type of assessment (As-is on premises or performance based). For **performance-based** assessment, it's multiplied with utilization value of the resources, whereas for **As-is on premises** assessment it's multiplied by allocated resources. <br> The default values change. <br>  For example, a 10-core VM with 20% utilization normally results in a two-core VM. With a comfort factor of 2.0, the result is a four-core VM instead. |
| **Pricing settings**  | **Default savings option**  | Specify the savings option that you want the assessment to consider to help optimize your Azure compute cost. </br> [Azure reservations](/azure/cost-management-billing/reservations/save-compute-costs-reservations?view=migrate&preserve-view=true) (One year or three years reserved) are a good option for the most consistently running resources. </br> [Azure Savings Plan](../cost-management-billing/savings-plan/savings-plan-overview.md) (One year or three years savings plan) provide additional flexibility and automated cost optimization. </br> When you select **None**, the Azure compute cost is based on the Pay-as-you-go rate considering 730 hours as VM uptime, unless specified otherwise in VM uptime attribute.|
| |**Offer/Licensing program**| The [Azure offer](https://azure.microsoft.com/support/legal/offer-details/) in which you're enrolled. The assessment estimates the cost for that offer. Select one of the pay-as-you-go, Enterprise Agreement support, or Microsoft Customer Agreement. </br> You need to select pay-as-you-go in offer/licensing program to be able to use Reserved Instances or [Azure Savings Plan](../cost-management-billing/savings-plan/savings-plan-overview.md). When you select any savings option other than **None**, the *Discount (%)* and *VM uptime* properties aren't applicable. The monthly cost estimates are calculated by multiplying 744 hours in the VM uptime field with the hourly price of the recommended SKU. Enterprise Agreement or Microsoft Customer Agreement should be used only if you have a valid offer on your subscription.|
| |**Currency** | The billing currency for your account.| 
| |**Discount (%)** | Any subscription-specific discounts you receive on top of the Azure offer. The default setting is 0%. | 
| | **VM uptime** | The duration in days per month and hours per day for Azure VMs that won't run continuously. Cost estimates are based on that duration. The default values are 31 days per month and 24 hours per day. | 
| | **Azure Hybrid Benefit**| Specifies if you have software assurance and are eligible for [Azure Hybrid Benefit](https://azure.microsoft.com/pricing/hybrid-benefit/) to use your existing OS licenses. For Azure VM assessments, you can bring in both Windows and Linux licenses. If the setting is enabled, Azure prices for selected operating systems aren't considered for VM costing.  |
|**Security** | **Security** | Specifies if you want to assess readiness and cost for security tooling on Azure. If the setting has the default value **Yes, with Microsoft Defender for Cloud**, it assesses security readiness and costs for your Azure VM with Microsoft Defender for Cloud. | 
|**VM Security Type** | | Specifies if you want to verify readiness for **Trusted Launch Virtual Machines (TVMs)**, **Standard Virtual Machines** and **Confidential Virtual Machines (CVMs)**. By default, readiness is verified for Trusted Launch and Standard Virtual Machines. We recommend migrating eligible VMs to **Trusted Launch**, as TVMs provide enhanced security features, such as secure boot and virtual TPM. </br> For VMs requiring stronger security and compliance, you can also choose **Azure Confidential Virtual Machine (CVM)**, which provide hardware-backed memory encryption and trusted execution environments to help protect data in use. VMs that don't meet Confidential Virtual machine requirements are assigned **Standard** or **Trusted Launch** security type accordingly to ensure migration compatibility. |


### Workload-specific settings reference

Workload-specific settings refine which target configurations Azure Catalyst considers. Configure their defaults on the **Advanced** tab, or use Excel for supported per-workload overrides.

| Setting | What it does |
|---|---|
| **Preferred target** | Expresses a preference for a target service, such as SQL Managed Instance or Azure Container Apps. A no-preference value lets Azure Catalyst recommend the target. For web apps, the selected target must be covered by the assessment and the app must be ready for it. |
| **Disk type and redundancy** | Restrict the disk technologies and storage redundancy considered for server recommendations. |
| **VM series** | Restricts the VM families considered when selecting a suitable VM size. Excluding too many families can leave no suitable configuration. |
| **SQL service tier and deployment type** | Controls the SQL Managed Instance or SQL Database tiers and deployment configurations considered, such as Business Critical or an elastic pool. |
| **SQL availability and disaster recovery settings** | Captures availability intent, asynchronous commit intent, connectivity, and a disaster recovery region for SQL assessment. |
| **Database service tier and storage type** | Restricts the compute tiers or storage options considered for supported MySQL, PostgreSQL, MongoDB, and Oracle workloads. Available values differ by workload type. |
| **Container VM family** | Restricts worker node VM families for both AKS and Azure Red Hat OpenShift results. |

Support for an individual workload override varies by setting and sheet. A setting shown in the workbook might be read-only or not applicable for that workload type.

For SQL-specific settings, including optimization preference, service tiers, VM series, storage, and availability options, see [Azure SQL assessment settings](concepts-azure-sql-assessment-calculation.md#what-properties-are-used-to-create-and-customize-an-azure-sql-assessment).

## Ways to update assessment settings

You can update assessment settings in two ways:

| Method | Scope | When to use |
|---|---|---|
| **Assessment settings in the Azure portal** | Set assessment-level defaults that apply to all workloads and apps in scope, unless a supported workload-level override exists. | Use the same settings across the assessment. |
| **Workload settings in Excel** | Override supported settings for individual workloads in the same assessment. | Use different settings for workloads, such as three-year reserved instances for production SQL and pay-as-you-go pricing for development workloads. |

A workload-level override takes precedence over the assessment default for that setting. Settings without an override continue to use the assessment default. For example, overriding the savings option for one SQL instance doesn't change the savings option for other workloads or the instance's other inherited settings.

Currency, licensing program, and subscription remain assessment-level settings. You can't override them in the workbook.

## Configure assessment defaults in the portal

Use the portal when you want to set the baseline for all workloads and apps in an assessment.

### Set defaults when you create an assessment

1. Open your Azure Catalyst project in the Azure portal.
1. Under **Plan**, select **Assessments** > **Create assessment**.
1. Name the assessment, select **Add workloads**, and choose the workloads to assess. Review the selected workloads, and then select **Next**.
1. On the **General** tab, configure the target, sizing, pricing, and security properties described in [Assessment settings](#assessment-settings).
1. Select **Next** to open the **Advanced** tab.
1. Select **Edit defaults** for a workload type to configure its workload-specific defaults. Repeat for other workload types as needed.
1. Review and create the assessment.

For the complete scope-selection procedure, see [Create an application assessment](create-application-assessment.md).

### Change defaults for an existing assessment

1. Open the assessment you want to update in your Azure Catalyst project.
1. Open its assessment settings and update the applicable general or workload-specific defaults. For example, change the currency here rather than editing the currency cells in Excel.
1. Save your changes and review the recalculated assessment results.

The navigation depends on the assessment experience. For example, an individual MySQL assessment exposes **Settings** on its overview page. For the Discovery and assessment experience that exposes **Edit properties**, follow [Edit assessment properties](how-to-modify-assessment.md#edit-assessment-properties).

Changing a default doesn't replace an existing workload-level override for that setting. If a workload doesn't use the new default, check whether it has an override before changing the default again.

## Update settings for individual workloads with Excel

The workload settings workbook lets you customize an assessment without creating separate assessments for every combination of settings. An export from an application contains only that application's workloads.

### Before you start

- Have an existing assessment that contains the workloads you want to update. You can't change an existing assessment's scope. To include newly discovered workloads or otherwise change the scope, create a new assessment with the required workloads and export its settings workbook.
- Identify which workloads need different settings and what you expect to change in their recommendations or estimated costs.
- Use Excel or an editor that preserves .xlsx sheets, hidden rows, and hidden columns.
- Keep the README supplied with your export. It lists the editable columns, exact input values, workload-specific restrictions, and validation procedure for that workbook.

### Step 1: Export and keep an original copy

1. Open the assessment whose workload settings you want to change.
1. Export the workload settings package from that assessment. The downloaded .zip file contains the settings workbook and its README.
1. Extract both files.
1. Keep the untouched workbook as a reference, for example, `original.xlsx`.
1. Create a separate working copy, for example, `workload-settings-edited.xlsx`, and open that copy in Excel.

The workbook contains the current settings for workloads in the exported scope. An application export contains only that application's workloads. Import your edited workbook back into the same assessment.

### Step 2: Find the workloads and editable cells

Open the sheet for the workload type you want to change, such as **Server**, **SQL**, or **Webapps**. Each data row represents a workload. Only workload types in the exported scope have sheets; don't create missing sheets. For the complete sheet and column reference, use the README supplied with the export.

1. Read the column headers in row 1. Data starts in row 3. Row 2 is hidden and contains import keys; don't unhide or edit it.
1. Locate a workload by **Workload** and **Server**. Use **Workload id** to distinguish rows if their names are similar, but don't change the ID.
1. Use Excel filters on columns such as **Server**, **Operating system**, or **Environment** to narrow the list. When editing filtered results, select only the intended visible data cells; don't paste into a range that includes hidden rows.
1. Check the README's column reference for that sheet before editing. A visible value doesn't necessarily mean that the cell is editable.

Edit only supported calculation preferences. Leave workload identity, discovered data, global settings, and cells exported as `NA` unchanged. A setting that's editable on one sheet might be read-only on another.

### Step 3: Enter workload overrides

Change only the cells needed for your scenario. Don't change other cells. Use plain values rather than formulas, and use Excel's **Paste Special** > **Values** when copying settings.

Use the exported README for the complete list of allowed values, numeric limits, date formats, and per-sheet restrictions. It also provides the validation procedure you can use with an AI assistant. The [worked example](#example-different-pricing-for-production-and-development) shows how to apply selected settings without reproducing that reference.

When entering values:

- Use the exact workbook value, not a portal display label. For example, enter `RI3Year` for a three-year reservation and `15` for a 15% discount.
- Don't add leading or trailing spaces, units, or percent signs.
- For settings that accept multiple values, separate items with a comma and a space, such as `Premium, StandardSSD`.
- Follow the README's additional instructions for settings with dependencies, such as custom performance periods or savings options.

#### Preferred target values

Use **Preferred target** to express where you want a workload to run. Choose an accepted value for that sheet from the exported README. For example, use `SqlMI` for SQL Managed Instance or `ContainerApps` for Azure Container Apps. This column is read-only on **Server** and isn't present on **Containers**.

`AzureRecommended` means that you have no target preference and want Azure Catalyst to recommend the target. For MySQL and PostgreSQL, the corresponding no-preference values are `Azure_Flexible_server_for_MySQL` and `Azure_Flexible_server_for_PgSQL`. A SQL row initially shows the assessment's preferred targets; changing the value sets a workload preference.

On **Webapps**, only rows whose **Workload id** ends in `/webAppCompoundAssessments/{assessment}/assessedWebApps/{web app}` support a preferred target. Inspect the ID without editing it. All web apps on the same VM must have the same preferred target. Follow the colocation guidance in the exported README before updating these rows.

### Step 4: Validate and save the workbook

Before importing, compare your working copy with the original export.

1. Confirm that sheet names, headers, column order, and workload IDs are unchanged. Don't add or duplicate workload rows.
1. Check each changed cell against the allowed values for its sheet. For example, use `RI3Year`, not `RI 3 Year`, and `15`, not `15%`.
1. Review dependent settings:
   - Discount and VM uptime apply only when **Savings Plan** is `None`.
   - Performance history and percentile apply to performance-based sizing, not `AsOnPremises`.
   - A `Custom` performance period requires both timestamps, with the start before the end.
   - Windows and Linux Azure Hybrid Benefit apply only to the corresponding eligible workloads.
   - Web apps on the same VM must have the same preferred target.
1. Review any cleared cells as intentional reset requests. See [Reset workload overrides](#reset-workload-overrides) for exceptions.
1. Follow the validation procedure in the exported README. If you use an AI assistant, provide the README, the edited workbook, and the original export, and ask it to validate without modifying the files. The README contains a validator specification, not a ready-to-run validator script.
1. Fix every validation error and review every warning. Errors can cause a value or row to be rejected, skipped, or replaced by a default. Warnings can indicate accepted settings that won't have the intended effect.
1. Save the working copy as .xlsx. Don't use .csv or .xls, which don't preserve the required workbook structure. Don't password-protect or encrypt the file.

### Step 5: Import and verify the results

1. Return to the same assessment from which you exported the workbook.
1. Import the edited .xlsx file. Don't upload the downloaded .zip file.
1. Review the import result for skipped values, unsupported edits, and failed rows. An accepted file doesn't mean that every requested change was applied.
1. Open the recalculated assessment and check the workloads you changed:
   - For pricing edits, review the workload's cost estimate and savings or licensing assumptions.
   - For sizing edits, review the recommended configuration.
   - For target edits, review the selected target and readiness.
1. Check representative unchanged workloads to confirm that their settings weren't unintentionally changed.
1. If a row failed, correct the reported problem and retry. If settings changed after export or the result requests a fresh workbook, export again and reapply only your intended edits.

Keep the original export and the imported copy so you can identify which settings changed.

## Example: Different pricing for production and development

Suppose production servers run continuously, but development servers run 10 hours a day for 22 days a month. Use reservations for production and pay-as-you-go pricing for development. Leave other cells as exported.

1. Open **Server** and filter **Environment** to locate the production servers you want to change.
1. Set **Savings Plan** to `RI3Year` on those rows.
1. Change the filter to select the development servers.
1. Set **Savings Plan** to `None`, **VM uptime - Day(s) per month** to `22`, and **VM uptime - Hour(s) per day** to `10`.
1. If you need to model a subscription-specific discount for those development servers, enter a whole number in **Discount (%)**, such as `15`.
1. Remove the filter and check that only the intended rows changed.
1. Validate and import the workbook, and then review the recalculated cost estimates for both sets of servers.

| Example server | Savings Plan | VM uptime - Day(s) per month | VM uptime - Hour(s) per day | Discount (%) |
|---|---|---|---|---|
| Production server | `RI3Year` | Leave as exported; not applied | Leave as exported; not applied | Leave as exported; not applied |
| Development server | `None` | `22` | `10` | `15` |

**Environment** is discovered data; don't edit it. **Default Environment** is also read-only on **Server** and **SQL**. Part-time uptime doesn't change either field or enable Dev/Test pricing. On sheets that support **Default Environment**, such as **MySQL** and **PgSQL**, you can enter `DevTest` to apply Dev/Test pricing where available.

## Reset workload overrides

Clearing an editable cell removes that setting's workload override, so the workload inherits the assessment default. Don't clear cells just because you don't want to change them; leave them as exported.

For workload types that require a nonempty set of overrides in an imported row, including Containers, a row that maps to no overrides is left unchanged. Clearing the last override, clearing every editable cell, or copying assessment defaults into the row isn't a reliable full reset.

For Containers:

- To remove one override while retaining others, clear its cell and retain at least one other valid override in the row.
- A value you explicitly set for the workload stays set while its cell is unchanged, even if it equals the assessment default.
- To reset all Container overrides, delete the workload's `azureContainerWorkloadSettings/default` resource through the settings API, and then recompute the assessment. An empty workbook row doesn't perform this deletion. Use the reset instructions in the exported README.

After any reset, review the recalculated workload to confirm that it uses the intended assessment defaults.

## Troubleshoot workbook updates

| Problem | What to check and how to resolve it |
|---|---|
| The workbook can't be read. | Remove password protection or use a sensitivity label that doesn't encrypt the file. Save as .xlsx and upload that file, not the .zip package. |
| A value or row was skipped. | Check the import result. Verify the exact spelling and format, and confirm the setting is editable on that sheet. For example, use `RI3Year` instead of `RI 3 Year`. |
| A discount or part-time uptime didn't affect cost. | Set **Savings Plan** to `None` on a sheet that supports the setting. Reservations and savings plans don't use the discount and uptime fields. |
| A sizing edit didn't affect the recommendation. | Check **Sizing Criteria**. Performance history and percentile aren't used with `AsOnPremises`. Confirm that you edited a supported setting, not discovered data. |
| A web app didn't use the selected target. | Confirm row eligibility, assessment target coverage, and app readiness. Check that every web app on the same VM has the same preferred target. |
| A cleared row didn't reset settings. | A row that maps to no overrides can leave stored settings unchanged. Follow [Reset workload overrides](#reset-workload-overrides), including the separate full-reset procedure for Containers. |
| A Container row failed after someone changed settings. | Export a fresh workbook and reapply your intended edits. Import rejects conflicting changes rather than overwriting newer settings. |
| A Container row failed after columns were removed or values were skipped. | Start from a fresh export with all columns intact. Preserve hidden **Settings read** and **Settings snapshot** values, and fix invalid cells before retrying. These checks protect stored settings from being unintentionally cleared. |
| A workload isn't in the workbook. | Check the exported assessment or application scope. If you need a different scope, create a new assessment with the required workloads and export its settings workbook. Don't manually add workload rows. |

### Workbook requirements and limitations

- **Preserve the workbook structure.** Don't insert, delete, rename, or reorder columns or sheets, or add workload rows. Don't unhide, edit, or delete the hidden second row, which contains the column keys used during import.
- **Edit settings, not workload identity or discovered data.** Leave workload IDs, workload and server names, discovered configuration, and read-only cells unchanged. Leave cells exported as `NA` unchanged.
- **Use exact values.** Follow the input values and formats in the supplied README. Don't use formulas. Save as .xlsx without password protection or a sensitivity label that encrypts the file.
- **Review resets carefully.** Clearing an editable cell can remove its workload override so the setting inherits the assessment default. However, for some workload types, including Containers, a row that maps to no overrides is left unchanged. Clearing every editable cell isn't a reliable way to reset all settings. Follow the workload-specific reset instructions in the supplied README.
- **Keep colocated web app targets consistent.** All web apps on the same VM must have the same **Preferred target**. If their targets differ, the system selects one target for all of them, which might not match your intent. This requirement doesn't apply across different workload types on that VM, such as server and SQL workloads.
- **Check web app target eligibility.** A preferred target applies only to supported web app compound assessment rows. The assessment must cover the selected target, and the web app must be ready for it; otherwise, the app keeps its recommended target.
- **Check Container availability.** Where per-workload Container settings aren't available, the export shows assessment values without a VM family column, and the import reports Container rows as unsupported.

## Next steps

- [Review an assessment](assessment-report.md).
