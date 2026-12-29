---
title: Azure Service Bus Geo-Replication | Microsoft Docs
description: How to use geographical regions to promote between regions in Azure Service Bus for metadata and data
ms.topic: article
ms.date: 12/28/2026
ms.custom:
  - references_regions
---

# Azure Service Bus Geo-Replication

The Service Bus Geo-Replication feature is one of the options to [insulate Azure Service Bus applications against outages and disasters](service-bus-outages-disasters.md), providing replication of both metadata (entities, configuration, properties) and data (message data and message property / state changes). You can enable Geo-Replication on new and existing namespaces.

The Geo-Replication feature continuously replicates the metadata and data of a namespace from a primary region to one or more secondary regions. It replicates:
- Queues, topics, subscriptions, and filters.
- Data that resides in the entities.
- All state changes and property changes executed against the messages within a namespace.
- Namespace configuration.

This feature allows you to promote any secondary region to primary, at any time. Promoting a secondary repoints the namespace to the selected secondary region, and switches the roles between the primary and secondary region.

:::image type="content" source="./media/service-bus-geo-replication/geo-replication-overview.png" alt-text="Diagram showing Geo-Replication with a primary region (East US) replicating to a secondary region (East US 2), with clients connected to the primary.":::

> [!NOTE]
> - This feature is available for the Premium tier of Azure Service Bus, including [partitioned namespaces](enable-partitions-premium.md).
> - Currently only a single secondary region is supported.

