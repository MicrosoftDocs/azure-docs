---
title: Process Service Bus Messages in Parallel
description: Combine an auto-complete Service Bus trigger with splitOn in a stateful workflow so each message gets its own run and messages process in parallel in Standard workflows in Azure Logic Apps.
services: logic-apps
ms.suite: integration
author: rohithah
ms.author: rohithah
ms.reviewer: estfan, azla
ms.topic: concept-article
ms.date: 11/29/2026
#Customer intent: As an integration developer who works with Standard workflows in Azure Logic Apps, I want to process each Service Bus message in its own run so that I get the most throughput and can clear spikes fast.
---

# Process messages in parallel in Azure Logic Apps

[!INCLUDE [logic-apps-sku-standard](../../../../includes/logic-apps-sku-standard.md)]

This article describes a [Service Bus message processing](overview.md) design that uses an auto-complete Service Bus trigger and `splitOn` in a stateful workflow, so each Azure Service Bus message gets its own workflow run.

## When to use this pattern

Use this pattern when messages are independent, the work for each message is short, and downstream systems can take the full rate. It helps in these cases:

- **High, steady volume.** Messages arrive faster than the workflow finishes them, and the backlog grows.
- **Spikes.** A burst fills the queue, and you want it gone in minutes.

If the workflow must act after all messages in a batch finish, such as to aggregate results, use a **For each** loop over the batch instead of `splitOn`.

## Prerequisites and known limitations

### Prerequisites

- A Standard logic app with a stateful workflow. `splitOn` and trigger concurrency work only in stateful workflows.
- The built-in Service Bus trigger, **When messages are available in a queue**, with auto-complete.
- A Service Bus queue. For rates above a few hundred messages a second, use the Premium tier.
- A plan with a minimum instance count high enough for your spikes, and a maximum instance count high enough for your peak.

### Known limitations

- The full message rate reaches downstream systems. This pattern doesn't cap it.
- You can't remove trigger concurrency from a deployed workflow. The trigger fails with `CannotDisableTriggerConcurrency`, so deploy the change under a new workflow name.

## Design

A stateful workflow receives a batch of messages, and `splitOn` starts one run for each message. Each run does the work itself or calls a child workflow.

:::image type="content" source="media/pattern-01-process-messages-parallel/flow-diagram.png" alt-text="Diagram shows a Service Bus queue feeding a stateful workflow trigger that uses splitOn to start one run per message. Each run calls the downstream system, optionally through a child workflow." lightbox="media/pattern-01-process-messages-parallel/flow-diagram.png":::

Messages wait in the queue until the trigger receives them. After `splitOn`, each message is an independent run.

| Part | Choice |
|---|---|
| Trigger | Built-in Service Bus, **When messages are available in a queue** (`receiveQueueMessages`), auto-complete |
| Workflow type | Stateful. `splitOn` and trigger concurrency work only in stateful workflows. |
| `splitOn` | On, so each message gets its own run, history, and retry |
| Trigger concurrency | Off, so runs aren't capped |
| Child workflow | Optional. A stateless child with a Request trigger and a Response action can do the work. |
| Settlement | The trigger completes each message after it hands the message to a run. The workflow has nothing to settle. |

