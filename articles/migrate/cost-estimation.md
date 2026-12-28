--- 
title: Cost estimation of assessments in Azure Catalyst  
description: Learn about cost estimation in assessments in Azure Catalyst  
author: ankitsurkar06
ms.service: azure-migrate 
ms.topic: concept-article 
ms.date: 12/24/2026
ai-usage: ai-assisted
ms.reviewer: v-gajeronika
ms.custom: engagement-fy24
ms.update-cycle: 1825-days
# Customer intent: As a cloud architect, I want to estimate hosting costs for Azure migrations using assessment data, so that I can make informed decisions about resource allocation and budgeting in the transition to cloud infrastructure.
---

# Cost estimation of Assessment in Azure Catalyst

Azure Catalyst assessments provide you with an estimated cost of hosting the recommended targets on Azure. These costs are identified for each right-sized target on Azure. 

> [!NOTE]
> The cost estimates are dependent on the rates in the specified region, any applicable offers, and the licensing program selected by you. 

This article describes Azure Catalyst assessments, which estimate hosting costs for recommended targets on Azure, based on region rates, applicable offers, and selected licensing programs.

## Pricing settings 

The following assessment attributes affect your cost estimates: 

| **Setting** | **Details** |
| --- | ---  |
| **Savings options (compute)** | Specify the savings option that you want the assessment to consider to help optimize your Azure compute cost. </br> [Azure reservations](../cost-management-billing/reservations/save-compute-costs-reservations.md) (one year or three years reserved) are a good option for the most consistently running resources. </br> [Azure Savings Plan](../cost-management-billing/savings-plan/savings-plan-overview.md) (one year or three years savings plan) provide additional flexibility and automated cost optimization. </br> Savings options other than **None** require **Program/offer** to be **Pay-as-you-go** and are available with **Environment type** set to either **Production** or **Dev/Test**. When you select a savings option, **Discount (%)** and **VM uptime** aren't applicable, and monthly compute costs use 744 hours at the recommended SKU's hourly price. When you select **None**, compute costs use the selected program/offer and VM uptime. |
| **Program/offer** | Select **Pay-as-you-go**, **Enterprise Agreement (EA)**, or **Microsoft Customer Agreement (MCA)**. The assessment estimates compute and disk costs by using the selected program's prices, including negotiated EA disk prices. |
| **Environment type** | Select **Production** or **Dev/Test** separately from **Program/offer**. Dev/Test is an environment type, not an offer. |
|**Currency** | The billing currency for your account.| 
| **Discount (%)** | A custom discount applied to compute and disk costs when enabled. The default is 0%. This field is available only with **Pay-as-you-go** and savings options set to **None**. It's disabled for **EA** and **MCA**, and when a savings option is selected. |
| **VM uptime** | The duration in days per month and hours per day for Azure VMs that won't run continuously. Cost estimates are based on that duration. The default values are 31 days per month and 24 hours per day. | 
| **Azure Hybrid Benefit** | Specifies whether you have software assurance and are eligible for [Azure Hybrid Benefit](https://azure.microsoft.com/pricing/hybrid-use-benefit/) to use your existing OS licenses. For Azure VM assessments, you can bring in both Windows and Linux licenses. If the setting is enabled, Azure prices for selected operating systems aren't considered for VM costing. | 

## Storage costing

Disk cost estimates use the selected **Program/offer**, including negotiated EA disk prices, and any applicable **Discount (%)**. The custom discount applies only when the field is enabled under the rules in [Pricing settings](#pricing-settings).

## Dev/Test environment costing

For workloads identified as Dev/Test environments, the target cost estimates include only infrastructure costs. License costs for Windows and SQL are excluded, as these workloads can run with Visual Studio subscriptions where the licenses aren't charged separately. This applies to Azure VM and Azure SQL targets. This benefit helps customers accurately reflect reduced costs for non-production environments, and the assessment clearly calls it out for correct cost calculations.

## Retained and retired server costing

For servers that are marked as retained or retired, the Azure cost is currently shown as $0, as these servers aren't migrating to Azure. Azure Arc is available at no additional cost for retained servers. However, Azure Arc management costs may apply based on the management services availed by the customer.

## Next steps 

- [Create an application assessment](create-application-assessment.md) to analyze the cost of migrating your workloads to Azure.
- Learn about discovering servers running in [VMware](./tutorial-discover-vmware.md) and [Hyper-V](./tutorial-discover-hyper-v.md) environment, and [physical servers](./tutorial-discover-physical.md).
