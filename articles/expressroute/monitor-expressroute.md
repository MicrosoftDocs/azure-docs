---
title: Monitor Azure ExpressRoute
description: Start here to learn how to monitor Azure ExpressRoute by using Azure Monitor. This article includes links to other resources.
ms.date: 07/27/2026
ms.custom: horz-monitor, subject-monitoring, FY 23 content-maintenance
ms.topic: concept-article
author: diberry
ms.author: diberry
ms.service: azure-expressroute
# Customer intent: "As a network administrator, I want to monitor Azure ExpressRoute metrics and logs, so that I can ensure optimal performance and troubleshoot connectivity issues effectively."
---

# Monitor Azure ExpressRoute

[!INCLUDE [horz-monitor-intro](~/reusable-content/ce-skilling/azure/includes/azure-monitor/horizontals/horz-monitor-intro.md)]

[!INCLUDE [horz-monitor-insights](~/reusable-content/ce-skilling/azure/includes/azure-monitor/horizontals/horz-monitor-insights.md)]

ExpressRoute uses Network insights to provide a detailed topology mapping of all ExpressRoute components, such as peerings, connections, and gateways, in relation to one another. Network insights for ExpressRoute also have a preloaded metrics dashboard for availability, throughput, packet drops, and gateway metrics. For more information, see [Azure ExpressRoute Insights using Networking Insights](expressroute-network-insights.md).

[!INCLUDE [horz-monitor-resource-types](~/reusable-content/ce-skilling/azure/includes/azure-monitor/horizontals/horz-monitor-resource-types.md)]
For more information about the resource types for ExpressRoute, see [Azure ExpressRoute monitoring data reference](monitor-expressroute-reference.md).

[!INCLUDE [horz-monitor-data-storage](~/reusable-content/ce-skilling/azure/includes/azure-monitor/horizontals/horz-monitor-data-storage.md)]

Resource logs aren't collected and stored until you create a diagnostic setting and route them to one or more locations.

