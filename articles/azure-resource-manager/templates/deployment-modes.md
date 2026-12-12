---
title: Deployment modes
description: Describes how to specify whether to use a complete or incremental deployment mode with Azure Resource Manager.
ms.topic: article
ms.custom: devx-track-arm-template
ms.date: 12/06/2026
---

# Azure Resource Manager deployment modes

When deploying your resources, you specify that the deployment is either an incremental update or a complete update. The difference between these two modes is how Resource Manager handles existing resources in the resource group that aren't in the template.

> [!IMPORTANT]
> Use [deployment stacks](../bicep/deployment-stacks.md) to perform resource deletions when using ARM templates or Bicep files, as the [complete mode](#complete-mode) will be gradually deprecated.

For both modes, Resource Manager tries to create all resources specified in the template. If the resource already exists in the resource group and its settings are unchanged, no operation is taken for that resource. If you change the property values for a resource, the resource is updated with those new values. If you try to update the location or type of an existing resource, the deployment fails with an error. Instead, deploy a new resource with the location or type that you need.

The default mode is incremental.

The deployment mode only controls what happens to resources that **aren't** in the template. It doesn't change how a resource that **is** in the template is updated. In both modes, a resource in the template is set to exactly what the template describes. The deployment doesn't merge your template with the resource's current settings: properties that you leave out of the template are typically reset to their default values, not preserved. For details and an example, see [Redeploying an existing resource replaces its configuration](#redeploying-an-existing-resource-replaces-its-configuration).

## Incremental mode

In incremental mode, Resource Manager **leaves unchanged** resources that exist in the resource group but aren't specified in the template. Resources in the template **are added** to the resource group.

> [!IMPORTANT]
> Complete mode is no longer recommended, as it can delete resources that you didn't intend to delete. If you need to delete resources that you remove from a Bicep file or ARM JSON template, use [deployment stacks](../bicep/deployment-stacks.md) instead.

### Redeploying an existing resource replaces its configuration

Incremental mode is incremental at the *resource* level, not at the *property* level. Keep these two cases separate:

| What's missing from the template | Result in incremental mode |
| --- | --- |
| A whole **resource** that exists in the resource group | The resource is left unchanged. It's not updated or deleted. |
| A **property** of a resource that *is* in the template | The resource is updated to match the template's complete definition. The omitted property is typically reset to the resource provider's default value. Its current value isn't preserved. |

When you redeploy an existing resource, Resource Manager doesn't apply only the values that you changed. It applies the complete resource definition from the template, and the resource is updated to match that definition. The resource definition in the template always represents the final state of the resource. It can't represent a partial update. Specify all non-default values for the resource, not just the ones you're updating.

For example, you deploy a storage account with the following resource definition:

```json
{
  "type": "Microsoft.Storage/storageAccounts",
  "apiVersion": "2025-06-01",
  "name": "examplestorage",
  "location": "eastus",
  "sku": {
    "name": "Standard_LRS"
  },
  "kind": "StorageV2",
  "tags": {
    "environment": "production"
  },
  "properties": {}
}
```

Later, someone adds a tag to the storage account outside of the template, for example in the Azure portal. The storage account now has these tags:

```json
{
  "tags": {
    "environment": "production",
    "costCenter": "1234"
  }
}
```

If you redeploy the original template, the tags in the template replace the existing tags. The `costCenter` tag isn't in the template, so it's removed, and the storage account has only the `environment` tag. To keep the tag, add it to the template before you redeploy. For more information, see [Apply tags with ARM templates](../management/tag-resources-templates.md). The same rule applies to resource properties: if someone changes a property outside of the template, such as a network rule or a security setting, and the template doesn't specify that property, the redeployment typically returns it to the provider's default value.

Resetting configuration doesn't delete the data that the resource holds. In the previous example, blobs in the storage account aren't deleted. Similarly, redeploying a database server doesn't delete rows in its databases. However, configuration that the provider stores as resource properties, such as network rules, tags, or security settings, can be reset.

Each resource type handles updates in its own way, so the exact behavior can vary. For some resource types, certain values that you omit are kept, for others the deployment fails, and for others the values are reset. Don't rely on provider-specific exceptions. Before you redeploy to existing resources, run the [what-if operation](./deploy-what-if.md) to see which properties are changed or removed.

### Child resources defined inline or separately

> [!WARNING]
> Some child resources can be defined either as a property of the parent resource or as a separate child resource. Two common examples are **subnets on virtual networks** and **site configuration values for web apps**. In these cases, you must handle incremental updates carefully.
>
> For subnets, the `subnets` array on the [Microsoft.Network/virtualNetworks](/azure/templates/microsoft.network/virtualnetworks) resource is part of the virtual network's configuration. If you redeploy a virtual network and its definition doesn't include the `subnets` array, the deployment tries to remove the existing subnets, even if those subnets are defined as separate [Microsoft.Network/virtualNetworks/subnets](/azure/templates/microsoft.network/virtualnetworks/subnets) resources or were created outside the template. If a subnet is in use, the deployment fails instead. To avoid this problem, specify the subnets through the `subnets` property of the virtual network instead of as separate child resources. As long as the subnets are defined on the virtual network, you can redeploy the virtual network and not lose the subnets.
>
> For site configuration values, the values are implemented in the child resource type `Microsoft.Web/sites/config`. If you redeploy the web app and specify an empty object for the site configuration values, the child resource isn't updated. However, if you provide new site configuration values, the child resource type is updated.

## Complete mode

> [!WARNING]
> Complete mode is not recommended. If you wish to perform deletes with Bicep or ARM template deployments, use [Deployment stacks](../bicep/deployment-stacks.md).

In complete mode, Resource Manager **deletes** resources that exist in the resource group but aren't specified in the template.

> [!NOTE]
> Always use the [what-if operation](./deploy-what-if.md) before deploying a template in complete mode. What-if shows you which resources will be created, deleted, or modified. Use what-if to avoid unintentionally deleting resources.

If your template includes a resource that isn't deployed because [condition](conditional-resource-deployment.md) evaluates to false, the result depends on which REST API version you use to deploy the template. If you use a version earlier than 2019-05-10, the resource **isn't deleted**. With 2019-05-10 or later, the resource **is deleted**. The latest versions of Azure PowerShell and Azure CLI delete the resource.

Be careful using complete mode with [copy loops](copy-resources.md). Any resources that aren't specified in the template after resolving the copy loop are deleted.

If you deploy to [more than one resource group in a template](./deploy-to-resource-group.md), resources in the resource group specified in the deployment operation are eligible to be deleted. Resources in the secondary resource groups aren't deleted.

There are some differences in how resource types handle complete mode deletions. Parent resources are automatically deleted when not in a template that's deployed in complete mode. Some child resources aren't automatically deleted when not in the template. However, these child resources are deleted if the parent resource is deleted.

For example, if your resource group contains a DNS zone (`Microsoft.Network/dnsZones` resource type) and a CNAME record (`Microsoft.Network/dnsZones/CNAME` resource type), the DNS zone is the parent resource for the CNAME record. If you deploy with complete mode and don't include the DNS zone in your template, the DNS zone and the CNAME record are both deleted. If you include the DNS zone in your template but don't include the CNAME record, the CNAME isn't deleted.

For a list of how resource types handle deletion, see [Deletion of Azure resources for complete mode deployments](./deployment-complete-mode-deletion.md).

If the resource group is [locked](../management/lock-resources.md), complete mode doesn't delete the resources.

> [!NOTE]
> Only root-level templates support the complete deployment mode. For [linked or nested templates](linked-templates.md), you must use incremental mode.
>
> [Subscription level deployments](deploy-to-subscription.md) don't support complete mode.
>
> Currently, the portal doesn't support complete mode.
>

## Example result

To illustrate the difference between incremental and complete modes, consider the following scenario.

**Resource Group** contains:

* Resource A
* Resource B
* Resource C

**Template** contains:

* Resource A
* Resource B
* Resource D

When deployed in **incremental** mode, the resource group has:

* Resource A
* Resource B
* Resource C
* Resource D

When deployed in **complete** mode, Resource C is deleted. The resource group has:

* Resource A
* Resource B
* Resource D

## Set deployment mode

To set the deployment mode when deploying with PowerShell, use the `Mode` parameter.

```azurepowershell-interactive
New-AzResourceGroupDeployment `
  -Mode Complete `
  -Name ExampleDeployment `
  -ResourceGroupName ExampleResourceGroup `
  -TemplateFile c:\MyTemplates\storage.json
```

To set the deployment mode when deploying with Azure CLI, use the `mode` parameter.

```azurecli-interactive
az deployment group create \
  --mode Complete \
  --name ExampleDeployment \
  --resource-group ExampleResourceGroup \
  --template-file storage.json
```

The following example shows a linked template set to incremental deployment mode:

```json
"resources": [
  {
    "type": "Microsoft.Resources/deployments",
    "apiVersion": "2025-04-01",
    "name": "linkedTemplate",
    "properties": {
      "mode": "Incremental",
          <nested-template-or-external-template>
    }
  }
]
```

## Next steps

* To learn about creating Resource Manager templates, see [Understand the structure and syntax of ARM templates](./syntax.md).
* To learn about deploying resources, see [Deploy resources with ARM templates and Azure PowerShell](deploy-powershell.md).
* To view the operations for a resource provider, see [Azure REST API](/rest/api/).

