---
title: Pace Message Releases with the Batch Trigger
description: Move Service Bus messages into the Logic Apps batch store and release them on a schedule with the Batch trigger in Standard workflows, to pace work for downstream systems or spread a backlog over a time window.
services: logic-apps
ms.suite: integration
author: rohithah
ms.author: rohithah
ms.reviewer: estfan, azla
ms.topic: concept-article
ms.date: 11/26/2026
#Customer intent: As an integration developer, I want to use the Batch trigger in Standard workflows to control how fast Service Bus messages reach downstream systems.
---

# Pace message releases in Azure Logic Apps

[!INCLUDE [logic-apps-sku-standard](../../../../includes/logic-apps-sku-standard.md)]

This article describes a [Service Bus message processing](overview.md) design that paces work by using the Logic Apps Batch trigger. An ingress workflow reads messages from the queue and sends each one to the Logic Apps batch store. The messages leave the Service Bus queue at that point and wait in the batch store. The ingress trigger completes each message when it hands the message to the run, so the Service Bus lock duration and message time to live no longer apply. The batch store doesn't expire or dead-letter messages, so set the release schedule to drain the backlog within your time limits. A receiver workflow with a Batch trigger then releases them on a schedule. You choose how often releases happen and the most messages that one release can carry. To raise throughput, run several ingress and receiver pairs.

> [!NOTE]
>
> A *Service Bus message batch* is the set of messages that the Service Bus trigger receives together. The *Batch trigger* is a different feature: it releases messages from the Logic Apps batch store. This article uses the Batch trigger.

## When to use this pattern

Use this pattern when the pace of the work matters more than the pace of arrival:

- **Scheduled pacing.** A downstream system needs work at a steady pace, whatever the incoming rate. Small trickles of work should flow without bursts.
- **Spread a backlog over a window.** A large drop of messages must be processed evenly over a set time, such as 30 minutes.

If you only need to cap how many runs call a target at once, use [Limit concurrent runs](pattern-03-limit-concurrent-runs.md). If you need the most throughput, use [Process messages in parallel](pattern-01-process-messages-parallel.md).

## Prerequisites and known limitations

### Prerequisites

