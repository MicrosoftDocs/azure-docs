---
title: How Azure applies centrally assigned SQL licenses to hourly usage
description: This article provides a detailed explanation about how Azure applies centrally assigned SQL licenses to hourly usage with Azure Hybrid Benefit.
author: pri-mittal
ms.author: primittal
ms.date: 12/02/2026
ms.topic: concept-article
ms.service: cost-management-billing
ms.subservice: azure-hybrid-benefit
ms.reviewer: primittal
---

# How Azure applies centrally assigned SQL licenses to hourly usage

This article provides details about how centrally managing Azure Hybrid Benefit for SQL Server works. The process starts with an administrator assigning licenses to subscription or a billing account scope.

Each resource reports its usage once an hour using the appropriate full price or pay-as-you-go meters. Internally in Azure, the Usage Application engine evaluates the available normalized cores (NCs) and applies them for that hour. For a given hour of vCore resource consumption, the pay-as-you-go meters are switched to the corresponding Azure Hybrid Benefit meter with a zero ($0) price if there's enough unutilized NCs in the selected scope.

## Scope changes and resource-level Azure Hybrid Benefit

If a subscription selected as the scope of a SQL Server license assignment is deleted or moved to another billing scope, the license assignment automatically changes to **Shared** scope. The assigned licenses can then apply to eligible SQL usage across all subscriptions in the billing account.

> [!IMPORTANT]
> Centrally managed Azure Hybrid Benefit overrides resource-level Azure Hybrid Benefit settings for eligible SQL resources in the selected scope. When a license assignment uses shared scope, this override applies across all subscriptions in the billing account. Resource-level settings don't provide additional coverage on top of centrally assigned licenses.
>
> Assign enough qualifying SQL Server licenses centrally for the total eligible SQL usage you want to cover across all subscriptions in the scope, including resources that previously used resource-level Azure Hybrid Benefit. Any usage beyond the centrally assigned license quantity is billed at the appropriate pay-as-you-go rate.

For help determining license quantities, see [Check how many SQL licenses you use before transition](transition-existing.md#check-how-many-sql-licenses-you-use-before-transition).

## License discount 

The following diagram shows the discounting process when there's enough unutilized NCs to discount the entire vCore consumption by all the SQL resources for the hour.

>[!NOTE]
> Although the Hyperscale service tier is shown in the diagram, it's no longer available to receive the Azure Hybrid Benefit discount for new Hyperscale databases. Existing Hyperscale single databases with provisioned compute can continue to use Azure Hybrid Benefits to save on compute costs.

Prices shown in the following image are only examples.

:::image type="content" source="./media/manage-licenses-centrally/fully-discounted-consumption.svg" alt-text="Diagram showing fully discounted vCore consumption." border="false" lightbox="./media/manage-licenses-centrally/fully-discounted-consumption.svg":::


When the vCore consumption by the SQL resources in the scope exceeds the number of unutilized NCs, the excess vCore consumption is billed using the appropriate pay-as-you-go meter. The following diagram shows the discounting process when the vCore consumption exceeds the number of unutilized NCs.

Prices shown in the following image are only examples.

:::image type="content" source="./media/manage-licenses-centrally/partially-discounted-consumption.svg" alt-text="Diagram showing partially discounted consumption." border="false" lightbox="./media/manage-licenses-centrally/partially-discounted-consumption.svg":::

The Azure SQL resources covered by the assigned Core licenses can vary from hour to hour. The variance depends on what resources run and in what order the automated system processes their usage. However, the system ensures the maximum usage of the assigned SQL licenses in the selected scope. You can monitor the usage using Cost Management. For more information, see [How to track assigned license usage](create-sql-license-assignments.md#track-assigned-license-use).

The following diagram shows how the assigned SQL Server licenses apply over time to get the maximum Azure Hybrid Benefit allocation.

:::image type="content" source="./media/manage-licenses-centrally/ncl-utilization-over-time.png" alt-text="Diagram showing NC use over time." border="false" lightbox="./media/manage-licenses-centrally/ncl-utilization-over-time.png":::

## Related content

- Review the [Centrally managed Azure Hybrid Benefit FAQ](faq-azure-hybrid-benefit-scope.yml).
- Learn about how to [transition from existing Azure Hybrid Benefit experience](transition-existing.md).
