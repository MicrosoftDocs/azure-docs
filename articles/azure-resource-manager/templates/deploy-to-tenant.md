---
title: Deploy resources to tenant
description: Describes how to deploy resources at the tenant scope in an Azure Resource Manager template.
ms.topic: how-to
ms.date: 08/06/2026
ms.custom:
  - devx-track-azurepowershell
  - devx-track-azurecli
  - devx-track-arm-template
  - sfi-ga-nochange
---

# Tenant deployments with ARM templates

As your organization matures, you might need to define and assign [policies](../../governance/policy/overview.md) or [Azure role-based access control (Azure RBAC)](../../role-based-access-control/overview.md) across your Microsoft Entra tenant. With tenant-level templates, you can declaratively apply policies and assign roles at a global level.

> [!TIP]
> [Bicep](../bicep/overview.md) is recommended since it offers the same capabilities as ARM templates, and the syntax is easier to use. To learn more, see [tenant deployments](../bicep/deploy-to-tenant.md).

## Supported resources

Not all resource types can be deployed to the tenant level. This section lists which resource types are supported.

For Azure role-based access control (Azure RBAC), use:

* [roleAssignments](/azure/templates/microsoft.authorization/roleassignments)

For nested templates that deploy to management groups, subscriptions, or resource groups, use:

* [deployments](/azure/templates/microsoft.resources/deployments)

For creating management groups, use:

* [managementGroups](/azure/templates/microsoft.management/managementgroups)

For creating subscriptions, use:

* [aliases](/azure/templates/microsoft.subscription/aliases)

For managing costs, use:

* [billingProfiles](/azure/templates/microsoft.billing/billingaccounts/billingprofiles)
* [billingRoleAssignments](/azure/templates/microsoft.billing/billingaccounts/billingroleassignments)
* [instructions](/azure/templates/microsoft.billing/billingaccounts/billingprofiles/instructions)
* [invoiceSections](/azure/templates/microsoft.billing/billingaccounts/billingprofiles/invoicesections)
* [policies](/azure/templates/microsoft.billing/billingaccounts/billingprofiles/policies)

For configuring the portal, use:

* [tenantConfigurations](/azure/templates/microsoft.portal/tenantconfigurations)

Built-in policy definitions are tenant-level resources, but you can't deploy custom policy definitions at the tenant. For an example of assigning a built-in policy definition to a resource, see a [`tenantResourceId` example](./template-functions-resource.md#tenantresourceid-example).

## Schema

The schema you use for tenant deployments is different than the schema for resource-group deployments.

For templates, use:

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-08-01/tenantDeploymentTemplate.json#",
  ...
}
```

The schema for a parameter file is the same for all deployment scopes. For parameter files, use:

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentParameters.json#",
  ...
}
```

## Required access

The deployment principal needs `Microsoft.Resources/deployments/*` at root scope (`/`) and permission to create the resources in the template. Owner isn't required.

