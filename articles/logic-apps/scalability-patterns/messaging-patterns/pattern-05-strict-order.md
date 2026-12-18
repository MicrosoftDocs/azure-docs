---
title: Process Messages in Strict Order with Sessions
description: Combine a Service Bus session trigger, a workflow without splitOn, and a sequential For each loop to keep messages in order per key in Standard workflows.
services: logic-apps
ms.suite: integration
author: rohithah
ms.author: rohithah
ms.reviewer: estfan, azla
ms.topic: concept-article
ms.date: 11/28/2026
#Customer intent: As an integration developer who works with Standard workflows in Azure Logic Apps, I want to process messages in order per key so that each customer, order, or device ends in the correct state.
---

# Process messages in strict order in Azure Logic Apps

[!INCLUDE [logic-apps-sku-standard](../../../../includes/logic-apps-sku-standard.md)]

This article describes a [Service Bus message processing](overview.md) design that combines a session-enabled Service Bus queue, a session trigger, a workflow with `splitOn` off, and a **For each** loop that runs one item at a time.

## When to use this pattern

Use this pattern when messages for the same key, such as a customer, order, or device, must be handled in the order they were sent. Different keys can run in parallel.

Ordered processing has these limits:

- Parallel runs process messages out of order.
- Parallelism is limited to the number of active session IDs. One busy key slows everything behind it.
- If later messages depend on a failed message, your workflow must stop processing the session and leave the failed message for a retry. The session then waits until that message succeeds or moves to the dead-letter queue.

## Prerequisites and known limitations

### Prerequisites

