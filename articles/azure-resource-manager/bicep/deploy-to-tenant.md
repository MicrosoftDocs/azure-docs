---
title: Use Bicep to deploy resources to tenant
description: Describes how to deploy resources at the tenant scope in a Bicep file.
ms.topic: how-to
ms.date: 06/26/2026
ms.custom:
  - devx-track-bicep
  - sfi-ga-nochange
---

# Tenant deployments with Bicep file

As your organization matures, you may need to define and assign [policies](../../governance/policy/overview.md) or [Azure role-based access control (Azure RBAC)](../../role-based-access-control/overview.md) across your Microsoft Entra tenant. With tenant level templates, you can declaratively apply policies and assign roles at a global level.

**What you'll learn:**

- How to deploy resources at the tenant scope
- Required permissions and setup steps
- Deployment commands for tenant-level resources
- Examples for creating management groups and role assignments

## Supported resources

Not all resource types can be deployed to the tenant level. This section lists which resource types are supported.

For Azure role-based access control (Azure RBAC), use:

- [roleAssignments](/azure/templates/microsoft.authorization/roleassignments)

For nested templates that deploy to management groups, subscriptions, or resource groups, use:

- [deployments](/azure/templates/microsoft.resources/deployments)

For creating management groups, use:

- [managementGroups](/azure/templates/microsoft.management/managementgroups)

For creating subscriptions, use:

- [aliases](/azure/templates/microsoft.subscription/aliases)

For managing costs, use:

- [billingProfiles](/azure/templates/microsoft.billing/billingaccounts/billingprofiles)
- [billingRoleAssignments](/azure/templates/microsoft.billing/billingaccounts/billingroleassignments)
- [instructions](/azure/templates/microsoft.billing/billingaccounts/billingprofiles/instructions)
- [invoiceSections](/azure/templates/microsoft.billing/billingaccounts/billingprofiles/invoicesections)
- [policies](/azure/templates/microsoft.billing/billingaccounts/billingprofiles/policies)

For configuring the portal, use:

- [tenantConfigurations](/azure/templates/microsoft.portal/tenantconfigurations)

Built-in policy definitions are tenant-level resources, but you can't deploy custom policy definitions at the tenant. For an example of assigning a built-in policy definition to a resource, see [tenantResourceId example](./bicep-functions-resource.md#tenantresourceid).

## Set scope

To set the scope to tenant, use:

```bicep
targetScope = 'tenant'
```

## Required access

The deployment principal needs `Microsoft.Resources/deployments/*` at root scope (`/`) and permission to create the resources in the template. Owner isn't required.

