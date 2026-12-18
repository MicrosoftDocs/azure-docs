---
title: Service Bus Message Processing in Azure Logic Apps
description: Learn how to process Service Bus messages with Standard workflows and the built-in Service Bus trigger, and choose a design that fits your requirement.
services: logic-apps
ms.suite: integration
author: rohithah
ms.author: rohithah
ms.reviewer: estfan, azla
ms.topic: overview
ms.date: 11/28/2026
#Customer intent: As an integration developer who works with Standard workflows in Azure Logic Apps, I want to understand Service Bus triggers and how to combine them with workflow features so that I can choose a design that fits my requirement.
---

# Service Bus message processing with Standard workflows in Azure Logic Apps

[!INCLUDE [logic-apps-sku-standard](../../../../includes/logic-apps-sku-standard.md)]

This overview helps you process Azure Service Bus messages in Standard logic apps that use the built-in Service Bus trigger. A design that works for steady traffic can fail under spikes, ordered keys, slow work, large messages, or mixed priorities. The right design depends on the trigger you pick and the workflow features you combine with it.

The articles in this section cover two areas: how the Service Bus triggers work, and design patterns that pair a trigger with workflow features.

## How Service Bus triggers work

Start with these articles to learn what happens between a message arriving in a queue and a workflow run.

| Article | What it covers |
|---|---|
| [How Service Bus triggers work](service-bus-triggers.md) | Trigger types, how each trigger settles messages, and when settlement happens in stateful and stateless workflows |
| [Service Bus trigger settings](service-bus-listener-settings.md) | The controls for messages per batch, concurrent runs, prefetch, and instances, and where each setting lives |
| [Scale Service Bus workflows](scaling-standard.md) | Choose designs and settings by workload, such as steady volume, bursts, ordering, long processing, and large messages |

The most important choice is who settles the message:

- **Automatic completion.** The **When messages are available in a queue** and **When messages are available in a topic** triggers complete messages for you when they hand them to the workflow. If the run fails later, Service Bus doesn't deliver the message again, so your workflow owns recovery.
- **Peek-lock settlement.** The peek-lock triggers leave the message locked. The workflow must complete, abandon, dead-letter, or defer the message before the lock expires. If the workflow doesn't, Service Bus delivers the message again.

For when settlement happens in stateful and stateless workflows, see [How Service Bus triggers work](service-bus-triggers.md).

## Choose a design pattern

Each design pattern pairs a trigger with workflow features for one requirement. Most workloads combine two or three patterns. Start with the requirement that's hardest to meet.

| Your requirement | Suggested pattern |
|---|---|
| Process independent messages at high volume, or clear a spike fast | [Process messages in parallel](pattern-01-process-messages-parallel.md) |
| Pace messages sent downstream at a sustained rate | [Pace message releases](pattern-02-batch-trigger.md) |
| Keep the number of concurrent calls to a downstream system under a limit | [Limit concurrent runs](pattern-03-limit-concurrent-runs.md) |
| Process payloads that approach message-size limits or create memory and storage pressure | [Handle large messages](pattern-04-large-messages.md) |
| Process messages in order for each key | [Process messages in strict order](pattern-05-strict-order.md) |
| Process long-running work and handle redelivery | [Process long-running work and handle redelivery](pattern-06-peek-lock-long-running.md) |

> [!IMPORTANT]
>
> Service Bus delivers each message at least once. Every design must handle duplicates.

## How to use the patterns

Each pattern article has the same sections:

| Section | What it tells you |
|---|---|
| When to use this pattern | The requirement the pattern fits, and when to pick another pattern |
| Prerequisites and known limitations | The plan, Service Bus tier, network, and settings you need, and what the design can't do |
| Design | How the trigger and workflow features fit together |
| Required configuration | The settings to change, and where they live |
| Failure behavior | What happens when a run fails, a lock expires, or an instance stops |
| Samples | Each sample, its test, the results, and how to monitor the pattern |
| Related content | Links to related patterns and settings |

The sample results show how each design behaves in one test setup, not service limits. Throughput depends on message size, workflow design, plan, and downstream systems. You can find the samples, infrastructure templates, load tests, and queries in the [Azure/logicapps](https://github.com/Azure/logicapps/tree/master/scalability-patterns/messaging-patterns) repository.

## Related content

- [How Service Bus triggers work](service-bus-triggers.md)
- [Service Bus trigger settings](service-bus-listener-settings.md)
- [Scale Service Bus workflows](scaling-standard.md)
- [Built-in Service Bus connector](/azure/logic-apps/connectors/built-in/reference/servicebus/)
- [Limits and configuration for Azure Logic Apps](../../logic-apps-limits-and-config.md)