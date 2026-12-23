---
title: What is Azure Logic Apps?
description: Learn how Azure Logic Apps automates enterprise business process workflows, integrates cloud and on-premises systems, and compares with other automation services.
services: azure-logic-apps
ms.suite: integration
author: divyaswarnkar
ms.reviewer: azla
ms.topic: overview
ms.collection: ce-skilling-ai-copilot
ms.update-cycle: 180-days
ms.date: 12/23/2026
#Customer intent: As a developer who builds enterprise business process automation and integration solutions, I want learn about Azure Logic Apps capabilities so I can choose the right service platform for my workloads.
---

# What is Azure Logic Apps?

Azure Logic Apps is a cloud service and platform for automating enterprise business process workflows and integrating services, systems, apps, and data across cloud, on-premises, and hybrid environments. Build visually, with code, or both.

This platform supports the following primary scenarios:

- Orchestrate business process workflows across multiple systems.
- Connect legacy, modern, and cutting-edge platforms by using [1,400+ prebuilt connectors](/connectors/connector-reference/connector-reference-logicapps-connectors).
- Build integration workflows by combining a visual designer with your own code.
- Create deterministically or dynamically run workflows that use AI agents and large language models.

To decide whether this service fits your workload, [compare automation services](#choose-the-appropriate-automation-service). To get started with building a workflow, [choose a getting-started guide](#get-started). To select a hosting model, [compare Consumption and Standard workflows](single-tenant-overview-compare.md).

For example, the following sample workflow shows how Azure Logic Apps can route an incoming order for manual review when the cost exceeds a specified threshold:

:::image type="content" source="./media/logic-apps-overview/example-enterprise-workflow.png" alt-text="Screenshot that shows the workflow designer with an example order review workflow that uses condition and switch actions." lightbox="./media/logic-apps-overview/example-enterprise-workflow.png":::

The workflow uses conditions and switches to determine the next action. For more information about the logic behind this workflow, see [How logic apps work](#how-logic-apps-work).

Other common example automation scenarios include:

- Send an Office 365 notification when a file is uploaded.
- Process customer orders across cloud and on-premises systems.
- Move files from an SFTP or FTP server to Azure Blob Storage.
- Analyze social media sentiment and create alerts for review.

This overview helps you explore the following concepts:

- [Benefits from using Azure Logic Apps](#why-use-azure-logic-apps)
- [Core concepts](#key-terms)
- [Capabilities and hosting options](#azure-logic-apps-capabilities)
- [How logic app workflows run](#how-logic-apps-work)
- [Automation service comparison](#choose-the-appropriate-automation-service)
- [Get started guides](#get-started)

## Why use Azure Logic Apps?

Azure Logic Apps helps you:

- **Integrate systems faster:** Choose from [1,400+ prebuilt Microsoft-managed connectors](/connectors/connector-reference/connector-reference-logicapps-connectors) for Azure services, Microsoft services, external apps, databases, and on-premises systems.

  Reduce or eliminate the work to access your resources. Focus on designing and developing your solutions' business logic and functionality to meet your business needs.

- **Build visually:** Create orchestration logic with a workflow designer rather than write all the integration code yourself.

- **Optimize performance:** Use [built-in connectors](../connectors/built-in.md) that run natively and directly on the Azure Logic Apps runtime.

  These connector operations communicate with service endpoints, run your own code, control your workflow structure, manipulate data, or connect to commonly used resources with increased speed, capacity, and throughput.

- **Access managed services:** Use [managed connectors](../connectors/managed.md) for prebuilt access to service and system APIs.

  These connector operations run in global, multitenant Azure. For example:

  - Office 365 services such as Outlook, Excel, and SharePoint
  - Enterprise systems such as SAP and IBM MQ

- **Build with code:** Write local .NET functions alongside your workflows, define entire workflows in C# (preview), call Azure Functions, run inline snippets, or create custom connectors.

- **Use managed scaling:** With Azure-hosted options, let Azure host, monitor, and scale your workflows while you focus on business logic.

### Combine visual design and code

Azure Logic Apps supports both visual and code-based development. Choose how you want to define your workflows:

- **Visually:** Use the designer and connectors to orchestrate your integration, and add your own code for business logic, complex transformations, or anything else you prefer to express in code.
- **In code:** Define entire Standard workflows in C# by using the [Azure Logic Apps Standard SDK (preview)](standard-sdk/create-workflows-with-csharp.md). During preview, some capabilities aren't available, such as service provider-based built-in connectors and managed identity authentication.

To add code to workflows that you build with the designer, choose an option based on where your code belongs and how you want to manage it:

| Option | Best for | Languages | Availability |
|--------|----------|-----------|--------------|
| **[Local functions](create-run-custom-code-functions.md)** (recommended for Standard) | Business logic specific to your logic app. Write, debug, and deploy your code in the same project as your workflows, without a separate function app. | .NET | Standard |
| **[Azure Functions](call-azure-functions-from-workflows.md)** | Code that you share across apps, expose through its own endpoint, or version, deploy, and scale independently. | [Languages supported by Azure Functions](../azure-functions/supported-languages.md) | Consumption and Standard |
| **Inline code** | Short snippets, such as reshaping data or calculating a value between actions. | [JavaScript](add-run-javascript.md), [C# scripts](add-run-csharp-scripts.md), [PowerShell scripts](add-run-powershell-scripts.md) | JavaScript: Consumption and Standard <br><br>C# and PowerShell: Standard |

### Event integration and hosting

If your workflow needs to interact with events from other Azure services, custom apps, or other solutions, you can monitor, route, and publish events by using [Azure Event Grid](../event-grid/overview.md) or [Azure Event Hubs](../event-hubs/event-hubs-about.md).

For Azure-hosted workflows, Microsoft Azure manages the underlying platform, which frees you from worrying about hosting, scaling, managing, monitoring, and maintaining solutions built with these services. When you use these capabilities to create ["serverless" apps and solutions](logic-apps-serverless-overview.md), you can focus more on building the business logic and functionality. Serverless platforms automatically scale to meet your needs, make integrations work faster, and help you build robust cloud apps.

With [hybrid deployment](create-standard-workflows-hybrid-deployment.md), you provide and manage the infrastructure that runs your workflows.

To learn how other companies improved their agility and increased focus on their core businesses when they combined Azure Logic Apps with other Azure services and Microsoft products, [check out these customer stories](https://aka.ms/logic-apps-customer-stories).

<a name="logic-app-concepts"></a>

## Key terms

The following table briefly defines core terminology and concepts in Azure Logic Apps.

| Term | Description |
|------|-------------|
| **Logic app** | The Azure resource that you create when you want to build a workflow. You can create the following types of logic app resources: <br><br>- A **Consumption** logic app resource that supports a single workflow, which is hosted and run in multitenant Azure Logic Apps <br><br>- A **Standard** logic app resource that supports multiple workflows, which are hosted and run in single-tenant Azure Logic Apps, App Service Environment (ASE) v3 - Windows plans only, or your own infrastructure with hybrid deployment <br><br>Learn more about [logic app resource types along with their respective computing resource and billing models](#resource-environment-differences). |
| **Workflow** | A series of operations that define a task, business process, or workload. Each workflow always starts with a single trigger operation, after which you must add one or more action operations. |
| **Trigger** | The first operation in any workflow that specifies the criteria to meet before running any subsequent operations in that workflow. For example, a trigger event might be getting an email in your inbox or detecting a new file in a storage account. |
| **Action** | Each subsequent operation that follows the trigger in the workflow. |
| **Built-in connector** | This connector or operation type runs natively on the Azure Logic Apps runtime for faster performance, compared to Microsoft-managed connectors that are hosted and run in Azure. <br><br>Built-in connectors support workflow control, running your own code, data processing, endpoint communication, and other workflow tasks. For more information, see [Built-in connectors](../connectors/built-in.md). |
| **Managed connector** | This connector or operation type is a Microsoft-managed proxy for a service or system API. Most managed connectors require an authenticated connection. For more information, see [Managed connectors](../connectors/managed.md). |
| **Integration account** | This Azure resource lets you define and store B2B artifacts, such as trading partners, agreements, schemas, and maps, to use in your workflows. Your workflows can use these artifacts to exchange messages by using AS2, EDIFACT, X12, and RosettaNet. <br><br>Consumption workflows need a [linked integration account](enterprise-integration/create-integration-account.md) to use these artifacts. Standard workflows can use maps and schemas that you upload directly to the logic app resource, without an integration account. For more information, see [When do I need an integration account?](logic-apps-enterprise-integration-overview.md#when-do-i-need-an-integration-account) |

## Azure Logic Apps capabilities

You can start small with a workflow that connects your current systems and services, and then add capabilities as your integration requirements grow:

- [Build workflows visually](#visually-create-and-edit-workflows-with-easy-to-use-tools).
- [Build with custom code](#build-with-custom-code).
- [Connect cloud, on-premises, and hybrid systems](#connect-different-systems-across-various-environments).
- [Choose a hosting environment](#create-and-deploy-to-different-environments).
- [Build AI agentic workflows](#ai-agentic-capabilities).
- [Exchange enterprise and B2B messages](#enterprise-integration-and-b2b-scenarios).
- [Migrate from BizTalk Server](#migrate-from-biztalk-server).
- [Access resources in Azure virtual networks](#direct-access-to-resources-in-azure-virtual-networks).

### Visually create and edit workflows with easy-to-use tools

Each workflow always starts with a trigger followed by any number of actions from the [connectors gallery](/connectors/connector-reference/connector-reference-logicapps-connectors).

To save time and simplify complex processes, create your workflows by using the graphical workflow designer in the Azure portal or Visual Studio Code. Each workflow also has an underlying definition that's defined in JavaScript Object Notation (JSON) format. If you prefer, you can edit workflows by changing this JSON definition. For some creation and management tasks, you can also use Azure PowerShell and Azure CLI commands. For automated deployment, see [Automate deployment across environments](#automate-deployment-across-environments).

### Build with custom code

Use your own code alongside connectors and the workflow designer, or define your workflows in code. To choose an option, see [Combine visual design and code](#combine-visual-design-and-code).

- For Standard workflows, you can use the following capabilities:

  - Create [local functions](create-run-custom-code-functions.md) to run .NET code that you develop and deploy with your workflows.
  - Define entire workflows in C# with the [Azure Logic Apps Standard SDK (preview)](standard-sdk/create-workflows-with-csharp.md).
  - Include **Inline Code** actions that run [C# scripts](add-run-csharp-scripts.md) or [PowerShell scripts](add-run-powershell-scripts.md).

- For Consumption and Standard workflows, you can use the following capabilities:

  - Create and run code with [Azure Functions](call-azure-functions-from-workflows.md).
  - Include the **Inline Code** action that runs [JavaScript](add-run-javascript.md).
  - Create and use custom connector operations. For Consumption workflows, see [Custom connectors for Consumption](custom-connector-overview.md#consumption-logic-apps). For Standard workflows, see [Create custom built-in connectors](create-custom-built-in-connector-standard.md).
  - Create and call [custom APIs](logic-apps-create-api-app.md).

### Connect different systems across various environments

Integrations often span systems that use different protocols, data formats, and locations. Azure Logic Apps helps you seamlessly connect disparate systems across cloud, on-premises, and hybrid environments. For example, you can connect a cloud marketing solution to an on-premises billing system, or centralize messaging across APIs and systems using Azure Service Bus. Azure Logic Apps provides a fast, reliable, and consistent way to deliver reusable and reconfigurable solutions for these scenarios.

<a name="resource-environment-differences"></a>

### Create and deploy to different environments

Based on your scenario, solution requirements, and desired capabilities, choose whether to create a Consumption or Standard logic app workflow. Based on this choice, the workflow can run in multitenant Azure Logic Apps, single-tenant Azure Logic Apps, an App Service Environment (v3), or your own infrastructure with hybrid deployment. With single-tenant Azure Logic Apps, your workflows can more easily access resources protected by Azure virtual networks. With hybrid deployment, you can run Standard workflows in partially connected environments on infrastructure that you control, including on-premises systems, private clouds, and public clouds. For more information, see [Single-tenant versus multitenant in Azure Logic Apps](single-tenant-overview-compare.md).

The following table briefly summarizes differences between a Consumption and Standard logic app workflow. You also learn the differences between the multitenant environment, single-tenant environment, App Service Environment v3 (ASEv3), and hybrid environment for deploying, hosting, and running your logic app workflows.

[!INCLUDE [Logic app resource type and environment differences](includes/logic-apps-resource-environment-differences-table.md)]

### AI agentic capabilities

Azure Logic Apps supports AI-powered automation through deterministic and probabilistic agentic workflows. These workflows combine large language models (LLMs), agent loops, agents, MCP servers, and tools built from connector actions to interpret natural-language instructions, make decisions, access data, and complete multistep tasks across Microsoft and non-Microsoft systems. You can also expose workflows and connector actions as reusable tools for agents in Microsoft Foundry, while Azure Logic Apps handles orchestration concerns such as long-running processes, retries, error handling, and integration with external systems.

For more information, see:

- [Agentic workflows in Azure Logic Apps](agent-workflows-concepts.md)
- [What is Azure Logic Apps Automation?](automation/dynamic-workflow-automation-introduction.md)
- [Compare automation platforms](automation/compare-automation-services.md)

### Enterprise integration and B2B scenarios

Organizations exchange business documents by using industry protocols and standards such as AS2, X12, EDIFACT, and RosettaNet. By using Azure Logic Apps, you can build workflows that receive, validate, transform, and send these messages, and help protect them with encryption and digital signatures.

To define and store business-to-business (B2B) artifacts, such as partners, agreements, schemas, and maps, create an [*integration account*](#logic-app-concepts). Whether you need this account depends on your workflow:

- Consumption workflows need a linked integration account to use B2B artifacts.
- Standard workflows can use maps and schemas that you upload directly to the logic app resource, without an integration account. Partners and agreements still require an integration account.

For more information, see [When do I need an integration account?](logic-apps-enterprise-integration-overview.md#when-do-i-need-an-integration-account)

To get started, choose the task that matches your scenario:

| Task | Start here |
|------|------------|
| Plan a B2B solution | [B2B enterprise integration overview](logic-apps-enterprise-integration-overview.md) |
| Set up B2B artifacts | [Integration account](enterprise-integration/create-integration-account.md), [trading partners](logic-apps-enterprise-integration-partners.md), [agreements](logic-apps-enterprise-integration-agreements.md), [maps](logic-apps-enterprise-integration-maps.md), [schemas](logic-apps-enterprise-integration-schemas.md), and [certificates](logic-apps-enterprise-integration-certificates.md) |
| Exchange B2B messages | [Build a B2B workflow](logic-apps-enterprise-integration-b2b.md), or go to [AS2](logic-apps-enterprise-integration-as2.md), [X12](logic-apps-enterprise-integration-x12.md), [EDIFACT](logic-apps-enterprise-integration-edifact.md), or [RosettaNet](logic-apps-enterprise-integration-rosettanet.md) |
| Exchange healthcare messages | [HL7 and MLLP](connectors/integrate-healthcare-systems.md) <br><br>- HL7: Standard only <br>- MLLP (preview): Standard with hybrid deployment only |
| Process documents | [XML messages](logic-apps-enterprise-integration-xml.md) and [flat files](logic-apps-enterprise-integration-flatfile.md) |

### Migrate from BizTalk Server

Azure Logic Apps is the successor to BizTalk Server. BizTalk Server 2020 is the final release, and mainstream support continues through April 12, 2028. Move your integrations to Standard workflows, which can run in Azure or on infrastructure that you manage.

You can reuse many of your existing BizTalk investments:

| BizTalk Server | Azure Logic Apps (Standard) |
|----------------|-----------------------------|
| Orchestrations | Refactor into stateful or stateless workflows. |
| Schemas and maps | Reuse compatible schemas and maps. |
| Pipelines and .NET helper code | Reuse or refactor with [local functions](create-run-custom-code-functions.md), workflow actions, or custom connectors. |
| Business rules | Reuse supported policies with the [Azure Logic Apps Rules Engine](rules-engine/rules-engine-overview.md). |
| EDI and B2B | Use B2B connectors and integration accounts. |
| Adapters | Use built-in, managed, or custom connectors. |

The [Azure Logic Apps Migration Agent](migration/migration-agent-overview.md) for Visual Studio Code helps you discover, plan, convert, validate, and deploy your BizTalk integrations. You review and approve the results.

To get started, see:

- [Why migrate from BizTalk Server?](biztalk-server-migration-overview.md)
- [Plan your BizTalk Server migration](biztalk-server-migration-approaches.md)
- [Migrate with the Migration Agent](migration/migration-agent-quickstart.md)

### Automate deployment across environments

Set up automated deployments across multiple environments and regions, based on your logic app type:

- **Consumption:** Use [Azure Resource Manager templates](logic-apps-azure-resource-manager-templates-overview.md) to deploy your workflow together with its Azure resources.
- **Standard:** Use your own [DevOps tools and pipelines](devops-deployment-single-tenant-azure-logic-apps.md) to deploy your workflows separately from the underlying infrastructure.

### Direct access to resources in Azure virtual networks

When you use [Azure Logic Apps (Standard)](single-tenant-overview-compare.md), your workflows can access secured resources such as virtual machines, other services, and systems in an [Azure virtual network](../virtual-network/virtual-networks-overview.md). Azure Logic Apps (Standard) is a single-tenant instance of Azure Logic Apps that uses dedicated resources and runs separately from global, multitenant Azure Logic Apps.

By hosting and running logic app workflows in your own dedicated instance, you reduce the impact that other Azure tenants might have on app performance or the ["noisy neighbors" effect](https://en.wikipedia.org/wiki/Cloud_computing_issues#Performance_interference_and_noisy_neighbors).

Azure Logic Apps (Standard) provides the following benefits:

- You get your own static IP addresses, which are separate from the static IP addresses that logic apps share in multitenant Azure Logic Apps. You can also set up a single public, static, and predictable outbound IP address to communicate with destination systems. By using this IP address, you don't have to set up extra firewall openings at those destination systems.

- You get increased limits on run duration, storage retention, throughput, HTTP request and response timeouts, message sizes, and custom connector requests. For more information, see [Limits and configuration for Azure Logic Apps](logic-apps-limits-and-config.md).

<a name="how-logic-apps-work"></a>

## How logic apps work

A logic app workflow always starts with a single [trigger](#logic-app-concepts). The trigger fires when a condition is met, for example, when a specific event happens or when data meets specific criteria. Many triggers include [scheduling capabilities](concepts-schedule-automated-recurring-tasks-workflows.md) that control how often your workflow runs. After the trigger fires, one or more [actions](#logic-app-concepts) run operations that process, handle, or convert data that travels through the workflow, or that advance the workflow to the next step.

In the earlier example order workflow, the following steps occur:

1. The trigger receives an order.
1. A condition compares the order cost with the review threshold.
1. Orders below the threshold continue processing.
1. Orders above the threshold require sending email for manual review.
1. A switch handles the reviewer's response:

   - **Approve:** Continue processing the order.
   - **Escalate:** Get more information and reevaluate the order.
   - **Requirements not met:** Send an email about the problem.

:::image type="content" source="./media/logic-apps-overview/example-enterprise-workflow.png" alt-text="Screenshot that shows the workflow designer with a sample enterprise workflow that uses condition and switch actions." lightbox="./media/logic-apps-overview/example-enterprise-workflow.png":::

### Guaranteed message delivery

Azure Logic Apps delivers a message "at least once". No messages are lost, and rarely does the service deliver a message more than once. However, if your business doesn't handle or can't handle duplicate messages, you need to implement *idempotence*. This approach accepts identical or duplicate messages, while preserving data integrity and system stability. After the first execution, duplicate operations don't change the result.

## Pricing models for Consumption and Standard logic apps

Each logic app hosting option (multitenant, single-tenant, App Service Environment (ASE) v3, or hybrid deployment) has a different [pricing model](logic-apps-pricing.md). For example, multitenant Consumption logic app workflows follow the Consumption pricing model, while single-tenant Standard logic app workflows follow the Standard pricing model. For specific pricing details, see [Azure Logic Apps pricing](https://azure.microsoft.com/pricing/details/logic-apps/).

## Choose the appropriate automation service

To decide whether Azure Logic Apps matches your workload, use the following comparisons:

| Choose | Scenarios |
|--------|-----------|
| Azure Logic Apps | Automated orchestration workflows, built visually and with code, for enterprise business processes across services, systems, applications, and data sources. Can call functions in Azure Functions. |
| Azure Functions | Code-first automated orchestrations using the Durable Functions extension. Can call workflows in Azure Logic Apps. |
| Microsoft Power Automate | Codeless automation workloads for business users, office workers, and citizen developers. |
| Azure Automation Runbooks | Infrastructure management and straightforward remediation tasks, such as restarting virtual machines. |

For detailed decision information, see:

- [Choose the right integration and automation services in Azure](../azure-functions/functions-compare-logic-apps-ms-flow-webjobs.md)
- [Compare Azure automation platforms](automation/compare-automation-services.md)
- [Azure Automation Runbooks](/azure/automation/automation-runbook-types)

## Get started

- Before you try out Azure Logic Apps, you need an Azure account and subscription. If you don't have a subscription, [get a free Azure account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).

- When you're ready, choose a get-started guide based on your scenario:

| You want to create | Start here |
|---|---|
| Consumption-based, multitenant workflow | [Create Consumption logic app workflows](quickstart-create-example-consumption-workflow.md) |
| Isolated, single-tenant, or ASE v3 workflow | [Create Standard logic app workflows](create-single-tenant-workflows-azure-portal.md) |
| Hybrid workflow on your own infrastructure | [Create Standard logic app workflows for hybrid deployment](create-standard-workflows-hybrid-deployment.md) |
| Code-first Standard workflow in C# (preview) | [Create Standard workflow projects with C#](standard-sdk/create-workflows-with-csharp.md) |
| Autonomous agentic workflow | [Create autonomous agentic workflows](create-autonomous-agent-workflows.md) |
| Conversational agentic workflow | [Create conversational agentic workflows](create-conversational-agent-workflows.md) |
| Dynamically run agentic workflow | [Create dynamically-run agentic workflows](https://auto.azure.com/docs/getting-started/introduction) |

## Next steps

- [Compare Azure automation platforms](automation/compare-automation-services.md)
