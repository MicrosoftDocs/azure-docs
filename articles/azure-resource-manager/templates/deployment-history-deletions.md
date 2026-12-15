---
title: Deployment history deletions
description: Describes how Azure Resource Manager automatically deletes deployments from the deployment history. Deployments are deleted when the history is close to exceeding the limit of 800.
ms.topic: article
ms.date: 12/06/2026
ms.custom: devx-track-azurecli, devx-track-arm-template
---

# Automatic deletions from deployment history

When you deploy resources to Azure, the deployment details are recorded in the deployment history at the scope where the deployment occurs. Each scope, whether it's a [resource group](./deploy-to-resource-group.md), [subscription](./deploy-to-subscription.md), [management group](./deploy-to-management-group.md), or [tenant](./deploy-to-tenant.md), can store up to **800 deployments** in its history. The 800 limit is a hard limit: a deployment that would exceed it fails.

To keep you below that limit, Azure Resource Manager **automatically deletes the oldest deployments** from the history before the limit is reached. This automatic cleanup process was implemented on **August 6, 2020**.

> [!NOTE]
> Deleting a deployment from the history only removes the deployment record: its template, parameters, outputs, and operation details. It doesn't delete, change, or roll back any of the resources that the deployment created or updated. Because the record is removed, you can no longer view that deployment's details.

## Overview of automatic deployment history deletions

Two thresholds control the cleanup, and both are below the 800 limit:

| Threshold | What happens |
| --- | --- |
| More than **700** deployments | Resource Manager starts deleting deployments from the history, oldest first. |
| **600** deployments | Resource Manager stops deleting. The cleanup reduces the history to 600 so that there's room for new deployments before the next cleanup. |
| **800** deployments | Hard limit. A deployment that would exceed it fails with a [deployment quota error](../troubleshooting/deployment-quota-exceeded.md). |

:::image type="content" border="false" source="./media/deployment-history-deletions/deployment-history.png" alt-text="Diagram of deployment history deletion.":::

Deployments, [what-if operations](./deploy-what-if.md), and validation requests trigger the cleanup. The cleanup runs asynchronously, separately from the operation that triggered it, so the history can briefly stay above 700. Your history can reach 800 only if the cleanup can't run or can't keep up. For example:

- The identity that runs the deployment doesn't have permission to delete deployments. See [Permissions required for automatic deletions](#permissions-required-for-automatic-deletions).
- A `CanNotDelete` lock prevents deletions. See [Handling resource locks](#handling-resource-locks).
- You [opted out of automatic deletions](#opting-out-of-automatic-deletions).
- Many deployments run concurrently, and new records are added faster than the cleanup removes old ones.

> [!IMPORTANT]
> If your scope is already at the 800 limit, your next deployment fails with an error. The failed attempt triggers the automatic deletion process. If the cleanup can run, retry your deployment after a short wait. If it fails again, fix the cause from the preceding list or [delete deployments from the history manually](../troubleshooting/deployment-quota-exceeded.md).

When you give a deployment the same name as one in the history, you reset its place in the history. The deployment moves to the most recent place in the history. You also reset a deployment's place when you [roll back to that deployment](rollback-on-error.md) after an error.

## Permissions required for automatic deletions

The deletions are requested under the identity that started the deployment: a user, service principal, or managed identity. To delete deployments, that identity must have access to the **Microsoft.Resources/deployments/delete** action at the deployment scope. If the identity doesn't have the required permissions, deployments aren't deleted from the history.

Automatic deletion is attempted again during the next deployment, what-if operation, or validation request, so cleanup resumes after an identity with the required permission runs one of these operations.

## Handling resource locks

If you have a [CanNotDelete lock](../management/lock-resources.md) on a resource group or a subscription, the deployments for that scope can't be automatically deleted. To enable automatic cleanup of the deployment history, you need to remove the lock.

To delete a resource group lock, run the following commands:

### [PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
$lockId = (Get-AzResourceLock -ResourceGroupName lockedRG).LockId
Remove-AzResourceLock -LockId $lockId
```

### [Azure CLI](#tab/azure-cli)

```azurecli-interactive
lockid=$(az lock show --resource-group lockedRG --name deleteLock --output tsv --query id)
az lock delete --ids $lockid
```

### [REST](#tab/rest)

```rest
DELETE https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Authorization/locks/{lockName}?api-version=2016-09-01
```

---

## Opting out of automatic deletions

You can opt out of automatic deletion to manually manage your deployment history. **Use this option cautiously**, as the **800-deployment limit** remains enforced, and exceeding it causes deployment failures.

> [!IMPORTANT]
> Opting out is available only for subscription scopes, as it's controlled by the subscription-level `Microsoft.Resources/DisableDeploymentGrooming` feature flag. You can't opt out for only a particular resource group. For tenant or management group scopes, open a [support ticket](./overview.md#get-support) to disable automatic deletion.

To disable automatic deletion at the subscription scope (affects all resource groups within it):

### [PowerShell](#tab/azure-powershell)

For PowerShell, use [Register-AzProviderFeature](/powershell/module/az.resources/Register-AzProviderFeature).

```azurepowershell-interactive
Register-AzProviderFeature -ProviderNamespace Microsoft.Resources -FeatureName DisableDeploymentGrooming
```

To see the current status of your subscription, use:

```azurepowershell-interactive
Get-AzProviderFeature -ProviderNamespace Microsoft.Resources -FeatureName DisableDeploymentGrooming
```

To reenable automatic deletions, use Azure REST API or Azure CLI.

### [Azure CLI](#tab/azure-cli)

For Azure CLI, use [az feature register](/cli/azure/feature#az-feature-register).

```azurecli-interactive
az feature register --namespace Microsoft.Resources --name DisableDeploymentGrooming
```

To see the current status of your subscription, use:

```azurecli-interactive
az feature show --namespace Microsoft.Resources --name DisableDeploymentGrooming
```

To reenable automatic deletions, use [az feature unregister](/cli/azure/feature#az-feature-unregister).

```azurecli-interactive
az feature unregister --namespace Microsoft.Resources --name DisableDeploymentGrooming
```

### [REST](#tab/rest)

For REST API, use [Features - Register](/rest/api/resources/features/register).

```rest
POST https://management.azure.com/subscriptions/{subscriptionId}/providers/Microsoft.Features/providers/Microsoft.Resources/features/DisableDeploymentGrooming/register?api-version=2015-12-01
```

To see the current status of your subscription, use:

```rest
GET https://management.azure.com/subscriptions/{subscriptionId}/providers/Microsoft.Features/providers/Microsoft.Resources/features/DisableDeploymentGrooming/register?api-version=2015-12-01
```

To reenable automatic deletions, use [Features - Unregister](/rest/api/resources/features/unregister)

```rest
POST https://management.azure.com/subscriptions/{subscriptionId}/providers/Microsoft.Features/providers/Microsoft.Resources/features/DisableDeploymentGrooming/unregister?api-version=2015-12-01
```

---

## Next steps

* To learn about viewing the deployment history, see [View deployment history with Azure Resource Manager](deployment-history.md).

