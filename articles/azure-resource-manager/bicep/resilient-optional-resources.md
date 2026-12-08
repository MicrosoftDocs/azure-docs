---
title: Handle optional resources and transient failures in Bicep
description: Choose between conditions, existing-resource checks, safe dereference, null assertions, and retries in Bicep, and learn which failures each pattern handles.
ms.topic: concept-article
ms.custom: devx-track-bicep
ms.date: 12/07/2026
---

# Handle optional resources and transient failures in Bicep

Bicep has several features for values or resources that might not be available during a deployment. Some features change how Azure Resource Manager (ARM) deploys a resource. Others only change what the Bicep compiler checks. This article explains how these features work together and which failures each feature handles.

| Situation | Use | What it handles | What still fails |
| --- | --- | --- | --- |
| You decide whether to deploy a resource. | [`if` condition](./conditional-resource-deployment.md) | ARM skips the resource when the condition is `false`. | Runtime property access on a skipped resource, unless the access is guarded. |
| A resource that you reference might not exist. | [`@nullIfNotFound()`](./resource-declaration.md#nullifnotfound) on an [existing resource](./existing-resource.md) | A `404 Not Found` response makes the resource evaluate to `null`. | Authorization failures and other errors. Using the resource to drive an `if` condition. |
| A resource that you deploy might already exist. | [`@onlyIfNotExists()`](./resource-declaration.md#onlyifnotexists), [`this.exists()`, or `this.existingResource()`](./bicep-functions-resource.md#the-this-namespace) | Skips creation, or bases property values on the current resource. | Property drift on a resource that `@onlyIfNotExists()` skips. |
| A value might be `null` or a property might be missing. | [Safe dereference (`.?`, `[?]`)](./operator-safe-dereference.md) and the [coalesce operator (`??`)](./operators-logical.md#coalesce-) | Returns `null` instead of failing, and then substitutes a fallback. | Values that aren't `null`, such as `false`, `0`, and `''`. |
| You know that a value isn't `null`, but the compiler doesn't. | [Null-forgiving operator (`!`)](./operator-null-forgiving.md) | Removes the compiler's nullable warning. | Everything. `!` adds no runtime check. |
| A resource deployment fails with a known transient error code. | [`@retryOn()`](./resource-declaration.md#retryon) | Retries that resource when it fails with a listed error code. | Unlisted error codes, exhausted retries, and failures that occur before ARM deploys the resource. |

## Know which values can be null

A conditional resource, or an existing resource with `@nullIfNotFound()`, has a nullable type such as `Microsoft.Storage/storageAccounts | null`. The compiler treats properties of these resources in two different ways:

- **Compile-time properties**: `id`, `name`, `type`, and `apiVersion` are calculated from the declaration. They're never `null`, and the compiler doesn't warn when you use them. For example, `sharedWorkspace.id` returns the calculated resource ID even when the workspace doesn't exist, so `sharedWorkspace.?id ?? ''` never uses the fallback.
- **Runtime properties**: Properties such as `location`, `sku`, `tags`, and `properties` are read from the resource during deployment. Direct access produces warning [BCP318](./diagnostics/bcp318.md). If the resource is `null` during deployment, direct access fails the deployment.

To test whether a resource exists, compare the resource itself to `null`, for example `sharedWorkspace != null`. Don't compare a compile-time property such as `id` to `null`.

## Compare null-handling operators

The operators in the following table look similar but behave differently during deployment. In the examples, `res` is a conditional resource or a resource with `@nullIfNotFound()`.

| Expression | Compiler checks | If `res` is `null` during deployment | Use when |
| --- | --- | --- | --- |
| `res.properties.x` | Warning BCP318 | The deployment fails. | Never on a nullable resource. Use one of the other forms. |
| `res.?properties.x` | No warning. The result is nullable. | Returns `null`. | A `null` result is acceptable. |
| `res.?properties.x ?? 'fallback'` | No warning | Returns `'fallback'`. | You need a non-null value. |
| `cond ? res!.properties.x : 'fallback'` | No warning | Returns `'fallback'`, because ARM evaluates only the selected branch. | The resource's own condition, or a `res != null` test, guards the access. |
| `res!.properties.x` | No warning | The deployment fails. | Only when another rule guarantees that `res` isn't `null`. |

The null-forgiving operator emits the same ARM expression as unguarded access. It removes the warning, but it doesn't prevent the runtime failure.

## Pattern: reference a resource that might not exist

By default, a deployment fails with a `NotFound` error when an `existing` resource doesn't exist. To continue without the resource, add [`@nullIfNotFound()`](./resource-declaration.md#nullifnotfound). Then check for `null` before you use the resource's runtime properties or pass its ID to another resource.

The following example passes a shared Log Analytics workspace ID to a module only when the workspace exists. The `monitoring.bicep` module declares a `workspaceId` string parameter and treats an empty string as "no workspace":

```bicep
param sharedWorkspaceName string = 'central-log-analytics'

@nullIfNotFound()
resource sharedWorkspace 'Microsoft.OperationalInsights/workspaces@2025-02-01' existing = {
  name: sharedWorkspaceName
}

var workspaceFound = sharedWorkspace != null

module monitoring 'monitoring.bicep' = {
  params: {
    // The id property is calculated from the name, so test existence first.
    workspaceId: workspaceFound ? sharedWorkspace.id : ''
  }
}

output workspaceFound bool = workspaceFound
output workspaceCustomerId string = sharedWorkspace.?properties.customerId ?? ''
```

This pattern handles the following cases:

- **The workspace exists**: `workspaceFound` is `true`, and the module receives the workspace ID.
- **The workspace doesn't exist**: ARM receives `404 Not Found`, `sharedWorkspace` evaluates to `null`, and the module receives `''`.

The following cases still fail:

- **Other read errors**: Only `404 Not Found` produces `null`. The deployment still fails if ARM can't read the resource for another reason, such as missing authorization.
- **Conditions that depend on existence**: You can't use `sharedWorkspace != null` in an `if` condition or a resource name. These values must be calculated at the start of the deployment, so the compiler reports error [BCP177](./bicep-core-diagnostics.md#BCP177). To pass the decision into a deployment, use a parameter. To create a resource only when it's missing, see [Create a resource only if it's missing](#pattern-create-a-resource-only-if-its-missing).
- **Unchecked IDs**: If you pass `sharedWorkspace.id` without checking for `null`, the consumer receives the ID of a resource that doesn't exist. The consuming resource might fail when it uses that ID.

## Pattern: consume a conditional resource

When a condition is `false`, ARM doesn't deploy the resource, and the resource evaluates to `null`. Use safe dereference with a fallback, or guard the access with the same condition:

```bicep
param deployZone bool
param zoneName string = 'contoso.example'

resource zone 'Microsoft.Network/dnsZones@2023-07-01-preview' = if (deployZone) {
  name: zoneName
  location: 'global'
}

// Returns [] when the zone isn't deployed.
output nameServers array = zone.?properties.nameServers ?? []

// Evaluates zone!.properties only when the zone is deployed.
output nameServersGuarded array = deployZone ? zone!.properties.nameServers : []
```

Both outputs return an empty array when `deployZone` is `false`. If you write `zone!.properties.nameServers` without the `deployZone ?` guard, the template compiles without a warning, but the deployment fails when `deployZone` is `false`. Conditions don't cascade to child resources, so apply the same condition to each dependent resource. For more information, see [Conditional deployments](./conditional-resource-deployment.md).

## Pattern: create a resource only if it's missing

Use these features when the resource that you declare might already exist:

- **[`@onlyIfNotExists()`](./resource-declaration.md#onlyifnotexists)**: ARM creates the resource only when no resource with the same ID exists. If the resource exists, ARM doesn't change it. Template property values aren't applied to an existing resource.
- **[`this.exists()`](./bicep-functions-resource.md#exists) and [`this.existingResource()`](./bicep-functions-resource.md#existingresource)**: Inside a resource body, these functions read the current state of the resource that you're deploying. You can base property values on that state.

The following example keeps the current access tier when the storage account exists, and it uses `Cool` for a new account:

```bicep
param location string = resourceGroup().location
param storageAccountName string

resource storage 'Microsoft.Storage/storageAccounts@2025-06-01' = {
  name: storageAccountName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    // Keep the current tier on redeployment; use Cool only for a new account.
    accessTier: this.existingResource().?properties.accessTier ?? 'Cool'
  }
}
```

## Pattern: retry transient resource failures

Some failures resolve after a short delay. For example, a role assignment for a newly created principal can fail with `PrincipalNotFound` while the principal replicates. First, use settings that avoid the delay where they're available. For role assignments, setting `principalType` tells Azure RBAC to skip the directory lookup that causes this error. When you can't set `principalType`, for example because the principal is passed in and its type isn't known, use [`@retryOn()`](./resource-declaration.md#retryon) to retry the known transient error code:

```bicep
@description('Object ID of a user, group, or service principal that might have been created recently.')
param principalId string

var readerRoleId = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'acdd72a7-3385-48ef-bd42-f606fba81ae7')

@retryOn(['PrincipalNotFound'], 5)
resource readerAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(resourceGroup().id, principalId, readerRoleId)
  properties: {
    principalId: principalId
    roleDefinitionId: readerRoleId
  }
}
```

The following failures still stop the deployment:

- **Unlisted errors**: ARM retries only the error codes that you list on the decorated resource.
- **Exhausted retries**: ARM stops after the number of retries that you specify, or at its service retry limit if that's lower.
- **Failures in other resources**: The decorator doesn't retry dependent resources or modules.
- **Earlier failures**: Retries don't apply to compilation, template validation, or preflight failures that occur before ARM deploys the resource.

ARM determines the delay between attempts, for example from a `Retry-After` header that the resource provider returns. When retries are exhausted, the deployment fails with the last error. In a `for` loop, ARM applies the retry settings to each resource instance, including loops that use `@batchSize()`.

List only error codes that are known to be transient for the resource. Retrying a configuration error makes a deployment take longer before it fails. For syntax, see [retryOn](./resource-declaration.md#retryon).

## Version requirements

The decorators and functions in this article require the following Bicep versions. With the recommended version, each feature causes Bicep to emit an ARM template with [`languageVersion` 2.0](../templates/syntax.md#languageversion-20).

| Feature | Available without an experimental flag | Emits `languageVersion` 2.0 |
| --- | --- | --- |
| `@onlyIfNotExists()` | 0.38.3 | 0.38.3 |
| `@nullIfNotFound()`, `this.exists()`, `this.existingResource()` | 0.44.1 | 0.48.1 |
| `@retryOn()` | 0.45.6 | 0.45.6 |

Bicep versions 0.44.1 through 0.47.x emit `languageVersion` `2.1-experimental` for `@nullIfNotFound()`, `this.exists()`, and `this.existingResource()`. Use version 0.48.1 or later for these features.

## Validate both branches

Bicep warnings show where a value might be `null`. Warnings can't show whether a resource exists in a target environment, or whether an error is transient. Before you depend on one of these patterns:

- **Test every branch**: Run a [what-if operation](./deploy-what-if.md) or a deployment with each relevant parameter value, for example both values of a condition.
- **Test existence**: Deploy into one environment where the referenced resource exists and one where it doesn't.
- **Check the deployment operations**: Confirm that retries and the final error code are what you expect. Retries can make a failing deployment take longer before it reports an error.

## Related content

- [Conditional deployments](./conditional-resource-deployment.md)
- [Reference existing resources](./existing-resource.md)
- [Safe-dereference operator](./operator-safe-dereference.md)
- [Null-forgiving operator](./operator-null-forgiving.md)
- [Resource decorators](./resource-declaration.md#use-decorators)
