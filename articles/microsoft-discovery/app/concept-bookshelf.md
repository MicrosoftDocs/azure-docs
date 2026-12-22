---
title: Bookshelf and document indexing in the Microsoft Discovery app
description: Understand Bookshelf retrieval, answer-generation models, embeddings, and the difference between indexed collections and session attachments.
author: surajmb
ms.author: surmb
ms.service: azure
ms.topic: concept-article
ms.date: 11/13/2026
---

# Bookshelf and document indexing

> [!NOTE]
> This article is specific to the Microsoft Discovery app. For the Microsoft Discovery services equivalent, see [Bookshelf & knowledge bases](../concept-bookshelf-knowledge-bases.md).

Use Bookshelf in the Microsoft Discovery app to convert your data into curated knowledge graphs. Agents can use bookshelves as grounding skills and query them for various use cases, including answering questions, summarization, and reasoning. Create a bookshelf in **AI capabilities** > **Bookshelves**, add files, and use the indexed collection through chat, where it's automatically used in relevant prompts, or through an agent with Bookshelf tools. You don't need a bookshelf to use data in a Discovery project, such as [files attached to a session](how-to-work-with-files.md).

## Two model roles

The bookshelf creation wizard distinguishes answer generation from embeddings:

| Model role | Purpose |
|---|---|
| **Answer generation** | Generates an answer from the question and relevant text retrieved from the bookshelf. Choose a model available to your GitHub account. |
| **Embedding model** | Converts document chunks and query text into vectors used to find relevant content by meaning. It doesn't generate the answer. |

> [!NOTE]
> Bookshelf indexing uses **text-embedding-3-small (Copilot)** as the embedding model. Document chunks and query text are sent to GitHub through the Copilot account. GitHub sign-in is required. Review your organization's data policies before adding documents.

## Choose a coherent collection

Use a small collection of related sources for your first Bookshelf. For example, group papers about one research question rather than unrelated papers from different projects.

Add specific instructions to your agents for focused retrieval for questions that identify the collection and the evidence you want. For example:

```text
Using the caffeine-literature bookshelf, summarize the main research
questions represented in the indexed documents. Identify the sources
supporting each point and say where evidence is missing.
```

Inspect the answer and source references. If the response doesn't provide enough information to verify a claim, request the supporting document and passage.

## Important notes and known limitations

- Each Bookshelf's total input data should be less than 200 MB.
- Bookshelf supports individual files up to 50 MB. If you need to index a file greater than 50 MB, split the content into multiple smaller files or convert it to plain text (.txt) to reduce its size.
- Bookshelf supports unstructured (text-based) file types, including .txt, .md, .pdf, and Office formats (.docx, .pptx, .xlsx).
- Bookshelf doesn't support structured data formats such as code, tables, or images, including instances of these formats embedded within supported unstructured files. To include that information, convert it to text before ingestion.
- A file attached to a session or a chat isn't added to a Bookshelf.
- Bookshelf file additions or deletions are staged in the Bookshelf's edit view until you select **Save**.
- Changing a source file on disk doesn't automatically update a Bookshelf.
- Bookshelf indexing time varies based on the size, number, and nature of the files ingested.
- Bookshelf answers and source details depend on the content retrieved from the indexed documents.

## Next step

> [!div class="nextstepaction"]
> [Create a bookshelf and index documents](how-to-index-documents.md)

## Related content

- [Create a bookshelf and index documents](how-to-index-documents.md).
- [Create an agent](how-to-create-agent.md).
- [Work with files in a session](how-to-work-with-files.md).
