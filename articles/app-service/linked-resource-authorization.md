---
title: Linked resource authorization requirements
description: Learn which linked resource permissions Azure App Service operations require and how to troubleshoot linked authorization failures.
author: naveedaz
ms.author: naveeda
ms.date: 12/03/2026
ms.topic: reference
ms.service: azure-app-service
---

# Linked resource authorization requirements for Azure App Service

Some Azure App Service management operations reference resources other than the one being modified. For example, creating a web app references an App Service plan, and integrating an app with a virtual network references a subnet. In these cases, the identity that submits the request needs permissions on the target App Service resource *and* on each *linked resource*.

This article lists the linked resource permissions that App Service operations require and describes how to troubleshoot linked authorization failures. The requirements apply whether you use the Azure portal, the Azure CLI, Azure PowerShell, Azure Resource Manager (ARM) or Bicep templates, Terraform, or the REST API directly.

## How linked resource authorization works

When a request references a linked resource, Azure verifies that the caller has the required permission on that resource before it applies the change. If the caller doesn't have the permission, the request fails. Depending on the operation, the failure is either HTTP 403 with the `LinkedAuthorizationFailed` error code or HTTP 401 with a message that names the request property and the missing permission. For details, see [Troubleshoot linked authorization failures](#troubleshoot-linked-authorization-failures).

The check evaluates the *caller identity*: the user, service principal, or managed identity that submits the management request. The caller identity is different from the app's managed identity, which application code uses to access other services.

A role assignment on the web app doesn't grant permissions on a linked resource. The caller needs the required action at the linked resource's scope or at a parent scope, such as its resource group or subscription. This requirement applies even when the linked resource is in the same subscription.

## User-assigned managed identities

