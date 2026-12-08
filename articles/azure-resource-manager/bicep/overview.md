---
title: What is Bicep?
description: Learn how Bicep helps you define, deploy, and manage Azure infrastructure as code with concise syntax, first-class tooling, AI assistance, reusable modules, and safe, repeatable deployments.
ms.topic: overview
ms.custom: devx-track-bicep
ms.date: 12/07/2026
---

# What is Bicep?

Bicep is Azure's native infrastructure-as-code (IaC) language. You describe the Azure resources you want in a concise, declarative Bicep file, and Azure Resource Manager creates, updates, and orchestrates your resources in the right order every time you deploy.

Bicep is designed from the ground up for Azure. It gives you day-zero access to every Azure resource type and API version, rich editor tooling with type safety and IntelliSense, AI-assisted authoring, reusable modules, and safe, repeatable deployments with no state files to manage. Bicep is free, open source, and fully supported by Microsoft.

[!INCLUDE [Bicep-experimental-features-not-supported](../../../includes/resource-manager-experimental-features.md)]

## Why Bicep?

### Clean, readable code

Bicep syntax is concise and approachable, so your infrastructure code is easy to write, review, and maintain. You don't need prior programming experience to be productive. Give each resource a symbolic name, reference its properties directly, and use string interpolation, conditions, and [loops](./loops.md) to express what you need.

The following Bicep file deploys a storage account with a blob container, and picks a more resilient SKU in production:

```bicep
@description('The Azure region for all resources.')
param location string = resourceGroup().location

@allowed([
  'dev'
  'prod'
])
param environment string = 'dev'

resource storageAccount 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: 'toylaunch${uniqueString(resourceGroup().id)}'
  location: location
  sku: {
    name: environment == 'prod' ? 'Standard_GRS' : 'Standard_LRS'
  }
  kind: 'StorageV2'
}

resource blobService 'Microsoft.Storage/storageAccounts/blobServices@2023-05-01' = {
  parent: storageAccount
  name: 'default'
}

resource container 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  parent: blobService
  name: 'uploads'
}

output blobEndpoint string = storageAccount.properties.primaryEndpoints.blob
```

Bicep automatically works out that the container depends on the storage account, so you never need to declare dependencies by hand. For more about the language, see [Bicep file structure and syntax](./file.md).

### Day-zero support for all of Azure

Bicep supports every Azure resource type and API version, both preview and generally available, as soon as a resource provider ships it. You don't wait for a provider plugin or tool update before you can use a new Azure service or feature. To explore what you can deploy, see the [Bicep resource reference](/azure/templates/).

### First-class authoring experience

The [Bicep extension for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-bicep) understands the schema of every Azure resource, so it catches mistakes as you type rather than at deployment time. You get:

