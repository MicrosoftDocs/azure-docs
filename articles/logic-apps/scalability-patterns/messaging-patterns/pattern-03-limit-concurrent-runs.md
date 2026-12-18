---
title: Limit Concurrent Runs with Trigger Concurrency
description: Combine an auto-complete Service Bus trigger, a stateful workflow, splitOn, and trigger concurrency in Standard workflows to cap how many runs call a downstream system at the same time.
services: logic-apps
ms.suite: integration
author: rohithah
ms.author: rohithah
ms.reviewer: estfan, azla
ms.topic: concept-article
ms.date: 11/26/2026
#Customer intent: As an integration developer, I want to cap how many Standard workflow runs call a downstream system at once so that the system isn't overloaded.
---

# Limit concurrent runs in Azure Logic Apps

[!INCLUDE [logic-apps-sku-standard](../../../../includes/logic-apps-sku-standard.md)]

This article describes a [Service Bus message processing](overview.md) design that combines an auto-complete Service Bus trigger, a stateful workflow, `splitOn`, and trigger concurrency. It caps the number of runs in flight when a downstream system accepts only a fixed number of calls at once, such as a legacy API, a database with a connection limit, or a partner endpoint.

## When to use this pattern

Use this pattern when messages arrive faster than the target can take them, the target has a strict limit on concurrent calls, and messages can wait in the queue. Without a cap, these problems happen:

- The target rejects calls, times out, or slows down for every caller.
- Retries add load at the worst time.

The concurrency limit caps runs in flight. It isn't a rate limit, and it doesn't control throughput. A low limit lowers throughput and the demand to scale out. To process messages as fast as possible, see [Process messages in parallel](pattern-01-process-messages-parallel.md). To control how many messages reach processing in a time window, see [Pace message releases](pattern-02-batch-trigger.md).

## Prerequisites and known limitations

### Prerequisites

- A Standard logic app with a stateful workflow that uses the built-in Service Bus trigger **When messages are available in a queue**, with auto-complete and `splitOn` on, and `extensions.serviceBus.prefetchCount` set to 0 in host.json. Trigger concurrency and `splitOn` work only in stateful workflows.
- The number of calls the target accepts at once, and the number of calls each run makes.
- For limits above 100, the app setting `Runtime.Trigger.MaximumRunConcurrency` raised to the limit you need, up to 1,000.

### Known limitations