When you use `identity.userAssignedIdentities` to assign a user-assigned managed identity to an app, deployment slot, App Service plan, or App Service Environment, the caller needs `Microsoft.ManagedIdentity/userAssignedIdentities/assign/action` on the identity or a parent scope. The [Managed Identity Operator](../role-based-access-control/built-in-roles/identity.md#managed-identity-operator) role grants this permission.

For the full list of identity permissions, see [Azure permissions for identity](../role-based-access-control/permissions/identity.md#microsoftmanagedidentity). For app and slot configuration, see [Use managed identities for App Service and Azure Functions](overview-managed-identity.md#prerequisites).

## Web apps and deployment slots

The following requirements apply to `Microsoft.Web/sites` and `Microsoft.Web/sites/slots`. For a slot, the operation on the app uses the corresponding `Microsoft.Web/sites/slots/*` action.

| Operation | Request property | Linked resource | Required permission on the linked resource |
|---|---|---|---|
| Create or update an app in an App Service plan, or move an app to a different plan | `properties.serverFarmId` | App Service plan | `Microsoft.Web/serverFarms/join/action` |
| Configure regional virtual network integration | `properties.virtualNetworkSubnetId`, or `properties.subnetResourceId` on `config/virtualNetwork` | Subnet | `Microsoft.Network/virtualNetworks/subnets/join/action` |
| Add an access restriction rule that uses a service endpoint | `ipSecurityRestrictions[*].vnetSubnetResourceId` or `scmIpSecurityRestrictions[*].vnetSubnetResourceId` | Subnet | `Microsoft.Network/virtualNetworks/subnets/joinViaServiceEndpoint/action` |
| Clone an app | `properties.cloningInfo.sourceWebAppId` | Source app | `Microsoft.Web/sites/write` |
| Clone an app into an App Service Environment | `properties.cloningInfo.sourceWebAppId` and `properties.cloningInfo.hostingEnvironment` | Source app and App Service Environment | `Microsoft.Web/sites/write` and `Microsoft.Web/hostingEnvironments/join/action` |
| Restore an app from a snapshot or recover an app | `properties.recoverySource.id` or `properties.recoveryTarget.id` | Source or target app | `Microsoft.Web/sites/write` |
| Restore a deleted app | `properties.deletedSiteId` | Deleted app | `Microsoft.Web/locations/deletedSites/restore/action` |

> [!NOTE]
> If you specify an App Service plan by name instead of by full resource ID, the plan must be in the same resource group as the app.

For more information about virtual network integration permissions, including the `Microsoft.Network/virtualNetworks/subnets/write` permission that's required when App Service must add the subnet delegation, see [Integrate your app with an Azure virtual network](overview-vnet-integration.md#permissions).

## App Service plans

| Operation | Request property | Linked resource | Required permission on the linked resource |
|---|---|---|---|
| Create a plan in an App Service Environment | `properties.hostingEnvironmentProfile.id` | App Service Environment | `Microsoft.Web/hostingEnvironments/join/action` |

## App Service Environments

| Operation | Request property | Linked resource | Required permission on the linked resource |
|---|---|---|---|
| Create an App Service Environment | `properties.virtualNetwork.id` | Subnet | `Microsoft.Network/virtualNetworks/subnets/join/action` |
| Use a Key Vault certificate for the default domain | `properties.sslCertKeyVaultId` | Key vault | `Microsoft.KeyVault/vaults/read` |

For the network permissions that are required to create an App Service Environment, see [Create an App Service Environment](environment/creation.md).

## Certificates

| Operation | Request property | Linked resource | Required permission on the linked resource |
|---|---|---|---|
| Import a certificate from Azure Key Vault | `properties.keyVaultId` | Key vault | `Microsoft.KeyVault/vaults/deploy/action` |
| Create a certificate in an App Service Environment | `properties.hostingEnvironmentProfile.id` | App Service Environment | `Microsoft.Web/hostingEnvironments/join/action` |
| Create a certificate for an App Service plan | `properties.serverFarmId` | App Service plan | `Microsoft.Web/serverFarms/write` |

The `Microsoft.KeyVault/vaults/deploy/action` permission authorizes the *caller* to reference the key vault. Separately, the App Service resource provider identity must be able to read the certificate secret from the key vault. For more information, see [Import a certificate from Key Vault](configure-ssl-certificate.md#import-a-certificate-from-key-vault).

## Built-in roles that grant linked resource permissions

The following built-in roles include commonly required linked resource actions:

| Linked resource action | Built-in role |
|---|---|
| `Microsoft.Web/serverFarms/join/action` | [Website Contributor](../role-based-access-control/built-in-roles/web-and-mobile.md#website-contributor) |
| `Microsoft.Web/hostingEnvironments/join/action` | [Web Plan Contributor](../role-based-access-control/built-in-roles/web-and-mobile.md#web-plan-contributor) |
| `Microsoft.ManagedIdentity/userAssignedIdentities/assign/action` | [Managed Identity Operator](../role-based-access-control/built-in-roles/identity.md#managed-identity-operator) |
| `Microsoft.Network/virtualNetworks/subnets/join/action` | [Network Contributor](../role-based-access-control/built-in-roles/networking.md#network-contributor) |

If a built-in role grants more access than you want, create a [custom role](../role-based-access-control/custom-roles.md) that includes only the required actions.

## Troubleshoot linked authorization failures

### Identify the error

A linked authorization failure returns one of the following errors.

**HTTP 403 `LinkedAuthorizationFailed`.** The error message is similar to the following example:

```output
Code: LinkedAuthorizationFailed
Message: The client '<caller>' with object id '<caller-object-id>' has permission to perform
action 'Microsoft.Web/sites/write' on scope '<app-resource-id>'; however, it does not have
permission to perform action(s) 'Microsoft.ManagedIdentity/userAssignedIdentities/assign/action'
on the linked scope(s) '<identity-resource-id>' (respectively) or the linked scope(s) are invalid.
```

Read the message as follows:

| Part of the message | Meaning |
|---|---|
| `object id '<caller-object-id>'` | The caller identity whose permissions are evaluated. |
| `has permission to perform action 'Microsoft.Web/sites/write'` | The action on the target resource. The caller already has this permission. |
| `does not have permission to perform action(s) '...'` | The missing permission. |
| `on the linked scope(s) '...'` | The linked resource that requires the permission. |

The message also says *or the linked scope(s) are invalid*. An incorrect, deleted, or inaccessible resource ID can cause the same error, so verify the resource ID before you change role assignments.

**HTTP 401 with an invalid property message.** The message names the request property that references the linked resource and describes the missing permission. For example:

```output
ServerFarmId is invalid.  User does not have 'Microsoft.Web/serverFarms/join/action' access to the referenced resource.
```

```output
VirtualNetworkSubnetId is invalid.  User does not have access to VNET.
```

**HTTP 429 `LinkedAccessCheckUnavailable`.** Access to the linked resource couldn't be verified because of a temporary service issue. The response includes a `Retry-After` header. This error doesn't indicate missing permissions. Wait and retry the request.

### Get the error from a failed deployment

For a resource group deployment, inspect the failed operations and their status messages:

# [Azure CLI](#tab/azure-cli)

```azurecli-interactive
az deployment operation group list \
  --resource-group <deployment-resource-group> \
  --name <deployment-name> \
  --query "[?properties.provisioningState=='Failed'].{resource:properties.targetResource.id, status:properties.statusMessage}" \
  --output json
```

# [Azure PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
Get-AzResourceGroupDeploymentOperation `
  -ResourceGroupName '<deployment-resource-group>' `
  -DeploymentName '<deployment-name>' |
  Where-Object ProvisioningState -eq 'Failed' |
  Select-Object ProvisioningState, TargetResource, StatusMessage |
  Format-List
```

---

For subscription or management group deployments, use the deployment-operation command or cmdlet for that scope.

### Verify the caller and the linked resource

Use the object ID from the error message rather than assuming that the signed-in account is the caller. A pipeline, service principal, or managed identity might have submitted the request.

Verify that the linked resource exists and that its ID matches the ID in the request:

# [Azure CLI](#tab/azure-cli)

```azurecli-interactive
az resource show \
  --ids <linked-resource-id> \
  --query "{id:id, name:name, type:type}" \
  --output json
```

# [Azure PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
Get-AzResource -ResourceId '<linked-resource-id>' |
  Select-Object ResourceId, Name, ResourceType |
  Format-List
```

---

If this command fails, the resource ID might be incorrect, the resource might have been deleted, or it might be in a subscription that you can't access.

### Check role assignments on the linked resource

List the caller's role assignments that apply at the linked resource scope, including assignments inherited from parent scopes:

# [Azure CLI](#tab/azure-cli)

```azurecli-interactive
az role assignment list \
  --assignee <caller-object-id> \
  --scope <linked-resource-id> \
  --include-inherited \
  --output table
```

# [Azure PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
Get-AzRoleAssignment `
  -ObjectId '<caller-object-id>' `
  -Scope '<linked-resource-id>'
```

---

For a user caller, add `--include-groups` to the Azure CLI command to include group assignments. In PowerShell, run `Get-AzRoleAssignment -ObjectId '<caller-object-id>' -ExpandPrincipalGroups` separately and check the returned scopes. To check a specific group, run either scoped command with the group's object ID.

To check whether a role includes the required action, review its `actions` and `notActions`:

# [Azure CLI](#tab/azure-cli)

```azurecli-interactive
az role definition list \
  --name "<role-name>" \
  --query "[].permissions" \
  --output json
```

# [Azure PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
Get-AzRoleDefinition -Name '<role-name>' |
  Select-Object Name, Actions, NotActions, DataActions, NotDataActions |
  Format-List
```

---

Wildcards in `actions` can grant the permission. An action in `notActions`, a [deny assignment](../role-based-access-control/deny-assignments.md), or a [role assignment condition](../role-based-access-control/conditions-overview.md) can remove it.

### Grant the required permission

An administrator with permission to assign roles, such as `Microsoft.Authorization/roleAssignments/write`, can assign a role at the linked resource scope. For example, to allow a service principal to create apps in an App Service plan in another resource group:

# [Azure CLI](#tab/azure-cli)

```azurecli-interactive
PLAN_ID=$(az appservice plan show \
  --resource-group <plan-resource-group> \
  --name <plan-name> \
  --query id --output tsv)

az role assignment create \
  --assignee-object-id <caller-object-id> \
  --assignee-principal-type ServicePrincipal \
  --role "Website Contributor" \
  --scope "$PLAN_ID"
```

# [Azure PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
$plan = Get-AzAppServicePlan `
  -ResourceGroupName '<plan-resource-group>' `
  -Name '<plan-name>'

New-AzRoleAssignment `
  -ObjectId '<caller-object-id>' `
  -ObjectType ServicePrincipal `
  -RoleDefinitionName 'Website Contributor' `
  -Scope $plan.Id
```

---

To allow a caller to assign a user-assigned managed identity to an app:

# [Azure CLI](#tab/azure-cli)

```azurecli-interactive
IDENTITY_ID=$(az identity show \
  --resource-group <identity-resource-group> \
  --name <identity-name> \
  --query id --output tsv)

az role assignment create \
  --assignee-object-id <caller-object-id> \
  --assignee-principal-type ServicePrincipal \
  --role "Managed Identity Operator" \
  --scope "$IDENTITY_ID"
```

# [Azure PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
$identity = Get-AzUserAssignedIdentity `
  -ResourceGroupName '<identity-resource-group>' `
  -Name '<identity-name>'

New-AzRoleAssignment `
  -ObjectId '<caller-object-id>' `
  -ObjectType ServicePrincipal `
  -RoleDefinitionName 'Managed Identity Operator' `
  -Scope $identity.Id
```

---

For a user or group caller, specify `User` or `Group` as the principal type (`--assignee-principal-type` in Azure CLI or `-ObjectType` in Azure PowerShell). Avoid assigning broad roles, such as Contributor, at the subscription scope only to resolve a linked authorization failure.

### Check virtual network specific requirements

For regional virtual network integration, also verify the following items:

- The subnet is delegated to `Microsoft.Web/serverFarms`, or the caller has `Microsoft.Network/virtualNetworks/subnets/write` so that App Service can add the delegation.
- If the virtual network is in a different subscription than the app, the `Microsoft.Web` resource provider is registered in the virtual network's subscription:

    # [Azure CLI](#tab/azure-cli)

    ```azurecli-interactive
    az provider show \
      --namespace Microsoft.Web \
      --subscription <vnet-subscription-id> \
      --query registrationState \
      --output tsv
    ```

    # [Azure PowerShell](#tab/azure-powershell)

    ```azurepowershell-interactive
    Set-AzContext -Subscription '<vnet-subscription-id>'
    Get-AzResourceProvider -ProviderNamespace Microsoft.Web |
      Select-Object ProviderNamespace, RegistrationState
    ```

    ---

### Distinguish linked failures from failures on the target resource

If the error code is `AuthorizationFailed` instead of `LinkedAuthorizationFailed`, the caller is missing permission on the target resource, such as `Microsoft.Web/sites/write` on the app. Granting access to the plan, subnet, or identity doesn't resolve this error. When you create a resource, assign the role at the resource group or another existing parent scope, because the resource doesn't exist yet.

### Retry the operation

After you change role assignments, allow a few minutes for the changes to take effect. Some tools cache access tokens, so you might need to sign in again before you retry. If the retry fails with a different action or scope, repeat these steps for the new linked resource.

## Related content

- [Integrate your app with an Azure virtual network](overview-vnet-integration.md)
- [Use managed identities for App Service and Azure Functions](overview-managed-identity.md)
- [Troubleshoot Azure RBAC](../role-based-access-control/troubleshooting.md)
- [Azure built-in roles for web and mobile](../role-based-access-control/built-in-roles/web-and-mobile.md)