- IntelliSense and completions for resource types, API versions, properties, and allowed values.
- Type checking and validation, with quick fixes for common problems.
- Go to definition, find references, rename, and hover documentation.
- A built-in [linter](./linter.md) that applies best practices and can be customized for your team.
- Refactoring tools like [extracting parameters, variables, and types](./visual-studio-code.md#extract-parameters-variables-and-types), plus [Paste JSON as Bicep](./visual-studio-code.md#paste-json-as-bicep-command).
- A [visualizer](./visual-studio-code.md#open-bicep-visualizer-command) that shows your resources and their relationships as a diagram.
- A [deployment pane](./visual-studio-code.md#show-deployment-pane-command) to validate, preview, and deploy without leaving the editor.

![A screen capture of authoring a Bicep file in real time.](./media/overview/bicep-intellisense.gif)

You can also author Bicep files in Visual Studio with the [Bicep extension for Visual Studio](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.visualstudiobicep), or experiment with expressions interactively in the [Bicep console](./bicep-console.md).

### Built for AI-assisted development

Bicep works great with AI coding assistants like GitHub Copilot. The [Bicep MCP server](./bicep-mcp-server.md) gives AI agents accurate, up-to-date context, such as Azure resource type schemas, Bicep best practices, Azure Verified Modules metadata, and compiler diagnostics, so they generate valid, high-quality Bicep code. Because Bicep is concise and strongly typed, it's easy for both people and AI tools to read, and easy to review what an agent produces.

To try it, see [Quickstart: Create Bicep files with Visual Studio Code and Bicep MCP server](./quickstart-create-bicep-use-visual-studio-code-model-context-protocol.md).

### Reuse and share at scale

Build on proven building blocks instead of starting from scratch:

- **[Modules](./modules.md)**: Split your infrastructure into composable, reusable units.
- **[Azure Verified Modules](https://azure.github.io/Azure-Verified-Modules/)**: Use Microsoft-owned modules, aligned with the Azure Well-Architected Framework, from the [public module registry](./modules.md#public-module-registry).
- **[Private module registries](./private-module-registry.md)** and **[template specs](./template-specs.md)**: Publish and version your organization's approved modules.
- **[User-defined types](./user-defined-data-types.md)**, **[user-defined functions](./user-defined-functions.md)**, and **[imports](./bicep-import.md)**: Share strongly typed contracts and logic across files.
- **[Parameters files](./parameter-files.md)**: Use `.bicepparam` files with full type checking to configure each environment.

### Safe, repeatable deployments

- **Declarative and idempotent**: Describe the desired state once. Deploy the same file as many times as you like, and Resource Manager only changes what's different.
- **Orchestration built in**: Resource Manager deploys interdependent resources in the correct order, and deploys independent resources in parallel so your deployments finish faster.

   :::image type="content" source="./media/overview/bicep-processing.png" alt-text="A diagram comparing deployment between a Bicep file and infrastructure as code not in a template." border="false":::

- **No state files**: Azure is the source of truth for the state of your resources. There's no state file to store, secure, lock, or repair, which makes it easier to collaborate.
- **Preview before you deploy**: Use the [what-if operation](./deploy-what-if.md) to see which resources will be created, updated, or deleted, and [preflight validation](./deploy-preflight.md) to catch problems before any resources change.
- **Test changes locally**: Use [snapshots](./snapshots.md) to confirm that a refactor, including one suggested by AI, doesn't unintentionally change your infrastructure.

### Manage the full lifecycle

[Deployment stacks](./deployment-stacks.md) let you manage a group of resources as a single unit. When you remove a resource from your Bicep file, the stack can automatically detach or delete it. You can preview those changes first with [what-if for deployment stacks](./deployment-stacks-what-if.md), and deny settings protect managed resources from unwanted changes outside of your IaC workflow.

Bicep also integrates with the rest of your Azure governance and delivery tooling, including [Azure Policy](../../governance/policy/overview.md), [Azure Pipelines](./add-template-to-azure-pipelines.md), and [GitHub Actions](./deploy-github-actions.md).

### Beyond Azure Resource Manager

With [Bicep extensions](./bicep-extension.md), you can use the same language and tooling to manage resources outside Resource Manager, such as [Microsoft Graph](https://aka.ms/graphbicep) objects and [Kubernetes](./bicep-kubernetes-extension.md) resources.

### Free, open source, and supported

Bicep is free to use, with no premium tier. It's developed in the open on [GitHub](https://github.com/Azure/bicep), and it's fully supported through Microsoft Support plans.

## Get started

1. **Install the tools.** See [Set up Bicep development and deployment environments](./install.md), or use the [VS Code dev container/Codespaces repository](https://github.com/Azure/vscode-remote-try-bicep) for a preconfigured authoring environment.
1. **Create your first Bicep file.** Complete [Quickstart: Create Bicep files with Visual Studio Code](./quickstart-create-bicep-use-visual-studio-code.md), or try the [AI-assisted quickstart with the Bicep MCP server](./quickstart-create-bicep-use-visual-studio-code-model-context-protocol.md).
1. **Learn the fundamentals.** Follow the [Fundamentals of Bicep](/training/paths/fundamentals-bicep/) learning path.

Already have Azure resources or ARM JSON templates? You can [export Bicep from the Azure portal](./export-bicep-portal.md), [decompile ARM JSON templates to Bicep](./decompile.md), or follow the [migration guide](./migrate.md). To see Bicep and its JSON equivalent side by side, use the [Bicep Playground](https://aka.ms/bicepdemo).

For more examples, see the [Azure Quickstart Templates](https://github.com/Azure/azure-quickstart-templates/tree/master/quickstarts) repository.

To learn about Bicep, watch the following video:

> [!VIDEO https://www.youtube.com/embed/sc1kJfcRQgY]

## How Bicep works

When you deploy a Bicep file, the Bicep CLI compiles it into an Azure Resource Manager JSON template (ARM template), which Resource Manager then deploys. Bicep is a transparent abstraction over ARM templates: everything you can do in an ARM template, you can do in Bicep, and any resource type, API version, or property that's valid in an ARM template is valid in Bicep. Your existing ARM templates keep working, and you can adopt Bicep at your own pace.

Bicep is purpose-built for declaring infrastructure. It isn't a general-purpose programming language for writing applications, so a Bicep file describes the resources you want, rather than a sequence of commands to create them.

Compared to authoring ARM templates directly in JSON, Bicep:

- Replaces bracketed expressions like `[parameters('location')]` with direct references, function calls, and string interpolation.
- Uses symbolic names to reference resources, and infers `dependsOn` for you.
- Lets you declare parameters, variables, and outputs anywhere in the file, instead of in fixed sections.

The following tabs compare a Bicep file with its equivalent JSON template:

# [Bicep](#tab/bicep)

```bicep
param location string = resourceGroup().location
param storageAccountName string = 'toylaunch${uniqueString(resourceGroup().id)}'

resource storageAccount 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageAccountName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    accessTier: 'Hot'
  }
}
```

# [JSON](#tab/json)

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "location": {
      "type": "string",
      "defaultValue": "[resourceGroup().location]"
    },
    "storageAccountName": {
      "type": "string",
      "defaultValue": "[format('toylaunch{0}', uniqueString(resourceGroup().id))]"
    }
  },
  "resources": [
    {
      "type": "Microsoft.Storage/storageAccounts",
      "apiVersion": "2023-05-01",
      "name": "[parameters('storageAccountName')]",
      "location": "[parameters('location')]",
      "sku": {
        "name": "Standard_LRS"
      },
      "kind": "StorageV2",
      "properties": {
        "accessTier": "Hot"
      }
    }
  ]
}
```

---

For a full comparison, see [Comparing JSON and Bicep for templates](compare-template-syntax.md).

[!INCLUDE [Request ARM template support](../../../includes/template-support.md)]

## Contribute to Bicep

Bicep is an open-source project, and you're welcome to contribute and participate in the community:

- **Code and ideas.** Suggest features, report issues, or contribute pull requests to the language and tooling. For more information, see [Contributing to Bicep](https://github.com/Azure/bicep/blob/main/CONTRIBUTING.md), and track ongoing work in the [Bicep project repository](https://github.com/Azure/bicep).
- **Modules.** Contribute to [Azure Verified Modules](https://azure.github.io/Azure-Verified-Modules/).
- **Snippets.** Add your favorite snippet to the Visual Studio Code extension. For more information, see [Contributing to Bicep](https://github.com/Azure/bicep/blob/main/CONTRIBUTING.md#snippets).
- **Examples.** Contribute example Bicep files to the Azure Quickstart Templates repository. For more information, see the [Azure Quickstart Templates contribution guide](https://github.com/Azure/azure-quickstart-templates/blob/master/1-CONTRIBUTION-GUIDE/README.md#contribution-guide).
- **Documentation.** Bicep's documentation is open to contributions. For more information, see the [contributor guide overview](/contribute/).

## Related content

- [Quickstart: Create Bicep files with Visual Studio Code](./quickstart-create-bicep-use-visual-studio-code.md)
- [Best practices for Bicep](./best-practices.md)
- [Frequently asked questions for Bicep](frequently-asked-questions.yml)
