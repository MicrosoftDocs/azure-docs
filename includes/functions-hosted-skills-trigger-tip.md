---
ms.service: azure-functions
ms.topic: include
ms.date: 12/14/2026
author: ggailey777
ms.author: glenga
---

> [!TIP]
> Some steps are hard to write as code, such as classifying free-form text, summarizing a document, or deciding where to route a request. By using [Azure Functions hosted skills](../articles/azure-functions/functions-hosted-skills.md) (preview), this trigger can run AI reasoning for those steps. You write the instructions in Markdown, and the hosted skill can call tools and services, such as MCP servers and connectors, before it returns a result. To keep the rest of your logic in code, call a hosted skill from your Python function with a [Hosted Skill binding](../articles/azure-functions/functions-hosted-skills-bindings.md). Your function decides when to use it and what to do with the result.