A stateful parent can call a stateless child. In the tests, a stateless child finished the same work sooner than a stateful child. For the results, see [Stateful or stateless child](#stateful-or-stateless-child). Use a child workflow when you want to reuse the processing logic or keep it apart from the trigger.

:::image type="content" source="media/pattern-01-process-messages-parallel/1a-workflow-orders-max-throughput-v2.png" alt-text="Diagram shows a stateful parent workflow with a Service Bus trigger that calls a stateless child workflow." lightbox="media/pattern-01-process-messages-parallel/1a-workflow-orders-max-throughput-v2.png":::

## Required configuration

| Where | Setting | Value | Why |
|---|---|---|---|
| `host.json` | `extensions.serviceBus.maxMessageBatchSize` | Up to 100 | More messages per receive raises throughput. Applies to every Service Bus trigger in the app. |
| Trigger | `maxMessageBatchSize` | Up to 100 | Overrides the `host.json` value for one trigger. For details, see [Trigger parameters](service-bus-triggers.md#trigger-parameters). |
| `host.json` | `extensions.serviceBus.prefetchCount` | On for small messages | Lowers receive latency |
| Plan | Minimum instance count | Warm instances ready for a spike | Lowers latency at the start of a spike |
| Plan | Maximum instance count | High enough for the peak | Lets the app scale out to keep up |
| Service Bus | Tier | Premium for high rates | Raises the rate that the namespace can take |
| Service Bus | Message time to live | Longer than the longest backlog | Messages don't expire while they wait |
| Service Bus | Dead-letter on expiration | On | Expired messages aren't lost |

For where each setting lives, see [Service Bus trigger settings](service-bus-listener-settings.md#settings-reference).

Keep these points in mind:

- Keep actions per run low. Each action in a stateful run adds work, so fewer actions raise throughput.
- To lower spike latency, set a minimum instance count instead of relying on scale-out alone. Extra minimum instances cost money while the queue is empty.
- To cap the rate that reaches downstream systems, use [Pace message releases](pattern-02-batch-trigger.md) or [Limit concurrent runs](pattern-03-limit-concurrent-runs.md).

## Failure behavior

- **The trigger completes each message after it hands the message to a run.** A failed run doesn't return the message to the queue. For details, see [When the trigger completes a message](service-bus-triggers.md#when-the-trigger-completes-a-message).
- **A message can run twice.** If the lock expires or the complete call fails, Service Bus delivers the message again. Make the work idempotent.
- **To keep the message until the work succeeds,** use a peek-lock trigger. The maximum throughput sample includes a peek-lock variant (`orders-max-throughput-peeklock`). For details, see [Process long-running work and handle redelivery](pattern-06-peek-lock-long-running.md).

## Samples

Each sample in the following list implements this pattern and includes its own test. In every test, senders put JSON orders of about 1 KB on a Service Bus queue, and each message ran a child workflow with a Liquid transform, C# custom code, and an Azure Cosmos DB upsert. The numbers are observations from these tests, not limits of the design.

Each sample README includes the infrastructure as code to deploy the sample to a resource group, the test scripts, the full results and charts, and the Application Insights queries, so you can reproduce the results.

### Maximum throughput

This sample finds the highest steady message rate that one logic app keeps up with.

**Setup:** WS3 plan with 10 always-ready instances, Service Bus Premium, and Cosmos DB autoscale.

#### Results summary

| Send rate | Observed result |
|---|---|
| 2,000 msg/s | Kept up on 50 to 60 instances. p50 0.3 s, p95 5.4 s, p99 16.2 s. |
| 3,000 msg/s | Didn't keep up. The app processed about 2,550 msg/s. |

With one trigger workflow, the app stopped keeping up between 2,000 and 3,000 messages a second. Storage throttled first. Above 3,000 messages a second, the queue stayed empty while the backlog grew inside the app, so track finished runs, not queue depth.

:::image type="content" source="media/benchmarks/large-scale-design-a-timeline.png" alt-text="Chart shows the app scaling from 10 to about 83 instances. Above 3,000 messages a second, a backlog of about 1.16 million messages builds up and then drains in about 14 minutes." lightbox="media/benchmarks/large-scale-design-a-timeline.png":::

For the full test setup, results, charts, and queries, see the [maximum throughput sample](https://github.com/Azure/logicapps/tree/master/scalability-patterns/messaging-patterns/patterns/01-parallel-max-throughput).

#### Compare with a For each design

The same test also ran a design that uses a **For each** loop instead of `splitOn`. The trigger received batches of 20 messages, and a loop with a concurrency of 50 called the child workflow for each message. The lock duration was 5 minutes.

| Result | Split each batch | For each loop |
|---|---|---|
| 2,000 msg/s | Kept up on 50 to 60 instances | Kept up on average, but fell about 198,000 messages behind while the app scaled from 33 to 82 instances |
| 3,000 msg/s | Processed about 2,550 msg/s | Processed about 2,600 to 2,700 msg/s |
| Messages not processed | 88 of 6.06 million | 0 of 3.66 million |
| Duplicate runs | About 1.7% | 0.4% |

Splitting each batch is faster, because the trigger hands off each batch and fetches the next one. A **For each** run must wait for every item to finish. Fit each batch inside the lock: an earlier run with batches of 100 and a 1-minute lock ran about 6% of messages twice.

:::image type="content" source="media/benchmarks/large-scale-design-b-timeline.png" alt-text="Chart shows the For each design scaling from 1 to 82 instances with CPU between 70% and 95%. A backlog of about 200,000 messages builds up twice and drains each time." lightbox="media/benchmarks/large-scale-design-b-timeline.png":::

### Increase throughput with more trigger workflows

One trigger receives messages at a limited rate, even when the app has room to scale out. This variant of the maximum throughput sample adds a second workflow with the same trigger and `splitOn` design on the same queue. Each trigger receives its own batches, and Service Bus gives each message to only one of them. Give each copy a different workflow name, and keep the work idempotent, as with one trigger.

**Setup:** Same as the maximum throughput sample, with two trigger workflows on the same app.

#### Results summary

The app kept up with 3,000 messages a second on 70 to 79 instances, with p95 latency of 2.3 s and no lost messages. Both triggers still share the app's storage, which began to throttle at that rate. To go higher, split the load across more than one logic app, each with its own storage.

For the full results, see [Two trigger workflows](https://github.com/Azure/logicapps/blob/master/scalability-patterns/messaging-patterns/patterns/01-parallel-max-throughput/README.md#two-trigger-workflows) in the sample.

### Drain a spike fast

This sample empties the queue as soon as possible after a burst of 30,500 messages.

**Setup:** WS1 plan with a minimum of 1 and a maximum of 20 instances. This test was small. It shows how the design behaves, not its capacity.

#### Results summary

The app drained the spike 38.6 minutes after the load ended, with no failures. It stayed on one instance, so every action slowed while about 20,000 runs waited. By using warm instances, the same design drains far larger spikes: in the [maximum throughput](#maximum-throughput) test, the app drained about 1.16 million messages in about 14 minutes.

For the full test setup, results, charts, and queries, see the [drain a spike fast sample](https://github.com/Azure/logicapps/tree/master/scalability-patterns/messaging-patterns/patterns/01-parallel-drain-backlog).

### Stateful or stateless child

This sample compares child workflow types. The test changed only the child workflow type and sent each variant about 54,000 messages.

**Setup:** WS1 plan with two always-ready instances and a maximum of 20. This test was small. It shows how the design behaves, not its capacity.

#### Results summary

| Metric | Stateless child | Stateful child |
|---|---|---|
| Time from first message to last finished run | 412 s | 1,114 s |
| End-to-end latency p50 / p95 | 153 s / 284 s | 352 s / 454 s |
| Storage transactions | 1.16 million | 5.58 million |

The stateless child finished all the work about 2.7 times sooner. Use a stateless child for short work that doesn't need run history. Use a stateful child when you need history for each child run, and expect a longer tail.

:::image type="content" source="media/pattern-01-process-messages-parallel/child-type-matched-comparison.png" alt-text="Charts compare instances, parent runs per second, queue backlog, and end-to-end latency for a stateless and a stateful child run with the same settings." lightbox="media/pattern-01-process-messages-parallel/child-type-matched-comparison.png":::

For the full test setup, results, charts, and queries, see the [stateful or stateless child sample](https://github.com/Azure/logicapps/tree/master/scalability-patterns/messaging-patterns/patterns/01-parallel-child-workflow-type).

### Monitor this pattern

To track finished runs and latency in Application Insights, use the queries in the [maximum throughput sample](https://github.com/Azure/logicapps/blob/master/scalability-patterns/messaging-patterns/patterns/01-parallel-max-throughput/README.md#monitor-in-application-insights).

## Related content

- [Service Bus message processing overview](overview.md)
- [How Service Bus triggers work](service-bus-triggers.md)
- [Service Bus trigger settings](service-bus-listener-settings.md)
- [Scale Service Bus workflows](scaling-standard.md)
- [Stateful and stateless workflows](../../single-tenant-overview-compare.md#stateful-and-stateless-workflows)
- [Edit host and app settings](../../edit-app-settings-host-settings.md)
- [Service Bus built-in connector](/azure/logic-apps/connectors/built-in/reference/servicebus/)
