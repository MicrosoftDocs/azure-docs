---
title: Scale Service Bus Workflows in Standard
description: Choose the design and settings for Standard workflows that process Azure Service Bus messages, based on your workload and the outcome you need.
services: logic-apps
ms.suite: integration
author: rohithah
ms.author: rohithah
ms.reviewer: estfan, azla
ms.topic: concept-article
ms.date: 11/28/2026
#Customer intent: As an integration developer who works with Standard workflows in Azure Logic Apps, I want to choose the right pattern and settings for my Service Bus workload so that my workflows keep up with message volume.
---

# Scale Service Bus workflows in Standard

[!INCLUDE [logic-apps-sku-standard](../../../../includes/logic-apps-sku-standard.md)]

> [!NOTE]
>
> This guide covers the built-in Service Bus connector. In Standard workflows, use the built-in Service Bus operations for all Service Bus scenarios. They run inside your logic app and scale with it.

This guide helps you choose a design and settings for Standard workflows that process Azure Service Bus messages. Each section starts from a workload, names the main choice, and says what that choice does for throughput, latency, reliability, or cost. Most workloads have more than one trait, so combine the sections that apply.

For how the triggers work, see [How Service Bus triggers work](service-bus-triggers.md). For each setting, see [Service Bus trigger settings](service-bus-listener-settings.md).

## Choose by workload

