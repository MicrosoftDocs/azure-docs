---
title: Change analysis in Azure Enclave
description: Review recent changes to Azure Enclave resources in the Azure portal, including when each change happened and who made it.
author: jadean-msft
ms.author: jadean
ms.topic: how-to
ms.service: azure-enclave
ai-usage: ai-assisted
ms.date: 12/28/2026
---

# Change analysis in Azure Enclave

Change analysis shows the recent changes to an Azure Enclave resource in the Azure portal. Use it to troubleshoot problems by finding out what changed, when it changed, and who made the change, without leaving the resource. The information comes from [Azure Resource Graph resource changes](/azure/governance/resource-graph/changes/get-resource-changes).

> [!NOTE]
> Change analysis is rolling out. If you don't see **Change analysis** under **Monitoring**, it isn't available in your environment yet.

## Prerequisites

- Read access to the community, enclave, or workload that you want to review.

## View changes

1. Sign in to the [Azure portal](https://portal.azure.com).
1. Go to a community, enclave, or workload.
1. In the resource menu, under **Monitoring**, select **Change analysis**.

The page shows changes from the last two weeks. To change the period, select **Time range**, and then choose the last hour, 6 hours, 24 hours, week, or 2 weeks.

[ ![Screenshot showing change analysis for a community with a time range filter and a list of changes by time, type, user, and client.](./media/change-analysis-community.png) ](./media/change-analysis-community.png#lightbox)

## Understand the results

| Column | Description |
|--------|-------------|
| **Timestamp** | When the change happened. |
| **Change type** | The kind of change, such as **Create** or **Update**. |
| **Changes** | Select **Resource updated** to compare the resource before and after the change. |
| **Changed by** | The user or application that made the change. |
| **Client type** | The client that made the change, such as **Azure Portal**. The value is **Unspecified** when the client isn't recorded. |

## Considerations

- Change analysis lists changes to the selected resource only. It doesn't include changes to child resources or to resources in managed resource groups. To review those changes, open the resource or [query Azure Resource Graph](/azure/governance/resource-graph/changes/get-resource-changes).
- Azure Resource Graph keeps resource change data for 14 days.

## Related content

- [Observability in Azure Enclave](./observability.md)
- [Resource topology in Azure Enclave](./resource-topology.md)
