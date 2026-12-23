---
title: "Migration Stage 2 - Planning: Create Migration Plan"
titleSuffix: Azure Logic Apps
description: Learn how the Migration Agent creates plans or roadmaps for migration to Azure Logic Apps Standard during the Planning stage.
services: azure-logic-apps
ms.suite: integration
author: haroldcampos
ms.author: hcampos
ms.reviewers: estfan, azla
ms.topic: concept-article
ai-usage: ai-assisted
ms.update-cycle: 365-days
ms.date: 12/14/2026
# Customer intent: As an enterprise integration developer who works with BizTalk Server, MuleSoft, TIBCO BusinessWorks, or others, I want to learn how the Azure Logic Apps (Standard) Migration Agent in Visual Studio Code generates migration plans or roadmaps during the Planning stage.
---

# Migration to Azure Logic Apps Stage 2 - Planning: Create migration plan

[!INCLUDE [logic-apps-sku-standard](../includes/logic-apps-sku-standard.md)]

Although the previous Discovery stage gives you concrete information about your integration project's design, artifacts, components, and dependencies, you still face a key challenge: turning inventory into an executable migration roadmap. You need information about how artifacts and components map to equivalents in Azure Logic Apps (Standard), which parts might need redesign, and how much effort these activities take before you start the conversion process.

In the Planning stage, the Azure Logic Apps Migration Agent in Visual Studio Code uses the cataloged artifacts and generates a detailed migration plan for each logical flow group. This migration plan includes the target architecture, workflow definitions, required Azure components, action mappings, artifact dispositions, migration gaps, and integration patterns. With this knowledge, you can move on to the Conversion stage with greater predictability and a clear, low-risk plan.

This article explains how the Azure Logic Apps Migration Agent creates a migration plan during the Planning stage. You can then use this migration plan to map source artifacts to Azure Logic Apps (Standard), identify redesign gaps, and estimate effort before you start the conversion process.

## Planning stage actions

In the Azure Logic Apps Migration Agent, after you complete the **Analyze Source Design** activity, select **Plan Logic App Design**. Before generating workflow definitions, the agent reuses your analysis and saved answers. If you don't explicitly set a deployment model, the agent asks about hosting. It also asks about unresolved choices that materially affect the design, such as which message broker to use or whether to preserve custom code or replace it with native workflow operations. If you cancel, planning pauses and retains the answers you already provided.

