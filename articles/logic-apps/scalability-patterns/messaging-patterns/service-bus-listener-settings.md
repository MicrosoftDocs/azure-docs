---
title: Service Bus Trigger Settings in Standard Workflows
description: Learn which settings control how built-in Service Bus triggers hand messages to Standard workflows in Azure Logic Apps, how they interact, and when to change them.
services: logic-apps
ms.suite: integration
author: rohithah
ms.author: rohithah
ms.reviewer: estfan, azla
ms.topic: concept-article
ms.date: 11/28/2026
#Customer intent: As an integration developer, I want to know which settings control built-in Service Bus triggers in Standard workflows so that I can tune throughput without overloading my app.
---

# Service Bus trigger settings in Standard workflows

[!INCLUDE [logic-apps-sku-standard](../../../../includes/logic-apps-sku-standard.md)]

This guide explains the settings that control how built-in Service Bus triggers hand messages to a Standard workflow, where each setting goes, and how the settings interact. To choose a trigger and learn how it settles messages, see [How Service Bus triggers work](service-bus-triggers.md).

## Choose a setting

Each of the following settings controls a different thing. None of them alone sets how many messages your app processes each second. That rate also depends on how long each run takes, on downstream services, and on your plan.

| To change | Use | Where |
|---|---|---|
| Messages per trigger event | `maxMessageBatchSize` | Trigger input, or `extensions.serviceBus` in `host.json` |
| Runs at the same time for one workflow | `runtimeConfiguration.concurrency.runs` | Trigger, in `workflow.json` (stateful workflows only) |
| One run for each message instead of one run for each batch | `splitOn` | Trigger, in `workflow.json` (stateful workflows only) |
| Messages fetched ahead of time | `prefetchCount` | `extensions.serviceBus` in `host.json` |
| App instances | Plan, always-ready instances, and maximum burst | Logic app scale-out settings. See [Scale Service Bus workflows](scaling-standard.md). |

In this article, a *batch* means the group of Service Bus messages that one trigger event receives. It's different from the Logic Apps **Batch** trigger, which collects messages and releases them on a schedule. For that design, see [Pace message releases](pattern-02-batch-trigger.md).

## Where settings go

Settings live in three places:

- **Trigger settings** live in the trigger definition in `workflow.json`.
- **Service Bus extension settings** go in `host.json` under `extensions.serviceBus`.
- **Workflow runtime settings** go in `host.json` under `extensions.workflow.settings`. For steps and the full list, see [Edit host and app settings for Standard logic apps](../../edit-app-settings-host-settings.md).

The following `host.json` example shows both kinds of `host.json` settings. Other articles in this set use the same notation, such as `extensions.serviceBus.maxMessageBatchSize` and `extensions.workflow.settings.Runtime.Trigger.MaximumWaitingRuns`.

```json
{
  "version": "2.0",
  "extensions": {
    "serviceBus": {
      "maxMessageBatchSize": 100,
      "prefetchCount": 0
    },
    "workflow": {
      "settings": {
        "Runtime.Trigger.MaximumWaitingRuns": "200"
      }
    }
  }
}
```

## How a message becomes a run

Service Bus triggers get messages in one of two ways. *Listener-based* triggers use a Service Bus listener that your logic app keeps connected to the queue or subscription. *Session* triggers poll for messages on a recurrence.

### Listener-based triggers

The receive, peek-lock, and replication triggers follow this path:

1. Your logic app starts a Service Bus listener for each workflow trigger.
1. The listener receives a batch of messages from the queue or subscription.
1. The listener passes the batch to the trigger as one trigger event.
1. The trigger hands the batch to the workflow. The listener receives the next batch only after this handoff finishes, and how long that takes depends on the workflow:

   - **Stateful workflow with `splitOn`**: The trigger creates a job that starts one run for each message, and then gives control back to the listener. The listener can receive the next batch right away. A split job can create more split jobs, so a large batch fans out across the app quickly. Use `splitOn` when you want to process messages independently and drain a batch fast.
   - **Stateful workflow without `splitOn`**: The trigger starts one run for the whole batch and doesn't wait for the run to finish. The listener gets control back soon.
   - **Stateless workflow**: The workflow processes the whole batch in memory, and the listener waits until the run finishes before it receives the next batch. A slow run slows the listener.

The replication triggers make one call for each received batch. They pass the batch as an array to the **Replicate messages** action, which copies the messages to the target entity.

