---
title: Roll back on error to successful deployment
description: Specify that a failed deployment should roll back to a successful deployment.
ms.topic: how-to
ms.date: 12/06/2026
ms.custom: devx-track-azurecli
---

# Rollback on error to successful deployment

When a deployment fails, Resource Manager can automatically redeploy an earlier, successful deployment from the deployment history of the resource group. You can specify either a particular earlier deployment or the last successful deployment.

> [!IMPORTANT]
> Roll back on error is no longer recommended. It isn't a transactional undo of the failed deployment, and it can produce results that are hard to predict:
>
> - With the last successful deployment option, Resource Manager can pick a deployment that you didn't intend, such as a nested deployment, a deployment created by Azure Policy, or a deployment that another person or pipeline ran in the same resource group.
> - The rollback reruns an earlier deployment as it was originally submitted. It doesn't reverse the changes that the failed deployment made, and it doesn't restore data.
> - The rollback depends on the earlier deployment still being in the deployment history, and on any linked template or parameter files still being available.
>
> Instead, fix the problem and deploy again, or redeploy a known-good version of your template from source control. For more information, see [Recommended alternatives](#recommended-alternatives).

## Recommended alternatives

- **Fix forward.** Correct the template or parameter values that caused the failure, and deploy again. Use the [what-if operation](./deploy-what-if.md) to preview the changes first. Resources that were already deployed successfully aren't changed unless their definitions change.
- **Redeploy a known-good version.** Keep your templates and parameter files in source control, or publish them as versioned [template specs](./template-specs.md). To return to an earlier state, deploy the known-good version yourself. You choose exactly what's deployed, and the result doesn't depend on deployment history.
- **Use deployment stacks.** To manage the lifecycle of a set of resources, including deleting resources that you remove from the template, use [deployment stacks](../bicep/deployment-stacks.md).

## How the redeployment works

When you set the rollback option (the `onErrorDeployment` property) and the deployment fails, Resource Manager:

1. Finds the earlier deployment in the deployment history of the resource group:
    - With the `LastSuccessful` type, it uses the most recent deployment in the resource group's history that succeeded. Resource Manager doesn't check who started that deployment or what it deployed.
    - With the `SpecificDeployment` type, it uses the deployment that you name in `deploymentName`. That deployment must have succeeded.
1. Starts a new deployment that uses the same template, parameter values, and [deployment mode](./deployment-modes.md) as the earlier deployment. You can't change the template, the parameters, or the mode.

The `onErrorDeployment` property of the failed deployment shows the name of the deployment that was used for the rollback and the provisioning state of the rollback.

## Considerations for redeploying

If you use this feature despite the recommendation, consider these details:

- **The last successful deployment might not be the one you expect.** Every deployment recorded in the resource group's history counts, including nested deployments that target the resource group, deployments that Azure Policy creates for `deployIfNotExists` policies, and deployments from other people, pipelines, or the Azure portal. If you use rollback on error, specify a particular deployment instead of the last successful one.
- **The earlier deployment is rerun as it was submitted.** The deployment uses the earlier deployment's parameter values and deployment mode. If the earlier deployment used complete mode, resources in the resource group that aren't in its template are deleted, including resources that the failed deployment created.
- **Linked files are downloaded again.** If the earlier deployment used a linked template (`templateLink`) or a parameters file (`parametersLink`), Resource Manager downloads the file from the same URI again. If the file changed since the earlier deployment, the rollback uses the new content. If the file is no longer available, for example because a SAS token expired, the rollback fails.
- **It isn't a transactional undo.** The redeployment only affects resource configuration. It doesn't remove resources that the failed deployment created, unless the earlier deployment used complete mode. It doesn't restore data or revert data-plane changes, such as blobs, files, or database rows that were deleted or changed.
- **Resource configuration is reset.** Resources in the earlier deployment are redeployed with their full definitions. Properties that were changed outside of the earlier template are reset. For more information, see [Redeploying an existing resource replaces its configuration](./deployment-modes.md#redeploying-an-existing-resource-replaces-its-configuration).
- **The earlier deployment must still be in the deployment history.** Resource Manager [automatically deletes deployments from the history](./deployment-history-deletions.md) as the history approaches its limit, and you can delete deployments yourself. If the deployment you want to roll back to is removed, the rollback can't use it.
- You can use this feature only with resource group deployments. It doesn't support subscription, management group, or tenant level deployments. For more information about subscription level deployment, see [Create resource groups and resources at the subscription level](./deploy-to-subscription.md).
- You can only use this option with root level deployments. Deployments from a nested template aren't available for redeployment.

To use this option, your deployments must have unique names in the deployment history. It's only with unique names that a specific deployment can be identified. If you don't have unique names, a failed deployment might overwrite a successful deployment in the history.

If you specify an earlier deployment that doesn't exist in the deployment history, the rollback returns an error.

## PowerShell

To redeploy the last successful deployment, add the `-RollbackToLastDeployment` parameter as a flag.

```azurepowershell-interactive
New-AzResourceGroupDeployment -Name ExampleDeployment02 `
  -ResourceGroupName $resourceGroupName `
  -TemplateFile c:\MyTemplates\azuredeploy.json `
  -RollbackToLastDeployment
```

To redeploy a specific deployment, use the `-RollBackDeploymentName` parameter and provide the name of the deployment. The specified deployment must have succeeded.

```azurepowershell-interactive
New-AzResourceGroupDeployment -Name ExampleDeployment02 `
  -ResourceGroupName $resourceGroupName `
  -TemplateFile c:\MyTemplates\azuredeploy.json `
  -RollBackDeploymentName ExampleDeployment01
```

## Azure CLI

To redeploy the last successful deployment, add the `--rollback-on-error` parameter as a flag.

```azurecli-interactive
az deployment group create \
  --name ExampleDeployment \
  --resource-group ExampleGroup \
  --template-file storage.json \
  --parameters storageAccountType=Standard_GRS \
  --rollback-on-error
```

To redeploy a specific deployment, use the `--rollback-on-error` parameter and provide the name of the deployment. The specified deployment must have succeeded.

```azurecli-interactive
az deployment group create \
  --name ExampleDeployment02 \
  --resource-group ExampleGroup \
  --template-file storage.json \
  --parameters storageAccountType=Standard_GRS \
  --rollback-on-error ExampleDeployment01
```

## REST API

To redeploy the last successful deployment if the current deployment fails, use:

```json
{
  "properties": {
    "templateLink": {
      "uri": "http://mystorageaccount.blob.core.windows.net/templates/template.json",
      "contentVersion": "1.0.0.0"
    },
    "mode": "Incremental",
    "parametersLink": {
      "uri": "http://mystorageaccount.blob.core.windows.net/templates/parameters.json",
      "contentVersion": "1.0.0.0"
    },
    "onErrorDeployment": {
      "type": "LastSuccessful"
    }
  }
}
```

To redeploy a specific deployment if the current deployment fails, use:

```json
{
  "properties": {
    "templateLink": {
      "uri": "http://mystorageaccount.blob.core.windows.net/templates/template.json",
      "contentVersion": "1.0.0.0"
    },
    "mode": "Incremental",
    "parametersLink": {
      "uri": "http://mystorageaccount.blob.core.windows.net/templates/parameters.json",
      "contentVersion": "1.0.0.0"
    },
    "onErrorDeployment": {
      "type": "SpecificDeployment",
      "deploymentName": "<deploymentname>"
    }
  }
}
```

The specified deployment must have succeeded.

## Next steps

- To understand complete and incremental modes, see [Azure Resource Manager deployment modes](deployment-modes.md).
- To understand how to define parameters in your template, see [Understand the structure and syntax of Azure Resource Manager templates](./syntax.md).