| Your workload | Choose | What you get | Read |
|---|---|---|---|
| Messages arrive at a high, steady rate | One run per message with `splitOn` | Highest throughput, because runs spread across instances | [Steady high volume](#1-steady-high-volume), [Process messages in parallel](pattern-01-process-messages-parallel.md) |
| Traffic arrives in spikes | Always-ready instances, and a message time to live that covers the backlog | Lower latency at the start of a spike, and no expired messages | [Bursty traffic](#2-bursty-traffic) |
| Messages arrive faster than runs finish | A trigger concurrency limit | Steady load on downstream systems, at the cost of a slower drain | [Arrivals faster than processing](#3-arrivals-faster-than-processing), [Limit concurrent runs](pattern-03-limit-concurrent-runs.md) |
| Messages carry large payloads | A reference to Blob Storage instead of the payload | Less memory per run and fewer Service Bus credits | [Large messages](#4-large-messages), [Handle large messages](pattern-04-large-messages.md) |
| Order matters for each key | The polling session trigger and a good session key | Order per key, with parallel work across keys | [Ordered processing with sessions](#5-ordered-processing-with-sessions), [Process messages in strict order](pattern-05-strict-order.md) |
| Each message takes minutes to process | Hold and renew the lock, or let the trigger complete the message | Service Bus recovery, or higher throughput with your own recovery | [Long processing per message](#6-long-processing-per-message), [Process long-running work and handle redelivery](pattern-06-peek-lock-long-running.md) |
| One message becomes many work items | `splitOn` to debatch, **For each** to gather results | Fast, cheap fan-out, or fan-out with a join | [Fan-out with splitOn and For each](#7-fan-out-with-spliton-and-for-each) |
| A downstream system limits its request rate | Paced message releases | A release rate that you can turn up or down | [Rate-limited downstream systems](#8-rate-limited-downstream-systems), [Pace message releases](pattern-02-batch-trigger.md) |

## Before you start

Keep the following points in mind:

- **Test numbers** describe the setup that produced them, not a limit.
- **Trigger concurrency and `splitOn`** work only in stateful workflows. A stateful parent workflow can call stateless child workflows.
- **App isolation**: Workflows in one app share its memory and CPU. Move a workflow that starves the others to its own app.

> [!TIP]
>
> The system that your workflow calls often sets the top rate, not Service Bus. Size your design for the slowest system in the path.

## 1. Steady high volume

**Workload**: Messages arrive at a high, steady rate for hours, such as order traffic during the working day.

**Main choice**: For independent messages, start one run per message with `splitOn` ([Process messages in parallel](pattern-01-process-messages-parallel.md)). Use a **For each** loop with parallel iterations only when you must gather the results.

**Azure Logic Apps**:

- `splitOn` hands each batch to a background job and returns control to the trigger, which fetches the next batch at once. The runs then spread across instances.
- In the [maximum throughput test](pattern-01-process-messages-parallel.md#maximum-throughput), one WS3 app held about 2,000 messages a second on 50 to 60 instances and peaked at about 2,500 to 2,700. Those numbers describe that test, not a ceiling. For more, add instances or split the load across apps.
- Tune the `serviceBus` settings in `host.json`, such as `prefetchCount` and `maxMessageBatchSize`. See [Service Bus trigger settings](service-bus-listener-settings.md#service-bus-extension-settings).

**Service Bus**:

- The Standard tier throttles by credits. Sending, receiving, and settling each use credits, and all entities in the namespace share them, so credits don't map to end-to-end messages a second. In one test, a Standard namespace throttled at about 1,070 messages a second. Move to Premium for steady high volume.
- On Premium, add messaging units when CPU or memory stays high.
- Split work across several queues or subscriptions if one entity limits throughput.

**Learn more**: [Limits and configuration](../../logic-apps-limits-and-config.md), [Edit host and app settings](../../edit-app-settings-host-settings.md), [Service Bus Premium](/azure/service-bus-messaging/service-bus-premium-messaging).

## 2. Bursty traffic

**Workload**: Traffic arrives in spikes, such as after an upstream batch job, and the app must absorb them without long delays.

**Main choice**: Decide how many always-ready instances to keep for the spike, and how long Service Bus can hold the backlog while the app scales out.

**Azure Logic Apps**:

- The runtime scales on its own queued work, not the Service Bus backlog. A paused trigger or a concurrency limit keeps that queue short, so the app might not scale out while Service Bus fills.
- Raise the minimum instance count as a floor for the spike you expect. Raising the plan's maximum burst helps only if the app scales out.
- For drain and scale-out times from testing, see [Drain a spike fast](pattern-01-process-messages-parallel.md#drain-a-spike-fast).

**Service Bus**:

- Messages that wait in the queue unread hold no lock. Only their time to live limits how long they can wait. Set the time to live long enough that a backlog doesn't expire.
- Expired messages go to the dead-letter queue only if dead-lettering on expiration is on. Otherwise, Service Bus removes them.

**Learn more**: [Single-tenant versus multitenant Azure Logic Apps](../../single-tenant-overview-compare.md), [Message expiration](/azure/service-bus-messaging/message-expiration).

## 3. Arrivals faster than processing

**Workload**: Messages arrive faster than runs finish, at least for a while, so runs wait to start.

**Main choice**: Set a trigger concurrency limit. A low limit protects downstream systems but slows the drain. Adding instances doesn't raise the limit, which applies to the workflow across all instances.

- When waiting runs reach their limit, the trigger stops receiving, and new messages stay unread in Service Bus.
- With a peek-lock trigger, the wait before a run starts counts against the message lock.
- For order per key, use sessions instead of a limit of 1.

For the settings and test results, see [Limit concurrent runs](pattern-03-limit-concurrent-runs.md).

## 4. Large messages

**Workload**: Messages carry large payloads, such as documents or files.

**Main choice**: Carry the payload in the message on a Premium namespace, or store it in Blob Storage and send a reference. Either way, plan memory per instance as well as message size. For the size limits, options, and test results, see [Handle large messages](pattern-04-large-messages.md).

If runs slow down or fail when memory runs high, turn on memory-based throttling. An instance then picks up less new work as memory fills. Add these settings to `host.json`:

```json
{
  "version": "2.0",
  "extensions": {
    "workflow": {
      "settings": {
        "JobResourceGovernance.MemoryBasedThrottlingEnabled": "true",
        "JobResourceGovernance.MinimumMemoryUtilization": "75",
        "JobResourceGovernance.MaximumMemoryUtilization": "90"
      }
    }
  }
}
```

- `JobResourceGovernance.MemoryBasedThrottlingEnabled`: Turns on memory-based throttling. The default is `false`.
- `JobResourceGovernance.MinimumMemoryUtilization`: Memory use, in percent, at which the instance starts to pick up less work. The default is 75.
- `JobResourceGovernance.MaximumMemoryUtilization`: Memory use, in percent, at which the instance stops picking up work. The default is 90.

## 5. Ordered processing with sessions

**Workload**: Messages must process in order for each key, such as each customer or order.

**Main choice**: Choose a session key with many distinct values. Each key gets its own ordered stream, and the number of active keys sets how much work runs in parallel. A few busy keys limit throughput no matter how you scale.

Session actions in a stateful workflow need VNet integration and a larger receiver pool. For the setup, settings, and test results, see [Process messages in strict order](pattern-05-strict-order.md).

Scale-in and restarts drop the sessions that an instance holds, so running session work fails and the messages run again on another instance. For details, see [Sessions across instances](service-bus-triggers.md#sessions-across-instances).

## 6. Long processing per message

**Workload**: Each message takes minutes to process, longer than a Service Bus lock lasts by default.

**Main choice**: Hold and renew the message lock until the work finishes, so a failed run leaves the message in the queue. Or let the trigger complete the message, for higher throughput, and own recovery yourself.

- Use a stateful workflow. Stateless runs stop after 5 minutes by default.
- The lock lasts at most 5 minutes, so renew it from a parallel branch for longer work.
- Action retries add to run time. Keep renewing the lock until the retries finish.
- Make processing idempotent. Service Bus can always deliver a message more than once.

For the design, settings, and test results, see [Process long-running work and handle redelivery](pattern-06-peek-lock-long-running.md).

## 7. Fan-out with splitOn and For each

**Workload**: One trigger event produces thousands of runs or loop iterations.

**Main choice**: Use `splitOn` when each item can finish on its own. Use a **For each** loop when you must gather the results.

**What to configure**:

- `splitOn` spreads runs across instances. See [Steady high volume](#1-steady-high-volume).
- A **For each** loop must coordinate its iterations to join the results, so it's slower and uses more compute than `splitOn`.
- Set **For each** parallelism in the loop's `runtimeConfiguration.concurrency.repetitions`. Lower it to protect a slow downstream system.
- For large fan-outs, have a parent workflow call child workflows instead of running one large loop.

**Learn more**: [Loops](../../logic-apps-control-flow-loops.md).

## 8. Rate-limited downstream systems

**Workload**: Runs call systems that limit request rates, such as external APIs, or that slow down under load, such as SQL Server. A workflow that scales out can send calls faster than such a system can handle.

**Main choice**: Pace message releases with the Batch trigger ([Pace message releases](pattern-02-batch-trigger.md)). You set how many messages to release and how often, and you can turn the rate up or down as the downstream system allows. For a fixed limit on calls in flight, use [Limit concurrent runs](pattern-03-limit-concurrent-runs.md).

**What to configure**:

- Size the release rate for the downstream system's peak capacity, not its average.
- Send many rows or events per call where the API allows.
- The Batch trigger holds the backlog in the Logic Apps batch store and releases it at the rate you set. A release limit such as `messageCountLimit` caps one release, not the downstream calls in each time window, so size it with the release interval.

**Learn more**: [Handle throttling problems (429)](../../handle-throttling-problems-429-errors.md).

## Related content

- [Service Bus message processing overview](overview.md)
- [How Service Bus triggers work](service-bus-triggers.md)
- [Service Bus trigger settings](service-bus-listener-settings.md)
- [Settings reference](service-bus-listener-settings.md#settings-reference)
- [Edit host and app settings for Standard logic apps](../../edit-app-settings-host-settings.md)
- [Limits and configuration for Azure Logic Apps](../../logic-apps-limits-and-config.md)