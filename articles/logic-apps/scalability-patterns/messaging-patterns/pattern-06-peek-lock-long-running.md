---
title: "Process Long-Running Work and Handle Redelivery"
description: Decide who recovers a Service Bus message when long work fails, and keep the message lock alive on a parallel branch in Standard workflows.
services: logic-apps
ms.suite: integration
author: rohithah
ms.author: rohithah
ms.reviewer: estfan, azla
ms.topic: concept-article
ms.date: 11/26/2026
#Customer intent: As an integration developer who works with Standard workflows in Azure Logic Apps, I want to run long work for each message and know who recovers the message if the work fails.
---

# Process long-running work and handle redelivery in Azure Logic Apps

[!INCLUDE [logic-apps-sku-standard](../../../../includes/logic-apps-sku-standard.md)]

This article describes a [Service Bus message processing](overview.md) design pattern for messages that need minutes of work each, such as a slow API call, an approval, or a many-step process.

The main decision is who recovers the message if the run fails: Service Bus, through redelivery, or your workflow, through its own recovery path.

## When to use this pattern

Use this pattern when the work for one message can last longer than the message lock. Without a plan, these problems follow:

- A Service Bus message lock lasts at most five minutes. When it expires, Azure Service Bus delivers the message again, and two runs can process it.
- If the trigger completes the message when it hands the message to a run, Service Bus can't deliver it again. Your workflow must then recover failed work.

## Choose who owns recovery

