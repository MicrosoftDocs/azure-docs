---
title: Visualize data in a session in the Microsoft Discovery app
description: Request a data visualization, such as a molecular structure, inspect the result in the conversation, and open its viewer in the app.
author: surajmb
ms.author: surmb
ms.service: azure
ms.topic: how-to
ms.date: 11/13/2026
---

# Visualize data in a session

> [!NOTE]
> This article is specific to the Microsoft Discovery app. For the Microsoft Discovery services experience, see [Microsoft Discovery Studio](../concept-studio.md).

Use a session to request a data visualization and inspect the result without leaving the conversation. This guide uses a molecular structure as an example.

## Prerequisites

- Complete [first-run setup](quickstart.md) and open a project.
- Use an agent or environment with the capabilities needed to obtain or generate molecular coordinates.

## Request a visualization

1. Select **New session**.
1. Send a request that identifies the molecule.

   ```text
   Help me visualize a caffeine molecule.
   ```

1. Review the agent's activity. If it needs to run code or create files, review any requested permissions before proceeding.
1. Wait for the response and inspect the molecular file card in the conversation.
1. Select **Open** on the card to open its viewer.

This document demonstrates a generated `caffeine.xyz` file with a ball-and-stick preview. Use that file as the initial example, not as evidence that every molecular format or structure-generation workflow is supported.

:::image type="content" source="../media/app/how-to-visualize-data/molecule-visualizer.png" alt-text="Screenshot of a caffeine.xyz molecular preview card in a session with an Open button." lightbox="../media/app/how-to-visualize-data/molecule-visualizer.png":::

## Validate the result

Check the molecule identity, atom composition, source of coordinates, and whether the agent generated or retrieved the structure. Ask for the output file and the method used to create it.

A rendered structure isn't evidence of an experimentally measured conformation, optimized geometry, or suitability for simulation. Independently validate a structure before using it as scientific input.

Built-in visualization supports these file types:

| Category | File types |
|---|---|
| Molecular structures | `.xyz`, `.smi`, `.pdb`, `.cif`, `.sdf` |
| Documents and text | `.pdf`, `.txt`, `.md`, `.html`, `.csv` |

## Next step

> [!div class="nextstepaction"]
> [Bookshelf and document indexing](concept-bookshelf.md)

## Related content

- [Work with files in a session](how-to-work-with-files.md).
- [Start and manage sessions](how-to-manage-sessions.md).