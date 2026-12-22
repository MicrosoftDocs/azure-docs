---
title: Create a bookshelf and index documents in the Microsoft Discovery app
description: Create an app bookshelf, choose an answer-generation model, add documents, and check indexed results.
author: surajmb
ms.author: surmb
ms.service: azure
ms.topic: how-to
ms.date: 11/13/2026
---

# Create a bookshelf and index documents

> [!NOTE]
> This article is specific to the Microsoft Discovery app. For the Microsoft Discovery services equivalent, see [Create a Bookshelf and index a knowledge base](../how-to-index-bookshelf-knowledgebase.md).

Create a bookshelf to curate a collection of documents as evidence for research questions. Discovery uses bookshelves as grounding data for various use cases including answering questions, summarization, and reasoning.

## Prerequisites

- Complete [first-run setup](quickstart.md) and open the intended local project.
- Sign in with a GitHub account that has access to a model shown in the app. Use a GitHub Copilot Pro tier or higher license for best results.
- Prepare a small set of non-sensitive text-based documents for your first index. The product walkthrough uses plain-text `.txt` files.
- Review the [Bookshelf limitations](concept-bookshelf.md#important-notes-and-known-limitations).

## Create the bookshelf

1. Select **AI capabilities** > **Bookshelves**.
1. Select **New bookshelf** to open the bookshelf creation wizard.
1. On **Details**, enter a descriptive **Name**, such as `leukemiabookshelf`, and a **Description** that identifies the collection's scope.
1. Under **Answer generation**, choose a model available to your GitHub account.
:::image type="content" source="../media/app/how-to-index-documents/create-bookshelf-details.png" alt-text="Screenshot of the Microsoft Discovery app showing Bookshelf creation wizard's details tab." lightbox="../media/app/how-to-index-documents/create-bookshelf-details.png":::
1. Select **Next** to open **Files**.
1. Use the file picker to add the documents for this collection. Review the selected files before continuing.
:::image type="content" source="../media/app/how-to-index-documents/create-bookshelf-files.png" alt-text="Screenshot of the Microsoft Discovery app showing Bookshelf creation wizard's files tab." lightbox="../media/app/how-to-index-documents/create-bookshelf-files.png":::
1. Select **Next** to open **Review + create**.
1. Confirm the name, description, answer-generation model, and file list. Select **Create**.
:::image type="content" source="../media/app/how-to-index-documents/create-bookshelf-review.png" alt-text="Screenshot of the Microsoft Discovery app showing Bookshelf creation wizard's review tab." lightbox="../media/app/how-to-index-documents/create-bookshelf-review.png":::

The bookshelf list page shows the **Indexing** status. While you wait for the operation to succeed you can interact with rest of the app. Depending on the number and size of files, indexing time will vary.

## Check the result

1. Open the Bookshelf in **Bookshelves**.
1. Inspect its details and file list.
1. [Create or edit an agent](how-to-create-agent.md) with **discovery.bookshelf.listShelves** and **discovery.bookshelf.ask**.

   :::image type="content" source="../media/app/how-to-index-documents/add-bookshelf-tool-agent.png" alt-text="Screenshot of the Microsoft Discovery app agent creation page with the bookshelf tools listed in the Add tool search." lightbox="../media/app/how-to-index-documents/add-bookshelf-tool-agent.png":::

1. Start a session with that agent and ask a question whose answer appears in one of your documents:

   ```text
   Review the leukemiabookshelf. Summarize three findings,
   identify the supporting sources, and list unanswered questions.
   ```

   :::image type="content" source="../media/app/how-to-index-documents/query-bookshelf-report.png" alt-text="Screenshot of a Microsoft Discovery app session showing a generated review report based on the bookshelf." lightbox="../media/app/how-to-index-documents/query-bookshelf-report.png":::
1. Check that the response is based on the expected bookshelf and that you can identify the evidence for its claims.

## Add files to an existing bookshelf

1. Open the bookshelf and its edit view.
1. In **Files**, select **Upload** and choose the additional files.
1. Review the file list and select **Save**.
1. Wait for processing, then repeat a retrieval check with a question about the newly added content.

File additions or deletions are staged in the edit view until you select **Save**. Changing a source file on disk doesn't automatically update a Bookshelf.

## Recovery

If an operation fails, check sign-in, model access, the selected files, and the app's reported error. Retry indexing if it fails in any of these stages.

For Bookshelf limits, see [Bookshelf limitations](concept-bookshelf.md#important-notes-and-known-limitations).

## Next step

> [!div class="nextstepaction"]
> [Agents and tools](concept-agents-tools.md)
