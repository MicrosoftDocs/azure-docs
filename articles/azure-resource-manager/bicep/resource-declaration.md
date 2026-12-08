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

Write decorators in the format `@expression` and place them above resource declarations. The following table shows the available decorators for resources.

| Decorator | Argument | Description |
| --------- | ----------- | ------- |
| [batchSize](./bicep-import.md#export-variables-types-and-functions) | none | Set up instances to deploy sequentially. |
| [description](#description) | string | Provide descriptions for the resource. |
| [nullIfNotFound](#nullifnotfound) | none | If the resource doesn't exist, the resource symbol evaluates to `null` rather than causing the deployment to fail. |
| [onlyIfNotExists](#onlyifnotexists) | none | Deploy the resource only if it doesn't already exist in the target scope. |
| [retryOn](#retryon) | array of strings, int (optional) | Retry the resource deployment when one of the listed error codes is returned. |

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

Starting with Bicep version 0.48.1, apply the `@nullIfNotFound()` decorator to existing resource declarations. When you reference an existing resource in Bicep (by using the [existing](./existing-resource.md) keyword), ARM deployment fails if that resource isn't found at deployment time. By applying `@nullIfNotFound()`, if the resource doesn't exist, the resource symbol evaluates to `null` instead of causing a deployment failure.

Bicep calculates the `id`, `name`, `type`, and `apiVersion` properties from the declaration, so they aren't `null` even when the resource doesn't exist. Compare the resource itself to `null` before you use those properties, and use [safe dereference](./operator-safe-dereference.md) to read runtime properties.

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

Starting with Bicep version v0.38.3, the `@onlyIfNotExists()` decorator instructs ARM to create the resource only if it doesn't already exist. If ARM finds a resource with the resource ID, it skips creation and leaves the existing resource unchanged.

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

