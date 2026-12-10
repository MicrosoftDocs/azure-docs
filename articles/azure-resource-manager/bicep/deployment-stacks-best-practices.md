---
title: Best practices for deployment stacks
description: Learn how to name and tag Azure deployment stacks, including the name length limit, where a name must be unique, and how stack tags work.
ms.topic: best-practice
ms.custom: devx-track-azurecli, devx-track-azurepowershell, devx-track-bicep
ms.date: 12/07/2026
---

# Best practices for deployment stacks

This article recommends practices for naming and tagging [deployment stacks](./deployment-stacks.md).

## Name deployment stacks

Give each stack a short name that describes what it manages, such as the workload, the component, and the environment. For example, `contoso-web-prod` or `hub-network-eastus`. A descriptive name makes the stack easy to find in the Azure portal and in command output, and makes it clear which stack to update.

A deployment stack name follows these rules:

- It has 1 to 90 characters.
- It contains only letters, digits, hyphens (`-`), periods (`.`), underscores (`_`), and parentheses (`(` and `)`).
- It doesn't end with a period.
- It's unique within the resource group, subscription, or management group where you create the stack. It doesn't need to be globally unique.
- It isn't case-sensitive. For example, `App-Network` and `app-network` refer to the same stack.

A name that's longer than 90 characters, contains a character that isn't allowed, or ends with a period fails with the error code `DeploymentStackNameInvalid`. For the naming rules of other Azure resources, see [Naming rules and restrictions for Azure resources](../management/resource-name-rules.md#microsoftresources).

### Don't use a hash to make the name unique

Because a stack name only needs to be unique within its scope, you don't need a hash, such as a value from the [`uniqueString`](./bicep-functions-string.md#uniquestring) function, to make it unique. For example, you can create a stack named `app-network` in two resource groups and at subscription scope. A hashed name is hard to read and doesn't tell you what the stack manages.

If you create a stack with a name that already exists at the same scope, you update the existing stack.

### Keep other details out of the name

Don't add details such as the owner, the cost center, or the source repository to the stack name. Add them as [tags](#tag-deployment-stacks) on the stack, or add them to the stack description, which can have up to 4,096 characters. To set the description, use the `--description` parameter in Azure CLI or the `-Description` parameter in Azure PowerShell.

### Rename a deployment stack

You can't rename a deployment stack after you create it. To move resources to a stack with a different name, delete the existing stack and keep its resources by using `--action-on-unmanage detachAll` in Azure CLI or `-ActionOnUnmanage DetachAll` in Azure PowerShell. Then create a stack with the new name from the same Bicep file. Between the two steps, no stack manages the resources, and deny settings don't protect them.

## Tag deployment stacks

Deployment stacks support tags. Use them to record details about a stack, such as its owner, its environment, or the repository that holds its Bicep file.

Tags that you set on a stack apply only to the stack. The stack doesn't add them to the resources it manages. To tag those resources, set tags on the resources in your Bicep file. For more information, see [Apply tags with Bicep](../management/tag-resources-bicep.md).

Set stack tags when you create or update the stack:

# [Azure CLI](#tab/azure-cli)

```azurecli
az stack group create \
  --name 'contoso-web-prod' \
  --resource-group '<resource-group-name>' \
  --template-file '<bicep-file-name>' \
  --tags environment=prod owner=web-team \
  --action-on-unmanage 'detachAll' \
  --deny-settings-mode 'none'
```

# [Azure PowerShell](#tab/azure-powershell)

```azurepowershell
New-AzResourceGroupDeploymentStack `
  -Name "contoso-web-prod" `
  -ResourceGroupName "<resource-group-name>" `
  -TemplateFile "<bicep-file-name>" `
  -Tag @{ environment = "prod"; owner = "web-team" } `
  -ActionOnUnmanage "detachAll" `
  -DenySettingsMode "none"
```

---

An update replaces the stack's tags with the tags in the request. If you leave out `--tags` when you run `az stack group create`, `az stack sub create`, or `az stack mg create` for an existing stack, Azure CLI removes the stack's tags. A REST API request without `tags` also removes them. Azure PowerShell keeps the existing tags when you leave out `-Tag`. To keep tags with Azure CLI or the REST API, include them every time you update the stack.

To change a stack's tags, update the stack. The tag commands, such as `az tag update` and `Update-AzTag`, don't support deployment stacks and return the error code `HttpMethodIsNotSupported`.

## Related content

- [Create and deploy Azure deployment stacks in Bicep](./deployment-stacks.md)
- [Known issues for deployment stacks](./deployment-stacks-known-issues.md)
- [Naming rules and restrictions for Azure resources](../management/resource-name-rules.md)
- [Define your naming convention](/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming)
- [Define your tagging strategy](/azure/cloud-adoption-framework/ready/azure-best-practices/resource-tagging)