| Recovery owner | Design | Use when |
|---|---|---|
| Your workflow | Let the trigger complete the message. A stateful workflow with `splitOn` and the **When messages are available in a queue** trigger completes each message after it hands the message to a run. The run then owns the work. For details, see [When the trigger completes a message](service-bus-triggers.md#when-the-trigger-completes-a-message). | You have an adequate recovery path, such as run history, a work record keyed by `MessageId`, retries, and an alert or compensating flow for work that still fails. |
| Service Bus | Keep the message locked until the work completes. A stateful workflow with `splitOn` and a peek-lock trigger renews the lock on a parallel branch, then completes or abandons the message. | You need Service Bus to deliver the message again if the run fails or stops. |

When the trigger completes the message, you don't need lock renewal.

:::image type="content" source="media/pattern-06-peek-lock-long-running/7-workflow-long-running-settle-early.png" alt-text="Diagram shows the workflow where the trigger completes the message, which waits 3 minutes and then processes the order." lightbox="media/pattern-06-peek-lock-long-running/7-workflow-long-running-settle-early.png":::

The rest of this article covers the design that keeps the message locked.

## Prerequisites and known limitations

### Prerequisites

- A Logic Apps Standard app. The tests used a WS1 plan that scales from 1 to 20 instances.
- VNet integration, with a subnet delegated to `Microsoft.Web/serverFarms`, and the app's `vnetPrivatePortsCount` set to 2 or more. In a stateful workflow, the **Renew lock**, **Complete message**, and **Abandon message** actions fail with `VNetPrivatePortsNotConfigured` without them. For the steps, see the [long-running work sample](https://github.com/Azure/logicapps/blob/master/scalability-patterns/messaging-patterns/patterns/06-peek-lock-long-running/README.md).
- A stateful workflow with a peek-lock Service Bus trigger and `splitOn`, so each message gets its own run.
- A Service Bus queue or subscription with a lock duration of up to 5 minutes.
- host.json `extensions.serviceBus.prefetchCount` set to 0.
- A data store for a work record keyed by `MessageId`, so repeated work is safe.

### Known limitations

- A Service Bus message lock lasts at most 5 minutes, so the workflow must renew it for longer work.
- A stateless workflow times out after 5 minutes by default and can't use the **Wait** action.
- Settlement can wait up to one renewal interval after the work ends.
- Service Bus delivers messages at least once, so a message can be processed again.
- If a run claims the work record and then stops, later deliveries wait up to 15 minutes before they abandon the message.
- Long stateful runs keep run history for their whole life.
- You can't change a workflow between stateful and stateless in place. Create a workflow with a new name.
## Design

The workflow runs two branches in parallel. The work branch does the work and then records its result. The lock-renewal branch renews the lock until the work branch finishes or a renewal fails. After both branches end, the workflow settles the message only if it still holds the lock.

:::image type="content" source="media/pattern-06-peek-lock-long-running/flow-diagram.png" alt-text="Diagram shows a stateful workflow that starts one run per message from a peek-lock queue. A work branch processes the message and sets the processing status. A parallel branch waits half the lock duration and renews the lock until the work ends, and marks the lock lost if renewal fails. When both branches end, the workflow completes the message if the work succeeded, abandons it if the work failed, or leaves it unsettled if the lock was lost so that Service Bus delivers it again." lightbox="media/pattern-06-peek-lock-long-running/flow-diagram.png":::

Until the workflow settles the message, Service Bus owns recovery. If the run stops at any point before settlement, Service Bus delivers the message again.

The settle actions take the lock token from the trigger output, so they work from any instance while the lock is valid. For details, see [How Service Bus triggers work](service-bus-triggers.md#how-settle-actions-find-the-message).

## Required configuration

| Where | Setting | Value |
|---|---|---|
| Service Bus | Lock duration | Up to 5 minutes |
| host.json | `extensions.serviceBus.prefetchCount` | 0, so messages don't wait locked in a buffer |
| host.json | `Runtime.Backend.HttpOperation.RequestTimeout` | Raise it for HTTP calls that take longer than the default of 3 minutes 45 seconds |
| Data store | Work record | Keyed by `MessageId` |

### Build the workflow

The trigger doesn't renew the lock while the run works, so the workflow must renew it with the **Renew lock** action. Put the renewal in its own branch, not between work steps. Then a long step can't outlast the lock, and you don't have to move renewal points when the work changes.

The stateful sample uses this layout:

1. **Initialize variable** sets `processingStatus` to `Running` and `lockHeld` to `true`.
1. Two branches run in parallel:
   - **Process message** is a **Scope** that holds the work. A **Set variable** action runs after it, whatever its result, and sets `processingStatus` to `Succeeded` or `Failed`. This step tells the lock-renewal branch to stop.
   - **Keep lock alive** is an **Until** loop that runs while `processingStatus` is `Running` and `lockHeld` is `true`. Each pass waits half the lock duration and then runs **Renew lock**. If **Renew lock** fails or times out, a **Set variable** action sets `lockHeld` to `false`, and the loop stops. Set the loop count and timeout to cover your longest job.
1. After both branches end, a **Condition** checks `lockHeld`. If the lock is still held, the workflow completes the message when the work succeeded, or abandons it otherwise. If the lock is lost, the workflow doesn't settle the message.

The following diagram shows the stateful sample workflow. The **Process message** scope claims a work record, makes four slow HTTP calls, and processes the order. In parallel, the **Until: Keep lock alive** loop waits 30 seconds, renews the lock, and marks the lock as lost if the renewal fails. The **Settle message** condition then completes or abandons the message only if the workflow still holds the lock.

:::image type="content" source="media/pattern-06-peek-lock-long-running/7-workflow-long-running-peeklock-stateful.png" alt-text="Diagram shows the stateful hold-the-lock workflow. A peek-lock trigger with split-on starts one run per message. The Process message scope claims the work record, makes four slow HTTP calls, and processes the order. On a parallel branch, the Until Keep lock alive loop waits 30 seconds, renews the lock, and sets lock lost on failure. A final condition completes or abandons the message only if the lock is still held." lightbox="media/pattern-06-peek-lock-long-running/7-workflow-long-running-peeklock-stateful.png":::

Use a stateful workflow for this design. Each message gets its own run, and the run keeps its state for as long as the work lasts. A stateless workflow has a run timeout of 5 minutes by default. You can raise that timeout, but a stateless workflow that receives a batch still works through it one message at a time and can't set a variable inside a parallel **For each** loop.

## Failure behavior

- **Work fails while the lock is held:** The workflow abandons the message, and Service Bus delivers it again. After the maximum delivery count, Service Bus moves the message to the dead-letter queue.
- **Renewal fails and the lock is lost:** The workflow doesn't complete the message. Service Bus delivers it again after the lock expires. The work branch might still finish, so another run could repeat the same work. The sample guards against this condition with a work record keyed by `MessageId`: the first run claims the record, and a later run waits for the record to show done, then completes the message without doing the work again.
- **The run stops before it settles the message:** The lock expires, and Service Bus delivers the message again.
- **The workflow uses a session trigger:** Scale-in or a restart drops the session, and later session actions fail. For details, see [Sessions across instances](service-bus-triggers.md#sessions-across-instances).

If you let the trigger complete the message instead, Service Bus doesn't deliver the message again after a failure. Your run history, work record, and retry and alert logic must recover the work.

## Samples

Each sample in the following section implements a design from this article and has its own test. In every test, each message started about three minutes of work, and a checker counted lost, repeated, and duplicate messages. All runs used a WS1 plan with up to 20 instances, Service Bus Standard, and prefetch 0.

Each sample README has the infrastructure as code to deploy the sample to a resource group, the test scripts, the full results and charts, and the Application Insights queries, so you can reproduce the results.

### Trigger completes the message

This sample lets the trigger complete each message when it hands the message to a run. The run waits 3 minutes and then processes the order.

**Setup:** Stateful workflow with `splitOn` on a queue with a 5-minute lock. A script sent 2 messages a second for 5 minutes, 602 messages in all.

#### Results summary

| Throughput | Send to done p50 / p95 | Lock renewals | Max instances |
|---|---|---|---|
| About 2 msg/s | 183 s / 183 s | Not needed | 2 |

All 602 runs succeeded. Completions kept pace with arrivals, and latency was the 3-minute wait plus about a second. The workflow is the one shown in [Choose who owns recovery](#choose-who-owns-recovery).

For the full test setup, results, charts, and queries, see the [long-running work sample](https://github.com/Azure/logicapps/blob/master/scalability-patterns/messaging-patterns/patterns/06-peek-lock-long-running/README.md#results).

### Hold the lock, stateful

This sample uses the design that this article recommends: one stateful run per message, with lock renewal on a parallel branch.

**Setup:** Stateful workflow with `splitOn` on a queue with a 1-minute lock, so each run had to renew it. The **Until** loop renewed the lock every 30 seconds. A script sent 1 message a second for 3 minutes, 181 messages in all.

#### Results summary

| Throughput | Send to done p50 / p95 | Lock renewals | Max instances |
|---|---|---|---|
| 0.52 msg/s | 164 s / 171 s | 1,086, all succeeded | 4 |

No run failed, and no message was lost, delivered again, or processed twice. The loop renewed every lock six times. Each run took about 20 seconds longer than the work, because settlement waits for the loop to finish its current 30-second wait. Completions follow sends after about 3 minutes of work:

:::image type="content" source="media/pattern-06-peek-lock-long-running/hold-lock-stateful-timeline.png" alt-text="Chart shows stateful hold-the-lock sends, completions, backlog, instances, CPU, and memory each minute." lightbox="media/pattern-06-peek-lock-long-running/hold-lock-stateful-timeline.png":::

For the full test setup, results, charts, and queries, see the [long-running work sample](https://github.com/Azure/logicapps/blob/master/scalability-patterns/messaging-patterns/patterns/06-peek-lock-long-running/README.md#results).

### Hold the lock, stateless comparison

This sample is a stateless workflow that holds the lock for a batch of messages. It isn't the design that this article describes. It renews the lock in sequence after each call, not on a parallel branch.

**Setup:** Stateless workflow that takes up to 20 messages a run from a queue with a 1-minute lock. For each message, it makes an HTTP call and then renews the lock, four times in sequence. A script sent 1 message a second for 3 minutes, 181 messages in all.

:::image type="content" source="media/pattern-06-peek-lock-long-running/7-workflow-long-running-peeklock-stateless.png" alt-text="Diagram shows the stateless comparison workflow. For each message in the batch, it makes an HTTP call, then renews the lock, four times in sequence. It then processes the order and completes the message, or abandons it on failure." lightbox="media/pattern-06-peek-lock-long-running/7-workflow-long-running-peeklock-stateless.png":::

#### Results summary

| Throughput | Send to done p50 / p95 | Lock renewals | Max instances |
|---|---|---|---|
| 0.26 msg/s | 444 s / 528 s | 724, all succeeded | 5 |

No run failed, and no message was lost, delivered again, or processed twice. But each run worked through its batch one message at a time, so throughput was half that of the stateful sample, and messages waited up to 7 minutes in the queue.

For the full test setup, results, charts, and queries, see the [long-running work sample](https://github.com/Azure/logicapps/blob/master/scalability-patterns/messaging-patterns/patterns/06-peek-lock-long-running/README.md#results).

### Lock-loss test

This test checks what happens when **Renew lock** fails. It uses the stateful sample with a work record keyed by `MessageId`.

**Setup:** A script sent 181 messages at 1 msg/s. A test hook in **Renew lock** forced the first renewal of every tenth message to fail. Remove the hook before you use the workflow in production.

#### Results summary

| Metric | Result |
|---|---|
| Renewals that failed | 20: 19 forced, 1 during scale-in |
| Messages that Service Bus delivered again | 20 |
| Runs that lost the lock and then completed the message | 0 |
| Order updates | 181, with no duplicates |
| Messages in the dead-letter queue | 0 |

On the first delivery, the run lost the lock, finished the work, and left the message unsettled. On the second delivery, the run found the work record marked done, skipped the work, and completed the message.

:::image type="content" source="media/pattern-06-peek-lock-long-running/hold-lock-stateful-lock-loss.png" alt-text="Bar chart shows, for each minute from 22:58 to 23:05 UTC, first deliveries, failed lock renewals, deliveries again with the duplicate skipped, and completed messages. First deliveries peak at 61 in the second minute, failed renewals and second deliveries stay at 6 or fewer each minute, and completions peak at 65 at 23:02." lightbox="media/pattern-06-peek-lock-long-running/hold-lock-stateful-lock-loss.png":::

The work record has a limit. If a run claims the record and then stops before it marks the record done, later deliveries wait for up to 15 minutes and then abandon the message. After the maximum delivery count, Service Bus moves the message to the dead-letter queue, where you must recover it by hand.

For the test hook, full results, and per-message detail, see [Lock-loss test](https://github.com/Azure/logicapps/blob/master/scalability-patterns/messaging-patterns/patterns/06-peek-lock-long-running/README.md#lock-loss-test) in the sample.

### Monitor this pattern

To track latency, lock loss, and duplicate work in Application Insights, use the queries in [Monitor in Application Insights](https://github.com/Azure/logicapps/blob/master/scalability-patterns/messaging-patterns/patterns/06-peek-lock-long-running/README.md#monitor-in-application-insights) in the sample.

## Related content

- [Service Bus message processing overview](overview.md)
- [How Service Bus triggers work](service-bus-triggers.md)
- [Scale Service Bus workflows](scaling-standard.md#6-long-processing-per-message)
- [Service Bus message transfers, locks, and settlement](/azure/service-bus-messaging/message-transfers-locks-settlement)