- A Logic Apps Standard app. The tests used a WS1 plan that scales from 1 to 20 instances.
- For a stateful workflow that uses the session actions: VNet integration, with a subnet delegated to `Microsoft.Web/serverFarms`, and the app's `vnetPrivatePortsCount` set to 2 or more. Stateless workflows don't need these. For the steps, see the [strict order sample](https://github.com/Azure/logicapps/blob/master/scalability-patterns/messaging-patterns/patterns/05-strict-order-sessions/README.md).
- The app setting `Microsoft.Azure.Workflows.ServiceProviders.ServiceBus.MessageReceiverPoolSizePerProcessorCount` set large enough for your active sessions, such as 1024.
- Runtime scale monitoring turned on, so the app can scale out across sessions.
- A session-enabled Service Bus queue or subscription with a low max delivery count.
- Producers that set the session ID to the ordering key.

### Known limitations

- Each session processes one message at a time. A busy key can't go faster by adding instances.
- Parallelism is limited to the number of active session IDs.
- Session triggers are polling triggers and don't use most `host.json` listener settings.
- The session renew, close, and settle actions must run in the workflow that acquired the session.
- In a stateless workflow, keep the trigger's maximum message count at 100 or less. A stateless **For each** loop allows 100 items by default, and a larger batch fails the run.
- A stateful workflow can't use the session actions without VNet integration and private ports. The stateless receive-trigger benchmark in the following section doesn't show that a stateful workflow keeps strict order.

## Design

Service Bus sessions give one receiver exclusive access to a session and deliver that session's messages in order. The workflow must still process the messages it receives one at a time to keep that order.

:::image type="content" source="media/pattern-05-strict-order/flow-diagram.png" alt-text="Diagram shows a producer that sets the session ID to a key and sends to a session-enabled queue. Each session processes its messages in order. When a message fails, a business rule either dead-letters it and continues, or stops the session to retry later." lightbox="media/pattern-05-strict-order/flow-diagram.png":::

Different sessions run in parallel. Within one session, a **For each** loop with concurrency 1 processes messages one after another and completes each in the session. Whether to skip or stop on a failure is a business decision.

- Turn on sessions on the queue or subscription, and set the session ID to the ordering key.
- Choose keys with many distinct values. A key such as "region" gives too few sessions to run in parallel.
- Process each session's messages in one run, one message at a time.
- Complete each message in the session after you process it, and close the session at the end of the run.
- Decide what happens when a message fails. Later messages might depend on its result, so moving it to the dead-letter queue and going on isn't always right. Skipping a failed message is a business decision. If later messages can't proceed without it, stop processing the session instead and let the message be retried.

The following table describes the workflow:

| Part | Choice |
|---|---|
| Trigger | A session trigger, such as **On new messages from queue session** (`onNewMessagesFromQueueSession`) |
| Workflow type | Stateful or stateless |
| `splitOn` | Off; one run per session batch |
| Processing | **For each** with concurrency 1 over the batch. This setting is required to keep order. In the loop, process the message, then complete it in the session. |
| Errors | Your business rule: dead-letter the failed message and go on, or stop and leave the rest of the session for a retry |
| End | Close the session, whether the loop succeeds or fails |

The built-in session triggers are polling triggers. They check for messages on a recurrence and don't use the Service Bus listener. For details, see [Session triggers](service-bus-triggers.md#session-triggers). Long sessions need the renew session action.

A session trigger isn't the only way to get a session. The receive action can also acquire one when you set `acquireNewSession` to `true`. For details, see [Which actions need a session trigger](service-bus-triggers.md#which-actions-need-a-session-trigger).

## Required configuration

| Where | Setting | Value | Why |
|---|---|---|---|
| Service Bus | Sessions | On | Gives ordered, exclusive delivery per session |
| Producer | `SessionId` | The ordering key | Groups messages that must stay in order |
| Trigger | Recurrence and maximum message count | Set on the trigger | Session triggers don't use most host.json listener settings |
| Workflow | **For each** concurrency | 1 | Keeps processing order within the batch |
| Service Bus | Max delivery count | Low | A failed message leaves the session faster, so it blocks later messages for less time |
| App | VNet integration, and `vnetPrivatePortsCount` set to 2 or more | Required for stateful workflows that use the session actions | Lets the session actions reach the instance that holds the session |
| App setting | `Microsoft.Azure.Workflows.ServiceProviders.ServiceBus.MessageReceiverPoolSizePerProcessorCount` | Large enough for your active sessions, such as 1024 | Keeps each session's receiver cached until the run settles its messages. In the test with 201 keys, a smaller pool caused settle actions to fail with "Cached session not found." |

The session actions must run on the instance that holds the session. These actions are:

- Complete, abandon, dead-letter, and defer a message in a session.
- Renew and close a queue or topic session.
- Get messages from a queue or topic session.

In a stateful workflow, an action can run on a different instance from the trigger. The app then routes these actions to the session's instance over its private ports. Without VNet integration and private ports, they fail with HTTP 400 `VNetPrivatePortsNotConfigured`, even when the app has one instance.

A stateless workflow runs all its actions on the instance that received the trigger, so it doesn't need VNet integration for these actions. The recommended workflow in the sample is stateless.

Use the session renew, close, and settle actions in the same workflow that acquired the session, through the session trigger or the receive action.

## Failure behavior

- **Stopping on a failure is your workflow's job.** Session ownership and a sequential **For each** loop don't stop later messages after one fails. If later work depends on the failed message, the workflow must skip the rest of the batch, leave those messages unsettled, and follow your retry or recovery policy. For example, abandon the failed message and close the session. Service Bus then delivers the session again, starting with the failed message. Later messages for that key wait until it succeeds, reaches the max delivery count, or your workflow dead-letters it.
- **Skipping a message can break later work.** If you dead-letter a message and go on, later messages for that key run without its result. Decide per business case whether that's acceptable.
- **If the run ends without closing the session,** the session stays locked until its lock expires, then another run can take it.
- **Scale-in or a restart drops the session.** Later session actions in the run fail with `Cached session not found`, and another instance processes the messages again after the lock expires. For details, see [Sessions across instances](service-bus-triggers.md#sessions-across-instances).

## Samples

Each sample below implements this pattern and has its own test. In each test, a script sent messages with a key and a sequence number per key, the workflow wrote each message to Azure Cosmos DB, and a checker counted ordering violations per key.

Each sample README has the infrastructure as code to deploy the sample to a resource group, the test scripts, the full results and charts, and the Application Insights queries, so you can reproduce the results.

### Session trigger sample

This sample uses the recommended design: a session trigger, a **For each** loop with concurrency 1, and session actions to settle each message.

**Setup:** WS1 plan with 1 to 20 instances, VNet integration with 2 private ports, runtime scale monitoring on, and a stateless workflow. The **On new messages from queue session** trigger polled every second and took up to 50 messages a run. The session-enabled queue had a 1-minute lock and a max delivery count of 5.

#### Results summary

A script sent 3,600 messages at 10 messages a second for 6 minutes over 200 regular keys and one busy key that carried 20% of the traffic. Some messages were set to fail once or twice, and one message failed every time. When a message failed, the workflow abandoned it and closed the session, so Service Bus delivered the session again starting with the failed message.

| Metric | Result |
|---|---|
| Ordering violations | 0 across all 201 keys, including through retries and the dead-lettered message |
| Throughput while sending | About 5 messages per second against 10 sent |
| Latency p50 / p95, regular keys | 63 s / 123 s |
| Latency p50 / p95, busy key | 389 s / 413 s |
| Instances | 2 to 3 out of 20 allowed |

Order held for every key, but processing didn't keep up with the send rate. The busy key fell furthest behind, because one session handles one message at a time. To raise throughput while keeping order, use narrower keys, shorten the work for each message, and shorten the time a failure holds a key with a lower max delivery count or a shorter lock duration.

:::image type="content" source="media/pattern-05-strict-order/6a-session-throughput.png" alt-text="Line chart of messages sent and processed per minute. All keys were sent at 600 a minute for 6 minutes and processed at 220 to 510 a minute. The busy key was sent at about 125 a minute but processed near zero until minute 7, then at 110 to 185 a minute until minute 11." lightbox="media/pattern-05-strict-order/6a-session-throughput.png":::

For the full test setup, results, charts, and queries, see the [session trigger test in the strict order sample](https://github.com/Azure/logicapps/blob/master/scalability-patterns/messaging-patterns/patterns/05-strict-order-sessions/README.md#session-trigger-recommended).

### Receive trigger sample

This sample measures a stateless workflow on an app without VNet integration. It uses the receive trigger, **When messages are available in a queue** (`receiveQueueMessages`), on a session-enabled queue and processes each batch in sequence. The trigger settles the batch after the run finishes.

**Setup:** WS1 plan with 1 to 20 instances, no VNet integration, and a stateless workflow with prefetch 0, a batch size of 50, and **For each** concurrency 1.

#### Results summary

Azure Load Testing sent about 30,000 messages at 100 messages a second for 5 minutes over 100 keys.

| Metric | Result |
|---|---|
| Ordering violations | 0 across all 100 keys |
| Throughput, steady state | About 27 messages a second against 100 sent |
| End-to-end latency p50 / p95 | 597 s to 689 s / 1,040 s to 1,210 s |
| Instances | 1 |

Order held, but the app stayed on one instance and the backlog grew to about 29,000 messages. More concurrent sessions didn't add throughput on one instance. To raise throughput, use the session trigger design, which lets the app scale out across sessions.

:::image type="content" source="media/pattern-05-strict-order/6a-timeline.png" alt-text="Chart shows strict order sends, completions, backlog, instance count, CPU, and memory per minute." lightbox="media/pattern-05-strict-order/6a-timeline.png":::

For the full test setup, results, charts, and queries, see the [receive trigger test in the strict order sample](https://github.com/Azure/logicapps/blob/master/scalability-patterns/messaging-patterns/patterns/05-strict-order-sessions/README.md#receive-trigger-alternative).

### Monitor this pattern

To track runs, writes, and instances in Application Insights, see the queries in the [strict order sample](https://github.com/Azure/logicapps/blob/master/scalability-patterns/messaging-patterns/patterns/05-strict-order-sessions/README.md#monitor-in-application-insights).

## Related content

- [Service Bus message processing overview](overview.md)
- [How Service Bus triggers work](service-bus-triggers.md)
- [Scale Service Bus workflows: ordered processing with sessions](scaling-standard.md#5-ordered-processing-with-sessions)
- [Send related messages in order with a sequential convoy](../../send-related-messages-sequential-convoy.md)
- [Service Bus message sessions](/azure/service-bus-messaging/message-sessions)
