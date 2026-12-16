---
title: "Quickstart: Install the Microsoft Discovery app and start a session"
description: Download the app, install it, sign in, open a local project, and start your first research session.
author: surajmb
ms.author: surmb
ms.service: azure
ms.topic: quickstart
ms.date: 11/13/2026
---

# Quickstart: Install the app and start your first session

> [!NOTE]
> This article is specific to the Microsoft Discovery app. For the Microsoft Discovery services equivalent, see [Run your first agent and shared session](../quickstart-agents-studio.md).

In this quickstart, you install the Microsoft Discovery app, sign in with GitHub, open a local project, and send your first prompt.

## Prerequisites

- A supported computer for the installation procedure in this guide. Check the [Download the app](#download-the-app) section for supported platforms.
- A GitHub account with access to GitHub Copilot and models.
- Network access for sign-in and model requests.
- A local folder for a new research project.

## Download the app

Use a download link that matches your OS platform:

| Platform | Download |
|---|---|
| Windows x64 | [Windows x64 installer](https://aka.ms/discovery/download/x64/current) |
| Windows arm64 | [Windows arm64 installer](https://aka.ms/discovery/download/arm64/current) |
| macOS | [macOS installer](https://aka.ms/discovery/download/osx/current) |
| RHEL | [RHEL package](https://aka.ms/discovery/download/rhel/current) |

## Install the app

1. Run the downloaded installer on your preferred platform.
1. Follow the setup prompts. On **Select Additional Tasks**, optionally select **Create a desktop shortcut** and **Remove previous version(s) after install** before continuing.
1. Complete the installation and launch **Microsoft Discovery** from your app gallery.

> [!IMPORTANT]
> The installer includes an option to remove previous versions. Removing previous versions doesn't remove your project data. As a best practice, back up your research work before you upgrade.

## Sign in

1. When you open the app, Microsoft Discovery requests permission to sign in by using GitHub. Select **Allow** to continue.

   :::image type="content" source="../media/app/quickstart/github-login.png" alt-text="Screenshot of the Microsoft Discovery app requesting permission to sign in using GitHub." lightbox="../media/app/quickstart/github-login.png":::

1. Complete the GitHub device authorization flow in your browser. Enter the code provided by the app when prompted, and review and accept the authorization request.
1. Return to the app and wait for the model list to load in chat.

## Open a project

1. Open the project selector at the top of the Discovery sidebar.
1. On the **Projects** page, select **New project**.
1. In the local folder picker, create or select a folder for this exercise, such as `discovery-first-session`.
1. Select **Open local project**.

   :::image type="content" source="../media/app/quickstart/create-project.png" alt-text="Screenshot of the folder picker for choosing a local Microsoft Discovery project." lightbox="../media/app/quickstart/create-project.png":::

Confirm that the project name and folder path in the sidebar match your selection. The sidebar provides **New session**, **Project data**, and **AI capabilities**.

:::image type="content" source="../media/app/quickstart/project-home.png" alt-text="Screenshot of a Microsoft Discovery project home page with a new session prompt box." lightbox="../media/app/quickstart/project-home.png":::

## Start a session

1. Select **New session**.
1. Choose an available model in the prompt box.
1. (Optionally) Select the **+** button in the prompt box, select Agent, and select Scientific Reasoning. This selection invokes scientific reasoning for a detailed response.
1. Enter any request you want to work on. For example:

   ```text
   Help me plan a literature review on caffeine chemistry.
   Suggest three research questions and the evidence I should collect.
   ```

1. Send the prompt by pressing Enter on your keyboard or by selecting the **send** button in the prompt box.
1. Review the response. A session entry appears under **Sessions**.

:::image type="content" source="../media/app/quickstart/sample-prompt.png" alt-text="Screenshot of a Microsoft Discovery project home page with a sample prompt and scientific reasoning selected." lightbox="../media/app/quickstart/sample-prompt.png":::

## Continue your research

Select the session in the sidebar to return to the conversation. Send a follow-up that narrows the question or corrects an assumption.

When you're ready to add evidence, choose the appropriate path:

- [Attach a file](how-to-work-with-files.md) for a question about a specific source.
- [Index a Bookshelf](how-to-index-documents.md) for questions across a curated collection.
- [Create an agent](how-to-create-agent.md) for reusable instructions and selected tools.

## Next step

> [!div class="nextstepaction"]
> [Projects, sessions, and files](concept-projects-sessions-files.md)
