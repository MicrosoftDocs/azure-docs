---
title: Serverless with Azure
description: Learn how Azure serverless solutions help you focus on building cloud-based apps and manage less infrastructure by using Azure Logic Apps and Azure Functions.
ms.suite: integration
ms.reviewer: estfan, azla
ms.topic: concept-article
ms.update-cycle: 180-days
ms.date: 12/22/2026
---

# Azure serverless overview: Create cloud-based apps and solutions with Azure Logic Apps and Azure Functions

Azure serverless solutions help you focus more on building cloud-based apps and less on managing your infrastructure. Traditional app development often requires that you invest much time and energy on discussions about hosting, scaling, and monitoring solutions to address your apps' requirements and needs.

However, by using serverless apps and solutions, you can more easily handle these concerns as part of the app or solution. Serverless offers other benefits such as faster development, less code, simplicity, and scaling flexibility. All these capabilities free you to focus more on your apps' business logic. Many serverless offerings also bill based on usage. However, whether you pay when your app is idle depends on the service and hosting plan that you choose. For more information, see [Compare billing models](#compare-billing-models).

This article briefly summarizes two core serverless offerings in Azure: Azure Logic Apps and Azure Functions. Both services align with the previously described principles and help you build robust cloud apps and solutions with minimal code.

For more information about serverless in Azure, see the following resources:

