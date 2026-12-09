---
title: Declare resources in Bicep
description: Describes how to declare resources to deploy in Bicep.
ms.topic: article
ms.custom: devx-track-bicep
ms.date: 12/07/2026
---

# Resource declaration in Bicep

This article describes the syntax you use to add a resource to your Bicep file. You're limited to 800 resources in a Bicep file. For more information, see [Template limits](../templates/best-practices.md#template-limits).

## Define resources

Add a resource declaration by using the `resource` keyword. Set a symbolic name for the resource. The symbolic name isn't the same as the resource name. Use the symbolic name to reference the resource in other parts of your Bicep file.

```bicep
@<decorator>(<argument>)
resource <symbolic-name> '<full-type-name>@<api-version>' = {
  <resource-properties>
}
```

A declaration for a storage account can start with:

```bicep
resource stg 'Microsoft.Storage/storageAccounts@2025-06-01' = {
  ...
}
```

Symbolic names are case-sensitive. They can contain letters, numbers, and underscores (`_`). They can't start with a number. A resource can't have the same name as a parameter, variable, or module.

For the available resource types and versions, see [Bicep resource reference](/azure/templates/). Bicep doesn't support `apiProfile`, which is available in [Azure Resource Manager templates (ARM templates) JSON](../templates/syntax.md). You can also define Bicep extensibility provider resources. For more information, see [Bicep extensibility Kubernetes provider](./bicep-extensibility-kubernetes-provider.md).

To conditionally deploy a resource, use the `if` syntax. For more information, see [Conditional deployment in Bicep](conditional-resource-deployment.md).

```bicep
resource <symbolic-name> '<full-type-name>@<api-version>' = if (condition) {
  <resource-properties>
}
```

To deploy more than one instance of a resource, use the `for` syntax. You can use the `batchSize` decorator to specify whether the instances are deployed serially or in parallel. For more information, see [Iterative loops in Bicep](loops.md).

```bicep
@batchSize(int) // optional decorator for serial deployment
resource <symbolic-name> '<full-type-name>@<api-version>' = [for <item> in <collection>: {
  <properties-to-repeat>
}]
```

You can also use the `for` syntax on the resource properties to create an array.

```bicep
resource <symbolic-name> '<full-type-name>@<api-version>' = {
  properties: {
    <array-property>: [for <item> in <collection>: <value-to-repeat>]
  }
}
```

## Use decorators

Write decorators in the format `@expression` and place them above resource declarations. The following table shows the generally available decorators for resources. The **Without the decorator** column describes the default behavior, so you can tell which behaviors you must opt into.

