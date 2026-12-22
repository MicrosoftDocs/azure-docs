---
title: Create an agent in the Microsoft Discovery app
description: Create an app agent with reusable instructions and selected tools, then choose it in a session.
author: surajmb
ms.author: surmb
ms.service: azure
ms.topic: how-to
ms.date: 11/13/2026
---

# Create an agent

> [!NOTE]
> This article is specific to the Microsoft Discovery app. For the Microsoft Discovery services equivalent, see [Create agents](../how-to-agent-creation.md).

Microsoft Discovery agents are AI assistants that execute scientific research tasks on your behalf within the app. Create an agent when you want reusable instructions and a selected set of tools for a research task.

## Prerequisites

- An open local project and completed [first-run setup](quickstart.md).
- For the following example, an [indexed bookshelf](how-to-index-documents.md) containing sources you can verify.

## Define a literature-review agent

1. Select **AI capabilities** > **Agents**.
:::image type="content" source="../media/app/how-to-create-agent/agent-list.png" alt-text="Screenshot of the Microsoft Discovery app AI Capabilities page with agents tab selected." lightbox="../media/app/how-to-create-agent/agent-list.png":::
1. Select **New agent**.
1. Complete the required fields:

   | Field | Example |
   |---|---|
   | **Name** | `literature-reviewer` |
   | **Description** | `Reviews the current project's indexed research literature and identifies evidence gaps.` |
   | **Instructions** | Use the following example. |

   ```text
   Help the user review literature in the current project's bookshelves.
   Identify the relevant bookshelf before answering.
   Ground factual claims in retrieved sources and identify those sources.
   Separate reported findings from interpretation and open questions.
   If a source is missing or a tool fails, explain the limitation.
   Don't claim to have read a document based only on its filename.
   ```

1. Under **Tools**, select **Add tool**.
1. Add **discovery.bookshelf.listShelves** and **discovery.bookshelf.ask**.
1. Review the selected tools and select **Create**.
:::image type="content" source="../media/app/how-to-create-agent/agent-create.png" alt-text="Screenshot of the Microsoft Discovery app AI Capabilities agent creation page." lightbox="../media/app/how-to-create-agent/agent-create.png":::

The agent appears in **Agents**. Open it to inspect its instructions and selected tools.

## Use the agent

1. Select **New session**.
1. Select **+** in the prompt box, then **Agent**.
1. Choose your agent and confirm that its name appears in the prompt box.

   :::image type="content" source="../media/app/how-to-create-agent/tag-agent.png" alt-text="Screenshot of the Microsoft Discovery app Agent menu in the prompt box with a custom agent selected." lightbox="../media/app/how-to-create-agent/tag-agent.png":::

1. Ask a question about the indexed bookshelf.

   ```text
   Review the leukemiabookshelf. Summarize three findings,
   identify the supporting sources, and list unanswered questions.
   ```

1. Inspect the response and tool activity. Check source attribution rather than treating agent completion as proof of correctness.
:::image type="content" source="../media/app/how-to-create-agent/agent-query.png" alt-text="Screenshot of the Microsoft Discovery app session showing agent query and response." lightbox="../media/app/how-to-create-agent/agent-query.png":::

## Update the agent

1. Open **AI capabilities** > **Agents** and select the agent.
1. Select **Edit**.
1. Update instructions or use **Add tool** to change its capabilities.
1. Select **Update** and check the definition again.

Start a new session when verifying your update.

## Next step

> [!div class="nextstepaction"]
> [Create and connect tools](how-to-create-tools.md)

## Related content

- [Agents and tools](concept-agents-tools.md).
- [Create and connect tools](how-to-create-tools.md).
- [Start and manage sessions](how-to-manage-sessions.md).