- [Serverless on Azure](https://azure.microsoft.com/solutions/serverless/)
- [Serverless Computing](https://azure.microsoft.com/resources/cloud-computing-dictionary/what-is-serverless-computing)
- [Azure for developers overview](/azure/developer/intro/azure-developer-overview)
- [Microsoft Cloud Adoption Framework for Azure](/azure/cloud-adoption-framework/overview)
- [Azure application architecture fundamentals](/azure/architecture/guide/)

## Azure Logic Apps

This service provides simplified ways for you to design, develop, and orchestrate automated event-driven integration *workflows* that run and scale in the cloud. In Azure Logic Apps, you can use a visual designer to quickly model business processes as workflows. Each workflow always starts with a trigger as the first step. Following the trigger, one or more actions run subsequent operations in the workflow. These operations can include various combinations of actions, including conditional logic and data conversions.

To connect your workflows to Azure services, Microsoft services, other cloud-based environments, and on-premises environments without writing any code, add prebuilt triggers and actions from the following connector types:

- [Built-in connectors](../connectors/built-in.md) run directly on the Azure Logic Apps runtime. In Standard workflows, use these connectors first when they meet your requirements. They run in the same process as your workflow and don't incur per-call connector charges.

- [Managed connectors](../connectors/managed.md) are hosted, managed, and run in global, multitenant Azure. Choose from [1,400+ connectors](/connectors/connector-reference/connector-reference-logicapps-connectors), each of which is a proxy or wrapper around an API that lets the underlying service communicate with Azure Logic Apps. For example, the Office 365 Outlook connector offers a trigger named **When a new email arrives**.

If your workflow needs custom code, you don't always need a separate Azure Functions resource. Choose an option based on how you want to use and manage the code:

| Option | Workflow type | Use when |
|--------|---------------|----------|
| [Local functions](create-run-custom-code-functions.md) | Standard only | Your .NET code belongs to a specific logic app solution. You author, debug, deploy, and scale the code together with your workflows in the same project, without a separate function app, HTTP endpoint, or authentication flow. Local functions aren't suitable for processes that might run longer than 10 minutes. |
| [Azure Functions](call-azure-functions-from-workflows.md) | Consumption and Standard | Your code must be shared across apps, expose an independent endpoint, scale independently, or follow its own deployment and versioning lifecycle. Or, you want to use a language other than .NET. |

For short code snippets, you can also run [inline JavaScript](add-run-javascript.md) in your workflow. Standard workflows also support inline [C#](add-run-csharp-scripts.md) and [PowerShell](add-run-powershell-scripts.md) scripts.

If no prebuilt operations exist to meet your workflow's needs, use the built-in **HTTP** operations to call service endpoints that your workflow can reach over HTTP or HTTPS. To let other services call your workflow, use the built-in **Request** trigger. Or, you can create your own connector around an existing API.

Based on the logic app resource type that you choose, your workflow runs in one of the following environments:

| Resource type | Hosting environment |
|---------------|---------------------|
| **Consumption** | Multitenant Azure Logic Apps |
| **Standard** | One of the following hosting options: <br><br>- **Workflow Service Plan**: Single-tenant Azure Logic Apps <br>- **App Service Environment v3**: An isolated App Service Environment <br>- **Hybrid**: Your own infrastructure |

Each option has its own capabilities, benefits, and billing model.

To get up and running quickly, create your logic app resource and workflow by starting with the Azure portal as your entry point and following the [quickstart to create an example Consumption logic app workflow in multitenant Azure Logic Apps](quickstart-create-example-consumption-workflow.md). For local development or other scenarios, you can use Visual Studio Code, Azure PowerShell, Azure CLI, and other tools.

For more information, see the following resources:

- [What is Azure Logic Apps?](logic-apps-overview.md)
- [Azure Logic Apps](https://azure.microsoft.com/services/logic-apps/)
- [Single-tenant versus multitenant in Azure Logic Apps](single-tenant-overview-compare.md)

## Azure Functions

This service provides a simplified way for you to write and run pieces of code or *functions* in the cloud. You write only the code that you need for the current problem and host your functions in a *function app*, without managing the underlying servers. This approach makes development faster and more productive. You can use your preferred development language, such as C#, Go, Java, JavaScript, PowerShell, Python, or TypeScript. For other languages, such as Rust, use [custom handlers](../azure-functions/functions-custom-handlers.md).

Azure Functions offers several [hosting options](../azure-functions/functions-scale.md), which determine how your function app scales and how you're billed. For new serverless function apps, the recommended option is the [Flex Consumption plan](../azure-functions/flex-consumption-plan.md).

To get up and running quickly, [create your first function](../azure-functions/functions-get-started.md) by using a tool such as Visual Studio Code, the Azure Developer CLI, or the command line. If you want to create only the function app that hosts your functions, use the [Azure portal](../azure-functions/functions-create-function-app-portal.md).

For more information, see the following resources:

- [What is Azure Functions?](../azure-functions/functions-overview.md)
- [Azure Functions](https://azure.microsoft.com/services/functions/)
- [Getting started with Azure Functions](../azure-functions/functions-get-started.md)
- [Compare Azure Functions and Azure Logic Apps](../azure-functions/functions-compare-logic-apps-ms-flow-webjobs.md#compare-azure-functions-and-azure-logic-apps)

## Compare billing models

The following table summarizes how the hosting options for each service bill for compute and execution:

| Service | Hosting option | Billing model | Compute charges when idle? |
|---------|----------------|---------------|----------------------------|
| Azure Logic Apps | Consumption | Pay per operation execution, after an initial number of free built-in operations | No. However, polling triggers are billed each time they check for data or events, even when they find nothing. |
| Azure Logic Apps | Standard (Workflow Service Plan) | Reserved compute and memory capacity, based on the pricing tier | Yes |
| Azure Logic Apps | Standard (App Service Environment v3) | App Service plan instances | Yes |
| Azure Logic Apps | Standard (Hybrid) | vCPU usage, plus the cost of your own infrastructure | Depends on your configuration |
| Azure Functions | Flex Consumption | Number of executions and the memory of instances while they actively run functions | No, unless you set up always ready instances |
| Azure Functions | Premium | Core seconds and memory across needed and prewarmed instances | Yes. At least one instance is always billed. |
| Azure Functions | Dedicated | App Service plan rates | Yes |
| Azure Functions | Container Apps | Based on your Azure Container Apps plan type | Depends on your configuration |
| Azure Functions | Consumption (legacy) | Number of executions, execution time, and memory used | No |

Local functions in Standard workflows don't need their own hosting plan. They use the compute capacity of your Standard logic app.

Other charges might apply, such as for storage, monitoring, networking, managed connector calls, or integration accounts. For more information, see the following resources:

- [Azure Logic Apps pricing and billing models](logic-apps-pricing.md)
- [Azure Functions hosting options - Billing](../azure-functions/functions-scale.md#billing)

## Related content

- [Tutorial: Create workflows that process emails using Azure Logic Apps, Azure Functions, and Azure Storage](tutorial-process-email-attachments-workflow.md)
- [Choose the right integration and automation services in Azure](../azure-functions/functions-compare-logic-apps-ms-flow-webjobs.md)
