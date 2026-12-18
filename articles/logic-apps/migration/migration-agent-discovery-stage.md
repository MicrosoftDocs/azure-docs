---
title: "Migration Stage 1 - Discovery: Catalog Artifacts"
titleSuffix: Azure Logic Apps
description: Learn how the Migration Agent scans, analyzes, and catalogs source artifacts for migration to Azure Logic Apps Standard during the Discovery stage.
services: azure-logic-apps
ms.suite: integration
author: haroldcampos
ms.author: hcampos
ms.reviewers: estfan, azla
ms.topic: concept-article
ai-usage: ai-assisted
ms.update-cycle: 365-days
ms.date: 12/14/2026
# Customer intent: As an enterprise integration developer who works with BizTalk Server, MuleSoft, TIBCO BusinessWorks, or others, I want to learn how the Azure Logic Apps (Standard) Migration Agent in Visual Studio Code scans my source integration projects to find, catalog, and analyze integration artifacts during the Discovery stage.
---

# Migration to Azure Logic Apps Stage 1 - Discovery: Catalog integration artifacts

[!INCLUDE [logic-apps-sku-standard](../includes/logic-apps-sku-standard.md)]

Before you can start a migration, you need to understand the artifacts in your source integration projects. In Visual Studio Code, the Azure Logic Apps Migration Agent helps automate this task by scanning your source project files during the Discovery stage, detecting the source platform, and cataloging artifacts and dependencies. The agent then identifies logical flow groups, architecture, and migration gaps so you have the information you need to move to the Planning stage.

This article explains how the Azure Logic Apps Migration Agent scans your source, inventories your project assets, and generates a visualization that describes your integration architecture with its components and dependencies.

## Discovery stage actions

In Visual Studio Code, after you open the Azure Logic Apps Migration Agent on the Activity Bar, and select the source folder, the migration agent automatically completes the following steps by using the `@migration-analyser` GitHub Copilot agent:

| Step | Action | Description |
|------|--------|-------------|
| 1 | **Detect platform** | Examines file patterns to identify the source platform. <br><br>For example, `.btproj` and `.odx` files indicate a BizTalk Server project, `pom.xml` and `mule-*.xml` files indicate a MuleSoft Anypoint project, and `tibco.xml`, `module.bwm`, `.process`, or `.bwp` files indicate a TIBCO BusinessWorks project. <br><br>For more information, see: <br>- [BizTalk artifact support](migration-agent-overview.md#biztalk-support) <br>- [MuleSoft artifact support](migration-agent-overview.md#mulesoft-support) <br>- [TIBCO BusinessWorks artifact support](migration-agent-overview.md#tibco-support) |
| 2 | **Scan files** | Scans source files and extracts metadata into Intermediate Representation (IR) format by using a built-in parser for the detected platform. |
| 3 | **Catalog artifacts** | Inventories supported artifacts for the detected platform. Examples include projects, orchestrations or flows, schemas, maps and transformations, pipelines, ports, bindings, endpoint configurations, business rules, and host data layouts. |
| 4 | **Build dependency graph** | Generates a dependency graph that shows how artifacts relate to each other. For example, the graph shows which orchestrations reference which schemas and maps. |

<a id="source-design-analysis-results"></a>

### Source design analysis and results

After the migration agent completes the initial scan, the agent performs a deeper, AI-powered analysis by using the `@migration-analyser` GitHub Copilot agent:

| Action | Description |
|--------|-------------|
| **Detect flow groups** | Groups related artifacts into logical flow groups, which are sets of artifacts that work together to implement a business process. |
| **Visualize architecture** | Generates interactive Mermaid diagrams that show the overall system architecture. |
| **Map message flows** | Traces message flows starting with trigger event, through processing, and to completion for each flow group. |
| **Analyze dependencies** | Identifies missing or unresolved dependencies that might affect migration. |
| **Identify gaps** | Reports source platform features without direct equivalents in Azure Logic Apps (Standard) and recommended workarounds. |
| **Detect patterns** | Identifies common integration patterns such as publish-subscribe, request-reply, scatter-gather, and batch processing. |

For more information, see [Migration stage 1: Discovery](migration-agent-quickstart.md#migration-stage-1-discovery).

<a id="flow-visualization-results"></a>

### Flow visualization and results

After you start the source design analysis for a logical flow group, the migration agent generates and opens a flow visualization where you can explore your integration architecture through the following interactive views:

| View | Shows |
|------|-------|
| **Architecture Diagram** | A system architecture diagram with all artifacts and connections, rendered as a [Mermaid diagram](https://mermaid.ai/open-source). |
| **Message Flow** | One or multiple per-artifact message flows from trigger to completion. |
| **Components** | A components inventory with details such as adapters, endpoints, and pipelines. |
| **Missing Dependencies** | Any dependencies that were missing or unresolvable during discovery.  |
| **Gap Analysis** | Any source platform features without a direct equivalent in Azure Logic Apps, including suggested resolutions. |
| **Patterns** | Any detected integration patterns such as publish-subscribe, request-reply, and batch processing. |
| **Learn BizTalk** | A discovery report based on the findings, for example, about any existing message flow layers and proposed mappings to Azure Logic Apps or other services alternatives. |

The following example shows a sample flow visualization and results:

:::image type="content" source="media/migration-agent-discovery-stage/discovery-stage-analysis.png" alt-text="Screenshot that shows an example flow visualization from the Discovery stage analysis results." lightbox="media/migration-agent-discovery-stage/discovery-stage-analysis.png":::

You can switch between the interactive tabs to review your integration architecture. To learn more about this architecture, you can use the GitHub Copilot chat window to ask the `@migration-analyser` agent questions about the detected architecture, request corrections, and regenerate the analysis.

For more information, see [Discovery stage - Step 3: Analyze source design](migration-agent-quickstart.md#step-3-analyze-source-design).

### Export a BizTalk discovery report

After you analyze a BizTalk flow, select **Export Report** on the flow's **Analysis** tab to save a Word document. The report covers the selected flow, not the entire BizTalk estate. It includes a summary, current architecture, artifact inventory, message flow, adapter and connectivity assessment, and migration risks and recommendations.

The report includes details such as message types, frequency, processing mode, authentication, and TLS only when the analysis or matching source metadata records them. The export doesn't infer missing values or calculate a new complexity score. Review the report before sharing it or using it to make migration decisions.

## Related content

- [Migration automation from integration platforms to Azure Logic Apps](migration-agent-overview.md)
- [Quickstart: Migrate an integration project using the Azure Logic Apps Migration Agent](migration-agent-quickstart.md#migration-stage-1-discovery)

## Next steps

> [!div class="nextstepaction"]
> [Migration agent stage 2 - Planning: Create migration plan](migration-agent-planning-stage.md)
