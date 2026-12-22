---
title: Use Azure Key Vault to Pass a Secret as a Parameter During Bicep Deployment
description: Learn how to pass a secret from a key vault as a parameter during Bicep deployment.
ms.topic: article
ms.date: 12/02/2026
ms.custom: devx-track-azurepowershell, devx-track-azurecli, devx-track-bicep
---

# Use Azure Key Vault to pass a secret as a parameter during Bicep deployment

This article explains how to use Azure Key Vault to pass a secret as a parameter during Bicep deployment. Instead of entering a secure value like a password directly into your Bicep file or parameters file, you can retrieve the value from [Azure Key Vault](/azure/key-vault/general/overview) during a deployment.

When a [module](./modules.md) expects a string parameter with the `@secure()` decorator, you can use the [`getSecret` function](bicep-functions-resource.md#getsecret) to obtain a key vault secret. The template contains a reference to the vault and secret, not the secret value. The receiving module must still avoid exposing the value in logs, non-secure outputs, or resource properties.

> [!IMPORTANT]
> This article focuses on how to pass a sensitive value as a template parameter. When the secret is passed as a parameter, the key vault can exist in a different subscription than the resource group to which you're deploying.

This article doesn't cover how to set a virtual machine (VM) property to a certificate's URL in a key vault. For a quickstart template of that scenario, see [WinRM on a Windows VM](https://github.com/Azure/azure-quickstart-templates/tree/master/demos/vm-winrm-keyvault-windows).

## Deploy key vaults and secrets

### Understand the permission boundaries

To use a secret in a deployment, first set up the vault and secret, then let ARM retrieve the secret. These tasks need different permissions.

To create or update the vault, you need Azure RBAC management permissions, such as `Microsoft.KeyVault/vaults/write`. To set or read secrets directly, you need data-plane access: on an RBAC-enabled vault, assign **Key Vault Secrets Officer** to manage secrets or **Key Vault Secrets User** to read them; on a legacy access-policy vault, grant secret permissions such as `set` or `get`.

To let ARM read a secret as a deployment parameter, the deployment identity needs the Azure RBAC action `Microsoft.KeyVault/vaults/deploy/action` on the vault, and the vault must have `enabledForTemplateDeployment` set to `true`. Direct secret-read permission isn't required for this path.

The Azure RBAC roles **Owner** and **Contributor** let you manage a vault, but don't grant direct secret access in RBAC mode. Creating a vault doesn't automatically assign you Owner.

The deployment identity also needs permission to deploy the target resources. Vault network rules must allow ARM's access and, if used, direct access from your pipeline or application.

### Create a vault

The following examples create a vault that uses the recommended [Azure RBAC permission model](/azure/key-vault/general/rbac-guide) and allows ARM to retrieve its secrets during deployment. Use a globally unique vault name in place of `ExampleVault`. To use a vault you already have, skip to [Use an existing vault](#use-an-existing-vault).

### [Azure CLI](#tab/azure-cli)

```azurecli-interactive
az group create --name ExampleGroup --location centralus
az keyvault create \
  --name ExampleVault \
  --resource-group ExampleGroup \
  --location centralus \
  --enabled-for-template-deployment true \
  --enable-rbac-authorization true
```

### [Azure PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
New-AzResourceGroup -Name ExampleGroup -Location centralus
New-AzKeyVault `
  -VaultName ExampleVault `
  -resourceGroupName ExampleGroup `
  -Location centralus `
  -EnabledForTemplateDeployment `
  -DisableRbacAuthorization:$false
```

### [Bicep](#tab/bicep)

Deploy this example to an existing resource group:

```bicep
param vaultName string
param location string = resourceGroup().location

resource vault 'Microsoft.KeyVault/vaults@2025-05-01' = {
  name: vaultName
  location: location
  properties: {
    tenantId: tenant().tenantId
    enableRbacAuthorization: true
    enabledForTemplateDeployment: true
    sku: {
      family: 'A'
      name: 'standard'
    }
  }
}
```

---

### Use an existing vault

Check the vault's permission model by looking at its `enableRbacAuthorization` property. The rest of this section assumes it's `true`. If it's `false`, the vault uses legacy access policies: grant direct secret permissions with `az keyvault set-policy` or `Set-AzKeyVaultAccessPolicy` instead of the role assignments in the next section. Don't switch an existing vault to RBAC just to follow this article; switching invalidates its access policies.

Then ensure ARM can retrieve secret parameters from the vault by setting `enabledForTemplateDeployment` to `true`:

### [Azure CLI](#tab/azure-cli)

```azurecli-interactive
az keyvault show --name ExampleVault --query properties.enableRbacAuthorization
az keyvault update --name ExampleVault --enabled-for-template-deployment true
```

### [Azure PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
(Get-AzKeyVault -VaultName ExampleVault).EnableRbacAuthorization
Set-AzKeyVaultAccessPolicy -VaultName ExampleVault -EnabledForTemplateDeployment
```

### [Bicep](#tab/bicep)

In the Bicep file that manages your vault, set `properties.enabledForTemplateDeployment` to `true`, as shown in the [Create a vault](#create-a-vault) example, and redeploy it. Keep the vault's other settings in the declaration. An `existing` resource declaration can't change vault properties.

---

### Grant direct secret access

For the CLI or PowerShell secret-setting commands in the next section, grant the secret writer **Key Vault Secrets Officer** on the RBAC-enabled vault. The administrator making this grant needs `Microsoft.Authorization/roleAssignments/write` at the vault scope. Use the writer's object ID, not its application/client ID. Allow several minutes for the role assignment to take effect before setting the secret.

### [Azure CLI](#tab/azure-cli)

```azurecli-interactive
vaultId=$(az keyvault show --name ExampleVault --resource-group ExampleGroup --query id --output tsv)
secretWriterObjectId="<object-id-of-secret-writer>"
az role assignment create \
  --assignee-object-id "$secretWriterObjectId" \
  --assignee-principal-type User \
  --role "Key Vault Secrets Officer" \
  --scope "$vaultId"
```

### [Azure PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
$vault = Get-AzKeyVault -VaultName ExampleVault -ResourceGroupName ExampleGroup
$secretWriterObjectId = "<object-id-of-secret-writer>"
New-AzRoleAssignment `
  -ObjectId $secretWriterObjectId `
  -RoleDefinitionName "Key Vault Secrets Officer" `
  -Scope $vault.ResourceId
```

### [Bicep](#tab/bicep)

Deploy this example to the resource group that contains the vault. It requires Bicep CLI version 0.48.1 or later for [`getRoleAssignmentName`](./bicep-functions-resource.md#getroleassignmentname):

```bicep
param vaultName string
param writerObjectId string
param writerPrincipalType 'User' | 'Group' | 'ServicePrincipal' = 'User'

resource vault 'Microsoft.KeyVault/vaults@2025-05-01' existing = {
  name: vaultName
}

resource secretsOfficerRole 'Microsoft.Authorization/roleDefinitions@2022-04-01' existing = {
  scope: subscription()
  name: 'b86a8fe4-44ce-4948-aee5-eccb2c155cd7'
}

resource secretWriterAccess 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: getRoleAssignmentName({
    scope: vault.id
    principalId: writerObjectId
    roleDefinitionId: secretsOfficerRole.id
  })
  scope: vault
  properties: {
    principalId: writerObjectId
    principalType: writerPrincipalType
    roleDefinitionId: secretsOfficerRole.id
  }
}
```

---

For a service principal or managed identity, use `ServicePrincipal` instead of `User` for the CLI's `--assignee-principal-type` or Bicep's `writerPrincipalType`. An identity that only deploys a Key Vault parameter reference doesn't need this data-plane role.

### Add a secret

Choose one of the following options. Don't put a literal secret in source code or command history, or print the returned value. The CLI and PowerShell commands use the writer's direct secret access. The Bicep option writes a secret resource through ARM and instead requires `Microsoft.KeyVault/vaults/secrets/write` on the vault.

### [Azure CLI](#tab/azure-cli)

```azurecli-interactive
az keyvault secret set \
  --vault-name ExampleVault \
  --name ExamplePassword \
  --file /path/to/private/secret.txt \
  --output none
```

### [Azure PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
$secretValue = Read-Host "Enter the secret value" -AsSecureString
Set-AzKeyVaultSecret -VaultName ExampleVault -Name ExamplePassword -SecretValue $secretValue | Out-Null
```

### [Bicep](#tab/bicep)

Deploy this example to the resource group that contains the vault. Supply `secretValue` through your deployment environment's secret-management mechanism, not a literal in the Bicep file or a checked-in parameters file.

```bicep
param vaultName string

@secure()
param secretValue string

resource vault 'Microsoft.KeyVault/vaults@2025-05-01' existing = {
  name: vaultName
}

resource secret 'Microsoft.KeyVault/vaults/secrets@2025-05-01' = {
  parent: vault
  name: 'ExamplePassword'
  properties: {
    value: secretValue
  }
}
```

---

For the CLI example, provide a file accessible only to the secret writer, with exactly the intended secret contents. Don't commit or publish it, and remove it when it's no longer needed. For unattended pipelines, use your approved secret-management mechanism instead of an interactive prompt. Don't enable tracing or debug logging that reveals secrets.

For more information about creating key vaults and adding secrets, see:

- [Set and retrieve a secret by using the Azure CLI](/azure/key-vault/secrets/quick-create-cli)
- [Set and retrieve a secret by using Azure PowerShell](/azure/key-vault/secrets/quick-create-powershell)
- [Set and retrieve a secret by using the Azure portal](/azure/key-vault/secrets/quick-create-portal)
- [Set and retrieve a secret by using .NET](/azure/key-vault/secrets/quick-create-net)
- [Set and retrieve a secret by using Node.js](/azure/key-vault/secrets/quick-create-node)

## Grant access to the secrets

The deployment identity needs the Azure RBAC management-plane action `Microsoft.KeyVault/vaults/deploy/action` on the referenced vault, either directly or inherited from a parent scope. The Azure RBAC roles [Owner](../../role-based-access-control/built-in-roles/privileged.md#owner) and [Contributor](../../role-based-access-control/built-in-roles/privileged.md#contributor) include this action. In this context, **Owner** refers to the role assignment, not simply the person who created the vault.

This RBAC check applies whether the vault uses RBAC or legacy access policies for its data plane. It lets ARM retrieve a parameter; it doesn't grant direct secret access. Conversely, **Key Vault Secrets User** alone doesn't authorize ARM parameter retrieval. Grant permissions to deploy the target resources separately.

The following procedure shows how to create a role with the minimum permission and how to assign the user:

1. Create a custom JSON file with a role definition:

    ```json
    {
      "Name": "Key Vault Bicep deployment operator",
      "IsCustom": true,
      "Description": "Allows ARM to retrieve Key Vault secrets as deployment parameters.",
      "Actions": [
        "Microsoft.KeyVault/vaults/deploy/action"
      ],
      "NotActions": [],
      "DataActions": [],
      "NotDataActions": [],
      "AssignableScopes": [
        "/subscriptions/aaaa0a0a-bb1b-cc2c-dd3d-eeeeee4e4e4e"
      ]
    }
    ```

    Replace `aaaa0a0a-bb1b-cc2c-dd3d-eeeeee4e4e4e` with the subscription ID that contains the vault.

2. Choose an option to create and assign the role. CLI and PowerShell use the preceding JSON file; Bicep defines the role directly.

    ### [Azure CLI](#tab/azure-cli)

    ```azurecli-interactive
    az role definition create --role-definition "<path-to-role-file>"
    az role assignment create \
      --role "Key Vault Bicep deployment operator" \
      --scope /subscriptions/<subscription-id>/resourceGroups/<vault-resource-group>/providers/Microsoft.KeyVault/vaults/<vault-name> \
      --assignee <user-principal-name>
    ```

    ### [Azure PowerShell](#tab/azure-powershell)

    ```azurepowershell-interactive
    New-AzRoleDefinition -InputFile "<path-to-role-file>"
    New-AzRoleAssignment `
      -Scope "/subscriptions/<subscription-id>/resourceGroups/<vault-resource-group>/providers/Microsoft.KeyVault/vaults/<vault-name>" `
      -RoleDefinitionName "Key Vault Bicep deployment operator" `
      -SignInName <user-principal-name>
    ```

    ### [Bicep](#tab/bicep)

    Deploy this example at subscription scope in the subscription that contains the vault. Supply the vault's resource group and the object ID of the identity that deploys the consuming template. It creates the custom role at subscription scope and calls a resource-group module to assign it on the vault. The module requires Bicep CLI version 0.48.1 or later for [`getRoleAssignmentName`](./bicep-functions-resource.md#getroleassignmentname).

    ```bicep
    targetScope = 'subscription'

    param vaultResourceGroupName string
    param vaultName string
    param deploymentPrincipalId string
    param deploymentPrincipalType 'User' | 'Group' | 'ServicePrincipal' = 'ServicePrincipal'

    resource deploymentOperatorRole 'Microsoft.Authorization/roleDefinitions@2022-04-01' = {
      name: guid(subscription().id, 'Key Vault Bicep deployment operator')
      properties: {
        roleName: 'Key Vault Bicep deployment operator'
        description: 'Allows ARM to retrieve Key Vault secrets as deployment parameters.'
        type: 'CustomRole'
        assignableScopes: [
          subscription().id
        ]
        permissions: [
          {
            actions: [
              'Microsoft.KeyVault/vaults/deploy/action'
            ]
            notActions: []
            dataActions: []
            notDataActions: []
          }
        ]
      }
    }

    module vaultAccess './vault-access.bicep' = {
      name: 'grant-vault-deployment-access'
      scope: resourceGroup(vaultResourceGroupName)
      params: {
        vaultName: vaultName
        deploymentPrincipalId: deploymentPrincipalId
        deploymentPrincipalType: deploymentPrincipalType
        roleDefinitionId: deploymentOperatorRole.id
      }
    }
    ```

    Save the following module as `vault-access.bicep` alongside the subscription-scope file:

    ```bicep
    param vaultName string
    param deploymentPrincipalId string
    param deploymentPrincipalType 'User' | 'Group' | 'ServicePrincipal' = 'ServicePrincipal'
    param roleDefinitionId string

    resource vault 'Microsoft.KeyVault/vaults@2025-05-01' existing = {
      name: vaultName
    }

    resource deploymentAccess 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
      name: getRoleAssignmentName({
        scope: vault.id
        principalId: deploymentPrincipalId
        roleDefinitionId: roleDefinitionId
      })
      scope: vault
      properties: {
        principalId: deploymentPrincipalId
        principalType: deploymentPrincipalType
        roleDefinitionId: roleDefinitionId
      }
    }
    ```

    ---

    These examples grant only ARM secret-retrieval permission at the vault scope. The administrator running them needs role-definition management permission at subscription scope and role-assignment management permission on the vault. Deploying the Bicep example also requires deployment permissions at the subscription and vault resource-group scopes.

If you use a key vault with a Bicep file for a [managed application](../managed-applications/overview.md), you must grant access to the **Appliance Resource Provider** service principal. For more information, see [Access a Key Vault secret when deploying Azure managed applications](../managed-applications/key-vault-access.md).

## Retrieve secrets in a Bicep file

You can use the [`getSecret` function](./bicep-functions-resource.md#getsecret) in a Bicep file to obtain a key vault secret. The `getSecret` function can be used only with a `Microsoft.KeyVault/vaults` resource. Additionally, it can be used only within the `params` section of a module and only with parameters that have the `@secure()` decorator.

You can use another function called `az.getSecret()` in a Bicep parameters file to retrieve key vault secrets. For more information, see [Retrieve secrets in a parameters file](#retrieve-secrets-in-a-parameters-file).

Since the `getSecret` function can be used only in the `params` section of a module, create a _sql.bicep_ file in the same directory as the _main.bicep_ file with the following content:

```bicep
param sqlServerName string
param location string = resourceGroup().location
param adminLogin string

@secure()
param adminPassword string

resource sqlServer 'Microsoft.Sql/servers@2024-11-01-preview' = {
  name: sqlServerName
  location: location
  properties: {
    administratorLogin: adminLogin
    administratorLoginPassword: adminPassword
    version: '12.0'
  }
}
```

The `adminPassword` parameter has a `@secure()` decorator in the preceding file.

The following Bicep file consumes _sql.bicep_ as a module. The Bicep file references an existing key vault, calls the `getSecret` function to retrieve the key vault secret, and then passes the value as a parameter to the module:

```bicep
param sqlServerName string
param adminLogin string

param subscriptionId string
param kvResourceGroup string
param kvName string

resource kv 'Microsoft.KeyVault/vaults@2025-05-01' existing = {
  name: kvName
  scope: resourceGroup(subscriptionId, kvResourceGroup )
}

module sql './sql.bicep' = {
  name: 'deploySQL'
  params: {
    sqlServerName: sqlServerName
    adminLogin: adminLogin
    adminPassword: kv.getSecret('vmAdminPassword')
  }
}
```

## Retrieve secrets in a parameters file

If you don't want to use a module, you can retrieve key vault secrets in a parameters file. However, the approach varies depending on whether you use a JSON or Bicep parameters file.

The following Bicep file deploys a SQL server that includes an administrator password. While the password parameter is set to a secure string, Bicep doesn't specify the origin of that value:

```bicep
param sqlServerName string
param location string = resourceGroup().location
param adminLogin string

@secure()
param adminPassword string

resource sqlServer 'Microsoft.Sql/servers@2024-11-01-preview' = {
  name: sqlServerName
  location: location
  properties: {
    administratorLogin: adminLogin
    administratorLoginPassword: adminPassword
    version: '12.0'
  }
}
```

Next, create a parameters file for the preceding Bicep file.

### Bicep parameters file

The [`az.getSecret` function](./bicep-functions-parameters-file.md#getsecret) can be used in a `.bicepparam` file to retrieve the value of a secret from a key vault:

```bicep
using './main.bicep'

param sqlServerName = '<your-server-name>'
param adminLogin = '<your-admin-login>'
param adminPassword = az.getSecret('<subscription-id>', '<rg-name>', '<key-vault-name>', '<secret-name>', '<secret-version>')
```

Similar to `kv.getSecret()`, `az.getSecret()` compiles to a Key Vault reference rather than a resolved secret, so the [deployment access](#grant-access-to-the-secrets) described earlier applies. A pipeline step that reads the secret itself, such as with `az keyvault secret show`, needs its own direct secret-read access.

### JSON parameters file

In a JSON parameters file, specify a parameter that matches the name of the parameter in the Bicep file. For the parameter value, reference the secret from the key vault. Pass the resource identifier of the key vault and the name of the secret. In the following parameters file, the key vault secret must already exist. You provide a static value for its resource ID.

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentParameters.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "adminLogin": {
      "value": "<your-admin-login>"
    },
    "adminPassword": {
      "reference": {
        "keyVault": {
          "id": "/subscriptions/<subscription-id>/resourceGroups/<rg-name>/providers/Microsoft.KeyVault/vaults/<key-vault-name>"
        },
        "secretName": "ExamplePassword"
      }
    },
    "sqlServerName": {
      "value": "<your-server-name>"
    }
  }
}
```

If you need to use a version of the secret other than the current one, include a `secretVersion` property:

```json
"secretName": "ExamplePassword",
"secretVersion": "cd91b2b7e10e492ebb870a6ee0591b68"
```

## Related content

- For general information about key vaults, see [About Azure Key Vault](/azure/key-vault/general/overview).
- For complete GitHub examples that demonstrate how to reference key vault secrets, see [Key vault examples](https://github.com/rjmax/ArmExamples/tree/master/keyvaultexamples).
