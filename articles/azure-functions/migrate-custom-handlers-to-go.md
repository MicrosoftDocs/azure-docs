---
title: Migrate Go custom handlers to the Go worker
titleSuffix: Azure Functions
description: Learn how to assess and plan a migration from an Azure Functions Go custom handler to the Go worker.
ms.topic: how-to
ms.date: 11/30/2026
ms.devlang: golang
ms.custom:
  - devx-track-go
#customer intent: As a Go developer using custom handlers, I want to migrate my app to the Go worker so that I can use its programming model, tooling, and observability.
---

# Migrate Go custom handlers to the Go worker

The Azure Functions Go worker provides a code-first programming model, integrated build and packaging tools, and structured logging. Migrating an existing Go custom handler app involves changes to your function code, app configuration, and deployment workflow.

## Use Azure Functions Skills to assist your migration

[Azure Functions Skills](https://github.com/Azure/azure-functions-skills) provides Azure Functions-specific workflows for coding agents, including a guided Go custom-handler migration. To install the skills in your function app project, open GitHub Copilot, Claude Code, or Codex in the project directory and paste the following prompt:

```text
Read https://aka.ms/azure-functions-starter and follow it to set up Azure Functions Skills in this directory. Use the one-liner for your OS and coding agent; I authorize that one command for this directory only. Do not open a Canvas. Load no other skills until setup is reported; then use the skills it added to this directory.
```

For other installation methods, including installing the coding-agent plugin, see [Azure Functions Skills installation options](https://github.com/Azure/azure-functions-skills#quick-start).

After installation, ask your coding agent to start with an assessment and migration plan:

```text
Use azure-functions-update to assess my Go custom handler and save a migration plan only.
```

The following skills support the migration workflow:

| Skill | When to use it |
| --- | --- |
| [`azure-functions-update`](https://github.com/Azure/azure-functions-skills/tree/main/templates/skills/azure-functions-update) | Inventory the existing app, plan the migration, convert approved code and configuration, and validate the result. |
| [`azure-functions-setup`](https://github.com/Azure/azure-functions-skills/tree/main/templates/skills/azure-functions-setup) | Check Core Tools, the Azure CLI, Go, and other local prerequisites. |
| [`azure-functions-doctor`](https://github.com/Azure/azure-functions-skills/tree/main/templates/skills/azure-functions-doctor) | Review the converted project for local code, configuration, and dependency issues before deployment. |
| [`azure-functions-deploy`](https://github.com/Azure/azure-functions-skills/tree/main/templates/skills/azure-functions-deploy) | Prepare and deploy the target app after you separately approve Azure resource changes and deployment. |

> [!NOTE]
> The migration skill isn't a one-command conversion. It first inventories triggers, bindings, HTTP behavior, configuration, and hosting constraints. Code changes, toolchain updates, Azure resource changes, and deployment require separate approval.

## Why migrate?

### Use the Go programming model

For new Go function apps, Azure Functions recommends the Go worker instead of custom handlers. Microsoft support for custom handlers covers problems with the Functions host starting or communicating with the handler process, but not problems within the handler itself. See [Custom handler support](functions-custom-handlers.md#get-support).

The Go worker provides a Go-specific integration with the Functions host. Support is generally available on Flex Consumption and in preview on Linux Elastic Premium and Dedicated (App Service) plans. Review [hosting plan support](functions-reference-go.md#hosting-plan-support) before choosing a migration target.

### Reduce application infrastructure

A custom handler runs a web server to receive invocations from the Functions host. The Go worker manages this communication, so your app no longer needs a custom-handler listener or its invocation protocol.

The worker provides typed handler signatures and standard Go HTTP types, including support for HTTP streaming. Azure Functions Core Tools builds and packages your code for deployment, reducing manual build and packaging steps.

### Integrate logging and tracing

The Go worker supports structured logging with Go's standard logging package and correlation with function invocations. It also supports OpenTelemetry when you configure the Functions host and enable the Go worker's OpenTelemetry middleware. See [Use OpenTelemetry with Azure Functions](opentelemetry-howto.md?pivots=programming-language-go).

### Build durable workflows (preview)

The Go worker supports Durable Functions orchestrations and activities in preview. This capability requires Go 1.25 or later and Durable Task extension 3.15.0 or later. Durable entities aren't currently supported. See [Durable Functions for Go](functions-reference-go.md#durable-functions-preview).

## Migration considerations

Before migrating, review your app's hosting plan, triggers, bindings, and platform dependencies against the [Go worker's supported features](functions-reference-go.md).

> [!IMPORTANT]
> The Go worker doesn't currently support extra input bindings or non-HTTP output bindings. Apps that use these bindings need changes to their service integrations before migration. Windows and Linux Consumption apps also need a supported Linux hosting target.
