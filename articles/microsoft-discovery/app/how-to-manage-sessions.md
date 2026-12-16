---
title: Start and manage sessions in the Microsoft Discovery app
description: Start an app research session, select a model or agent, add context, and return to existing conversations.
author: surajmb
ms.author: surmb
ms.service: azure
ms.topic: how-to
ms.date: 11/13/2026
---

# Start and manage sessions

> [!NOTE]
> This article is specific to the Microsoft Discovery app. For the Microsoft Discovery services equivalent, see [Build a shared session with cognition](../how-to-build-investigations-cognition.md).

Use a session for a focused research question and its follow-up work.

## Prerequisites

Complete [first-run setup](quickstart.md), sign in, and open the local project for your work.

## Start a new session

1. Select **New session**.
1. Optionally change the model available in the prompt box.
1. Optionally select **+** > **Agent** and choose a project agent. **Scientific Reasoning** is available by default in all projects.
1. Optionally select **+** > **Upload files and folders** > **Files** or **Folder** to provide more context.
1. Enter your prompt and send it.

```text
   Help me plan a literature review on caffeine chemistry.
   Suggest three research questions and the evidence I should collect.
```
:::image type="content" source="../media/app/how-to-manage-sessions/chat-session.png" alt-text="Screenshot of a Microsoft Discovery app project chat session with a sample prompt." lightbox="../media/app/how-to-manage-sessions/chat-session.png":::

## Review activity and results

The conversation can show a progress summary and tool activity. Expand the activity details when you need to understand which capabilities were used or investigate a failure.

:::image type="content" source="../media/app/how-to-manage-sessions/thinking-stream.png" alt-text="Screenshot of a Microsoft Discovery app session showing expanded reasoning steps and a tool call in the response." lightbox="../media/app/how-to-manage-sessions/thinking-stream.png":::


Distinguish between a completed response and a successful operation. For example, the agent might finish a response that explains it couldn't read an attachment. Don't treat that as a successful document analysis.

Review source references and generated files before using them. AI-generated content can be incorrect.

## Return to a session

Select a conversation under **Sessions** in the sidebar to return to it. Continue the same session for related follow-up questions.

Start a new session for a separate goal, such as molecular visualization, to keep unrelated work distinct. Check the selected model and agent when starting the new conversation.

## Delete a session

To delete a session:

1. Select the "**...**" button next to a session name.
1. Select **Delete**.
1. Select **Delete** again when prompted to confirm.

Deleting a session doesn't delete any data generated within that session.

:::image type="content" source="../media/app/how-to-manage-sessions/chat-session-delete.png" alt-text="Screenshot of a Microsoft Discovery app project chat session with a sample prompt." lightbox="../media/app/how-to-manage-sessions/chat-session-delete.png":::

## Choose the right context

- For one source, [attach a file](how-to-work-with-files.md) and ask the agent to confirm it can read the content.
- For a collection, [index a bookshelf](how-to-index-documents.md) and use an agent with Bookshelf tools.
- For reusable behavior, [create an agent](how-to-create-agent.md).

This guide covers starting and returning to sessions. Session deletion, export, sharing, and cancellation behavior require separate release validation; don't substitute service shared-session instructions.

## Next step

> [!div class="nextstepaction"]
> [Work with files in a session](how-to-work-with-files.md)