- To create management groups, the principal needs `Microsoft.Management/managementGroups/write` and any permissions required for the parent group.
- To create role assignments, the principal also needs `Microsoft.Authorization/roleAssignments/write` at the assignment scope. [Contributor](../../role-based-access-control/built-in-roles/privileged.md#contributor) doesn't grant this action; add an appropriate role such as [Role Based Access Control Administrator](../../role-based-access-control/built-in-roles/privileged.md#role-based-access-control-administrator), subject to its assignment conditions.
- For nested deployments, the principal needs deployment and resource permissions at each target scope.

> [!WARNING]
> Roles assigned at `/` are inherited throughout the tenant, including all management groups and subscriptions. This scope differs from the tenant root management group. Prefer a lower scope when possible.

A Microsoft Entra Global Administrator doesn't automatically have Azure resource permissions. If elevation is needed to grant deployment access:

1. [Elevate access](../../role-based-access-control/elevate-access-global-admin.md) to obtain **User Access Administrator** at `/`.
1. [Assign the required Azure roles](../../role-based-access-control/role-assignments-portal.md) to the deployment principal.
1. As the same administrator, set **Access management for Azure resources** back to **No** before deactivating any Privileged Identity Management role.
1. After deployment, have an authorized administrator remove any temporary role assignments. Removing elevation doesn't remove those assignments.

## Deployment commands

The commands for tenant deployments are different than the commands for resource group deployments.

# [Azure CLI](#tab/azure-cli)

For the Azure CLI, use [`az deployment tenant create`](/cli/azure/deployment/tenant#az-deployment-tenant-create):

```azurecli-interactive
az deployment tenant create \
  --name demoTenantDeployment \
  --location WestUS \
  --template-uri "https://raw.githubusercontent.com/Azure/azure-quickstart-templates/master/tenant-deployments/new-mg/azuredeploy.json"
```

# [PowerShell](#tab/azure-powershell)

For Azure PowerShell, use [`New-AzTenantDeployment`](/powershell/module/az.resources/new-aztenantdeployment).

```azurepowershell-interactive
New-AzTenantDeployment `
  -Name demoTenantDeployment `
  -Location "West US" `
  -TemplateUri "https://raw.githubusercontent.com/Azure/azure-quickstart-templates/master/tenant-deployments/new-mg/azuredeploy.json"
```

---

For more information about deployment commands and options for deploying ARM templates, see:

* [Deploy resources with ARM templates and Azure portal](deploy-portal.md)
* [Deploy resources with ARM templates and Azure CLI](deploy-cli.md)
* [Deploy resources with ARM templates and Azure PowerShell](deploy-powershell.md)
* [Deploy resources with ARM templates and Azure Resource Manager REST API](deploy-rest.md)
* [Use a deployment button to deploy templates from GitHub repository](deploy-to-azure-button.md)
* [Deploy ARM templates from Cloud Shell](deploy-cloud-shell.md)

## Deployment location and name

For tenant-level deployments, you must provide a location for the deployment. The location of the deployment is separate from the location of the resources you deploy. The deployment location specifies where to store deployment data. [Subscription](deploy-to-subscription.md) and [management group](deploy-to-management-group.md) deployments also require a location. For [resource group](deploy-to-resource-group.md) deployments, the location of the resource group is used to store the deployment data.

You can provide a name for the deployment, or use the default deployment name. The default name is the name of the template file. For example, deploying a template named _azuredeploy.json_ creates a default deployment name of **azuredeploy**.

For each deployment name, the location is immutable. You can't create a deployment in one location when there's an existing deployment with the same name in a different location. For example, if you create a tenant deployment with the name **deployment1** in **centralus**, you can't later create another deployment with the name **deployment1** but a location of **westus**. If you get the error code `InvalidDeploymentLocation`, either use a different name or the same location as the previous deployment for that name.

## Deployment scopes

When deploying to a tenant, you can deploy resources to:

* The tenant
* Management groups within the tenant
* Subscriptions
* Resource groups

[!INCLUDE [Scope transitions](../../../includes/resource-manager-scope-transition.md)]

An [extension resource](scope-extension-resources.md) can be scoped to a target that's  different than the deployment target.

The user deploying the template must have access to the specified scope.

This section shows how to specify different scopes. You can combine these different scopes in one template.

### Scope to tenant

Resources defined within the **resources** section of the template are applied to the tenant:

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-08-01/tenantDeploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "resources": [
    tenant-resources
  ],
  "outputs": {}
}
```

### Scope to management group

To target a management group within the tenant, add a nested deployment and specify the `scope` property. Set the `scope` property to the fully qualified resource ID of the management group. Use the [`tenantResourceId()`](template-functions-resource.md#tenantresourceid) function to construct the ID in the `/providers/Microsoft.Management/managementGroups/<mg-name>` format.

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-08-01/tenantDeploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "mgName": {
      "type": "string"
    }
  },
  "variables": {
    "mgId": "[tenantResourceId('Microsoft.Management/managementGroups', parameters('mgName'))]"
  },
  "resources": [
    {
      "type": "Microsoft.Resources/deployments",
      "apiVersion": "2025-04-01",
      "name": "nestedMG",
      "scope": "[variables('mgId')]",
      "location": "eastus",
      "properties": {
        "mode": "Incremental",
        "template": {
          management-group-resources
        }
      }
    }
  ],
  "outputs": {}
}
```

### Scope to subscription

You can also target subscriptions within the tenant. The user deploying the template must have access to the specified scope.

To target a subscription within the tenant, use a nested deployment and the `subscriptionId` property:

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-08-01/tenantDeploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "resources": [
    {
      "type": "Microsoft.Resources/deployments",
      "apiVersion": "2025-04-01",
      "name": "nestedSub",
      "location": "westus2",
      "subscriptionId": "00000000-0000-0000-0000-000000000000",
      "properties": {
        "mode": "Incremental",
        "template": {
          "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
          "contentVersion": "1.0.0.0",
          "resources": [
            {
              subscription-resources
            }
          ]
        }
      }
    }
  ]
}
```

### Scope to resource group

You can also target resource groups within the tenant. The user deploying the template must have access to the specified scope.

To target a resource group within the tenant, use a nested deployment. Set the `subscriptionId` and `resourceGroup` properties. Don't set a location for the nested deployment because it's deployed in the location of the resource group:

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-08-01/tenantDeploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "resources": [
    {
      "type": "Microsoft.Resources/deployments",
      "apiVersion": "2025-04-01",
      "name": "nestedRGDeploy",
      "subscriptionId": "00000000-0000-0000-0000-000000000000",
      "resourceGroup": "demoResourceGroup",
      "properties": {
        "mode": "Incremental",
        "template": {
          "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
          "contentVersion": "1.0.0.0",
          "resources": [
            {
              resource-group-resources
            }
          ]
        }
      }
    }
  ]
}
```

## Create management group

The following template creates a management group.

:::code language="json" source="~/quickstart-templates/tenant-deployments/new-mg/azuredeploy.json":::

If your account doesn't have permission to deploy to the tenant, you can still create management groups by deploying to another scope. For more information, see [management group](deploy-to-management-group.md#management-group).

## Assign role

The following template assigns a role at the tenant scope.

> [!WARNING]
> This example defaults to **Owner at `/`**, not Contributor on a resource group. The assignment is inherited throughout the tenant. Use it only when that level of access is intended, or supply a different role definition GUID and use a narrower deployment scope.

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-08-01/tenantDeploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "principalId": {
      "type": "string",
      "metadata": {
        "description": "Object ID of the principal that receives the role at tenant root scope (/)."
      }
    },
    "roleDefinitionId": {
      "type": "string",
      "defaultValue": "8e3af657-a8ff-443c-a75c-2fe8c4bcb635",
      "metadata": {
        "description": "Built-in role definition GUID for the tenant-wide assignment. Defaults to Owner."
      }
    }
  },
  "variables": {
    "roleAssignmentName": "[guid('/', parameters('principalId'), parameters('roleDefinitionId'))]"
  },
  "resources": [
    {
      "type": "Microsoft.Authorization/roleAssignments",
      "apiVersion": "2022-04-01",
      "name": "[variables('roleAssignmentName')]",
      "properties": {
        "roleDefinitionId": "[tenantResourceId('Microsoft.Authorization/roleDefinitions', parameters('roleDefinitionId'))]",
        "principalId": "[parameters('principalId')]"
      }
    }
  ]
}
```

## Next steps

- To learn about assigning roles, see how to [assign Azure roles using Azure Resource Manager templates](../../role-based-access-control/role-assignments-template.md).
- You can also deploy templates at the [subscription](deploy-to-subscription.md) or [management-group](deploy-to-management-group.md) level.