- To create management groups, the principal needs `Microsoft.Management/managementGroups/write` and any permissions required for the parent group.
- To create role assignments, the principal also needs `Microsoft.Authorization/roleAssignments/write` at the assignment scope. [Contributor](../../role-based-access-control/built-in-roles/privileged.md#contributor) doesn't grant this action; add an appropriate role such as [Role Based Access Control Administrator](../../role-based-access-control/built-in-roles/privileged.md#role-based-access-control-administrator), subject to its assignment conditions.
- For modules, the principal needs deployment and resource permissions at each target scope.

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

For Azure CLI, use [az deployment tenant create](/cli/azure/deployment/tenant#az-deployment-tenant-create):

```azurecli-interactive
az deployment tenant create \
  --name demoTenantDeployment \
  --location WestUS \
  --template-file main.bicep
```

# [PowerShell](#tab/azure-powershell)

For Azure PowerShell, use [New-AzTenantDeployment](/powershell/module/az.resources/new-aztenantdeployment).

```azurepowershell-interactive
New-AzTenantDeployment `
  -Name demoTenantDeployment `
  -Location "West US" `
  -TemplateFile main.bicep
```

---

For more detailed information about deployment commands and options for deploying ARM templates, see:

- [Deploy resources with ARM templates and Azure CLI](deploy-cli.md)
- [Deploy resources with ARM templates and Azure PowerShell](deploy-powershell.md)
- [Deploy ARM templates from Cloud Shell](deploy-cloud-shell.md)

## Deployment location and name

For tenant level deployments, you must provide a location for the deployment. The location of the deployment is separate from the location of the resources you deploy. The deployment location specifies where to store deployment data. [Subscription](deploy-to-subscription.md) and [management group](deploy-to-management-group.md) deployments also require a location. For [resource group](deploy-to-resource-group.md) deployments, the location of the resource group is used to store the deployment data.

You can provide a name for the deployment, or use the default deployment name. The default name is the name of the template file. For example, deploying a file named _main.bicep_ creates a default deployment name of **main**.

For each deployment name, the location is immutable. You can't create a deployment in one location when there's an existing deployment with the same name in a different location. For example, if you create a tenant deployment with the name **deployment1** in **centralus**, you can't later create another deployment with the name **deployment1** but a location of **westus**. If you get the error code `InvalidDeploymentLocation`, either use a different name or the same location as the previous deployment for that name.

## Deployment scopes

In a Bicep file, all resources declared with the [`resource`](./resource-declaration.md) keyword must be deployed at the same scope as the deployment. For a tenant deployment, this means all `resource` declarations in the Bicep file must be deployed to the same tenant or as a child or extension resource of a resource in the same tenant as the deployment.  

However, this restriction doesn't apply to [`existing`](./existing-resource.md) resources. You can reference existing resources at a different scope than the deployment.  

To deploy resources at multiple scopes within a single deployment, use [modules](./modules.md). Deploying a module triggers a "nested deployment," allowing you to target different scopes. The user deploying the parent Bicep file must have the necessary permissions to initiate deployments at those scopes.

You can deploy a resource from within a tenant scope Bicep file at the following scopes:

- [The tenant](#scope-to-tenant)
- [The management group](#scope-to-management-group)
- [The subscription](#scope-to-subscription)
- [The resource group](#scope-to-resource-group)

### Scope to tenant

Resources defined within the Bicep file are applied to the tenant.

The following fragment illustrates the scope declaration; replace `...` with the resource's properties.

```bicep
targetScope = 'tenant'

// create resource at tenant
resource mgName_resource 'Microsoft.Management/managementGroups@2024-02-01-preview' = {
  ...
}
```

### Scope to management group

To target a management group within the tenant, add a [module](modules.md). Use the [managementGroup function](bicep-functions-scope.md#managementgroup) to set its `scope` property. Provide the management group name.

This example requires a `module.bicep` file with `targetScope = 'managementGroup'` and no required parameters.

```bicep
targetScope = 'tenant'

param managementGroupName string

// create resources at management group level
module deployToManagementGroup 'module.bicep' = {
  name: 'deployToMG'
  scope: managementGroup(managementGroupName)
}
```

### Scope to subscription

To target a subscription within the tenant, add a module. Use the [subscription function](bicep-functions-scope.md#subscription) to set its `scope` property. Provide the subscription ID.

This example requires a `module.bicep` file with `targetScope = 'subscription'` and no required parameters.

```bicep
targetScope = 'tenant'

param subscriptionID string

// create resources at subscription level
module deployToSubscription 'module.bicep' = {
  name: 'deployToSub'
  scope: subscription(subscriptionID)
}
```

### Scope to resource group

To target a resource group within the tenant, add a module. Use the [resourceGroup function](bicep-functions-scope.md#resourcegroup) to set its `scope` property. Provide the subscription ID and resource group name.

This example requires a `module.bicep` file with `targetScope = 'resourceGroup'` and no required parameters.

```bicep
targetScope = 'tenant'

param resourceGroupName string
param subscriptionID string

// create resources at resource group level
module deployToResourceGroup 'module.bicep' = {
  name: 'deployToRG'
  scope: resourceGroup(subscriptionID, resourceGroupName)
}
```

## Create management group

The following template creates a management group.

```bicep
targetScope = 'tenant'
param mgName string = 'mg-${uniqueString(newGuid())}'

resource mgName_resource 'Microsoft.Management/managementGroups@2024-02-01-preview' = {
  name: mgName
  properties: {}
}
```

If your account doesn't have permission to deploy to the tenant, you can still create management groups by deploying to another scope. For more information, see [Management group](deploy-to-management-group.md#management-group).

## Assign role

The following template assigns a role at the tenant scope.

> [!WARNING]
> This example defaults to **Owner at `/`**, not Contributor on a resource group. The assignment is inherited throughout the tenant. Use it only when that level of access is intended, or supply a different role definition GUID and use a narrower deployment scope.

```bicep
targetScope = 'tenant'

@description('Object ID of the principal that receives the role at tenant root scope (/).')
param principalId string

@description('Built-in role definition GUID for the tenant-wide assignment. Defaults to Owner.')
param roleDefinitionId string = '8e3af657-a8ff-443c-a75c-2fe8c4bcb635'

var roleAssignmentName = guid(principalId, roleDefinitionId)

resource roleAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: roleAssignmentName
  properties: {
    roleDefinitionId: tenantResourceId('Microsoft.Authorization/roleDefinitions', roleDefinitionId)
    principalId: principalId
  }
}
```

## Next steps

Now that you understand tenant deployments, explore these related deployment scopes:

- **[Resource group deployments](deploy-to-resource-group.md)** - Deploy resources to a specific resource group
- **[Subscription deployments](deploy-to-subscription.md)** - Deploy resources at the subscription level
- **[Management group deployments](deploy-to-management-group.md)** - Deploy resources to management groups