The `@migration-planner` GitHub Copilot agent generates one plan for the selected choices, not a complete plan for each alternative. For each flow group, the plan includes:

   | Section name | Description |
   |--------------|-------------|
   | **Architecture** | The designer view, code view, and architecture diagram for the proposed solution. |
   | **Additional Azure components** | The explicit and nonexplicit Azure component conversions required for the proposed design. |
   | **Operations mapping** | The one-to-one mappings from source platform components to their equivalents in Azure Logic Apps (Standard). <br><br>For example: <br><br>- A BizTalk FILE receive port maps to a **File System** trigger in a Standard workflow. <br>- A BizTalk HTTP send port maps to an **HTTP** action in a Standard workflow. <br><br>For more information, see [Operations mapping](#operations-mapping). |
   | **Artifact dispositions** | The artifacts that require conversion and their upload destinations. |
   | **Migration gaps** | The features or components that don't have direct equivalents in Standard workflows and the recommended workarounds. For example, a BizTalk custom pipeline component might require a .NET local function in a Standard workflow. <br><br>For more information, see [Migration gaps](#migration-gaps). |
   | **Integration patterns** | The detected patterns in the integration flow. |
   | **Summary** | Key decisions and modernization opportunities. Expand **Planning details** to review assumptions, alternatives, tradeoffs, and rationale. |

   The following example shows a sample generated migration plan:

   :::image type="content" source="media/migration-agent-planning-stage/planning-stage-main.png" alt-text="Screenshot that shows the Planning stage with the migration plan for a logical flow group and action mappings." lightbox="media/migration-agent-planning-stage/planning-stage-main.png":::

The following sections provide more information about specific migration plan areas:

### Operations mapping

The **Operations mapping** section describes how each source component maps to an equivalent in a Standard workflow, for example:

| Source component | Standard workflow equivalent | Operation type | Mapping type | Notes |
|------------------|-----------------------------|----------------|--------------|-------|
| Receive port (FILE) | **File System** trigger named **When a file is added or modified** | Built-in | Runtime native | Choose the *built-in* version that runs in the same process as the Azure Logic Apps runtime. The *shared* version runs in multitenant Azure. <br><br>For more information, see: <br><br>- [Connect to on-premises file systems from Azure Logic Apps](../../connectors/file-system.md?tabs=standard) <br>- [File System built-in connector reference](/azure/logic-apps/connectors/built-in/reference/filesystem/) |
| Send port (HTTP) | **HTTP** action | Built-in | Runtime native | For more information, see [Call external HTTP or HTTPS endpoints from Azure Logic Apps](../../connectors/connectors-native-http.md?tabs=standard). |
| SQL Server adapter or connector | **SQL Server** trigger or action, such as **Execute stored procedure** | Built-in | Runtime native | Doesn't require the on-premises data gateway. For more information, see [Connect to SQL databases from Azure Logic Apps](../../connectors/connectors-create-api-sqlazure.md?tabs=standard). |
| IBM MQ adapter or connector | **MQ** trigger or action, such as **Receive message** or **Send message** | Built-in | Runtime native | Doesn't require the on-premises data gateway. For more information, see [Connect to IBM MQ from Azure Logic Apps](../../connectors/connectors-create-api-mq.md?tabs=standard). |
| IBM DB2 adapter or connector | **DB2** action, such as **Execute query** | Built-in | Runtime native | Doesn't require the on-premises data gateway. The connector has no triggers. For more information, see [Connect to IBM DB2 from Azure Logic Apps](../../connectors/connectors-create-api-db2.md?tabs=standard). |
| SAP adapter or connector | **SAP** trigger or action, such as **[IDoc] Send document to SAP** or **[RFC] Call function in SAP** | Built-in | Runtime native | Doesn't require the on-premises data gateway. For more information, see [Connect to SAP from Azure Logic Apps](../connectors/sap.md?tabs=standard). |
| Orchestration shape (Transform) | **XML Operations** action named **Transform XML** | Built-in | Runtime native | For more information, see [Transform XML in Azure Logic Apps](../logic-apps-enterprise-integration-transform.md?tabs=standard). |
| Custom pipeline component | A .NET local function (recommended for workflow-specific code) <br>-or- <br>An **Azure Functions** function (for code that's shared across apps or needs independent scaling, deployment, or versioning) | Built-in | Custom | Requires code migration. Local functions run in your Standard logic app and don't need a separate Azure Functions resource. They don't support BizTalk pipeline components that implement streaming. <br><br>For more information, see: <br><br>- [Create and run .NET code from Standard workflows in Azure Logic Apps](../create-run-custom-code-functions.md) <br>- [Call Azure Functions from Azure Logic Apps](../call-azure-functions-from-workflows.md?tabs=standard) |

> [!IMPORTANT]
>
> When you review the plan, check that operations use built-in connectors where available. Built-in connectors
> don't use the on-premises data gateway, but your logic app must have network access to your on-premises
> systems. If the plan includes a managed connector or the gateway for a system that has a built-in connector,
> confirm that you need an operation or authentication type that the built-in connector doesn't support. For
> more information, see [Do you need the data gateway?](../install-on-premises-data-gateway-workflows.md#gateway-required)

### Migration gaps

For each identified gap, the plan includes the following information:

| Item | Description |
|------|-------------|
| **Gap description** | What the source component does and why no direct equivalent exists. |
| **Recommended resolution** | The suggested workaround, such as using a .NET local function, Azure Functions function, or a custom connector. |
| **Effort impact** | How the gap affects the migration effort estimate. |

## Review and adjust the plans

After the migration agent generates the migration plan, carefully review the plan so you understand the roadmap and recommendations. Make any updates necessary for your scenario before you go on to the Conversion stage. The accuracy of your plan greatly affects the quality of the conversion output.

Use **Regenerate Plan** to rerun planning with saved choices, or **Suggest a Change** to request different choices. The Planning view shows the current plan that Conversion uses. Finalized plans are archived, and **Export Report** creates a Word document that includes the current plan and compares saved scenarios when available.

If a downstream action takes a scalar value from a .NET local function, the planner checks that the workflow references a compatible result property rather than passing the entire result object. Resolve any reported contract mismatch before finalizing the plan.

To help you better understand the plan and determine whether you need to make updates, interact with the `@migration-planner` GitHub Copilot agent by using Copilot chat in Visual Studio Code for the following tasks:
   
   - Ask questions about specific mappings.
   - Request alternative approaches for gap resolution.
   - Request plan modifications before moving on to conversion.

After you approve and finalize the plan, the Conversion stage uses these planning results to create an ordered conversion task plan with dependencies and optional effort estimates.

## Related content

- [Migration automation from integration platforms to Azure Logic Apps](migration-agent-overview.md)
- [Quickstart: Migrate an integration project using the Azure Logic Apps Migration Agent](migration-agent-quickstart.md#migration-stage-2-planning)

## Next steps

> [!div class="nextstepaction"]
> [Migration agent stage 3 - Conversion: Generate workflows](migration-agent-conversion-stage.md)
