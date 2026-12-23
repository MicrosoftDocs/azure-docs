---
title: Model Provider Selection in Azure SRE Agent
description: Learn how to choose your Azure SRE Agent AI model provider and model to match your operational workloads and data residency requirements.
ms.topic: concept-article
ms.service: azure-sre-agent
ms.date: 10/28/2026
author: dm-chelupati
ms.author: dchelupati
ms.ai-usage: ai-assisted
ms.custom: model provider, Anthropic, Azure OpenAI, data residency, EUDB
#customer intent: As an SRE, I want to choose the right AI model provider for my agent so that I can balance performance, cost, and data residency requirements.
---

# Model provider selection in Azure SRE Agent

Choose **OpenAI** (OpenAI Direct), **Azure OpenAI**, or **Anthropic** where available. You can change providers anytime in **Settings** > **Basics** > **Model provider**. There's no downtime, and the change takes effect on the next conversation.

> [!TIP]
> - Your agent automatically selects the best model within your chosen provider. No manual model configuration is needed.
> - The [default provider for new agents](data-privacy.md#model-inference) depends on your region. Existing agents keep their provider and inference settings unless you change them.
> - You can change providers anytime in **Settings** > **Basics** > **Model provider**. There's no downtime, and the change takes effect on the next conversation.

## Available providers

| Provider | Models | Strengths |
|----------|--------|----------|
| **Azure OpenAI** | GPT family | Structured output, function calling, and fast tool execution |
| **OpenAI** | GPT family | Inference on OpenAI infrastructure |
| **Anthropic** | Claude family | Long-context reasoning and code analysis |

Available models within each provider might change as new versions are released. Your agent automatically selects the best model within your chosen provider for each task. You select the provider. The agent handles model routing.

## Change your model provider

1. Go to **Settings** > **Basics** in the agent portal.
1. Scroll to the **Model provider** section.
1. Select a provider from the **Provider** dropdown list. For OpenAI Direct, select **OpenAI**.
1. Select **Save**.

The change takes effect immediately. Your next conversation uses the new provider. No restart is required. Your agent automatically selects the best model within the provider for each task.

### Pricing

Different models have different Azure Agent Unit (AAU) rates. Select the ℹ icon next to the **Model provider** label to open the pricing page. For current rates, see [Azure SRE Agent pricing](https://azure.microsoft.com/pricing/details/sre-agent/).

### Data residency

For processing locations and Microsoft's EU Data Boundary (EUDB) commitments, see [Data residency and privacy](data-privacy.md#model-inference).

| Provider | Where inference runs |
|----------|-------------|
| **Azure OpenAI** | Within Azure. For agents deployed in EU and EFTA regions, inference stays within Microsoft's EU Data Boundary. |
| **OpenAI** (OpenAI Direct) | OpenAI processes eligible requests from [supported European regions](supported-regions.md#model-provider-availability-in-europe) in the EU and EFTA. Inference can occur globally elsewhere. |
| **Anthropic** | When you select **Anthropic (EU data zone)** in a supported region, inference respects Microsoft's EU Data Boundary commitments. Global Anthropic inference isn't covered by these commitments. Inference isn't restricted to the Azure region where you deploy your agent. |

## Configure Anthropic inference in the EU

In [supported regions](supported-regions.md#model-provider-availability-in-europe), select **Anthropic (EU data zone)** during creation or in **Settings** > **Basics** > **Model provider**. The portal offers this option instead of global Anthropic processing for new agents and agents switching from another provider. Existing global Anthropic agents can keep their setting or switch to the EU data zone.

With `api-version=2026-11-01-preview`, set `properties.defaultModel.dataResidency` to `DataZone` for EU processing or `Global` for global processing. Omitting the property defaults to global processing on creation and preserves the setting on update. Changing providers clears the setting. Omit the property for other providers, which reject it even if set to `Global`.

The EU data zone supports Claude Opus 5.5 and Claude Sonnet 5.5. If you pinned a different model through the API, remove or change the pin before enabling the EU data zone to avoid a validation error.

## What makes this approach different

- **Automatic model routing:** Your agent automatically selects the best model within your chosen provider for each task. Reasoning, code generation, and quick responses each use the optimal model. Manual configuration isn't needed.
- **No migration required:** Changing providers is a settings change. Existing knowledge, memory, connectors, and scheduled tasks all work with any model provider.

## Before and after

| Aspect | Before | After |
|--------|--------|-------|
| Provider choice | Single default provider | Choose an available model provider for each agent. |
| Model routing | Fixed model | Agent automatically selects the best model per task. |
| Switching providers | Not applicable | Change the provider in **Settings**. |

## Related content

- [Agent reasoning](agent-reasoning.md)
- [Deep context](agent-reasoning.md#deep-context)
- [Audit agent actions](audit-agent-actions.md)
- [Pricing and billing—AAU rates by model](pricing-billing.md)
