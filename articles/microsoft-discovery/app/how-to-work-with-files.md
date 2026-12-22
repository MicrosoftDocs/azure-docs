---
title: Work with files in a session in the Microsoft Discovery app
description: Attach files to app sessions, check whether their contents are readable, and inspect generated output cards.
author: surajmb
ms.author: surmb
ms.service: azure
ms.topic: how-to
ms.date: 11/13/2026
---

# Work with files in a session

> [!NOTE]
> This article is specific to the Microsoft Discovery app. For the Microsoft Discovery services equivalent, see [Files and task data inheritance](../concept-files-storage-assets.md).

Attach a file when a question depends on a specific source, and inspect output cards when an agent creates a file.

## Attach a source

1. Open the project and select **New session**.
1. Select **+** in the prompt box.
1. Select **Upload files and folders** > **Files** or **Folder**.
1. Choose a non-sensitive file or folder from your local computer.
1. Confirm that its filename appears in the prompt box.

   ```text
   Summarize the attached file's research question and identify supporting passages.
   ```

:::image type="content" source="../media/app/how-to-work-with-files/chat-file-attach.png" alt-text="Screenshot of a chat session in Microsoft Discovery app with a file attached." lightbox="../media/app/how-to-work-with-files/chat-file-attach.png":::

## Inspect an output in the conversation

When the agent returns a supported file card, inspect its preview and use **Open** if the card provides that action. The demonstrated report is an `.html` file.

:::image type="content" source="../media/app/how-to-work-with-files/output-file-preview.png" alt-text="Screenshot of a chat session in Microsoft Discovery app with a file preview." lightbox="../media/app/how-to-work-with-files/output-file-preview.png":::

You can preview only supported file types by default.

| Category | File types |
|---|---|
| Molecular structures | `.xyz`, `.smi`, `.pdb`, `.cif`, `.sdf` |
| Documents and text | `.pdf`, `.txt`, `.md`, `.html`, `.csv` |

> [!IMPORTANT]
> Attaching a file in chat doesn't index it. To add it to the bookshelf, use [Create a bookshelf and index documents](how-to-index-documents.md).

## Find previous outputs

New files are sorted and generated under **Session outputs** > *your session name* in the **Project data** tab and in your local project folder.

## Next step

> [!div class="nextstepaction"]
> [Visualize data in a session](how-to-visualize-data.md)

## Related content

- [Projects, sessions, and files](concept-projects-sessions-files.md).
- [Visualize data in a session](how-to-visualize-data.md).