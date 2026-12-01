---
ms.service: azure
ms.author: reburkea
author: reburkea
title: Microsoft Discovery Provenance and Watermarking
description: Microsoft Discovery provenance and watermarking compliance information
ms.topic: concept-article
ms.date: 11/30/2026
---

# Microsoft Discovery provenance and watermarking
Microsoft Discovery and the Discovery app are committed to supporting [content provenance and watermarking](/azure/foundry/responsible-ai/content-safety/provenance-disclosure). A text watermark is an invisible signal that helps identify AI-generated text. In Microsoft Discovery and the Discovery app, whether an answer is watermarked depends on the model that generates it and whether watermarking is turned on. 

For Discovery’s default chat experience, the Discovery Engine, and Bookshelf answer retrieval, Discovery deploys provenance and watermarking-compliant models by default. For all other components of Discovery, including agents, Discovery customers can choose to deploy a wide variety of models accessible via Foundry and GitHub Copilot model catalogues, which may or may not support content provenance and watermarking. You’re responsible for meeting the legal requirements that apply to your use of Microsoft Discovery and its outputs. These may include transparency requirements under the EU AI Act. If you need watermarked answers, check that text watermarking is turned on for the model deployment you select. If you switch from a default model to another model, your answers may no longer be watermarked. For models served through Microsoft Foundry, see [text watermarking support in Microsoft Foundry](/azure/foundry/responsible-ai/content-safety/provenance-disclosure#text).
