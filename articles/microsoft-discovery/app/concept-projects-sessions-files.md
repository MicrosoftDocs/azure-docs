---
title: Projects, sessions, and files in the Microsoft Discovery app
description: Understand the local project context, research sessions, project data, and session attachments in the app.
author: surajmb
ms.author: surmb
ms.service: azure
ms.topic: concept-article
ms.date: 11/13/2026
---

# Projects, sessions, and files

> [!NOTE]
> This article is specific to the Microsoft Discovery app. For the Microsoft Discovery services equivalent, see [Projects and shared sessions](../concept-projects-investigations.md).

The Microsoft Discovery app organizes research around a local project. The project selector shows the current project name and folder path. Check that context before creating capabilities, adding files, or starting a session.

## Project navigation

| Surface | Use it to |
|---|---|
| **New session** | Start working in a new session, such as a conversation about a research question or a scientific activity. |
| **Project data** | Access the project's data surface. |
| **AI capabilities** | Manage the project's agents, bookshelves, and tools. |
| **Sessions** | Return to a conversation listed in the current project. |

> [!NOTE]
> A local app project isn't an Microsoft Discovery services project resource. Creating a local project doesn't deploy service infrastructure or establish enterprise sharing and governance.

## Sessions

Sessions are primarily where you work in the app. A session contains a conversation, its selected agent and model context, tool activity, and responses. You can start a separate session for a different question without mixing both conversations.

For example, use one session to compare literature findings and another to visualize a molecular structure. Giving each conversation a focused goal makes it easier to inspect the reasoning and outputs.

## Files and bookshelf serve different purposes

You don't need a bookshelf to use data in Discovery projects. To learn more, see [Bookshelf and document indexing](concept-bookshelf.md).

| Resource | Purpose | What not to assume |
|---|---|---|
| Session attachment | Supply a specific file or folder with a prompt. | A filename chip doesn't prove that the agent successfully reads its contents. |
| Bookshelf | Index a curated collection and retrieve information from it. | Attaching a file to a session doesn't add it to a Bookshelf. |
| Generated output | Capture a result, such as a molecular coordinate file, for inspection. | Files generated as outputs are automatically indexed. |

## Considerations

- A session attachment is available for that session and isn't added to a bookshelf.
- Molecular previews are available for supported file types, such as `.xyz`, `.smi` files.

## Next step

> [!div class="nextstepaction"]
> [Start and manage sessions](how-to-manage-sessions.md)

## Related content

- [Start and manage sessions](how-to-manage-sessions.md).
- [Work with files in a session](how-to-work-with-files.md).
- [Bookshelf and document indexing](concept-bookshelf.md).
