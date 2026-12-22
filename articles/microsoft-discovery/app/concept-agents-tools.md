---
title: Agents and tools in the Microsoft Discovery app
description: Understand how instructions, tools, bookshelves, and sessions fit together in the app.
author: surajmb
ms.author: surmb
ms.service: azure
ms.topic: concept-article
ms.date: 11/13/2026
---

# Agents and tools

> [!NOTE]
> This article is specific to the Microsoft Discovery app. For the Microsoft Discovery services equivalents, see [Discovery Agent concepts](../concept-discovery-agent.md) and [Tools and model integration](../concept-tools-model-integration.md).

In the Microsoft Discovery app, agents bundle instructions, tools, and bookshelves to assist with your research tasks. You can manage them under the **AI capabilities** section in the current project.

## Agents

Microsoft Discovery agents are AI assistants that execute research tasks on your behalf within the Discovery app. An agent definition includes a **Name**, **Description**, **Instructions**, and selected **Tools**. Instructions define the task, evidence expectations, and boundaries. Tools provide capabilities the agent can invoke.

For example, a literature-review agent can use Bookshelf tools to find indexed collections and answer questions grounded in them. Its instructions can require source attribution and an explicit statement when evidence isn't available.

After you create an agent, select it from the **Agent** menu in a session prompt to use it.

:::image type="content" source="../media/app/concept-agents-tools/select-agent.png" alt-text="Screenshot of the Microsoft Discovery app prompt box with the Agent menu open and a project agent listed." lightbox="../media/app/concept-agents-tools/select-agent.png":::
## Tools

Tools provide additional capabilities and allow agents to perform specific operations in a repeatable, consistent, and efficient manner. Agents are optional: tools are invoked automatically in a chat session based on relevant context, and you can also attach them to an agent. The **Tools** page has **Installed** and **Available** tabs. Select the **Add tool** button to install a tool from one of the following source types:

| Source | Purpose |
|---|---|
| **HTTP MCP Server** | Connect to a remote Model Context Protocol endpoint. |
| **stdio MCP Server** | Start an MCP server command on your computer. |
| **Skills Folder** | Add a local package containing `skills/<name>/SKILL.md`. |

An MCP server exposes callable capabilities and can be hosted remotely or locally.

Review a tool's source, runtime requirements, network destinations, credentials, and permissions before enabling it. A local command can access local resources; a remote server processes requests at its endpoint. Only connect sources you trust.

## Skills

A skill packages instructions for a workflow. Add a skill by using the **Skills Folder** source. After you add a skill, you can invoke it directly in a chat session, with or without an agent. For steps, see [Create and connect tools](how-to-create-tools.md#use-tools).

## Bookshelf

The agent tool picker includes the **discovery.bookshelf.listShelves** and **discovery.bookshelf.ask** tools. By using these tools, an agent can discover available local bookshelves and request answers grounded in them.

You can also use a bookshelf without an agent. For more information, see [Bookshelf and document indexing](concept-bookshelf.md).
Other catalog tools can have different installation requirements.

## Considerations

- HTTP and stdio MCP servers can require their own runtime, network access, authentication, or credentials.
- A skill provides workflow instructions. It doesn't start a running service by itself.

## Next step

> [!div class="nextstepaction"]
> [Create an agent](how-to-create-agent.md)

## Related content

- [Create an agent](how-to-create-agent.md).
- [Create and connect tools](how-to-create-tools.md).
- [Start and manage sessions](how-to-manage-sessions.md).