- A Standard logic app with three stateful workflows: ingress, a receiver with the Batch trigger, and a batch-item workflow.
- The built-in Service Bus trigger, **When messages are available in a queue**, with auto-complete.
- The host settings and app setting in [Host and app settings](#host-and-app-settings). Without them, the shortest release interval is 10 seconds.
- Runtime scale monitoring turned on and a maximum instance count set on the plan. The tests used the WS1 plan, and the WS3 plan for the sustained rate tests.

### Known limitations

- `messageCountLimit` ranges from 1 to 8,000 and caps the size of one release. It isn't a strict rate. You set it in code view.
- A failed run doesn't return its message to the queue. For details, see [Failure behavior](#failure-behavior).

## Design

:::image type="content" source="media/pattern-02-batch-trigger/flow-diagram.png" alt-text="Diagram shows an ingress workflow that reads messages from a Service Bus queue and sends each to a batch store. A scheduled release starts one processing run per message, which calls the downstream system." lightbox="media/pattern-02-batch-trigger/flow-diagram.png":::

The ingress workflow moves messages out of the queue and into the Logic Apps batch store. The release schedule and `messageCountLimit` set how much work reaches the processing workflows.

The design has three workflows, all stateful:

| Workflow | Trigger | Main action |
|---|---|---|
| Ingress | Built-in Service Bus, **When messages are available in a queue** (`receiveQueueMessages`), auto-complete, `splitOn` | **Send to batch** |
| Receiver | **Batch** with a release recurrence and `messageCountLimit` | Calls the batch-item workflow with the released messages |
| Batch item | **Request**, `splitOn` over the released messages | Calls the shared child workflow for each order |

:::image type="content" source="media/pattern-02-batch-trigger/workflow-ingress.png" alt-text="Diagram shows the ingress workflow, which reads Service Bus messages and sends each one to a batch." lightbox="media/pattern-02-batch-trigger/workflow-ingress.png":::

:::image type="content" source="media/pattern-02-batch-trigger/workflow-receiver.png" alt-text="Diagram shows the receiver workflow, which releases batches on a schedule and calls the batch-item workflow." lightbox="media/pattern-02-batch-trigger/workflow-receiver.png":::

:::image type="content" source="media/pattern-02-batch-trigger/workflow-process-batch-item.png" alt-text="Diagram shows the batch-item workflow, which splits the batch into one run for each order." lightbox="media/pattern-02-batch-trigger/workflow-process-batch-item.png":::

## Scale out with multiple pairs

One receiver releases at most `messageCountLimit` messages each release interval, and its schedule doesn't speed up when the app scales out. To raise throughput, run several *pairs*. A pair is one ingress workflow and the receiver that it sends to. Each pair adds its own release capacity:

*release ceiling* ≈ number of pairs × `messageCountLimit` ÷ release interval

For example, 8 pairs with `messageCountLimit` set to 500 and a 1-second interval can release about 4,000 messages a second. In practice, releases arrive a little later than the interval, so measure the ceiling under load.

:::image type="content" source="media/pattern-02-batch-trigger/multiple-pairs.png" alt-text="Diagram shows several ingress workflows reading from the same Service Bus queue. Each sends messages to its own receiver workflow, and all receivers call the same process-batch-item workflow." lightbox="media/pattern-02-batch-trigger/multiple-pairs.png":::

How the workflows fit together:

- **Ingress workflows read the same queue.** Each one uses the same Service Bus trigger on the same queue, so they act as competing consumers. Service Bus hands each message to one of them.
- **Each ingress workflow sends to its own receiver.** In the **Send to batch** action, `host.workflow.id` names the receiver of that pair, such as `orders-receiver-2`. The batch name can be the same in every pair, because each receiver keeps its own batch.
- **Each receiver has its own schedule.** Every receiver has the same Batch trigger with its own recurrence and `messageCountLimit`. The receivers release on their own schedules, not in step.
- **All receivers share the processing workflows.** Each receiver calls the same batch-item workflow, which calls the same child workflow. Only the ingress and receiver workflows are copied.

To add a pair, copy an ingress workflow and a receiver workflow, give each a new name, and change the copied ingress workflow's **Send to batch** action to point to the new receiver. For example, the ingress action in the second pair:

```json
"Send_to_batch": {
  "type": "SendToBatch",
  "inputs": {
    "host": {
      "workflow": { "id": "orders-receiver-2" },
      "triggerName": "Batch_messages"
    },
    "batchName": "orders",
    "partitionName": "default",
    "messageId": "@triggerBody()?['messageId']",
    "content": "@triggerBody()"
  }
}
```

Pairs can also run in more than one app. Each app reads the same queue and brings its own CPU, which helps when ingress runs use most of one app's CPU.

For results with 2 and 8 pairs at 1,000 and 2,000 messages a second, see [Scheduled pacing: sustained rate](#scheduled-pacing-sustained-rate).

## Required configuration

### Release settings

Choose the release recurrence and `messageCountLimit` for the goal:

| Goal | Release recurrence | `messageCountLimit` | Samples |
|---|---|---|---|
| Scheduled pacing | Short, such as 1 to 3 seconds | The pace that you want downstream times the interval. Use a small value, such as 5, for a trickle. | [02-batch-steady-drain](https://github.com/Azure/logicapps/tree/master/scalability-patterns/messaging-patterns/patterns/02-batch-steady-drain), [02-batch-fixed-rate](https://github.com/Azure/logicapps/tree/master/scalability-patterns/messaging-patterns/patterns/02-batch-fixed-rate), [02-batch-trickle](https://github.com/Azure/logicapps/tree/master/scalability-patterns/messaging-patterns/patterns/02-batch-trickle), [02-batch-sustained-rate](https://github.com/Azure/logicapps/tree/master/scalability-patterns/messaging-patterns/patterns/02-batch-sustained-rate) |
| Spread a backlog over a window | Short | `ceil(backlog × interval / window)` | [02-batch-window](https://github.com/Azure/logicapps/tree/master/scalability-patterns/messaging-patterns/patterns/02-batch-window) |

`messageCountLimit` caps the size of one release. It isn't a strict rate: releases can be smaller, and when release runs overlap, a single second can see more than the limit. To release more messages a second than one receiver allows, see [Scale out with multiple pairs](#scale-out-with-multiple-pairs).

`messageCountLimit` ranges from 1 to 8,000. You can't combine it with a top-level `messageCount` or `batchSize`, and you set it in code view. Use `messageCountLimit`, not `messageCount`, with a recurrence. In the trickle test, `messageCount` with a recurrence released bursts of 39 messages.

```json
"triggers": {
  "Batch_messages": {
    "type": "Batch",
    "inputs": {
      "mode": "Inline",
      "configurations": {
        "orders": {
          "releaseCriteria": {
            "recurrence": {
              "frequency": "Second",
              "interval": 1,
              "messageCountLimit": 50
            }
          }
        }
      }
    }
  }
}
```

### Host and app settings

Each `Runtime.` key under `extensions.workflow.settings` sets the matching `Microsoft.Azure.Workflows.` runtime setting. For example, `Runtime.BatchConfiguration.MinimumRecurrenceInterval` sets the shortest allowed release interval, which is 10 seconds by default.

With the defaults, releases come at most every 10 seconds, start up to 5 seconds late, and leave in 15-second bursts, so downstream load arrives in spikes. To release every second, the samples set these host settings in **host.json** under `extensions.workflow.settings`:

| Setting | Value | Why |
|---|---|---|
| `Runtime.BatchConfiguration.MinimumRecurrenceInterval` | `00:00:01` | Allows a 1-second release recurrence. |
| `Runtime.BatchConfiguration.AllowMessageCountInRecurrence` | `true` | Turns on `recurrence.messageCountLimit`. |
| `Runtime.FlowBatchTriggerReleaseJob.ExecutionInterval` | `00:00:00.100` | Checks for due releases every 100 ms, so releases start close to schedule. |
| `Runtime.FlowBatchTriggerPushJob.ExecutionInterval` | `00:00:01` | Pushes released batches every second. |

Also set the app setting `Microsoft.Azure.Workflows.FlowBatchTriggerPushJob.DisableSafetyLimitsRelease` to `true`. By default, the batch store releases messages early, outside the recurrence, when safety limits are reached. With this setting on, messages wait for the scheduled release, so the schedule sets the pace.

### Plan settings

Set the plan's maximum instance count and turn on runtime scale monitoring. Without runtime scale monitoring, the Service Bus trigger took about five minutes to start, and a steady-drain test on at most five instances reached only 0.7 messages a second.

## Failure behavior

- **The ingress trigger completes each message after it hands the message to a run.** For details, see [When the trigger completes a message](service-bus-triggers.md#when-the-trigger-completes-a-message). If a later step fails, Service Bus doesn't deliver the message again. Handle failures in the runs.
- **Stopping the app doesn't clear the batch store.** Messages that wait there are released when the app starts again.
- **Each message costs several workflow runs.** Ingress, receiver, batch-item, and child runs all use CPU, so the plan can run out of CPU before the schedule limits you.

## Samples

Each sample uses the same three workflows and differs in the release settings, the plan size, and the load test. The sample README has the infrastructure as code to deploy it to a resource group, the load test scripts, the full results and charts, the Application Insights queries, and a dashboard, so you can repeat the test.

> [!NOTE]
>
> For how many messages a second one app can process, see [Maximum throughput](pattern-01-process-messages-parallel.md#maximum-throughput).

All tests had runtime scale monitoring on. In each results summary, the *release rate* is how fast messages left the batch store, and the *processing rate* is how fast the child runs finished.

### Scheduled pacing: sustained rate

**Sample:** [02-batch-sustained-rate](https://github.com/Azure/logicapps/tree/master/scalability-patterns/messaging-patterns/patterns/02-batch-sustained-rate)

**Setup:** WS3 plan with up to 100 instances. Each test sent 1,000 messages a second for 30 minutes. Configuration A used 2 [pairs](#scale-out-with-multiple-pairs) that release up to 200 messages each, and configuration B used 8 pairs that release up to 500 messages each. All other settings were the same.

#### Sustained rate results summary

| Metric | A: 2 pairs, up to 200 each | B: 8 pairs, up to 500 each |
|---|---|---|
| Processing rate | **254 messages/s** | **1,002 messages/s** |
| Backlog | Grew to about 1.36 million in the batch store | 7,000 to 10,000 |
| Send to done p95 | 2,504 s | 17.9 s |
| Instances, max | 22 | 55 |

In configuration A, the release schedule set the processing rate: every release was full, and the rest of the messages waited in the batch store. A configuration like A holds the downstream load near a chosen level, at the cost of a growing backlog and latency. In configuration B, the release ceiling was well above the incoming rate, so processing kept up while releases still smoothed bursts.

:::image type="content" source="media/pattern-02-batch-trigger/sustained-a-rates.png" alt-text="Chart shows the incoming rate against a processing rate held at about 254 messages a second for configuration A." lightbox="media/pattern-02-batch-trigger/sustained-a-rates.png":::

:::image type="content" source="media/pattern-02-batch-trigger/sustained-b-rates.png" alt-text="Chart shows the processing rate matching the incoming rate of 1,000 messages a second for configuration B." lightbox="media/pattern-02-batch-trigger/sustained-b-rates.png":::

For the full setup, results, charts, and queries, see the [sustained rate sample](https://github.com/Azure/logicapps/tree/master/scalability-patterns/messaging-patterns/patterns/02-batch-sustained-rate).

#### Raise throughput further

Each message costs an ingress run before it reaches the batch store, so one app can spend most of its CPU on ingress at high incoming rates. In a test at 2,000 messages a second into one app, ingress used 87% to 96% of the plan CPU, and processing fell far behind the incoming rate. To raise throughput, use these options:

- **Add ingress and receiver pairs.** Each pair adds release capacity. For the design, see [Scale out with multiple pairs](#scale-out-with-multiple-pairs).
- **Raise `messageCountLimit` or shorten the release interval** when releases, not CPU, set the rate.
- **Split the pairs across more apps on separate plans.** Each app reads the same queue as a competing consumer and brings its own CPU for ingress. This option raises throughput when ingress CPU limits one app.
- **Size the downstream system for the release rate.** For example, raise the Azure Cosmos DB throughput so that throttling doesn't limit processing.

**Setup:** To test the last two options together, the pairs were split across two apps. Each app ran on its own WS3 plan that could scale to 100 instances and ran 8 pairs that release up to 500 messages each. Both apps read the same queue. The test sent 2,000 messages a second for 30 minutes, 3,599,889 messages in total.

**Two apps results summary**

| Metric | App A | App B | Both apps |
|---|---|---|---|
| Processing rate | 524 messages/s | 1,470 messages/s | **1,994 messages/s** |
| Send to done p50 / p95 | 5.6 s / 14.1 s | 11.6 s / 30.6 s | 9.7 s / 27.4 s |
| Instances, max | 29 | 72 | 99 |

Processing matched the incoming rate, and the queue emptied about 4 minutes after sending stopped. Each app scales on its own, so the apps don't split the work evenly. Here, app B ran more instances and took three quarters of the messages.

:::image type="content" source="media/pattern-02-batch-trigger/scaleout-rates.png" alt-text="Chart shows the combined processing rate of two apps matching the incoming rate of 2,000 messages a second." lightbox="media/pattern-02-batch-trigger/scaleout-rates.png":::

For the full setup, results, charts, and queries, see [Scale out across apps](https://github.com/Azure/logicapps/blob/master/scalability-patterns/messaging-patterns/patterns/02-batch-sustained-rate/README.md#scale-out-across-apps).

### Scheduled pacing: steady drain

**Sample:** [02-batch-steady-drain](https://github.com/Azure/logicapps/tree/master/scalability-patterns/messaging-patterns/patterns/02-batch-steady-drain)

**Setup:** WS1 plan with up to 20 instances. The receiver released up to 200 messages every second. The test sent 60,800 messages.

#### Steady drain results summary

All 60,800 messages were processed at 50.5 messages per second on average, with a send-to-done p95 of 556 seconds. The 200 cap wasn't the limit: the release schedule and the work in each release set the pace.

:::image type="content" source="media/pattern-02-batch-trigger/steady-drain-rates.png" alt-text="Chart shows the incoming rate against the processing rate for the steady drain test." lightbox="media/pattern-02-batch-trigger/steady-drain-rates.png":::

For the full setup, results, charts, and queries, see the [steady drain sample](https://github.com/Azure/logicapps/tree/master/scalability-patterns/messaging-patterns/patterns/02-batch-steady-drain).

### Scheduled pacing: fixed target

**Sample:** [02-batch-fixed-rate](https://github.com/Azure/logicapps/tree/master/scalability-patterns/messaging-patterns/patterns/02-batch-fixed-rate)

**Setup:** WS1 plan. The goal was about 50 messages per second, with `messageCountLimit` set to 50 and a 1-second recurrence. The test sent 65,610 messages.

#### Fixed target results summary

All messages were processed. Releases came about every 1.16 seconds, not every second, so processing stayed at about 42 messages per second, below the target. To enforce a strict rate on a downstream system, limit the caller instead, such as with an Azure API Management rate limit.

:::image type="content" source="media/pattern-02-batch-trigger/fixed-rate-rates.png" alt-text="Chart shows the incoming rate against the processing rate for the fixed rate test." lightbox="media/pattern-02-batch-trigger/fixed-rate-rates.png":::

For the full setup, results, charts, and queries, see the [fixed rate sample](https://github.com/Azure/logicapps/tree/master/scalability-patterns/messaging-patterns/patterns/02-batch-fixed-rate).

### Scheduled pacing: trickle

**Sample:** [02-batch-trickle](https://github.com/Azure/logicapps/tree/master/scalability-patterns/messaging-patterns/patterns/02-batch-trickle)

**Setup:** WS1 plan. The goal was to let a burst flow out in small, even releases. The test sent 15,050 messages at about 50 a second for 5 minutes, with a cap of 5 for each 1-second release.

#### Trickle results summary

Releases averaged 4.8 messages, processing averaged 2.77 messages a second, and all messages finished in about 85 minutes.

:::image type="content" source="media/pattern-02-batch-trigger/trickle-timeline.png" alt-text="Chart shows the trickle timeline with the incoming burst and the slow, steady drain." lightbox="media/pattern-02-batch-trigger/trickle-timeline.png":::

For the full setup, results, charts, and queries, see the [trickle sample](https://github.com/Azure/logicapps/tree/master/scalability-patterns/messaging-patterns/patterns/02-batch-trickle).

### Spread a backlog over a window

**Sample:** [02-batch-window](https://github.com/Azure/logicapps/tree/master/scalability-patterns/messaging-patterns/patterns/02-batch-window)

**Setup:** WS1 plan. The goal was to spread 29,160 messages over a 30-minute window, with `messageCountLimit` set to 17.

#### Window results summary

Every release carried 17 messages, but releases came about every 1.1 seconds, not every second, so the drain took 35.4 minutes instead of 30.

:::image type="content" source="media/pattern-02-batch-trigger/window-rates.png" alt-text="Chart shows the incoming rate against the processing rate for the window test." lightbox="media/pattern-02-batch-trigger/window-rates.png":::

For the full setup, results, charts, and queries, see the [window sample](https://github.com/Azure/logicapps/tree/master/scalability-patterns/messaging-patterns/patterns/02-batch-window).

### Drain a backlog before a deadline

**Sample:** [02-batch-deadline](https://github.com/Azure/logicapps/tree/master/scalability-patterns/messaging-patterns/patterns/02-batch-deadline)

**Setup:** Up to 20 instances. The goal was to process a backlog of 100,000 messages within 10 minutes, which requires about 167 messages per second. Two pairs each released up to 100 messages every second, for a ceiling of 200 messages per second.

#### Deadline results summary

The queue emptied in 6.3 minutes, but the backlog moved into the batch store and waited there. Releases averaged 50 messages, not 100, so processing averaged about 99 messages per second. Only 27,240 messages finished by the deadline, and all 100,000 finished after about 20 minutes. All 20 instances ran at 96% to 100% CPU, because each message costs four workflow runs. For a hard deadline at this scale, use [Process messages in parallel](pattern-01-process-messages-parallel.md).

For the full setup, results, charts, and queries, see the [deadline sample](https://github.com/Azure/logicapps/tree/master/scalability-patterns/messaging-patterns/patterns/02-batch-deadline).

### Heavy load on one pair

**Sample:** [02-batch-vs-concurrency](https://github.com/Azure/logicapps/tree/master/scalability-patterns/messaging-patterns/patterns/02-batch-vs-concurrency)

**Setup:** WS1 plan. The goal was to see what happens when one release schedule faces far more messages than it can release. The test sent 119,180 messages at about 500 per second for 4 minutes to one pair that released up to 200 messages every second.

#### Heavy load results summary

The batch-item runs piled up on one instance, which reached 99% CPU, so each run took about 4 minutes. About 94,000 messages were still waiting after 20 minutes, and send to done was 899 s at p50 and 1,021 s at p95. To process this much load, [add ingress and receiver pairs](#scale-out-with-multiple-pairs), or use [Process messages in parallel](pattern-01-process-messages-parallel.md).

:::image type="content" source="media/pattern-02-batch-trigger/heavy-load-timeline.png" alt-text="Chart shows the heavy-load timeline with incoming messages, processing rate, and runs in flight." lightbox="media/pattern-02-batch-trigger/heavy-load-timeline.png":::

For the full setup, results, charts, and queries, see the [batch trigger compared with concurrency sample](https://github.com/Azure/logicapps/tree/master/scalability-patterns/messaging-patterns/patterns/02-batch-vs-concurrency).

### Monitor this pattern in Application Insights

To track release rate, batch store backlog, and send-to-done latency, use the Application Insights queries in [Monitor in Application Insights](https://github.com/Azure/logicapps/blob/master/scalability-patterns/messaging-patterns/patterns/02-batch-steady-drain/README.md#monitor-in-application-insights). Each sample has the same section with queries for its test.

## Related content

- [Service Bus message processing overview](overview.md)
- [How Service Bus triggers work](service-bus-triggers.md)
- [Limit concurrent runs](pattern-03-limit-concurrent-runs.md)
- [Scale Service Bus workflows](scaling-standard.md)
- [Send, receive, and batch process messages](../../logic-apps-batch-process-send-receive-messages.md)
