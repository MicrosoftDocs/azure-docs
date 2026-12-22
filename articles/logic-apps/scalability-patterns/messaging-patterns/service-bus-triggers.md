---
title: How Service Bus Triggers Work in Standard Workflows
description: Learn which built-in Service Bus triggers and actions exist in Standard workflows for Azure Logic Apps, how each trigger gets messages, and how messages get settled.
services: logic-apps
ms.suite: integration
author: rohithah
ms.author: rohithah
ms.reviewer: estfan, azla
ms.topic: concept-article
ms.date: 11/28/2026
#Customer intent: As an integration developer, I want to know how each built-in Service Bus trigger receives and settles messages so that I can pick the right trigger for my workflow.
---

# How Service Bus triggers work in Standard workflows

[!INCLUDE [logic-apps-sku-standard](../../../../includes/logic-apps-sku-standard.md)]

This guide describes the built-in Service Bus triggers and actions in Standard workflows: how each trigger gets messages, who settles each message, and where a settle action must run. Read it before you choose a [design pattern](overview.md#choose-a-design-pattern).

For the settings that control how fast a trigger pulls messages, see [Service Bus trigger settings](service-bus-listener-settings.md).

## Two ways a trigger gets messages

The built-in Service Bus connector has two kinds of triggers:

- **Push triggers.** Most Service Bus triggers use a listener that your logic app runs for each queue or subscription. The listener stays connected, receives a batch of messages as they arrive, and passes the batch to the trigger, which starts a run. The `extensions.serviceBus` settings in `host.json` decide how big each batch is and how many batches run at once.

- **Polling triggers.** The session triggers don't use the listener. They check for messages on a recurrence, like other polling triggers.

This difference matters for scale and for settings. Push triggers follow the `extensions.serviceBus` settings in `host.json` and pause when too many runs wait. Polling triggers follow their recurrence, and use only two of the `host.json` settings. For the step-by-step path of each kind, see [How a message becomes a run](service-bus-listener-settings.md#how-a-message-becomes-a-run).

## Trigger catalog

| Designer name | Operation ID | Entity | Delivery | Settlement | Kind |
|---|---|---|---|---|---|
| When messages are available in a queue | `receiveQueueMessages` | Queue | Batch | Auto-complete | Push |
| When messages are available in a topic | `receiveTopicMessages` | Topic subscription | Batch | Auto-complete | Push |
| When messages are available in a queue (peek-lock) | `peekLockQueueMessagesV2` | Queue | Batch | Peek-lock | Push |
| When messages are available in a topic subscription (peek-lock) | `peekLockTopicMessagesV2` | Topic subscription | Batch | Peek-lock | Push |
| On single new message from queue session | `onSingleNewMessageFromQueueSession` | Queue | One message | Session | Polling |
| On single new message from topic session | `onSingleNewMessageFromTopicSession` | Topic subscription | One message | Session | Polling |
| On new messages from queue session | `onNewMessagesFromQueueSession` | Queue | Batch | Session | Polling |
| On new messages from topic session | `onNewMessagesFromTopicSession` | Topic subscription | Batch | Session | Polling |
| When messages are available in a queue for replication | `receiveQueueMessagesForReplication` | Queue | Batch | Replication | Push, stateless only |
| When messages are available in a topic subscription for replication | `receiveTopicMessagesForReplication` | Topic subscription | Batch | Replication | Push, stateless only |

Batch triggers return an array of message objects, even when the batch holds one message. Single-message session triggers return one message object.

### Trigger parameters

| Parameter | Triggers | Notes |
|---|---|---|
| `queueName` | Queue triggers | Required. |
| `topicName`, `subscriptionName` | Topic triggers | Required. |
| `maxMessageBatchSize` | Batch triggers | Upper bound for one batch. Overrides `extensions.serviceBus.maxMessageBatchSize` in `host.json` for this trigger. |

The triggers also accept secure inputs and outputs, tracked properties, and correlation settings. In stateful workflows, they also accept `runtimeConfiguration.concurrency` and `splitOn`. Stateless workflows don't support either setting.

## Auto-complete triggers

The **When messages are available in a queue** (`receiveQueueMessages`) and **When messages are available in a topic** (`receiveTopicMessages`) triggers complete each batch for you. Service Bus then removes the messages. Your workflow doesn't settle these messages and must not try to.

### When the trigger completes a message

The trigger doesn't complete a message when it receives it. It completes the message after it hands the message to the workflow:

- **Stateful workflow**: After Logic Apps saves the run. The run hasn't started its actions yet, so the message is gone from the queue while the run waits or works.
- **Stateless workflow**: After the run finishes, whether it succeeds or fails.

In both cases, a failed run doesn't return the message to the queue. If the app stops before the handoff ends, Service Bus delivers the message again when its lock expires.

Use these triggers when your workflow can rebuild or replay the work on its own, or when the work is short and you accept that a failed run doesn't return the message to the queue. Plan your own retry or dead-letter handling inside the workflow.

## Peek-lock triggers

The two peek-lock triggers, **When messages are available in a queue (peek-lock)** (`peekLockQueueMessagesV2`) and **When messages are available in a topic subscription (peek-lock)** (`peekLockTopicMessagesV2`), don't complete messages for you. Service Bus locks each message when the trigger receives it. Your workflow must settle each message: complete, abandon, dead-letter, or defer it. It can renew the lock while it works. If the lock expires before the workflow settles the message, Service Bus delivers the message again.

### How settle actions find the message

The settle actions are `complete`, `abandon`, `deadLetter`, `defer`, and `renewLock`, each with a `QueueMessageV2` or `TopicMessageV2` suffix. A settle action needs only the lock token plus the queue name, or the topic and subscription names. Any instance of your logic app can run it, not only the one that received the message, so it works in stateful workflows and in apps that scale out. The lock must still be valid when the action runs.

The trigger doesn't renew locks for you. Set the lock duration on the queue or subscription, and use `renewLock` for long work.

## Session triggers

Session triggers are polling triggers. They run on a recurrence and don't use the listener, so most `extensions.serviceBus` settings in `host.json` don't apply to them:

- **Batch session triggers**, such as **On new messages from queue session**, take the batch size from the trigger's maximum message count. If that input is empty, they use `extensions.serviceBus.maxMessageBatchSize` from `host.json`. If neither is set, the batch size is 20.
- **Single-message session triggers**, such as **On single new message from queue session**, ask for one message at a time.
- Of the `clientRetryOptions` settings, session triggers read only `tryTimeout`, which limits how long each poll waits for messages.

When messages arrive, the trigger polls again at once instead of waiting for the next recurrence.

Each session trigger has an optional `sessionId` input:

- Without `sessionId`, the trigger accepts the next free session.
- With `sessionId`, the trigger accepts that named session.

Session actions, such as `completeMessageInSession`, `getMessagesFromQueueSession`, and `renewQueueSession`, need a session that the workflow holds. A workflow gets a session in one of two ways:

- **From a session trigger**: The trigger accepts a session, and later actions in the run work on it. Logic Apps runs them on the instance that holds that session.
- **From an action**: `getMessagesFromQueueSession` or `getMessagesFromTopicSession` with `acquireNewSession` set to `true` accepts the session named in `sessionId`, with no session trigger. Settle the messages it returns with the session settle actions in the same run.

With more than one instance, the app routes session actions to the instance that holds the session over its private ports. Turn on VNet integration and set `vnetPrivatePortsCount` to 2 or more. Without them, session actions fail with `VNetPrivatePortsNotConfigured`. If you have many active sessions, also raise `Microsoft.Azure.Workflows.ServiceProviders.ServiceBus.MessageReceiverPoolSizePerProcessorCount`, for example to 1024, so each session stays cached until the run settles its messages.

### Sessions across instances

Each instance keeps its open session receivers in memory. Only one instance holds a session at a time, and session actions for that session run on that instance.

:::image type="content" source="media/service-bus-triggers/sessions-across-instances.png" alt-text="Diagram that shows sessions A and B held by instance 1 and session C held by instance 2. Session D waits with no owner. A run on instance 2 that calls a session action for session A is routed to instance 1 over private ports." lightbox="media/service-bus-triggers/sessions-across-instances.png":::

Because the receivers live in memory, losing an instance loses its sessions:

:::image type="content" source="media/service-bus-triggers/session-scale-in.png" alt-text="Flowchart that shows a scale-in or restart that removes the instance holding session A. Later session actions fail with Cached session not found. The session lock expires, and another instance reprocesses the messages, or Service Bus moves them to the dead-letter queue at the maximum delivery count." lightbox="media/service-bus-triggers/session-scale-in.png":::

Keep these caveats in mind:

- **Scale-in and restarts break running work.** When an instance stops, its runs lose their session. Later session actions in those runs fail with `Cached session not found`. Scale-in, platform updates, deployments, and app setting changes all restart or remove instances.
- **Messages run again.** After the session lock expires, another instance accepts the session and receives the unsettled messages again. Make each step safe to run twice.
- **An unclosed session stays locked.** If a run ends without closing the session, no other instance can take it until the lock expires.
- **Long runs make this worse.** The longer a run holds a session, the more likely a restart interrupts it. Keep runs short, and use `renewQueueSession` when work takes longer than the lock duration.
- **Adding instances doesn't speed up one session.** One instance processes each session in order.

For more information, see [Message sessions](/azure/service-bus-messaging/message-sessions), [Process long-running work and handle redelivery](pattern-06-peek-lock-long-running.md), and [Scale Service Bus workflows in Standard](scaling-standard.md#5-ordered-processing-with-sessions).

For more on ordered processing, see [Process messages in strict order](pattern-05-strict-order.md) and [Send related messages in order with a sequential convoy](../../send-related-messages-sequential-convoy.md).

## Replication triggers

`receiveQueueMessagesForReplication` and `receiveTopicMessagesForReplication` work only in stateless workflows. Each received batch starts one trigger invocation. They have no outputs for your workflow to use. Pair them with the **Replicate messages** action, which copies the message to another queue or topic.

## Actions

| Group | Operation IDs |
|---|---|
| Send | `sendMessage`, `sendMessages` |
| Queue settle (lock token) | `completeQueueMessageV2`, `abandonQueueMessageV2`, `deadLetterQueueMessageV2`, `deferQueueMessageV2`, `renewLockQueueMessageV2` |
| Topic settle (lock token) | `completeTopicMessageV2`, `abandonTopicMessageV2`, `deadLetterTopicMessageV2`, `deferTopicMessageV2`, `renewLockTopicMessageV2` |
| Pull | `getMessagesFromQueueV2`, `getMessagesFromTopicV2` |
| Deferred pull | `getDeferredMessageFromQueueV2`, `getDeferredMessageFromTopicV2` |
| Session settle | `completeMessageInSession`, `abandonMessageInSession`, `deadLetterMessageInSession`, `deferMessageInSession` |
| Session pull | `getMessagesFromQueueSession`, `getMessagesFromTopicSession`, `getDeferredMessageFromQueueSession`, `getDeferredMessageFromTopicSession` |
| Session lock | `renewQueueSession`, `closeQueueSession`, `renewTopicSession`, `closeTopicSession` |
| Replication | `replicateMessages` |
| Management | `getQueues`, `getTopics`, `getTopicSubcriptions`, `getEntities`, `createTopicSubscription`, `deleteTopicSubscription`, `getCorrelationFilterInput` |

> [!NOTE]
> The operation ID `getTopicSubcriptions` is spelled this way in the connector. Use the exact string in workflow definitions.

### Which actions need a session trigger

- Session pull, renew, close, and settle actions work only on a session that the workflow holds. The workflow gets it from a session trigger, or from a session pull action with `acquireNewSession` set to `true`. You don't always need a session trigger.
- Pull and deferred pull actions work in any workflow. Settle the messages they return with the lock-token settle actions.

## Choose a trigger

| If you need | Use |
|---|---|
| Short work, high volume, and you handle failures inside the workflow | `receiveQueueMessages` or `receiveTopicMessages` (auto-complete) |
| At-least-once delivery, where a failed run returns the message to the queue | `peekLockQueueMessagesV2` or `peekLockTopicMessagesV2`, with the lock-token settle actions |
| Ordered or grouped processing by session | A session trigger, `onNewMessagesFromQueueSession` or related |
| Copy messages to another entity | A replication trigger or the `replicateMessages` action |

## Related content

- [Service Bus trigger settings](service-bus-listener-settings.md)
- [Scale Service Bus workflows](scaling-standard.md)
- [Design patterns for Service Bus message processing](overview.md#choose-a-design-pattern)
- [Service Bus built-in connector reference](/azure/logic-apps/connectors/built-in/reference/servicebus/)
