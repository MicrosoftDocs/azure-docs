---
title: "Run Vercel AI SDK Agents with Durable Task (Preview)"
description: Attach a Vercel AI SDK ToolLoopAgent to Durable Task Scheduler, run an offline agent locally, and configure an authenticated Azure scheduler connection.
author: tamirdresher
ms.author: tamirdresher
ms.topic: how-to
ms.service: durable-task
ms.subservice: durable-task-sdks
ms.date: 12/09/2026
ai-usage: ai-assisted
---

# Run Vercel AI SDK agents with Durable Task (Preview)

The [`ai-sdk-azure-durable-task` integration](https://github.com/vercel-labs/ai-sdk-azure-durable-task) attaches a Vercel AI SDK `ToolLoopAgent` to Durable Task Scheduler. It registers the orchestrator and activities on a Durable Task worker. Completed model steps and durable tool results are recorded so a compatible worker can resume from committed progress after a restart.

This guide runs a deterministic agent with a durable tool on the local scheduler emulator. It uses `scriptedModel` from `ai-sdk-azure-durable-task/testing`, so you don't need model API keys, an Azure subscription, or model charges. You then configure a real model provider and an authenticated Azure scheduler connection. For the integration's APIs and supported features, see the [Vercel AI SDK Azure Durable Task documentation](https://ai-sdk.dev/docs/agents/azure-durable-task).

> [!IMPORTANT]
> This integration is in **preview**. APIs and behavior can change before general availability. This guide uses `ai-sdk-azure-durable-task` 1.1.0, which supports AI SDK 6 and 7 (`ai >=6.0.303 <8.0.0`). Durable activities execute at least once, not exactly once.

## Prerequisites

- Node.js 22.15 or later.
- Docker with Linux containers enabled.
- A PowerShell terminal with access to Node.js, npm, and Docker.

## Install the packages

Create an ES module project and install the integration:

```powershell
mkdir vercel-ai-durable
cd vercel-ai-durable
npm init -y
npm pkg set type=module
npm install ai-sdk-azure-durable-task ai @microsoft/durabletask-js @microsoft/durabletask-js-azuremanaged zod
npm install -D tsx typescript @types/node
```

The example uses the `agent.run` API available in integration version 1.1.0. To install that version explicitly, run `npm install ai-sdk-azure-durable-task@1.1.0`.

## Start the emulator

In another terminal, run:

```powershell
docker run --rm --name dts-vercel-ai -p 127.0.0.1:8080:8080 -p 127.0.0.1:8082:8082 mcr.microsoft.com/dts/dts-emulator:latest
```

Keep the container running. This guide uses task hub `default` and the dashboard at `http://localhost:8082`. If you already have the emulator running for another guide, use that instance instead of binding the same ports twice.

## Create and run an agent

Save the following complete program as `hello-agent.ts` in your working directory:

```typescript
import { ToolLoopAgent } from 'ai';
import { z } from 'zod';
import {
  attachDurability,
  durableTool,
  RetryPolicy,
  ToolExecution,
  ToolPolicy,
} from 'ai-sdk-azure-durable-task';
import {
  calls,
  scriptedModel,
  text,
} from 'ai-sdk-azure-durable-task/testing';
import { createWorker } from 'ai-sdk-azure-durable-task/worker';

const settings = {
  model: scriptedModel(prompt =>
    prompt.some(message => message.role === 'tool')
      ? text('Hello, world!')
      : calls({
          name: 'greet',
          id: 'greet-1',
          input: { name: 'world' },
        }),
  ),
  instructions: 'Use the greet tool and return its greeting.',
  tools: {
    greet: durableTool({
      description: 'Create a greeting.',
      inputSchema: z.object({ name: z.string() }),
      policy: new ToolPolicy({
        execution: ToolExecution.DURABLE,
        retryPolicy: new RetryPolicy({
          maxNumberOfAttempts: 3,
          firstRetryIntervalInMilliseconds: 1000,
        }),
      }),
      execute: async ({ name }) => `Hello, ${name}!`,
    }),
  },
};

const nativeAgent = new ToolLoopAgent(settings);
const agent = attachDurability(nativeAgent, {
  name: 'hello-agent',
  ...settings,
});
const worker = createWorker({
  endpoint: process.env.DTS_ENDPOINT ?? 'http://localhost:8080',
  taskhub: 'default',
  credential: null,
  register: builder => agent.register(builder),
});

try {
  await worker.start();
  const result = await agent.run('Greet world.');
  console.log(result.text);
} finally {
  await worker.stop();
}
```

Run the program:

```powershell
npx tsx hello-agent.ts
```

Expected output, in addition to SDK logging:

```output
Hello, world!
```

Open `http://localhost:8082`, select task hub `default`, and inspect the completed `agent__hello-agent` orchestration and its activities. The `agent__hello-agent__tool__greet` activity records the tool input and result. Each call to `agent.run` without an instance ID starts a new orchestration.

If you publish the emulator's SDK port to a different host port, set `DTS_ENDPOINT` to that local HTTP endpoint before running the program. Otherwise, leave `DTS_ENDPOINT` unset to use `http://localhost:8080`.

`createWorker` binds its Durable Task client during agent registration, so `await agent.run(...)` waits for the durable result. `attachDurability` returns a new durable agent; calling the original `nativeAgent` still uses its ordinary in-memory loop. Passing `...settings` explicitly supports AI SDK releases that don't expose the original agent's settings.

The scripted model requests the tool once and then returns fixed text. This example verifies registration and durable execution, not model reasoning or worker crash recovery.

### Use a real model

When you're ready to call a provider, install it:

```powershell
npm install @ai-sdk/openai
$env:OPENAI_API_KEY = "<your-openai-api-key>"
```

Set the key through your shell or secret-management system. Don't put it in source control. Add this import to `hello-agent.ts`:

```typescript
import { openai } from '@ai-sdk/openai';
```

Replace the `model: scriptedModel(...)` property in `settings` with:

```typescript
model: openai('gpt-5.4-nano'),
```

Remove the unused imports from `ai-sdk-azure-durable-task/testing`. Use a model available to your provider account. This change makes billable model requests and produces model-generated text instead of the fixed test response.

## Connect to Azure Durable Task Scheduler

Follow the [Durable Task SDKs Container Apps quickstart](./quickstart-container-apps-durable-task-sdk.md) for scheduler and task hub provisioning, identity configuration, and Azure role assignments. Container Apps is one hosting option, not a requirement of the integration.

Grant the worker and client identities the **Durable Task Data Contributor** role at the appropriate scheduler or task hub scope. Use `az login` for local Azure development, or configure a managed identity on the Azure compute host. See [scheduler managed identity and role assignments](../scheduler/durable-task-scheduler-identity.md).

Install Azure Identity and set your provisioned endpoint and task hub:

```powershell
npm install @azure/identity
$env:DTS_ENDPOINT = "https://<scheduler>.<region>.durabletask.io"
$env:DTS_TASKHUB = "<task-hub-name>"
```

Add this import to `hello-agent.ts`:

```typescript
import { DefaultAzureCredential } from '@azure/identity';
```

Replace the `worker = createWorker(...)` declaration with:

```typescript
const worker = createWorker({
  endpoint: process.env.DTS_ENDPOINT!,
  taskhub: process.env.DTS_TASKHUB!,
  credential: new DefaultAzureCredential(),
  register: builder => agent.register(builder),
});
```

The remaining registration and execution code stays the same. Don't use the emulator's unauthenticated `credential: null` setting for Azure. Use the same endpoint and hub for workers and clients, and use separate hubs for separate environments. Model provider credentials are independent of scheduler authentication.

## Execution and compatibility constraints

- **Understand the activity boundary.** `ToolExecution.DURABLE` runs the tool as a checkpointed activity with optional retries and a timeout. `ToolExecution.LOCAL` runs inline in the orchestrator by default and can run again during replay. Use local tools only for small, deterministic, side-effect-free transformations; they can't configure durable retries or timeouts.
- **Make external effects idempotent.** Activities can execute more than once if a worker fails after performing external work but before recording completion. Forward `options.durable.idempotencyKey` from the tool's second argument to a destination that atomically deduplicates mutations and returns the original result. The key stays stable across retries of that logical tool call. Recording a completed result doesn't provide exactly-once external effects.
- **Keep orchestration control flow deterministic.** The integration supplies the orchestrator and runs model requests in activities. Don't perform network calls, wall-clock reads, random operations, or file access in orchestrator-inline tools. If you add your own orchestrator, follow [orchestrator code constraints](../common/durable-task-code-constraints.md).
- **Separate web routes from long-lived workers.** Use `createDurableClient` from `ai-sdk-azure-durable-task/client` in Node.js routes and `createWorker` in a separate, long-lived Node.js process. Don't start workers in request handlers or deploy either entry point to an Edge runtime. Browser clients can use `DurableChatTransport` from `/transport` for committed-step UI streaming, not live token-by-token output before a checkpoint commits. Share retained stream events across web and worker hosts.
- **Know where history and decisions live.** Use `PostgresHistoryStore` for shared history across hosts and `PostgresDecisionStore` for shared approval decisions. `SqliteHistoryStore` uses `node:sqlite` for local history and isn't a cross-host store or a decision store. With a history store, tool outputs larger than the default 32,768-byte threshold (approximately 32 KB) are offloaded into immutable snapshots. The model still receives the full output. Owned agent runs use `continueAsNew` for generation rollover at configured limits; a custom surrounding orchestrator must manage its own rollover. Manage storage availability, retention, tenant scope, and access separately.
- **Preserve agent and tool names for in-flight work.** Names contribute to registered orchestration and activity names. Keep compatible registrations available while affected runs are active. Review the integration's support matrix and migration guidance before changing persisted definitions.
- **Distinguish worker recovery from storage lifetime.** Compatible workers sharing a hub can recover pending work. Removing the disposable emulator can discard local state. This guide doesn't simulate a worker failure or configure production history, decisions, or streaming storage.

## Clean up

Stop the foreground emulator with Ctrl+C when you're finished. Remove Azure resources created solely for testing when you no longer need them to avoid ongoing charges.

## Next steps

- [Vercel AI SDK Azure Durable Task documentation](https://ai-sdk.dev/docs/agents/azure-durable-task)
- [Next.js Cookbook guide](https://ai-sdk.dev/cookbook/guides/durable-agent-dts)
- [Agentic application patterns](./durable-agents-patterns.md)
- [Run LangGraph workflows with Durable Task](./durable-agents-langgraph.md)
- [Run Pydantic AI agents with Durable Task](./durable-agents-pydantic-ai.md)
- [Monitor Durable Task Scheduler](../scheduler/durable-task-scheduler-dashboard.md)