| Decorator | Argument | Applies to | Without the decorator | With the decorator |
| --------- | -------- | ---------- | --------------------- | ------------------ |
| [batchSize](#batchsize) | int | Resources declared with a `for` expression | All instances deploy in parallel. | Instances deploy in serial batches of the specified size. |
| [description](#description) | string | Any resource declaration | No description. | Adds a description to the resource. |
| [nullIfNotFound](#nullifnotfound) | none | `existing` resources only | The deployment fails if the resource doesn't exist when the deployment evaluates a reference to it. | The resource symbol evaluates to `null` if the resource doesn't exist. |
| [onlyIfNotExists](#onlyifnotexists) | none | Resources that the file deploys | Resource Manager creates the resource or updates the existing resource. | Resource Manager creates the resource only if it doesn't exist and leaves an existing resource unchanged. |
| [retryOn](#retryon) | array of error-code strings; optional int | Resources that the file deploys | The deployment doesn't add retries for specific error codes. | The deployment retries the resource when it returns a listed error code. |

Module declarations support only `batchSize` and `description`. For the decorators available on other elements, see [Decorators](./file.md#decorators). For the Bicep versions that support each decorator, see [Bicep feature availability and version requirements](./feature-availability.md#feature-matrix).

Decorators are in the [sys namespace](bicep-functions.md#namespaces-for-functions). If you need to differentiate a decorator from another item with the same name, preface the decorator with `sys`. For example, if your Bicep file includes a parameter named `description`, you must add the sys namespace when using the **description** decorator.

### BatchSize

You can only apply `@batchSize()` to a resource or module definition that uses a [`for` expression](./loops.md).

By default, resources are deployed in parallel. When you add the `batchSize(int)` decorator, you deploy instances serially.

```bicep
@batchSize(3)
resource storageAccountResources 'Microsoft.Storage/storageAccounts@2025-06-01' = [for storageName in storageAccounts: {
  ...
}]
```

For more information, see [Deploy in batches](loops.md#deploy-in-batches).

### Description

To add explanation, add a description to resource declarations. For example:

```bicep
@description('Create a number of storage accounts')
resource storageAccountResources 'Microsoft.Storage/storageAccounts@2025-06-01' = [for storageName in storageAccounts: {
  ...
}]
```

You can use Markdown-formatted text for the description text.

### nullIfNotFound

Starting with Bicep version 0.48.1, you can apply the `@nullIfNotFound()` decorator to [existing](./existing-resource.md) resource declarations. By default, a deployment fails if it evaluates a reference to an existing resource that isn't found. If you use `@nullIfNotFound()`, the resource symbol evaluates to `null` instead. Applying the decorator to a resource that the file deploys causes error [BCP445](./bicep-core-diagnostics.md#BCP445).

Bicep calculates the `id`, `name`, `type`, and `apiVersion` properties from the declaration without checking whether the resource exists. Safe dereference doesn't help for these properties: `centralWorkspace.?id ?? ''` compiles to the static resource ID, so it returns the ID even when the workspace doesn't exist. Use an explicit `null` check, as in the following `workspaceId` output. To read runtime properties, use [safe dereference](./operator-safe-dereference.md) with a fallback value.

```bicep
@nullIfNotFound()
resource centralWorkspace 'Microsoft.OperationalInsights/workspaces@2025-02-01' existing = {
  name: 'central-log-analytics'
}

output workspaceExists bool = centralWorkspace != null
output workspaceId string = centralWorkspace != null ? centralWorkspace.id : ''
output customerId string = centralWorkspace.?properties.customerId ?? ''
```

For a worked example and the failures that `@nullIfNotFound()` doesn't handle, see [Reference a resource that might not exist](./resilient-optional-resources.md#pattern-reference-a-resource-that-might-not-exist).

### onlyIfNotExists

By default, when a Bicep deployment runs, Azure Resource Manager (ARM) creates the resource if it doesn't exist or updates it if it does. If an existing resource has properties that differ from your template, ARM might attempt to update it - or fail if updates aren't permitted.

Starting with Bicep version 0.38.3, the `@onlyIfNotExists()` decorator instructs ARM to create the resource only if it doesn't already exist. If ARM finds a resource with the resource ID, it skips creation and leaves the existing resource unchanged. The deployment doesn't correct differences between the existing resource and your declaration.

Use `@onlyIfNotExists()` on resources that the file deploys. To reference a resource that might not exist without creating it, use an `existing` declaration with [`@nullIfNotFound()`](#nullifnotfound).

```bicep
@onlyIfNotExists()
resource example 'Microsoft.Storage/storageAccounts@2025-06-01' = {
  name: 'mystorageacct'
  location: resourceGroup().location
  kind: 'StorageV2'
  sku: {
    name: 'Standard_LRS'
  }
}
```

For how `@onlyIfNotExists()` compares with `this.exists()` and `this.existingResource()`, see [Create a resource only if it's missing](./resilient-optional-resources.md#pattern-create-a-resource-only-if-its-missing).

### retryOn

Starting with Bicep version 0.45.6, the `@retryOn()` decorator retries a resource deployment when the deployment fails with one of the listed error codes. Use it for transient errors, such as replication delays that resolve after one or more retries. The decorator applies only to `resource` declarations; it's not supported on modules.

```bicep
@retryOn(<errorCodes> [, <retryCount>])
```

| Parameter | Type | Description |
| --- | --- | --- |
| `errorCodes` | array of strings | The error codes that trigger a retry. Must be a compile-time constant. |
| `retryCount` | int (optional) | The maximum number of retries. Must be a compile-time constant of at least 1. |

ARM stops retrying when the resource reaches `retryCount` or the ARM service retry limit, whichever comes first. The service limit also applies when you omit `retryCount`. ARM determines the delay between attempts, so don't depend on a specific delay or total duration. In a `for` loop, the retry settings apply to each resource instance.

```bicep
@retryOn(['ResourceNotFound'], 10)
resource storageAccount 'Microsoft.Storage/storageAccounts@2025-06-01' = {
  name: 'mystorageacct'
  location: resourceGroup().location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
}
```

For a worked example and the failures that retries don't handle, see [Retry transient resource failures](./resilient-optional-resources.md#pattern-retry-transient-resource-failures).

## Resource name

Each resource has a name. When setting the resource name, pay attention to the [rules and restrictions for resource names](../management/resource-name-rules.md).

```bicep
resource stg 'Microsoft.Storage/storageAccounts@2025-06-01' = {
  name: 'examplestorage'
  ...
}
```

Typically, set the name to a parameter so you can pass in different values during deployment.

```bicep
@minLength(3)
@maxLength(24)
param storageAccountName string

resource stg 'Microsoft.Storage/storageAccounts@2025-06-01' = {
  name: storageAccountName
  ...
}
```

## Resource location

Many resources require a location. You can determine if the resource needs a location either through IntelliSense or [template reference](/azure/templates/). The following example adds a location parameter that is used for the storage account.

```bicep
resource stg 'Microsoft.Storage/storageAccounts@2025-06-01' = {
  name: 'examplestorage'
  location: 'eastus'
  ...
}
```

Typically, set location to a parameter so you can deploy to different locations.

```bicep
param location string = resourceGroup().location

resource stg 'Microsoft.Storage/storageAccounts@2025-06-01' = {
  name: 'examplestorage'
  location: location
  ...
}
```

Different resource types are supported in different locations. To get the supported locations for an Azure service, see [Products available by region](https://azure.microsoft.com/global-infrastructure/services/). To get the supported locations for a resource type, use Azure PowerShell or Azure CLI.

# [PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
((Get-AzResourceProvider -ProviderNamespace Microsoft.Batch).ResourceTypes `
  | Where-Object ResourceTypeName -eq batchAccounts).Locations
```

# [Azure CLI](#tab/azure-cli)

```azurecli-interactive
az provider show \
  --namespace Microsoft.Batch \
  --query "resourceTypes[?resourceType=='batchAccounts'].locations | [0]" \
  --out table
```

---

## Resource tags

You can apply tags to a resource during deployment. Tags help you logically organize your deployed resources. For examples of the different ways you can specify the tags, see [ARM template tags](../management/tag-resources-bicep.md).

## Managed identities for resources

Some resources support [managed identities for Azure resources](../../active-directory/managed-identities-azure-resources/overview.md). These resources have an identity object at the root level of the resource declaration.

You can use either system-assigned or user-assigned identities.

The following example shows how to configure a system-assigned identity for an Azure Kubernetes Service cluster.

```bicep
resource aks 'Microsoft.ContainerService/managedClusters@2025-08-02-preview' = {
  name: clusterName
  location: location
  tags: tags
  identity: {
    type: 'SystemAssigned'
  }
```

The next example shows how to configure a user-assigned identity for a virtual machine.

```bicep
param userAssignedIdentity string

resource vm 'Microsoft.Compute/virtualMachines@2025-04-01' = {
  name: vmName
  location: location
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: {
      '${userAssignedIdentity}': {}
    }
  }
```

## Resource-specific properties

The preceding properties are generic to most resource types. After setting those values, set the properties that are specific to the resource type you're deploying.

Use IntelliSense or [Bicep resource reference](/azure/templates/) to determine which properties are available and which ones are required. The following example sets the remaining properties for a storage account.

```bicep
resource stg 'Microsoft.Storage/storageAccounts@2025-06-01' = {
  name: 'examplestorage'
  location: 'eastus'
  sku: {
    name: 'Standard_LRS'
    tier: 'Standard'
  }
  kind: 'StorageV2'
  properties: {
    accessTier: 'Hot'
  }
}
```

## Next steps

- To conditionally deploy a resource, see [Conditional deployment in Bicep](./conditional-resource-deployment.md).
- To reference an existing resource, see [Existing resources in Bicep](existing-resource.md).
- To learn about how deployment order is determined, see [Resource dependencies in Bicep](resource-dependencies.md).