- The limit counts runs, not calls to the target.
- The limit covers only this workflow, across all instances. Other callers of the same target add to its load.
- The limit isn't a rate limit. A low limit lowers throughput.
- The backlog waits in the queue. Size the queue and the message time to live for the longest backlog you expect. For details, see [Failure behavior](#failure-behavior).

## Design

A stateful workflow receives messages, and `splitOn` starts one run for each message. Trigger concurrency limits how many runs are in flight. Messages beyond the cap wait in the queue, not in the target, so latency moves into the queue.

:::image type="content" source="media/pattern-03-limit-concurrent-runs/flow-diagram.png" alt-text="Diagram shows a Service Bus queue feeding a stateful workflow trigger with a concurrency limit of N. Extra runs wait, and at most N active runs call the target system, optionally through a child workflow." lightbox="media/pattern-03-limit-concurrent-runs/flow-diagram.png":::

The trigger starts a new run only when fewer than N runs are active. Other messages wait as waiting runs or stay in the queue.

| Part | Choice |
|---|---|
| Trigger | Built-in Service Bus, **When messages are available in a queue** (`receiveQueueMessages`), auto-complete |
| Workflow type | Stateful. Trigger concurrency and `splitOn` work only in stateful workflows. |
| `splitOn` | On, one run per message |
| Trigger concurrency | The number of runs the target can take at once |
| Processing | Child workflow that calls the target |

## Required configuration

| Where | Setting | Value | Why |
|---|---|---|---|
| Trigger | `runtimeConfiguration.concurrency.runs` | The target's limit, such as 10 | Caps runs in flight |
| Trigger | `runtimeConfiguration.concurrency.maximumWaitingRuns` | Small, such as 200 | Keeps the backlog in the queue, not in the app |
| host.json | `extensions.serviceBus.prefetchCount` | 0 | Doesn't hold messages in the client while runs wait |
| Queue | Lock duration | Longer than the worst run plus the wait in the app | Matters if you switch to a peek-lock trigger |

The `Runtime.Trigger.MaximumRunConcurrency` setting, default 100, is the highest value that `runs` accepts. You can raise it to 1,000 to allow `runs` values up to 1,000. It isn't the limit that applies when you don't set concurrency: with concurrency off, the trigger doesn't cap runs. For details, see [Limits and configuration](../../logic-apps-limits-and-config.md#looping-debatching-limits). `Runtime.Trigger.MaximumWaitingRuns` defaults to 200.

Keep these points in mind when you set the limit:

- **The limit applies to the workflow across all instances.** Adding instances doesn't raise it.
- **The limit counts runs, not calls.** It caps calls to the target only when you know how many calls each run makes. For example, if each run makes two calls at once, set the limit to half of what the target accepts.
- **The limit covers only this workflow.** Other workflows, apps, or clients that call the same target add to its load.
- **Raise the limit only when the target can take more.** Raising it past the target's limit brings back the problems this pattern prevents.

## Failure behavior

- **The trigger completes each message after it hands the message to a run.** For details, see [When the trigger completes a message](service-bus-triggers.md#when-the-trigger-completes-a-message). A failed run doesn't return the message to the queue. Handle failures in the run, or use a [peek-lock trigger](service-bus-triggers.md#peek-lock-triggers) as described in [Process long-running work and handle redelivery](pattern-06-peek-lock-long-running.md).
- **Messages wait in the queue while runs are at the cap.** Set the message time to live and the queue size for the longest backlog you expect, or messages can expire or the queue can fill.

## Samples

Each sample in the following section implements this pattern and includes its own test. In every test, senders put messages on a Service Bus Standard queue faster than the cap allows, and a stateful workflow with trigger concurrency on processed them.

Each sample README includes the infrastructure as code to deploy the sample to a resource group, the test scripts, the full results and charts, and the Application Insights queries, so you can reproduce the results. For all files, see the [03-limit-concurrent-runs sample](https://github.com/Azure/logicapps/tree/master/scalability-patterns/messaging-patterns/patterns/03-limit-concurrent-runs).

In all tests, the cap held. Throughput was below what the cap allows, because receiving, settling, and polling between runs take time. Runs in flight roughly equaled the rate at which runs started times the run duration.

### Concurrency 10

This sample checks that a low cap holds under a load far above it.

**Setup:** WS1 plan that can scale to 3 instances, trigger concurrency 10, `maximumWaitingRuns` 200, and a child workflow that stands in for the target. The test sent 24,090 messages at about 100 a second.

#### Results summary
| Metric | Value |
|---|---|
| Runs in flight | max 10, p95 10; 0 seconds above 10 |
| Throughput | 1.45 runs/s mean (about 87 a minute) |
| Run duration p50 / p95 | 1,048 ms / 1,264 ms |
| Send to done p50 / p95 | 800 s / 1,524 s |
| Instances | 1 |

The cap held for the whole test, and latency moved into the queue: each run took about 1 second, but messages waited 13 to 25 minutes.

:::image type="content" source="media/pattern-03-limit-concurrent-runs/concurrency.png" alt-text="Chart shows runs in flight each second, which stay at or below 10." lightbox="media/pattern-03-limit-concurrent-runs/concurrency.png":::

For the full test setup, results, charts, and queries, see [Concurrency 10 results](https://github.com/Azure/logicapps/blob/master/scalability-patterns/messaging-patterns/patterns/03-limit-concurrent-runs/README.md#concurrency-10).

### Concurrency 100

This sample checks whether a higher cap brings more runs in flight.

**Setup:** WS1 plan and trigger concurrency 100. The test sent 119,100 messages at about 500 a second.

#### Results summary

All 5,976 runs succeeded at 5.65 runs a second on average, but runs in flight peaked at 49, so the app never reached the cap. A higher limit doesn't always mean more runs in flight.

:::image type="content" source="media/pattern-03-limit-concurrent-runs/concurrency-100-timeline.png" alt-text="Chart shows the concurrency 100 timeline with incoming messages, processing rate, and runs in flight." lightbox="media/pattern-03-limit-concurrent-runs/concurrency-100-timeline.png":::

For the full test setup, results, charts, and queries, see [Concurrency 100 results](https://github.com/Azure/logicapps/blob/master/scalability-patterns/messaging-patterns/patterns/03-limit-concurrent-runs/README.md#concurrency-100).

### Concurrency 1,000

This sample checks how a very high cap behaves when runs spend most of their time waiting.

**Setup:** 2 WS3 instances, `Runtime.Trigger.MaximumRunConcurrency` raised to 1,000, and trigger concurrency 1,000. Each run waited in a Delay action of 20 or 120 seconds.

#### Results summary

| Metric | 20-second runs | 120-second runs |
|---|---|---|
| Runs in flight | 200 steady | 800 peak, about 700 steady |
| Throughput | 6.4 runs/s mean | 5.5–6 runs/s |
| Failed runs | 0 | 0 |

Neither test reached the cap. The app started about 6 runs a second in both tests, so longer runs meant more runs in flight, not more throughput. Raise the limit when runs spend most of their time waiting, for example on a slow target or a Delay, and the target can take more calls at once.

:::image type="content" source="media/pattern-03-limit-concurrent-runs/concurrency-1000-long-runs.png" alt-text="Chart shows runs in flight, completed runs a minute, and queue depth for 120-second runs with trigger concurrency 1,000. Runs in flight stay near 800." lightbox="media/pattern-03-limit-concurrent-runs/concurrency-1000-long-runs.png":::

For the full test setup, results, charts, and queries, see [Concurrency 1,000 results](https://github.com/Azure/logicapps/blob/master/scalability-patterns/messaging-patterns/patterns/03-limit-concurrent-runs/README.md#concurrency-1000).

### Protect a target that rejects excess calls

This sample checks that the cap protects a target that enforces its own limit while the instance count changes.

**Setup:** WS1 plan. A test target on its own single-instance plan accepted at most 20 calls at once and returned HTTP 429 for any call above that limit. The workflow set trigger concurrency to 20 and had no retry policy, so a 429 would fail the run. The test sent 24,000 messages at 20 a second, about five times faster than the cap allows, and changed the instance count from 1 to 3 to 6 and back down to 3.

#### Results summary

| Metric | Value |
|---|---|
| Calls the target rejected with HTTP 429 | 0 |
| Calls in flight at the target | max 20; 0 seconds above 20 |
| Throughput | 1.4 calls/s on 1 instance; 3.4 to 3.5 calls/s on 3 to 6 instances |
| Send to done p50 / p95, completed calls only | 1,263 s / 2,134 s |

The cap held across every instance count. Adding instances from 3 to 6 didn't send more calls to the target, because the cap, not the instance count, set throughput. To clear a backlog faster, the target must accept more calls at once. Raise the cap only to match that new limit.

:::image type="content" source="media/pattern-03-limit-concurrent-runs/target-limit-calls-instances.png" alt-text="Chart shows calls in flight at the target each second against its limit of 20, with the Logic App instance count on a second axis. Calls in flight never go above 20 while instances change from 1 to 3 to 6 and back down to 3, and the target rejects no calls." lightbox="media/pattern-03-limit-concurrent-runs/target-limit-calls-instances.png":::

For the full test setup, results, charts, and queries, see [Protect a target that rejects excess calls results](https://github.com/Azure/logicapps/blob/master/scalability-patterns/messaging-patterns/patterns/03-limit-concurrent-runs/README.md#protect-a-target-that-rejects-excess-calls).

> [!NOTE]
>
> Trigger concurrency can lower throughput, because one trigger allows at most 100 concurrent runs by default. To get more throughput, split the work across several workflows, each with concurrency turned on, and keep the sum of their limits within what the target accepts. If you need a higher rate that stays under control, use the [batch trigger pattern](pattern-02-batch-trigger.md) instead.

### Monitor this pattern

To measure runs in flight, latency, and throughput for your own workflow, use the queries in [Monitor in Application Insights](https://github.com/Azure/logicapps/blob/master/scalability-patterns/messaging-patterns/patterns/03-limit-concurrent-runs/README.md#monitor-in-application-insights).

## Related content

- [Service Bus message processing overview](overview.md)
- [How Service Bus triggers work](service-bus-triggers.md)
- [Scale Service Bus workflows](scaling-standard.md)