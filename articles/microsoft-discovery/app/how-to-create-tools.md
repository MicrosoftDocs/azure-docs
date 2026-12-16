---
title: Create and connect tools in the Microsoft Discovery app
description: Choose an app tool source, prepare a local skill, and make selected capabilities available to an agent.
author: surajmb
ms.author: surmb
ms.service: azure
ms.topic: how-to
ms.date: 11/13/2026
---

# Create and connect tools

> [!NOTE]
> This article is specific to the Microsoft Discovery app. For the Microsoft Discovery services equivalent, see [Tools and model integration](../concept-tools-model-integration.md).

Tools provide extra capabilities and help agents perform specific tasks in a repeatable, consistent, and efficient way.

## Prerequisites

- An open local project and completed [first-run setup](quickstart.md).

## Add a tool

1. Open the local project.
1. Select **AI capabilities** > **Tools**.
1. Select **Add tool**.
1. Choose the source that matches what you're adding:

   | Source | Prepare before connecting |
   |---|---|
   | **HTTP MCP Server** | A trusted, reachable MCP endpoint and its provider's authentication instructions. This option connects to a server; it doesn't host one. |
   | **stdio MCP Server** | A trusted executable or server command, its arguments, and required runtime dependencies. The command runs on your computer. |
   | **Skills Folder** | A local package containing `skills/<name>/SKILL.md`. |

:::image type="content" source="../media/app/how-to-create-tools/create-tool.png" alt-text="Screenshot of the Microsoft Discovery app AI Capabilities page with tools tab selected and add tool option." lightbox="../media/app/how-to-create-tools/create-tool.png":::

For an HTTP source, the app first requests a server name. Complete the source-specific prompts with the values provided by the tool author.

## Prepare a local skill

A skill provides reusable workflow instructions. The following example helps an agent review evidence without adding a separate server or executable.

Create this package layout:

```text
research-review/
  skills/
    review-research-source/
      SKILL.md
```

Use the following content for `SKILL.md`:

```markdown
---
name: review-research-source
description: Review an available research source and distinguish evidence from interpretation.
---

Identify the source supplied by the user.
Confirm that its contents can be read before summarizing it.
Report its research question, method, main findings, and limitations.
Identify the passages supporting each factual claim.
If source contents aren't available, explain what's missing.
Don't infer results from a filename or title.
```

Select **Skills Folder** when adding this package. Follow the folder-selection prompts and verify that the app reports successful installation.

## Use tools

Tools are invoked automatically in a chat session based on relevant context, so you don't need an agent to use them. Skills can also be invoked directly in chat, like agents. You can attach tools to agents to give them specific capabilities.

### Check availability

Return to **Tools** and inspect **Installed**. Use **Available** to browse the other entries provided by the app.

### Invoke a skill

After you add a skill, you can invoke it directly in your chat session. The Microsoft Discovery app also provides built-in skills for your use.

1. Select **New session**.
1. Type `/` in the prompt input box.
1. View the list of added skills.
1. Select a skill and enter your prompt.

:::image type="content" source="../media/app/how-to-create-tools/invoke-skill.png" alt-text="Screenshot of the Microsoft Discovery app new session page with list of skills." lightbox="../media/app/how-to-create-tools/invoke-skill.png":::

### Attach tools to agents

1. [Create or edit an agent](how-to-create-agent.md).
1. Select **Add tool** and choose the required capability if it appears.
1. Save the agent and test it in a new session with a prompt that requires the tool to be invoked.

Installation, selection, and successful execution are separate checks. Inspect the tool result to confirm that the capability ran and produced the expected output.

## Permissions and compatibility

Only add code, commands, skills, and remote endpoints you trust. Review network calls and data access with the provider.

For a community contribution, identify the tested app channel and version in its README. See the [community authoring guides](https://github.com/microsoft/discovery/tree/main/docs/authoring-guides).