> [!IMPORTANT]
> - You can't use this feature in combination with the [Azure Service Bus Geo-Disaster Recovery](service-bus-geo-dr.md) feature.
> - Large messages aren't supported yet.
> - When you perform a failover, the timer for entities that have auto-delete on idle enabled is reset and starts over.
> - When you enable Event Grid integration on a namespace that uses Geo-Replication, note the following:
>   - Event Grid replicates to the [geo-paired location](/azure/reliability/reliability-event-grid#set-up-disaster-recovery), not the secondary region set up for geo-replication.
>   - [Promotion](#promotion-flow) of a secondary region for Service Bus doesn't initiate a failover of Event Grid. Consequently, after promotion, Service Bus is now running in the new primary region, but Event Grid is still running in the initial primary region.
>   - If you [remove](#delete-secondary-region) the initial primary region from the Geo-Replication configuration, this action breaks the Event Grid integration.

## Comparison with Geo-Disaster Recovery

Azure Service Bus offers two features for geographic resilience: Geo-Replication and [Geo-Disaster Recovery](service-bus-geo-dr.md). The key difference is that Geo-Replication replicates both metadata and data (messages, message states, property changes), while Geo-Disaster Recovery replicates metadata only. For most disaster recovery scenarios, Geo-Replication is the recommended choice. For a detailed comparison, see [Reliability in Azure Service Bus - Resilience to region-wide failures](/azure/reliability/reliability-service-bus?toc=/azure/service-bus-messaging/TOC.json#resilience-to-region-wide-failures).

## Scenarios
You can use the Geo-Replication feature to implement different scenarios, as described in this article. For guidance on when to trigger a promotion, see [Recommended scenarios to trigger promotion](#recommended-scenarios-to-trigger-promotion).

### Disaster recovery
The primary and secondary regions continuously synchronize data and metadata. If your primary region experiences a degradation of service, you can promote a secondary region as the primary. This promotion keeps workloads running without interruption in the newly promoted region. Such a promotion might be necessary because of degradation of Service Bus or other services within your workload, particularly if you aim to run the various components together. Depending on the severity and impacted services, the promotion can be planned or forced. In case of planned promotion, the process replicates in-flight messages before finalizing the promotion. Forced promotion immediately executes the promotion.

### Region migration
You might want to migrate your Service Bus workloads to run in a different region. For example, when Azure adds a new region that is geographically closer to your location, users, or other services. Alternatively, you might want to migrate when the regions where most of your workloads run is shifted. The Geo-Replication feature also provides a good solution in these cases. In this case, you set up Geo-Replication on your existing namespace with the desired new region as secondary region and wait for the synchronization to complete. When synchronization finishes, you start a planned promotion, which replicates any in-flight messages. When the promotion finishes, you can optionally remove the old region, which is now the secondary region, and continue running your workloads in the desired region.

### Planned maintenance
During planned maintenance activities in the primary region, you can promote the secondary region to maintain high availability for mission-critical applications. This approach allows you to perform maintenance without impacting your workloads.

## Basic concepts

The Geo-Replication feature implements metadata and data replication in a primary-secondary replication model. At a given time, there's a single primary region that serves both producers and consumers. Secondary regions can be in one of two states:

- **Active secondary**: A secondary region that's part of the replication configuration and is actively being replicated to. Active secondaries are part of quorum for synchronous replication. For more information, see the Ready state in [Management](#management).
- **Idle secondary**: A secondary region that's being set up or resynchronizing after a promotion. Idle secondaries aren't part of quorum and don't affect acknowledgments in synchronous mode. For more information, see the InBuild state in [Management](#management).

Secondary regions act as hot stand-by regions, meaning that you can't interact with these secondary regions. However, they run in the same configuration as the primary region, which allows for fast promotion. Your workloads can immediately continue running after promotion.

Some of the key aspects of the Geo-Replication feature are:
- Service Bus services perform fully managed replication of metadata, message data, and message state and property changes across regions adhering to the replication consistency configured at the namespace.
- Single namespace hostname. Upon successful configuration of a Geo-Replication enabled namespace, use the namespace hostname in your client application. The hostname behaves agnostic of the configured primary and secondary regions, and always points to the primary region.
- When you initiate a promotion, the hostname points to the region selected to be the new primary region. The old primary becomes a secondary region.
- You can't read or write on the secondary regions.
- No changes to data plane SDKs or client applications are required to use Geo-Replication.
- Synchronous and asynchronous replication modes, further described [here](#replication-modes).
- Customer-managed promotion from primary to secondary region, providing full ownership and visibility for outage resolution. [Replication lag metrics](#monitoring-data-replication) are available, which you can use to monitor replication status and automate promotion.
- You can add or remove secondary regions.
- When the replication lag reaches the configured maximum, publisher requests are throttled.

## Replication modes

There are two replication modes: synchronous and asynchronous. It's important to understand the differences between the two modes.

### Asynchronous replication

When you use asynchronous replication, the primary commits all requests and then sends an acknowledgment to the client. Replication to the secondary regions happens asynchronously. You can configure the maximum acceptable amount of lag time. The lag time is the service side offset between the latest action on the primary and the secondary regions. The service continuously replicates the data and metadata, ensuring the lag remains as small as possible. If the lag for an active secondary grows beyond the user configured maximum replication lag, the primary starts throttling incoming requests.

#### Choose a maximum replication lag

Start with your workload's recovery point objective (RPO): how much recent message data you can afford to lose if you have to force a promotion. Evaluate that objective separately from how quickly your application needs to process messages and how long it can tolerate send failures.

A lower limit reduces the potential window for data loss during a forced promotion, but the primary can start throttling sooner if the secondary falls behind. A higher limit lets the primary keep accepting sends longer, but more data might not reach the secondary before a forced promotion. Review lag during normal and peak traffic, and consider the effect of a temporary replication interruption on both objectives. [Configure replication lag alerts](#configure-replication-lag-alerts) when you enable Geo-Replication so you have time to investigate before lag reaches the limit.

### Synchronous replication

When you use synchronous replication, the system commits all requests to both the primary and secondary locations before it sends an acknowledgment to the client. Your application, therefore, publishes at the rate it takes to commit to all regions. This process also means that your application depends on the availability of both regions. If the secondary region lags or is unavailable, the primary doesn't acknowledge or commit messages and throttles incoming requests.

### Replication mode comparison

With **synchronous** replication:
- Latency is longer because of the distributed commit operations.
- Availability depends on the availability of two regions.

On the other hand, synchronous replication provides the greatest assurance that your data is safe. If you use synchronous replication, the commit operation commits in all of the regions you configured for Geo-Replication, providing the best data assurance.

With **asynchronous** replication:
- Latency is minimally impacted.
- The loss of a secondary region doesn't immediately impact availability. However, availability gets impacted once the configured maximum replication lag is reached.

As such, it doesn't have the absolute guarantee that all regions have the data before the commit like synchronous replication does, and data loss or duplication might occur when forced promotion is used. However, as you're no longer immediately impacted when a single region lags or is unavailable, application availability improves, in addition to having a lower latency.

| Capability                     | Synchronous replication                                      | Asynchronous replication                                           |
|--------------------------------|--------------------------------------------------------------|--------------------------------------------------------------------|
| Latency                        | Longer because of distributed commit operations              | Minimally impacted                                                 |
| Availability                   | Depends on availability of secondary regions                 | Loss of a secondary region doesn't immediately impact availability |
| Data consistency               | Data always committed in both regions before acknowledgment  | Data committed in primary only before acknowledgment               |
| RPO (Recovery Point Objective) | RPO 0, no data loss on promotion                             | RPO within configured lag, possible data loss on forced promotion  |

You can change the replication mode after configuring Geo-Replication. You can switch from synchronous to asynchronous or from asynchronous to synchronous. If you switch from asynchronous to synchronous, your secondary is configured as synchronous after lag reaches zero. If you're running with a continual lag for any reason, you might need to pause your publishers so that lag reaches zero and your mode can switch to synchronous. The reasons to enable synchronous replication instead of asynchronous replication are tied to the importance of the data, specific business needs, or compliance reasons, rather than availability of your application.

> [!NOTE]
> If a secondary region lags or becomes unavailable, the application can no longer replicate to this region and starts throttling once the replication lag is reached. To continue using the namespace in the primary location, remove the afflicted secondary region. If you remove all secondary regions, the namespace continues without Geo-Replication enabled. You can add additional secondary regions at any time.
> Top-level entities, which are queues and topics, are replicated synchronously, regardless of the replication mode you configure. However, topic subscriptions follow the selected replication mode. Therefore, it's crucial to take them into account when deciding on the appropriate replication mode.

## Secondary region selection

The Geo-Replication feature depends on replicating published messages from the primary to the secondary regions. If the secondary region is on another continent, this choice affects replication lag from the primary to the secondary region. If you use Geo-Replication for availability, choose secondary regions that are at least on the same continent where possible. For more information about the latency caused by geographic distance, see [Azure network round-trip latency statistics](/azure/networking/azure-network-latency).

## Geo-Replication management

The Geo-Replication feature enables you to configure a secondary region for replicating metadata and data. You can perform the following management tasks:
- Configure Geo-Replication. You can configure secondary regions on any new or existing namespace in a region by enabling the Geo-Replication feature.
- Configure the replication consistency. Set synchronous and asynchronous replication when you configure Geo-Replication. You can also switch this setting later.
- Trigger promotion. All promotions are customer initiated.
- Remove a secondary. You can remove a secondary region. The data in the secondary region is deleted.

## Setup

### Using the Azure portal

The following section provides an overview to set up the Geo-Replication feature on a new namespace through the Azure portal.

1. Create a new premium-tier namespace.
1. Check the **Enable Geo-replication** checkbox under the *Geo-Replication* section.
1. Select **Add secondary region**, and choose a region.
1. Either check the **Synchronous replication** checkbox, or specify a value for the **Async Replication - Max Replication lag** value in minutes.
:::image type="content" source="./media/service-bus-geo-replication/create-namespace-with-geo-replication.png" alt-text="Screenshot showing the Create Namespace experience with Geo-Replication enabled.":::

### Using a template

To create a namespace with the Geo-Replication feature enabled, add the *geoDataReplication* properties section.

# [Bicep](#tab/bicep)

```bicep
@description('Name of the Service Bus namespace')
param serviceBusName string

@description('Primary location for the namespace')
param primaryLocation string

@description('Secondary location for geo-replication')
param secondaryLocation string

@description('Maximum replication lag in seconds for async replication')
param maxReplicationLagInSeconds int

resource serviceBusNamespace 'Microsoft.ServiceBus/namespaces@2025-05-01-preview' = {
  name: serviceBusName
  location: primaryLocation
  sku: {
    name: 'Premium'
    tier: 'Premium'
    capacity: 1
  }
  properties: {
    geoDataReplication: {
      maxReplicationLagDurationInSeconds: maxReplicationLagInSeconds
      locations: [
        {
          locationName: primaryLocation
          roleType: 'Primary'
        }
        {
          locationName: secondaryLocation
          roleType: 'Secondary'
        }
      ]
    }
  }
}
```

# [ARM template](#tab/arm)

```json
{
    "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
    "contentVersion": "1.0.0.0",
    "parameters": {
        "serviceBusName": {
            "type": "string",
            "metadata": {
                "description": "Name of the Service Bus namespace"
            }
        },
        "primaryLocation": {
            "type": "string",
            "metadata": {
                "description": "Primary location for the namespace"
            }
        },
        "secondaryLocation": {
            "type": "string",
            "metadata": {
                "description": "Secondary location for geo-replication"
            }
        },
        "maxReplicationLagInSeconds": {
            "type": "int",
            "metadata": {
                "description": "Maximum replication lag in seconds for async replication"
            }
        }
    },
    "resources": [
        {
            "type": "Microsoft.ServiceBus/namespaces",
            "apiVersion": "2025-05-01-preview",
            "name": "[parameters('serviceBusName')]",
            "location": "[parameters('primaryLocation')]",
            "sku": {
                "name": "Premium",
                "tier": "Premium",
                "capacity": 1
            },
            "properties": {
                "geoDataReplication": {
                    "maxReplicationLagDurationInSeconds": "[parameters('maxReplicationLagInSeconds')]",
                    "locations": [
                        {
                            "locationName": "[parameters('primaryLocation')]",
                            "roleType": "Primary"
                        },
                        {
                            "locationName": "[parameters('secondaryLocation')]",
                            "roleType": "Secondary"
                        }
                    ]
                }
            }
        }
    ]
}
```

---

## Validate Geo-Replication configuration

To identify Service Bus namespaces with a configured secondary region, open [Azure Resource Graph Explorer](/azure/governance/resource-graph/first-query-portal) in the Azure portal, select the subscriptions used by your workload, and run the following query:

```kusto
Resources
| where type =~ 'microsoft.servicebus/namespaces'
| where sku.name =~ 'Premium'
| mv-expand replica = properties.geoDataReplication.locations
| where replica.roleType =~ 'Secondary'
| project id, name, resourceGroup, subscriptionId,
    secondaryRegion = tostring(replica.locationName)
```

The query returns only Premium namespaces that have a `Secondary` entry in `properties.geoDataReplication.locations`. A namespace with only a primary entry doesn't qualify. Each result identifies the namespace by its resource ID, name, resource group, and subscription, and shows its configured secondary region in `secondaryRegion`.

If a namespace doesn't appear in the results, no matching secondary configuration is visible to you in the selected subscription scope. This absence isn't proof that the configuration doesn't exist. Azure Resource Graph indexes resource changes asynchronously, so verify the current configuration on the namespace's **Geo-Replication** page in the Azure portal.

This query assesses configuration, not replication health or readiness for promotion. Use [Monitoring data replication](#monitoring-data-replication) to check replication lag, and check the [secondary region state](#management) on the namespace's **Geo-Replication** page before initiating a promotion.

## Management

After you create a namespace with the Geo-Replication feature enabled, you can manage the feature from the **Geo-Replication** blade.

The secondary region can be in one of the following states:

| State | Description |
|-------|-----------|
| InBuild | The secondary region is being set up and initial synchronization is in progress, or the region is resynchronizing after a forced promotion. Secondary regions in the InBuild state aren't part of quorum. |
| Ready | The secondary region is part of the replication configuration and is actively being replicated to. |
| Deleting | The secondary region is being removed from the replication configuration. |

### Switch replication mode

To switch between replication modes or update the maximum replication lag, select the link under **Replication consistency**. Select the check box to enable or disable synchronous replication, or update the value in the text box to change the asynchronous maximum replication lag.
:::image type="content" source="./media/service-bus-geo-replication/update-namespace-geo-replication-configuration.png" alt-text="Screenshot showing how to update the configuration of the Geo-Replication feature.":::

### Delete secondary region

To remove a secondary region, select **Delete**, and follow the instructions in the pop-up blade. While the deletion is in progress, the region shows the **Deleting** state.
:::image type="content" source="./media/service-bus-geo-replication/delete-secondary-region-from-geo-replication.png" alt-text="Screenshot showing how to delete a secondary region.":::

### Promotion flow

A customer manually triggers a promotion (either explicitly through a command or through client owned business logic that triggers the command). Azure never triggers a promotion. This approach gives the customer full ownership and visibility for outage resolution on Azure's backbone.

Two types of promotion exist:

- **Planned promotion**: The service waits to catch up the replication lag before initiating the promotion. The namespace is placed in read-only mode during this time, rejecting new messages and consumer operations until promotion completes.
- **Forced promotion**: The service immediately initiates the promotion without waiting for replication to catch up.

You can do a forced promotion at any time after a planned promotion initiates, putting you in control to expedite the promotion when a planned promotion takes longer than desired. However, switching to forced promotion carries the same data loss risks as initiating a forced promotion directly.

> [!IMPORTANT]
> When using **Forced** promotion, the service might lose any data or metadata that isn't replicated. Additionally, as specific state changes aren't replicated yet, this action might also result in duplicate messages being received, such as when a Complete or Defer state change wasn't replicated.
>
> After a forced promotion, the old primary (now secondary) still contains unreplicated data. This data is lost when the old primary resynchronizes as the new secondary.

> [!WARNING]
> After performing a **forced** promotion, the old primary region might contain unreplicated data and state inconsistencies. To ensure data integrity and avoid potential issues with your application, the current best practice is to **delete the old primary region and recreate it** rather than allowing it to resynchronize as a secondary.
>
> **Recommended steps after forced promotion**:
> 1. Complete the forced promotion to establish the new primary region.
> 1. Delete the old primary region from the Geo-Replication configuration.
> 1. Add a new secondary region to restore geo-redundancy.
>
> Following these steps helps ensure your namespace operates with consistent data across all regions.

After the promotion initiates:

1. The hostname updates to point to the secondary region, which can take several minutes.
    > [!NOTE]
    > You can check the current primary region by initiating a ping command:
    > ping *your-namespace-fully-qualified-name*

1. Clients automatically reconnect to the secondary region.
1. If forced promotion was used, the new secondary region enters the **InBuild** state while it resynchronizes, then transitions to **Ready**.

:::image type="content" source="./media/service-bus-geo-replication/promotion-flow.png" alt-text="Screenshot of the portal showing the flow of promotion from primary to secondary region." lightbox="./media/service-bus-geo-replication/promotion-flow.png":::

You can automate promotion either with monitoring systems or with custom-built monitoring solutions. However, such automation takes extra planning and work, which is out of the scope of this article.

### Using the Azure portal

In the portal, select the **Promote** icon, and follow the instructions in the pop-up pane to delete the region.

:::image type="content" source="./media/service-bus-geo-replication/promote-secondary-region.png" alt-text="Screenshot showing the flow to promote secondary region." lightbox="./media/service-bus-geo-replication/promote-secondary-region.png":::

### Using Azure CLI

Run the [Azure CLI command](/cli/azure/servicebus/namespace?#az-servicebus-namespace-failover) to start the promotion.

```azurecli
az servicebus namespace failover --namespace-name <your-namespace-name> --resource-group <your-resource-group> --primary-location <new-primary-location>
```

### Monitoring data replication
Monitor replication with the lag metrics in Azure Monitor. For the available aggregations and dimensions, see [Service Bus metrics](/azure/azure-monitor/reference/supported-metrics/microsoft-servicebus-namespaces-metrics).

Two replication lag metrics are available, both reported per entity (the `EntityName` dimension):

- **ReplicationLagDuration** - the time-based distance, in seconds, represented by outstanding replication work between the primary and secondary regions. Use it to monitor your recovery point objective (RPO) in time and to configure time-based alerts. It isn't the time since the last message was sent or an exact estimate of how long catch-up takes. When lag reaches the configured maximum, the primary throttles incoming requests.
- **ReplicationLagCount** - the number of outstanding replication-log operations, including message and message-state changes. Use it alongside duration to identify a growing backlog. It isn't a count of unreplicated messages, and neither metric predicts the exact number of messages that a forced promotion might lose.

During initial synchronization or rebuilding, duration can represent an estimated catch-up time and count can represent the workload measured at the start of synchronization. Interpret these values separately from steady-state replication lag.

The **Replication lag** value beside a secondary region on the **Geo-Replication** page shows the largest current duration across the namespace's queues and topics. The historical chart on that page instead shows the **Maximum** of `ReplicationLagDuration` within each chart interval. A historical peak can remain visible after current lag has decreased. If the current value shows `--`, the service can't determine the aggregate lag; `--` doesn't mean zero. The configured maximum replication lag is a separate setting, not a measured value.

#### View replication lag in the Azure portal
To monitor replication lag in the Azure portal:
1. Go to your Service Bus namespace in the Azure portal.
1. Select **Metrics** under the **Monitoring** section.
1. Select **ReplicationLagDuration** to view time-based lag in seconds, or **ReplicationLagCount** to view outstanding replication operations.
1. Split or filter the chart by **EntityName** to find the entities contributing to lag. Select **Maximum** to inspect peaks and compare them with **Minimum** to distinguish short spikes from sustained lag.

#### Configure replication lag alerts
Use `ReplicationLagDuration` for time-based RPO alerts. Choose a threshold in **seconds** that reflects your acceptable lag, and monitor the `EntityName` dimension so an affected entity isn't hidden by an aggregate. Use **Maximum** in a chart to investigate peaks, but avoid a static alert on **Maximum** over a long lookback period when you need a *sustained* breach: even one short peak can keep that window above the threshold. For periodic workloads, compare the duration chart with count and the current lag before treating a peak as an ongoing replication delay. **Average** can hide a brief but significant peak.

For example, if your maximum lag is 60 minutes, you might set an early warning at 900 seconds (15 minutes). Choose the warning threshold and lookback together based on normal peaks, how quickly lag can grow, and how much time your team needs to respond.

To alert on sustained lag with a fixed threshold, create an [Azure Monitor metric alert rule](/azure/azure-monitor/alerts/alerts-create-metric-alert-rule) for `ReplicationLagDuration` with **Static** threshold, **Greater than**, and **Minimum** aggregation over a lookback period such as 10 to 15 minutes. Check every minute and tune both the threshold and lookback period to your workload and RPO. This condition fires when the reported lag stays above the threshold throughout the lookback window, rather than when a single peak occurs. If you also alert on `ReplicationLagCount`, use it as a supporting indicator of persistent replication work, not as a message-loss or time-based RPO threshold.

> [!NOTE]
> The **Number of violations** and **Evaluation period** options for consecutive breaches apply to *dynamic-threshold* metric alerts. A dynamic threshold adapts to observed behavior; use a static threshold with **Minimum** over the lookback period when you need to enforce a fixed time-based limit.

#### Respond to rising replication lag

Use an [Azure Monitor action group](/azure/azure-monitor/alerts/action-groups) to notify your operations team and collect diagnostics without changing the namespace configuration. Check lag by entity and correlate it with `ServerSendLatency` and `ThrottledRequests` to assess the impact on publishers. Determine whether the primary region is impaired or the secondary region is falling behind.

- **The primary is healthy, but the secondary is falling behind:** If sustained lag is approaching the limit, you can [temporarily raise the limit](#switch-replication-mode) within a preapproved ceiling. This action buys time before throttling but doesn't make replication catch up faster. It also increases potential data loss if you force a promotion. If you automate the change, verify that the namespace accepted the new setting and notify your team of the change or any failure. If you [remove the secondary](#delete-secondary-region) to keep the primary serving, you lose geo-redundancy until you add a secondary and it reaches **Ready**.
- **The primary is impaired:** Follow your disaster recovery runbook and evaluate [planned versus forced promotion](#promotion-flow). Don't trigger promotion based on lag alone. Forced promotion doesn't wait for replication to catch up.

If you temporarily raised the limit, restore the original value only after the secondary is **Ready** and measured lag stays safely below the original limit. Lowering the limit too soon can bring throttling back. Don't treat missing readings or a resolved alert as proof that replication has recovered.

#### View replication lag in Log Analytics
To use Log Analytics for querying and historical analysis:
1. Enable Metrics logs in your Service Bus namespace as described in [Monitor Azure Service Bus](monitor-service-bus.md).
1. After you enable Metrics logs, you need to produce and consume data from the namespace for a few minutes before you start to see the logs.
1. To view Metrics logs, go to the Monitoring section of Service Bus and select the **Logs** blade. You can use the following query to find the replication lag (in seconds) between the primary and secondary regions.

```kusto
AzureMetrics
| where TimeGenerated > ago(1h)
| where MetricName == "ReplicationLagDuration"
```

## Considerations

Keep the following considerations in mind when using this feature:

- In your promotion planning, consider the time factor. For example, if you lose connectivity for longer than 15 to 20 minutes, you might decide to initiate the promotion.
- You should [rehearse](/azure/architecture/reliability/disaster-recovery#disaster-recovery-plan) promoting a complex distributed infrastructure at least once.

## Pricing
The Premium tier for Service Bus is priced per [Messaging Unit](service-bus-premium-messaging.md#how-many-messaging-units-are-needed). With the Geo-Replication feature, each replica runs on the same number of MUs as configured on the primary, and you're charged for the total MUs across all replicas. Additionally, there's a charge based on the data replicated to secondary replicas. The data transfer rate is determined by the zone where the primary region is located at the time of replication. For current pricing details, including data transfer rates, see the [Service Bus pricing page](https://azure.microsoft.com/pricing/details/service-bus/).

You can calculate the total cost as follows: </br> (number of replicas x MUs configured on primary x hours x hourly rate per MU) + (GBs replicated x data transfer rate per GB)

For example, if you have 2 MUs configured on the primary namespace with 10 GB of data replicated: </br> (2 replicas x 2 MUs x hours x hourly rate) + (10 GB x data transfer rate)

## Recommended scenarios to trigger promotion
While you can trigger a promotion at any time, here are some recommended scenarios where promoting a secondary to primary is advisable. For more details on each scenario, see [Scenarios](#scenarios).

- **Regional outage**: If there's a regional outage affecting the primary region, promote the secondary region to ensure business continuity and minimize downtime.
- **Performance degradation**: If the primary region is experiencing performance problems that impact the availability or reliability of your namespace, promoting the secondary region can help mitigate these problems.
- **Planned maintenance**: During scheduled maintenance activities in the primary region, promoting the secondary region helps maintain high availability.
- **Disaster recovery testing**: Periodically test your failover mechanisms to ensure your business continuity plan is effective and your applications can seamlessly switch to the secondary region when needed.

## Migration
To migrate from [Geo-Disaster Recovery](service-bus-geo-dr.md) to Geo-Replication, first break the pairing on your primary namespace.

:::image type="content" source="./media/service-bus-geo-replication/break-geo-dr-pairing.png" alt-text="Screenshot showing to click the Break pairing button in the Geo-DR overview.":::

After you break the pairing, follow the [setup](#setup) to enable Geo-Replication.

## Private endpoints

Clients connecting to a Service Bus namespace through a [private endpoint](private-link-service.md) automatically connect to the new primary region after failover. The Service Bus namespace routes traffic to the current primary region internally, so clients don't need to know which region is primary and the private endpoint keeps working without any change. Promotion typically completes in under two minutes, during which clients may see transient errors and reconnect. Configure retry policy accordingly.

Private endpoints are regional resources. For high availability, deploy your application across multiple regions and create a private endpoint in each region's virtual network.

:::image type="content" source="./media/service-bus-geo-replication/geo-replication-private-endpoints.png" alt-text="Diagram showing two virtual networks, each with a private endpoint to the same Service Bus namespace, and an application that spans both.":::

**DNS**

In each region, link the required private DNS zone to that region's virtual network only. Use `privatelink.servicebus.windows.net` for legacy hosts and `privatelink.servicebus.azure.net` for partitioned hosts. If clients use both host formats, configure both zones in each region. The A record for the local private endpoint is added automatically when you attach a private DNS zone group. Each region resolves the namespace host to its local endpoint, regardless of which region is primary. For details, see [Configure private DNS](../event-hubs/partitioned-dns.md#configure-private-dns).

If you share a single private DNS zone across both virtual networks, only one A record exists and it points to whichever endpoint was attached last. In that case, add [cross-region virtual network peering](/azure/virtual-network/virtual-network-peering-overview) so all clients can reach that endpoint.

For on-premises clients, resolve the namespace to the nearest region's private endpoint through conditional forwarding or a manually maintained record. Promotion doesn't require an on-premises DNS change.

**Failover scenarios**

- **Application-only failover.** The application moves to the other virtual network. It reaches the namespace through the local private endpoint.
- **Namespace-only failover.** The Service Bus primary role moves. Clients keep the same connection string and local endpoint; traffic is routed to the new primary automatically.
- **Regional outage.** The private endpoint in the affected region is unreachable. Clients with a private endpoint in a healthy region continue on the surviving region.

## Next steps

To learn more about Service Bus messaging, see the following articles:

* [Service Bus queues, topics, and subscriptions](service-bus-queues-topics-subscriptions.md)
* [Get started with Service Bus queues](service-bus-dotnet-get-started-with-queues.md)
* [How to use Service Bus topics and subscriptions](service-bus-dotnet-how-to-use-topics-subscriptions.md)
* [REST API](/rest/api/servicebus/)
