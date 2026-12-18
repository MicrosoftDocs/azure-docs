---
title: Handle Large Messages
description: Combine an auto-complete Service Bus trigger, a stateful workflow, and splitOn with a claim check in Blob Storage or Service Bus Premium to handle large messages in Standard workflows.
services: logic-apps
ms.suite: integration
author: rohithah
ms.author: rohithah
ms.reviewer: estfan, azla
ms.topic: concept-article
ms.date: 11/26/2026
#Customer intent: As an integration developer who works with Standard workflows in Azure Logic Apps, I want to handle large Service Bus messages so that my workflows don't run out of memory or hit size limits.
---

# Handle large messages in Azure Logic Apps

[!INCLUDE [logic-apps-sku-standard](../../../../includes/logic-apps-sku-standard.md)]

This article describes a [Service Bus message processing](overview.md) design that combines an auto-complete Service Bus trigger, a stateful workflow, and `splitOn` with one of two ways to carry a large payload: a claim check in Blob Storage, or the message itself on Service Bus Premium.

## When to use this pattern

Use this pattern when payloads approach the message size limit of your Service Bus tier, or are large enough to put pressure on memory or storage in your workflows. Large messages cause these problems:

- Stateful runs store the inputs and outputs of each action, so each action that handles the payload adds storage traffic and slows runs.
- Large payloads raise memory use and can slow or stall runs.
- Large payloads can hit size limits and cause out-of-memory errors.

The following table compares the two options:

| Option | Goal | Core design | Measure of success |
|---|---|---|---|
| [Claim check](#claim-check) | Large payloads on any tier | Claim check through Blob Storage | Latency and cost per message |
| [Service Bus Premium](#large-messages-in-service-bus-premium) | Large payloads with no extra store | Service Bus Premium, few actions touch the body | Latency, memory use |

## Prerequisites and known limitations

### Prerequisites

- A Standard logic app with a stateful workflow. `splitOn` works only in stateful workflows.
- The built-in Service Bus trigger **When messages are available in a queue**, with auto-complete and `splitOn` on.
- For the claim check: an Azure Storage account for the payloads, with a lifecycle rule to delete old blobs. Any Service Bus tier works.
- For Service Bus Premium: a Premium namespace with the queue's maximum message size raised to fit the payload, and a low `extensions.serviceBus.maxMessageBatchSize` in host.json.

### Known limitations

- Service Bus Standard allows 256 KB per message, Premium up to 100 MB, and a Logic Apps action 105 MB per input or output.
- The built-in Blob read action loads the whole blob into memory.
- The claim check blob must outlive all retries and dead-letter handling.
- Premium costs more than Standard, whatever the load.

## Design

Both options follow the same rule: read only the part of the payload you need. Put routing data in message properties, so the workflow can branch without opening the body. Fewer actions that handle the payload mean less memory use and storage traffic per run, which keeps runs fast.

:::image type="content" source="media/pattern-04-large-messages/inline-vs-claim-check.png" alt-text="Diagram compares two designs. Inline payload: a producer sends the full payload to a Premium queue, and the workflow reads it. Claim check: the producer writes the payload to Blob Storage and sends a small message with the blob URL, and the consumer reads the blob." lightbox="media/pattern-04-large-messages/inline-vs-claim-check.png":::

With a claim check, the message and the run carry only a reference. The body moves once, from Blob Storage to the step that needs it, instead of through every step.

### Claim check

The producer writes the payload to Azure Blob Storage and sends a small message with the blob URL and key properties. The workflow reads the blob only in the step that needs it.

| Part | Choice |
|---|---|
| Producer | Writes the blob, then sends a message with the blob URL |
| Trigger | Built-in Service Bus, **When messages are available in a queue** (`receiveQueueMessages`), auto-complete |
| Workflow type | Stateful. `splitOn` works only in stateful workflows. Stateful runs store each action's inputs and outputs, so keep the payload out of the run. |
| `splitOn` | On |
| Processing | Branch on properties. Pass the blob reference onward; don't load the blob into the run unless a step needs the content. |
| Cleanup | Delete the blob after processing and recovery finish, or use a lifecycle rule |

:::image type="content" source="media/pattern-04-large-messages/5a-workflow-orders-claim-check.png" alt-text="Diagram shows the orders-claim-check workflow trigger and actions in run order." lightbox="media/pattern-04-large-messages/5a-workflow-orders-claim-check.png":::

### Large messages in Service Bus Premium

Send the payload in the message on a Premium namespace, and minimize the number of actions that access the body.

| Part | Choice |
|---|---|
| Trigger | Built-in Service Bus, **When messages are available in a queue** (`receiveQueueMessages`), auto-complete |
| Workflow type | Stateful, with few actions |
| `splitOn` | On |
| Processing | One action reads the body; the rest use properties |

:::image type="content" source="media/pattern-04-large-messages/5b-workflow-orders-premium-large.png" alt-text="Diagram shows the orders-premium-large workflow trigger and actions in run order." lightbox="media/pattern-04-large-messages/5b-workflow-orders-premium-large.png":::

## Required configuration

### Claim check

| Where | Setting | Value | Why |
|---|---|---|---|
| Message | Properties | Routing data and the blob URL | Lets the workflow branch without reading the blob |
| Storage | Lifecycle rule | Delete payload blobs after processing and recovery can no longer need them | Removes old payloads without deleting ones a retry still needs |
| Service Bus | Tier | Any | Messages stay small |

### Service Bus Premium

| Where | Setting | Value | Why |
|---|---|---|---|
| Service Bus | Tier | Premium | Allows large messages |
| Service Bus | Maximum message size | Raise to fit the payload | Rejects messages over the limit otherwise |
| `host.json` | `extensions.serviceBus.maxMessageBatchSize` | Low | Limits how many large messages the app holds in memory at once |
| Plan | Tier | WS2 or WS3 for more memory. Not measured; the tests used only WS1. | More memory per instance |

The following table lists message size limits:

| Component | Limit |
|---|---|
| Service Bus Standard | 256 KB per message |
| Service Bus Premium | Up to 100 MB per message (AMQP) |
| Built-in Service Bus connector | Over 1 MB, up to the namespace limit |
| Azure Logic Apps action | 105 MB per input or output |

## Failure behavior

- **The trigger completes the message after it hands the message to a run.** If a run fails, the message isn't delivered again. For the trade-off, see [When the trigger completes a message](service-bus-triggers.md#when-the-trigger-completes-a-message). To retry or dead-letter failed work, see [Process long-running work and handle redelivery](pattern-06-peek-lock-long-running.md).
- **The claim check needs the blob until all recovery finishes.** If the blob is gone, the message can't be processed. Keep the blob through retries, redelivery, and dead-letter handling, not just until the message time to live ends. Delete it only after the work succeeds or you handle the dead-lettered message.
- **A claim check keeps the queue small but doesn't cut the work if the workflow reads the whole blob.** Each message also needs an extra write and read.
- **Memory pressure can stall runs without errors.** Memory use grows with payload size, and runs can slow from seconds to minutes with no failure reported. Watch memory, not only failures.

## Samples

Each sample below implements one option of this pattern and has its own test. Both tests sent 1,200 messages with 1-MB to 5-MB payloads at two messages a second for 10 minutes.

Each sample README has the infrastructure as code to deploy the sample to a resource group, the test scripts, the full results and charts, and the Application Insights queries, so you can reproduce the results.

### Claim check sample

This sample carries large payloads through Blob Storage and sends only a reference on the queue.

**Setup:** WS1 plan, Service Bus Standard, a storage account for the payloads, `extensions.serviceBus.maxMessageBatchSize` set to 10, and no trigger concurrency limit. The workflow read the whole blob.

#### Results summary

This test shows a claim check that keeps the queue small, not the memory savings of passing only the reference. The queue didn't drain. Only 64 of the 251 parent runs that started finished in the measured window. Later, runs stopped finishing while the app kept starting new ones.

| Metric | Value |
|---|---|
| Parent runs started / ended | 251 / 64 |
| End-to-end latency p50 / p95 | 920 s / 1,163 s |
| Peak queue backlog | 752 |
| Memory working set | 2.5 to 2.77 GB on WS1 |
| Failures, dead letters, size or memory errors | 0 |

:::image type="content" source="media/pattern-04-large-messages/5a-timeline.png" alt-text="Chart shows claim check sends, completions, backlog, instance count, CPU, and memory per minute." lightbox="media/pattern-04-large-messages/5a-timeline.png":::

For the full test setup, results, charts, and queries, see the [claim check sample results](https://github.com/Azure/logicapps/blob/master/scalability-patterns/messaging-patterns/patterns/04-large-messages-claim-check/README.md#results).

### Service Bus Premium sample

This sample sends the full payload in the message on a Premium namespace.

**Setup:** WS1 plan, Service Bus Premium with 1 messaging unit, the queue maximum message size raised to 10 MB, `extensions.serviceBus.maxMessageBatchSize` set to 10, and no trigger concurrency limit.

#### Results summary

The Premium sample ended more than twice as many runs as the claim check because it doesn't read the payload a second time, but the queue still didn't drain. At about 2.7 GB of memory, run duration grew from seconds to minutes.

| Metric | Value |
|---|---|
| Parent runs started / ended | 205 / 155 |
| End-to-end latency p50 / p95 | 259 s / 1,065 s |
| Peak queue backlog | 996 |
| Memory working set | 0.9 to 1.7 GB, then 2.65 to 2.72 GB |
| Failures, dead letters, size or memory errors | 0 |
| Premium cost | about $0.93 an hour, whatever the load |

:::image type="content" source="media/pattern-04-large-messages/5b-premium-large-e2e-latency.png" alt-text="Chart shows Premium sample latency rising from seconds to minutes as memory fills." lightbox="media/pattern-04-large-messages/5b-premium-large-e2e-latency.png":::

For the full test setup, results, charts, and queries, see the [Service Bus Premium sample results](https://github.com/Azure/logicapps/blob/master/scalability-patterns/messaging-patterns/patterns/04-large-messages-premium/README.md#results).

### What limited throughput

In these tests, neither option kept up with two messages per second of 1-MB to 5-MB payloads on WS1. Both reached a memory plateau of about 2.7 GB per instance, after which runs slowed from seconds to minutes. Neither option reported size or memory errors. To raise throughput for large payloads, use these options:

- **Pass only the reference.** Load the payload in the step that needs it, not in the parent workflow, so fewer runs hold a full payload in memory at once.
- **Lower the number of payloads in memory on each instance.** Reduce `extensions.serviceBus.maxMessageBatchSize`, or set a trigger concurrency limit, so that each instance holds fewer payloads at once and the plan scales out instead.
- **Use a plan with more memory.** WS2 and WS3 instances have more memory than WS1.
- **Watch memory, not only failures,** and scale before memory reaches a plateau.

### Monitor this pattern

To track runs, size and memory errors, and memory use in Application Insights, see the queries in the [claim check sample](https://github.com/Azure/logicapps/blob/master/scalability-patterns/messaging-patterns/patterns/04-large-messages-claim-check/README.md#monitor-in-application-insights). Both samples use the same queries.

## Related content

- [Service Bus message processing overview](overview.md)
- [How Service Bus triggers work](service-bus-triggers.md)
- [Scale Service Bus workflows: large messages](scaling-standard.md#4-large-messages)
- [Handle large messages in workflows](../../logic-apps-handle-large-messages.md)
- [Large message support in Service Bus Premium](/azure/service-bus-messaging/service-bus-premium-messaging#large-messages-support)
