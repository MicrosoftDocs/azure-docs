---
title: Reference existing resource in Bicep
description: Learn how to reference resources that exist.
ms.topic: article
ms.custom: devx-track-bicep
ms.date: 06/26/2026
---

# Reference existing resources in Bicep

To reference an existing resource that isn't deployed in your current Bicep file, declare the resource with the `existing` keyword. Use the `existing` keyword when you're deploying a resource that needs to get a value from an existing resource. You access the existing resource's properties through its symbolic name.

The resource doesn't deploy again when the `existing` keyword references it.

## Same scope

The following example gets an existing storage account in the same resource group as the current deployment. Notice that you provide only the name of the existing resource. The properties are available through the symbolic name.

```bicep
resource stg 'Microsoft.Storage/storageAccounts@2025-06-01' existing = {
  name: 'examplestorage'
}

output blobEndpoint string = stg.properties.primaryEndpoints.blob
```

## Different scope

Set the `scope` property to access a resource in a different scope. The following example references an existing storage account in a different resource group:

```bicep
resource stg 'Microsoft.Storage/storageAccounts@2025-06-01' existing = {
  name: 'examplestorage'
  scope: resourceGroup(exampleRG)
}

output blobEndpoint string = stg.properties.primaryEndpoints.blob
```

For more information about setting the scope, see [Scope functions for Bicep](bicep-functions-scope.md).

## Troubleshooting

If you attempt to reference a resource that doesn't exist, you get the `NotFound` error and your deployment fails. Check the name and scope of the resource you're trying to reference.

If the resource might legitimately be absent, add the [`@nullIfNotFound()`](./resource-declaration.md#nullifnotfound) decorator (Bicep v0.48.1 or later). The resource symbol then evaluates to `null` when the resource isn't found. Check for `null` before you use the resource's properties:

```bicep
@nullIfNotFound()
resource stg 'Microsoft.Storage/storageAccounts@2025-06-01' existing = {
  name: 'examplestorage'
}

output blobEndpoint string = stg.?properties.primaryEndpoints.blob ?? ''
```

Don't use `stg.?id` to test for existence. Bicep computes the resource ID from the declaration, so the ID is returned even when the resource doesn't exist.

## Next steps

- For the syntax to deploy a resource, see [Resource declaration in Bicep](resource-declaration.md).
- For patterns that handle resources that might not exist, and the failures those patterns don't handle, see [Handle optional resources and transient failures](./resilient-optional-resources.md).