See [Create diagnostic setting to collect platform logs and metrics in Azure](/azure/azure-monitor/essentials/diagnostic-settings) for the detailed process for creating a diagnostic setting by using the Azure portal, CLI, or PowerShell. When you create a diagnostic setting, specify which categories of logs to collect. The categories for *Azure ExpressRoute* are listed in [Azure ExpressRoute monitoring data reference](monitor-expressroute-reference.md#resource-logs).

> [!IMPORTANT]
> Enabling these settings requires additional Azure services, such as a storage account, event hub, or Log Analytics, which might increase your cost. To calculate an estimated cost, visit the [Azure pricing calculator](https://azure.microsoft.com/pricing/calculator).

[!INCLUDE [horz-monitor-platform-metrics](~/reusable-content/ce-skilling/azure/includes/azure-monitor/horizontals/horz-monitor-platform-metrics.md)]

For a list of available metrics for ExpressRoute, see [Azure ExpressRoute monitoring data reference](monitor-expressroute-reference.md#metrics).

> [!NOTE]
> Don't use **Classic Metrics**.
>

## Analyzing metrics

You can analyze metrics for *Azure ExpressRoute* alongside metrics from other Azure services by using Metrics Explorer. Open **Metrics** from the **Azure Monitor** menu. For details about using this tool, see [Analyze metrics with Azure Monitor metrics explorer](/azure/azure-monitor/essentials/analyze-metrics).

:::image type="content" source="./media/expressroute-monitoring-metrics-alerts/metrics-page.png" alt-text="Screenshot of the metrics dashboard for ExpressRoute.":::

For reference, see the list of [all resource metrics supported in Azure Monitor](/azure/azure-monitor/essentials/metrics-supported).

- To view **ExpressRoute** metrics, filter by Resource Type *ExpressRoute circuits*. 
- To view **Global Reach** metrics, filter by Resource Type *ExpressRoute circuits* and select an ExpressRoute circuit resource that has Global Reach enabled. 
- To view **ExpressRoute Direct** metrics, filter Resource Type by *ExpressRoute Ports*. 

Once you select a metric, the portal applies the default aggregation. Optionally, you can apply splitting, which shows the metric with different dimensions.

### ExpressRoute metrics

To view **Metrics**, go to the *Azure Monitor* page and select *Metrics*. To view **ExpressRoute** metrics, filter by Resource Type *ExpressRoute circuits*. To view **Global Reach** metrics, filter by Resource Type *ExpressRoute circuits* and select an ExpressRoute circuit resource that has Global Reach enabled. To view **ExpressRoute Direct** metrics, filter Resource Type by *ExpressRoute Ports*. 

After you select a metric, the portal applies the default aggregation. Optionally, you can apply splitting, which shows the metric with different dimensions.

> [!IMPORTANT]
> When you view ExpressRoute metrics in the Azure portal, select a time granularity of **5 minutes or greater** for best results.

For the ExpressRoute metrics, see [Azure ExpressRoute monitoring data reference](monitor-expressroute-reference.md).

### Aggregation types

Metrics Explorer supports sum, maximum, minimum, average, and count as [aggregation types](/azure/azure-monitor/essentials/metrics-charts#aggregation). Use the recommended aggregation type when you review the insights for each ExpressRoute metric.

- Sum: The sum of all values captured during the aggregation interval.
- Count: The number of measurements captured during the aggregation interval.
- Average: The average of the metric values captured during the aggregation interval.
- Min: The smallest value captured during the aggregation interval.
- Max: The largest value captured during the aggregation interval.

[!INCLUDE [horz-monitor-resource-logs](~/reusable-content/ce-skilling/azure/includes/azure-monitor/horizontals/horz-monitor-resource-logs.md)]

For the available resource log categories, their associated Log Analytics tables, and the log schemas for ExpressRoute, see [Azure ExpressRoute monitoring data reference](monitor-expressroute-reference.md#resource-logs).

[!INCLUDE [horz-monitor-activity-log](~/reusable-content/ce-skilling/azure/includes/azure-monitor/horizontals/horz-monitor-activity-log.md)]

### More metrics in Log Analytics

You can also view ExpressRoute metrics by going to your ExpressRoute circuit resource and selecting the **Logs** tab. For any metrics you query, the output contains the following columns.

| Column | Type | Description |
|:-------|:-----|:------------|
| TimeGrain | string | PT1M (metric values are pushed every minute) |
| Count     | real   | Usually is 2 (each MSEE pushes a single metric value every minute) |
| Minimum   | real   | The minimum of the two metric values pushed by the two MSEEs |
| Maximum   | real   | The maximum of the two metric values pushed by the two MSEEs | 
| Average   | real   | Equal to (Minimum + Maximum)/2 |
| Total     | real   | Sum of the two metric values from both MSEEs (the main value to focus on for the metric queried) |

<a name="collection-and-routing"></a>

## Analyzing logs

Azure Monitor Logs stores data in tables, and each table has its own unique set of properties.  

All resource logs in Azure Monitor include the same fields, followed by service-specific fields. The common schema is outlined in [Azure Monitor resource log schema](/azure/azure-monitor/essentials/resource-logs-schema#top-level-common-schema). You can find the schema for ExpressRoute resource logs in the [Azure ExpressRoute Data Reference](monitor-expressroute-reference.md#schemas).

The [Activity log](/azure/azure-monitor/essentials/activity-log) is a platform log that provides insight into subscription-level events. You can view it independently or route it to Azure Monitor Logs. By using Log Analytics, you can run more complex queries on the data.

ExpressRoute stores data in the following tables.

| Table | Description |
|:------|:------------|
| AzureDiagnostics | Common table used by multiple services to store resource logs. You can identify resource logs from ExpressRoute by using `MICROSOFT.NETWORK`. |
| AzureMetrics | Metric data emitted by ExpressRoute that measure their health and performance. |

To view these tables, go to your ExpressRoute circuit resource and select **Logs** under *Monitoring*.

> [!NOTE]
> Azure diagnostic logs, such as BGP route table logs, update every 24 hours.

[!INCLUDE [horz-monitor-analyze-data](~/reusable-content/ce-skilling/azure/includes/azure-monitor/horizontals/horz-monitor-analyze-data.md)]

[!INCLUDE [horz-monitor-external-tools](~/reusable-content/ce-skilling/azure/includes/azure-monitor/horizontals/horz-monitor-external-tools.md)]

[!INCLUDE [horz-monitor-kusto-queries](~/reusable-content/ce-skilling/azure/includes/azure-monitor/horizontals/horz-monitor-kusto-queries.md)]

### Sample Kusto queries

These queries work with the [new language](/azure/azure-monitor/logs/log-query-overview).

- Query for Border Gateway Protocol (BGP) route table learned over the last 12 hours.

  ```kusto
  AzureDiagnostics
  | where TimeGenerated > ago(12h)
  | where ResourceType == "EXPRESSROUTECIRCUITS"
  | project TimeGenerated, ResourceType , network_s, path_s, OperationName
  ```

- Query for BGP informational messages by level, resource type, and network.

  ```kusto
  AzureDiagnostics
  | where Level == "Informational"
  | where ResourceType == "EXPRESSROUTECIRCUITS"
  | project TimeGenerated, ResourceId , Level, ResourceType , network_s, path_s
  ```

- Query for Traffic graph BitInPerSeconds in the last one hour.

  ```kusto
  AzureMetrics
  | where MetricName == "BitsInPerSecond"
  | summarize by Average, bin(TimeGenerated, 1h), Resource
  | render timechart
  ```

- Query for Traffic graph BitOutPerSeconds in the last one hour.

  ```kusto
  AzureMetrics
  | where MetricName == "BitsOutPerSecond"
  | summarize by Average, bin(TimeGenerated, 1h), Resource
  | render timechart
  ```

- Query for graph of ArpAvailability in 5-minute intervals.

  ```kusto
  AzureMetrics
  | where MetricName == "ArpAvailability"
  | summarize by Average, bin(TimeGenerated, 5m), Resource
  | render timechart
  ```

  The `ArpAvailability` metric measures ARP (Layer-2) resolution from the MSEE towards all peers, reported as a percentage. Every circuit is measured across two peers, the Primary and Secondary ExpressRoute routers, and the metric uses average as its default aggregation across both. A value of **100%** means ARP resolves on both peers, and a value of **50%** means ARP failed on one of them. Split by the **Peer** dimension to identify which router is affected. For the dimensions and aggregation this metric supports, see [ARP Availability](monitor-expressroute-reference.md#arp).

- Query for graph of BGP availability in 5-minute intervals.

  ```kusto
  AzureMetrics
  | where MetricName == "BGPAvailability"
  | summarize by Average, bin(TimeGenerated, 5m), Resource
  | render timechart
  ```

  The `BgpAvailability` metric measures BGP (Layer-3) session state from the MSEE towards all peers. A value of **100%** means all BGP sessions are established and peers are exchanging routes. A value of **0%** means the session is down, for example because the peer didn't receive keepalive messages within the hold-time interval. The default hold time is 180 seconds and the default keepalive interval is 60 seconds. Split by the **Peer** dimension to isolate which router is affected.

  To separate a Layer-2 problem from a Layer-3 one, compare `BgpAvailability` against `ArpAvailability` over the same period. BGP runs over the Layer-2 adjacency that ARP resolves, so a drop in `ArpAvailability` brings BGP down with it. If BGP drops while `ArpAvailability` stays at 100%, the cause is above Layer 2: either a BGP-specific problem such as a configuration mismatch or hold-timer expiry, or platform maintenance as described in the following note. For faster failure detection, consider enabling [Bidirectional Forwarding Detection (BFD)](expressroute-bfd.md), which reduces detection time from up to three minutes to less than one second.

[!INCLUDE [horz-monitor-alerts](~/reusable-content/ce-skilling/azure/includes/azure-monitor/horizontals/horz-monitor-alerts.md)]

> [!NOTE]
> During maintenance between the Microsoft edge and core network, BGP availability appears down even if the BGP session between the customer edge and Microsoft edge remains up. For information about maintenance between the Microsoft edge and core network, make sure to [turn on and configure maintenance alerts](./maintenance-alerts.md).

[!INCLUDE [horz-monitor-insights-alerts](~/reusable-content/ce-skilling/azure/includes/azure-monitor/horizontals/horz-monitor-insights-alerts.md)]

### ExpressRoute alert rules

The following table lists some suggested alert rules for ExpressRoute. These alerts are just examples. You can set alerts for any metric, log entry, or activity log entry listed in the [Azure ExpressRoute monitoring data reference](monitor-expressroute-reference.md).

| Alert type | Condition | Description  |
|:---|:---|:---|
| ARP availability down | Dimension name: Peering Type, Aggregation type: Avg, Operator: Less than, Threshold value: 100% | When ARP availability is down for a peering type. |
| BGP availability down | Dimension name: Peer, Aggregation type: Avg, Operator: Less than, Threshold value: 100% | When BGP availability is down for a peer. |

### Alerts for ExpressRoute gateway connections

1. To configure alerts, go to **Azure Monitor**, and then select **Alerts**.

1. Select **+ Create** > **Alert rule** and select the ExpressRoute gateway connection resource. Select **Next: Condition >** to configure the signal.

1. On the *Select a signal* page, select a metric, resource health, or activity log that you want to be alerted on. Depending on the signal you select, you might need to enter additional information such as a threshold value. You can also combine multiple signals into a single alert. Select **Next: Actions >** to define who and how they get notify.

   :::image type="content" source="./media/expressroute-monitoring-metrics-alerts/signal.png" alt-text="Screenshot of list of signals that can be alerted for ExpressRoute gateways.":::

1. Select **+ Select action groups** to choose an existing action group you previously created or select **+ Create action group** to define a new one. In the action group, you determine how to send notifications and who receives them.

1. Select **Review + create** and then **Create** to deploy the alert into your subscription.

[!INCLUDE [horz-monitor-advisor-recommendations](~/reusable-content/ce-skilling/azure/includes/azure-monitor/horizontals/horz-monitor-advisor-recommendations.md)]

### Alerts based on each peering

After you select a metric, you can set up dimensions based on peering or a specific peer (virtual networks) for certain metrics.

:::image type="content" source="./media/expressroute-monitoring-metrics-alerts/alerts-peering-dimensions.png" alt-text="Screenshot of an alert rule based on ExpressRoute peering setup.":::

### Configure alerts for activity logs on circuits

When you select signals to be alerted on, select the **Activity Log** signal type.

:::image type="content" source="./media/expressroute-monitoring-metrics-alerts/activity-log.png" alt-text="Screenshot of activity log signals from the select a signal page.":::

## Related content

- For a reference of the metrics, logs, and other important values created for ExpressRoute, see [Azure ExpressRoute monitoring data reference](monitor-expressroute-reference.md).
- For general details on monitoring Azure resources, see [Monitoring Azure resources with Azure Monitor](/azure/azure-monitor/essentials/monitor-azure-resource).