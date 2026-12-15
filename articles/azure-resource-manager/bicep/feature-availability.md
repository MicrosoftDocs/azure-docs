---
title: Bicep feature availability and version requirements
description: Determine whether your Bicep compiler, editor, Azure CLI, Azure PowerShell, deployment API, and resource API versions support a Bicep feature.
ms.topic: concept-article
ms.custom: devx-track-bicep, devx-track-azurecli, devx-track-azurepowershell
ms.date: 12/02/2026
#customer intent: As a Bicep author, I want to know which tool versions support a feature so that I don't write Bicep files that my toolchain can't build or deploy.
---

# Bicep feature availability and version requirements

Whether you can use a Bicep feature depends on several independently versioned components. A feature can compile in Visual Studio Code but fail in a pipeline that uses an older Bicep CLI. A file can also compile but deploy a resource property that its resource API version doesn't support. Before you adopt a feature, check every component that processes your file.

## Components that determine availability

### Bicep CLI

The Bicep CLI is the compiler. It determines the syntax, functions, decorators, and diagnostics that are available, and the JSON template that it emits. Most entries in the [feature matrix](#feature-matrix) are compiler requirements. Check the version with `bicep --version`, or with `az bicep version` for the copy that Azure CLI uses.

### Bicep extension

The Bicep extension for Visual Studio Code or Visual Studio provides completions, diagnostics, and deployments started from the editor. The extension includes its own language server, so the editor can accept syntax that a separately installed Bicep CLI rejects. Check the extension version in the **Extensions** view.

### Azure CLI

Azure CLI determines which deployment, what-if, and template spec commands and parameter files are available. Azure CLI uses its own copy of the Bicep CLI, which it doesn't add to your `PATH`. Check the versions with `az version` and `az bicep version`.

### Azure PowerShell

Azure PowerShell determines which deployment, what-if, and template spec cmdlets are available. It runs the `bicep` executable that it finds on your `PATH` and doesn't install the Bicep CLI. Check the versions with `Get-Module -Name Az, Az.Resources -ListAvailable`, `Get-Command bicep`, and `bicep --version`. The Azure PowerShell versions in this article are versions of the `Az` rollup module, not the `Az.Resources` module.

### Deployment engine

Azure Resource Manager determines which ARM template features and language versions it accepts. Bicep selects the `Microsoft.Resources/deployments` API version that it emits for modules. Check the `languageVersion` property and the module `apiVersion` values in the compiled JSON.

### Resource provider API

Each resource type's API version determines its available properties and values. You select this version in each resource declaration, such as `Microsoft.Storage/storageAccounts@2025-06-01`. Check the [resource reference](/azure/templates/), [BCP081](./diagnostics/bcp081.md) warnings, and the [use-recent-api-versions](./linter-rule-use-recent-api-versions.md) linter rule.

### Pipeline environments

Pipeline agents and hosted runners provide their own versions of these tools. Check the versions in the environment that runs the command, not only on your workstation.

## Check effective versions

Run version checks in the same environment as the build or deployment.

# [Azure CLI](#tab/azure-cli)

```azurecli
az version
az bicep version
```

# [PowerShell](#tab/azure-powershell)

```azurepowershell
Get-Module -Name Az, Az.Resources -ListAvailable | Select-Object Name, Version
Get-Command bicep | Select-Object Source
bicep --version
```

---

To confirm which compiler produced a template and which language version it requires, inspect the compiled JSON. The `metadata._generator.version` property records the Bicep CLI version.

# [Azure CLI](#tab/azure-cli)

```azurecli
az bicep build --file main.bicep --stdout \
  | jq '{generator: .metadata._generator.version, languageVersion: .languageVersion, experimental: .metadata._EXPERIMENTAL_FEATURES_ENABLED}'
```

This example requires [jq](https://jqlang.org/).

# [PowerShell](#tab/azure-powershell)

```azurepowershell
$template = bicep build main.bicep --stdout | Out-String | ConvertFrom-Json
[pscustomobject]@{
  Generator       = $template.metadata._generator.version
  LanguageVersion = $template.languageVersion
  Experimental    = $template.metadata._EXPERIMENTAL_FEATURES_ENABLED
}
```

---

An empty `languageVersion` means that the template uses the original ARM template language. Some features, such as `@nullIfNotFound()`, `@onlyIfNotExists()`, and `@retryOn()`, cause Bicep to emit [language version 2.0](../templates/syntax.md#languageversion-20). An experimental language version, such as `2.1-experimental`, or a populated `_EXPERIMENTAL_FEATURES_ENABLED` list means that the template depends on experimental features.

To make builds fail when they use an unexpected compiler, declare a compiler version requirement in _bicepconfig.json_. For more information, see [Configure Bicep compiler version requirements](./bicep-config-version.md).

## Experimental features

Experimental features are off by default. To enable one, see [Enable experimental features](./bicep-config.md#enable-experimental-features). For the current list, see [Experimental features](https://aka.ms/bicep/experimental-features).

## Feature matrix

The following table lists minimum versions for selected features. Use the latest available version of each tool unless you need to match an existing environment. Versions come from the [Bicep release notes](https://github.com/Azure/bicep/releases) and the Azure CLI and Azure PowerShell release notes. Versions from **Experimental from** up to the **Generally available in** version require an experimental feature flag or are marked experimental in the release notes.

| Feature | Generally available in | Experimental from | Other requirements |
| --- | --- | --- | --- |
| [Linter](./linter.md) | Bicep 0.4.1 | None | None |
| [Deploy Bicep files](./deploy-cli.md) | Not applicable | Not applicable | Azure CLI 2.20.0 or Azure PowerShell 5.6.0. Azure PowerShell also requires a Bicep CLI on `PATH`. |
| [Publish a Bicep file as a template spec](./template-specs.md#create-template-spec) | Not applicable | Not applicable | Azure CLI 2.27.0 or Azure PowerShell 6.3.0. Azure PowerShell also requires a Bicep CLI on `PATH`. |
| [Bicep parameters files](./parameter-files.md) (_.bicepparam_) | Bicep 0.18.4 | Before 0.18.4 | Azure CLI 2.47.0 or Azure PowerShell 9.7.1. To deploy by passing only the _.bicepparam_ file to Azure PowerShell, use 10.4.0 or later. |
| [`using` with JSON templates, registry modules, and template specs](./bicep-using.md) | Bicep 0.22.6 | None | Azure CLI 2.53.0 |
| [Compile-time imports](./bicep-import.md) | Bicep 0.25.3 | 0.21.1 | None |
| [User-defined functions](./user-defined-functions.md) | Bicep 0.26.54 | 0.17.1 | None |
| [Secure outputs](./outputs.md#secure-outputs) | Bicep 0.35.1 | 0.30.3 | Bicep emits language version 2.0 and deployments API version 2025-04-01 or later. |
| [Module identities](./modules.md#module-identity) | Bicep 0.38.3 | 0.36.1 | Compiler support only. Backend deployment support isn't available yet. |
| [`@onlyIfNotExists()`](./resource-declaration.md#onlyifnotexists) | Bicep 0.38.3 | 0.35.1 | Language version 2.0 |
| [Multi-line interpolated strings](./data-types.md#multi-line-strings) | Bicep 0.40.2 | 0.39.26 | None |
| [`bicep snapshot`](./bicep-cli.md#snapshot) | Bicep 0.41.2 | 0.36.1 | None |
| [`bicep console`](./bicep-cli.md#console) | Bicep 0.42.1 | 0.38.3 | None |
| [Extendable parameters files](./bicep-extend.md) | Bicep 0.44.1 | 0.29.45 | None |
| [`@retryOn()`](./resource-declaration.md#retryon) | Bicep 0.45.6 | 0.34.1 | Language version 2.0. Version 0.43.1 removed the feature flag, and 0.43.8 restored it until deployment support was available. |
| [`@nullIfNotFound()`](./resource-declaration.md#nullifnotfound) | Bicep 0.48.1 | 0.41.2 | Language version 2.0. Versions 0.44.1 through 0.47.16 don't require a feature flag but emit the experimental `2.1-experimental` language version. |
| [`this.exists()` and `this.existingResource()`](./bicep-functions-resource.md#the-this-namespace) | Bicep 0.48.1 | 0.40.2 | Language version 2.0. Versions 0.44.1 through 0.47.16 don't require a feature flag but emit the experimental `2.1-experimental` language version. |
| [`getRoleAssignmentName()`](./bicep-functions-resource.md#getroleassignmentname) | Bicep 0.48.1 | None | None |
| [`--config`](./bicep-config.md#specify-a-configuration-file-in-the-bicep-cli) | Bicep 0.49.2 | None | To use with Azure CLI, run `az bicep run` with Azure CLI 2.88.0 or later. |
| [What-if diagnostics](./deploy-what-if.md#running-the-what-if-operation) | Not applicable | Not applicable | Azure CLI 2.75.0 or Azure PowerShell 13.1.0 |
| [What-if validation level](./deploy-what-if.md#choose-a-validation-level) | Not applicable | Not applicable | Azure CLI 2.76.0 or Azure PowerShell 13.4.0 |

Resource property support isn't part of this matrix. For each resource type, check the properties that are available in the API version you declare. For more information, see [Resource declaration](./resource-declaration.md).

## Related content

- [Install Bicep tools](./install.md)
- [Configure Bicep compiler version requirements](./bicep-config-version.md)
- [Bicep CLI commands](./bicep-cli.md)
- [Use Bicep linter](./linter.md)