For how each trigger type settles messages, see [How Service Bus triggers work](service-bus-triggers.md#choose-a-trigger).

### Session triggers

Session triggers don't use the listener, so the [dynamic listener](#dynamic-listener-pause-and-resume-under-load) doesn't apply to them. Each poll follows this path:

1. The trigger runs on its recurrence.
1. The trigger accepts the next free session, or the session that you name in the trigger.
1. The trigger waits for messages from that session. The batch session triggers, such as **On new messages from queue session**, ask for up to the trigger's maximum message count. The single-message session triggers, such as **On single new message from queue session**, ask for one message.
1. If messages arrive, the trigger starts a run. Then it polls again at once, without waiting for the recurrence.
1. If no messages arrive, the trigger waits for the next recurrence.

For session settings and ordering, see [Session triggers](service-bus-triggers.md#session-triggers).

## Concurrency control

Concurrency control limits how many runs of one workflow happen at the same time. You turn it on when you set `runtimeConfiguration.concurrency.runs` on the trigger. Concurrency control and `splitOn` are available only in stateful workflows.

Concurrency control works on runs, not on the listener, and it works the same way for every trigger. When the trigger starts a run and all run slots are in use, the run waits in the trigger's dispatch queue. The dispatch queue holds runs until a slot is free, so the workflow never runs more than the limit at once. The limit applies to the workflow across all instances of your app, not to each instance.

Without concurrency control, runs start right away, and the trigger has no dispatch queue.

## Dynamic listener: pause and resume under load

When you use concurrency control, runs can back up in the dispatch queue faster than run slots free up. To stop the backlog from growing, the runtime turns the Service Bus listener off for a short time and turns it on again later. This behavior is called the *dynamic listener*. Without concurrency control, the runtime doesn't pause the listener for this reason.

How the runtime decides depends on the trigger:

- **Trigger with `splitOn`**: The runtime pauses the listener while it creates the split job for each batch. By default, the pause is about 5 seconds.
- **Trigger without `splitOn`**: The runtime counts the runs that wait in the dispatch queue. If the count is at or above the allowed depth, the runtime turns the listener off. Otherwise, the listener stays on, and the runtime checks again later, by default about 30 seconds later.

These intervals are current defaults, and can change.

The following diagram shows how the runtime turns the listener off and on for a trigger without `splitOn`:

:::image type="content" source="media/service-bus-listener-settings/dynamic-listener.png" alt-text="Flowchart that shows the trigger receiving messages into the dispatch queue. When waiting runs reach the allowed depth, the runtime turns the listener off and messages stay in the queue. When waiting runs drop below the allowed depth, the listener turns on again." lightbox="media/service-bus-listener-settings/dynamic-listener.png":::

The allowed depth is:

- `runtimeConfiguration.concurrency.maximumWaitingRuns`, if you set it.
- Otherwise, `runs` plus 10.

In both cases, the depth can't exceed `Runtime.Trigger.MaximumWaitingRuns`, which is 200 by default.

For example, suppose a stateful workflow's trigger doesn't use `splitOn`, sets `runs` to 20, and doesn't set `maximumWaitingRuns`. Each run takes 1 minute, and 500 messages arrive at once:

1. The trigger starts 20 runs, and each new run after that waits in the dispatch queue.
1. When 30 runs wait, which is `runs` plus 10, the runtime turns off the listener. The remaining messages stay in the queue.
1. As runs finish, waiting runs take the free slots, and the dispatch queue gets shorter.
1. When the runtime next finds fewer than 30 waiting runs, it turns the listener on again, and the listener receives more messages.

The app never runs more than 20 runs of this workflow at once, and never holds more than about 30 waiting runs.

### What happens to messages while the listener is off

Pausing the listener doesn't delete messages, but messages in different states behave differently:

- **Unread messages** stay in the queue or subscription without a lock. When the listener starts again, it receives them. The entity's time to live still applies, so a message can expire while it waits.
- **Messages that the trigger already received** are subject to their locks. If the workflow doesn't settle a peek-lock message before its lock expires, Service Bus delivers the message again and its delivery count rises. When the delivery count reaches the entity's maximum delivery count, Service Bus moves the message to the dead-letter queue.

## Scaling

The runtime scales your app on its own queued and running jobs, not on the Service Bus backlog. For plan choices and instance counts, see [Scale Service Bus workflows](scaling-standard.md).

## Settings reference

This section lists the settings that you're most likely to change.

### Trigger settings

| Setting | Effect |
|---|---|
| `maxMessageBatchSize` | Maximum messages in one trigger event. Overrides the `host.json` value for this trigger. |
| `splitOn` | Starts one run for each message in the batch. Stateful workflows only. |
| `runtimeConfiguration.concurrency.runs` | Maximum runs of this workflow at the same time, across all instances. Turns on concurrency control. Stateful workflows only. |
| `runtimeConfiguration.concurrency.maximumWaitingRuns` | Waiting runs allowed before the listener turns off. Can't exceed `Runtime.Trigger.MaximumWaitingRuns`. |

### Workflow runtime settings

Add these settings to `host.json` under `extensions.workflow.settings`.

| Setting | Default | Effect and example |
|---|---|---|
| `Runtime.Trigger.MaximumRunConcurrency` | 100 | The highest value you can set for a trigger's `runs`. You can raise it to 1,000. It doesn't limit runs when the trigger has no concurrency control. For example, to set `runs` to 1,000, first set this setting to 1,000. A higher limit doesn't start runs faster; see [Limit concurrent runs](pattern-03-limit-concurrent-runs.md#concurrency-1000). |
| `Runtime.Trigger.MaximumWaitingRuns` | 200 | The highest allowed waiting depth. It caps the default depth, which is `runs` plus 10, and it caps any `maximumWaitingRuns` value that you set. You can't save a trigger whose `maximumWaitingRuns` is higher than this setting. For example, to set `maximumWaitingRuns` to 500, first set this setting to 500. |

### Service Bus extension settings

Add these settings to `host.json` under `extensions.serviceBus`. They apply differently to each kind of trigger.

| Setting | Listener-based triggers | Batch session triggers | Single-message session triggers |
|---|---|---|---|
| `prefetchCount` | Applies. Default 0. | Doesn't apply. | Doesn't apply. |
| `maxMessageBatchSize` | Applies when the trigger input is empty. Default 1,000. | Applies when the trigger's maximum message count is empty. Default 20. | Doesn't apply. The trigger asks for one message. |
| `minMessageBatchSize` | Applies. Default 1. | Doesn't apply. | Doesn't apply. |
| `maxBatchWaitTime` | Applies when `minMessageBatchSize` is larger than 1. Default 30 seconds. | Doesn't apply. | Doesn't apply. |
| `clientRetryOptions` | Applies. | Only `tryTimeout` applies. | Only `tryTimeout` applies. |

For the full list, see [host.json settings for the Service Bus extension](/azure/azure-functions/functions-bindings-service-bus#hostjson-settings).

#### prefetchCount

The number of extra messages the listener fetches ahead of time and holds in memory, so that the next batch is ready sooner. The default, 0, turns off prefetch.

Service Bus locks a prefetched message as soon as it reaches the listener, and the lock time keeps running while the message waits in memory. For peek-lock triggers, a message can lose its lock before your workflow settles it. Prefetched messages that the app never delivers, for example because the app restarts, come back only after their locks expire, and their delivery count rises. Leave this setting at 0 unless you measure a gain. If you turn it on, keep the value small compared to `maxMessageBatchSize`.

#### maxMessageBatchSize

The largest number of messages that one trigger event receives. Larger batches mean fewer calls to Service Bus, but more messages are locked and waiting at the same time.

#### minMessageBatchSize and maxBatchWaitTime

These two settings work together. By default, the listener hands over whatever messages it has as soon as it has at least one. If you set `minMessageBatchSize` higher than 1, the listener keeps collecting messages until it has that many. `maxBatchWaitTime` limits how long it keeps collecting. When the wait time ends, the listener hands over the messages it has, even if there are fewer than the minimum. If you leave `minMessageBatchSize` at 1, the listener ignores `maxBatchWaitTime`.

For example, with `minMessageBatchSize` set to 50 and `maxBatchWaitTime` set to 10 seconds:

- When 50 or more messages wait, the trigger gets a batch right away.
- When only 5 messages arrive, the trigger gets those 5 after 10 seconds.

Use these settings when your workflow handles a batch more efficiently than single messages, for example when it writes all messages to a database in one call. The cost is delay: when traffic is low, each message can wait up to `maxBatchWaitTime` before a run starts.

Messages stay locked while the listener waits. Keep `maxBatchWaitTime` at or below half the lock duration of the queue or subscription, and no higher than 2 minutes and 30 seconds. Otherwise, locks can expire before your workflow gets the messages. This limit matters most for peek-lock triggers, where your workflow must settle each message before its lock expires.

#### clientRetryOptions

Controls how the app retries failed calls to Service Bus, such as a receive call that fails because of a network error. The options are `mode`, `tryTimeout`, `delay`, `maxDelay`, and `maxRetries`. Session triggers read only `tryTimeout`, which limits how long each poll waits for messages.

Change these options only when you see timeout or retry errors in your logs.

## Related content

- [How Service Bus triggers work](service-bus-triggers.md)
- [Scale Service Bus workflows](scaling-standard.md)
- [Limit concurrent runs](pattern-03-limit-concurrent-runs.md)
