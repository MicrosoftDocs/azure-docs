---
title: Key Vault secret with template
description: Shows how to pass a secret from a key vault as a parameter during deployment.
ms.topic: how-to
ms.date: 12/02/2026
ms.custom: devx-track-azurepowershell, devx-track-azurecli
---

# Use Azure Key Vault to pass secure parameter value during deployment

Instead of putting a secure value (like a password) directly in your template or parameter file, you can retrieve the value from an [Azure Key Vault](/azure/key-vault/general/overview) during a deployment. Your parameter file contains a reference to the vault and secret, not the secret value. Use a `securestring` parameter in the template, and ensure that its consumers don't expose the value in logs, non-secure outputs, or resource properties.

> [!IMPORTANT]
> This article focuses on how to pass a sensitive value as a template parameter. When the secret is passed as a parameter, the key vault can exist in a different subscription than the resource group you're deploying to.
>
> This article doesn't cover how to set a virtual machine property to a certificate's URL in a key vault. For a quickstart template of that scenario, see [Install a certificate from Azure Key Vault on a Virtual Machine](https://github.com/Azure/azure-quickstart-templates/tree/master/demos/vm-winrm-keyvault-windows).

## Deploy key vaults and secrets

### Understand the permission boundaries

To use a secret in a deployment, first set up the vault and secret, then let ARM retrieve the secret. These tasks need different permissions:

| Task | Required access |
| --- | --- |
| Create or update the vault | Azure RBAC management permissions, such as `Microsoft.KeyVault/vaults/write`. |
| Set or read secrets directly | For an RBAC-enabled vault, **Key Vault Secrets Officer** to manage secrets or **Key Vault Secrets User** to read them. For a legacy access-policy vault, secret permissions such as `set` or `get`. |
| Let ARM read a secret as a deployment parameter | The deployment identity needs the Azure RBAC action `Microsoft.KeyVault/vaults/deploy/action` on the vault. The vault must also have `enabledForTemplateDeployment: true`. Direct secret-read permission isn't required for this path. |

The Azure RBAC roles **Owner** and **Contributor** let you manage a vault, but don't grant direct secret access in RBAC mode. Creating a vault doesn't automatically assign you Owner.

The deployment identity also needs permission to deploy the target resources. Vault network rules must allow ARM's access and, if used, direct access from your pipeline or application.

### Create a vault

The following examples create a vault that uses the recommended [Azure RBAC permission model](/azure/key-vault/general/rbac-guide) and allows ARM to retrieve its secrets during deployment. Use a globally unique vault name in place of `ExampleVault`. To use a vault you already have, skip to [Use an existing vault](#use-an-existing-vault).

# [Azure CLI](#tab/azure-cli)

```azurecli-interactive
az group create --name ExampleGroup --location centralus
az keyvault create \
  --name ExampleVault \
  --resource-group ExampleGroup \
  --location centralus \
  --enabled-for-template-deployment true \
  --enable-rbac-authorization true
```

# [PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
New-AzResourceGroup -Name ExampleGroup -Location centralus
New-AzKeyVault `
  -VaultName ExampleVault `
  -resourceGroupName ExampleGroup `
  -Location centralus `
  -EnabledForTemplateDeployment `
  -DisableRbacAuthorization:$false
```

---

### Use an existing vault

Check the vault's permission model by looking at its `enableRbacAuthorization` property. The rest of this section assumes it's `true`. If it's `false`, the vault uses legacy access policies: grant direct secret permissions with `az keyvault set-policy` or `Set-AzKeyVaultAccessPolicy` instead of the role assignments in the next section. Don't switch an existing vault to RBAC just to follow this article; switching invalidates its access policies.

Then ensure ARM can retrieve secret parameters from the vault by setting `enabledForTemplateDeployment` to `true`:

# [Azure CLI](#tab/azure-cli)

```azurecli-interactive
az keyvault show --name ExampleVault --query properties.enableRbacAuthorization
az keyvault update --name ExampleVault --enabled-for-template-deployment true
```

# [PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
(Get-AzKeyVault -VaultName ExampleVault).EnableRbacAuthorization
Set-AzKeyVaultAccessPolicy -VaultName ExampleVault -EnabledForTemplateDeployment
```

---

### Grant direct secret access

For the secret-setting commands in the next section, grant the secret writer **Key Vault Secrets Officer** on the RBAC-enabled vault. The administrator making this grant needs `Microsoft.Authorization/roleAssignments/write` at the vault scope. Use the writer's object ID, not its application/client ID. Allow several minutes for the role assignment to take effect before setting the secret.

# [Azure CLI](#tab/azure-cli)

```azurecli-interactive
vaultId=$(az keyvault show --name ExampleVault --resource-group ExampleGroup --query id --output tsv)
secretWriterObjectId="<object-id-of-secret-writer>"
az role assignment create \
  --assignee-object-id "$secretWriterObjectId" \
  --assignee-principal-type User \
  --role "Key Vault Secrets Officer" \
  --scope "$vaultId"
```

# [PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
$vault = Get-AzKeyVault -VaultName ExampleVault -ResourceGroupName ExampleGroup
$secretWriterObjectId = "<object-id-of-secret-writer>"
New-AzRoleAssignment `
  -ObjectId $secretWriterObjectId `
  -RoleDefinitionName "Key Vault Secrets Officer" `
  -Scope $vault.ResourceId
```

---

For a service principal or managed identity, use `ServicePrincipal` instead of `User` for `--assignee-principal-type`. An identity that only deploys a Key Vault parameter reference doesn't need this data-plane role.

### Add a secret

As the authorized secret writer, add the secret. Don't put a literal secret in command history or print the returned value:

# [Azure CLI](#tab/azure-cli)

```azurecli-interactive
az keyvault secret set \
  --vault-name ExampleVault \
  --name ExamplePassword \
  --file /path/to/private/secret.txt \
  --output none
```

# [PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
$secretValue = Read-Host "Enter the secret value" -AsSecureString
Set-AzKeyVaultSecret -VaultName ExampleVault -Name ExamplePassword -SecretValue $secretValue | Out-Null
```

---

For the CLI example, provide a file accessible only to the secret writer, with exactly the intended secret contents. Don't commit or publish it, and remove it when it's no longer needed. For unattended pipelines, use your approved secret-management mechanism instead of an interactive prompt. Don't enable tracing or debug logging that reveals secrets.

For more information about creating key vaults and adding secrets, see:

- [Set and retrieve a secret by using CLI](/azure/key-vault/secrets/quick-create-cli)
- [Set and retrieve a secret by using PowerShell](/azure/key-vault/secrets/quick-create-powershell)
- [Set and retrieve a secret by using the portal](/azure/key-vault/secrets/quick-create-portal)
- [Set and retrieve a secret by using .NET](/azure/key-vault/secrets/quick-create-net)
- [Set and retrieve a secret by using Node.js](/azure/key-vault/secrets/quick-create-node)

## Grant deployment access to the secrets

The deployment identity needs the Azure RBAC management-plane action `Microsoft.KeyVault/vaults/deploy/action` on the referenced vault, either directly or inherited from a parent scope. The Azure RBAC roles [Owner](../../role-based-access-control/built-in-roles/privileged.md#owner) and [Contributor](../../role-based-access-control/built-in-roles/privileged.md#contributor) include this action. Here, Owner refers to the role assignment, not simply the person who created the vault. By checking this action, ARM prevents an unauthorized user from retrieving a secret just by passing in the vault's resource ID.

This RBAC check applies whether the vault uses RBAC or legacy access policies for its data plane. It lets ARM retrieve a parameter; it doesn't grant direct secret access. Conversely, **Key Vault Secrets User** alone doesn't authorize ARM parameter retrieval. Grant permissions to deploy the target resources separately.

The following procedure shows how to create a role with only this permission and assign it to a user.

1. Create a custom role definition JSON file:

  ```json
  {
    "Name": "Key Vault resource manager template deployment operator",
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

1. Create the new role using the JSON file:

  # [Azure CLI](#tab/azure-cli)
  
  ```azurecli-interactive
  az role definition create --role-definition "<path-to-role-file>"
  az role assignment create \
    --role "Key Vault resource manager template deployment operator" \
    --scope /subscriptions/<subscription-id>/resourceGroups/<vault-resource-group>/providers/Microsoft.KeyVault/vaults/<vault-name> \
    --assignee <user-principal-name>
  ```
  
  # [PowerShell](#tab/azure-powershell)
  
  ```azurepowershell-interactive
  New-AzRoleDefinition -InputFile "<path-to-role-file>"
  New-AzRoleAssignment `
    -Scope "/subscriptions/<subscription-id>/resourceGroups/<vault-resource-group>/providers/Microsoft.KeyVault/vaults/<vault-name>" `
    -RoleDefinitionName "Key Vault resource manager template deployment operator" `
    -SignInName <user-principal-name>
  ```
  
  ---
  
  The preceding examples assign only ARM secret-retrieval permission at the vault scope. Creating the custom role and assigning it require role-definition and role-assignment management permissions, respectively.

When using a key vault with the template for a [Managed Application](../managed-applications/overview.md), you must grant access to the **Appliance Resource Provider** service principal. For more information, see [Access Key Vault secret when deploying Azure Managed Applications](../managed-applications/key-vault-access.md).

## Reference secrets with static ID

With this approach, you reference the key vault in the parameter file, not the template. The following image shows how the parameter file references the secret and passes that value to the template.

:::image type="content" source="./media/key-vault-parameter/statickeyvault.png" alt-text="Diagram showing Resource Manager key vault integration with Static ID.":::

[Tutorial: Integrate Azure Key Vault in Resource Manager Template deployment](./template-tutorial-use-key-vault.md) uses this method.

The following template deploys a SQL server that includes an administrator password. The password parameter is set to a secure string. But the template doesn't specify where that value comes from.

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "sqlServerName": {
      "type": "string"
    },
    "location": {
      "type": "string",
      "defaultValue": "[resourceGroup().location]"
    },
    "adminLogin": {
      "type": "string"
    },
    "adminPassword": {
      "type": "securestring"
    }
  },
  "resources": [
    {
      "type": "Microsoft.Sql/servers",
      "apiVersion": "2024-05-01-preview",
      "name": "[parameters('sqlServerName')]",
      "location": "[parameters('location')]",
      "properties": {
        "administratorLogin": "[parameters('adminLogin')]",
        "administratorLoginPassword": "[parameters('adminPassword')]",
        "version": "12.0"
      }
    }
  ]
}
```

Now, create a parameter file for the preceding template. In the parameter file, specify a parameter that matches the name of the parameter in the template. For the parameter value, reference the secret from the key vault. You reference the secret by passing the resource identifier of the key vault and the name of the secret:

In the following parameter file, the key vault secret must already exist, and you provide a static value for its resource ID.

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentParameters.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "adminLogin": {
      "value": "exampleadmin"
    },
    "adminPassword": {
      "reference": {
        "keyVault": {
          "id": "/subscriptions/<subscription-id>/resourceGroups/<rg-name>/providers/Microsoft.KeyVault/vaults/<vault-name>"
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

If you need to use a version of the secret other than the current version, include the `secretVersion` property.

```json
"secretName": "ExamplePassword",
"secretVersion": "cd91b2b7e10e492ebb870a6ee0591b68"
```

Deploy the template and pass in the parameter file:

# [Azure CLI](#tab/azure-cli)

```azurecli-interactive
az group create --name SqlGroup --location westus2
az deployment group create \
  --resource-group SqlGroup \
  --template-uri <template-file-URI> \
  --parameters <parameter-file>
```

# [PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
New-AzResourceGroup -Name $resourceGroupName -Location $location
New-AzResourceGroupDeployment `
  -ResourceGroupName $resourceGroupName `
  -TemplateUri <template-file-URI> `
  -TemplateParameterFile <parameter-file>
```

---

## Reference secrets with dynamic ID

The previous section showed how to pass a static resource ID for the key vault secret from the parameter. In some scenarios, you need to reference a key vault secret that varies based on the current deployment. Or you may want to pass parameter values to the template rather than create a reference parameter in the parameter file. The solution is to dynamically generate the resource ID for a key vault secret by using a linked template.

You can't dynamically generate the resource ID in the parameters file because template expressions aren't allowed in the parameters file.

In your parent template, you add the nested template and pass in a parameter that contains the dynamically generated resource ID. The following image shows how a parameter in the linked template references the secret.

:::image type="content" source="./media/key-vault-parameter/dynamickeyvault.png" alt-text="Diagram illustrating dynamic ID generation for key vault secret.":::

The following template dynamically creates the key vault ID and passes it as a parameter.

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
      "location": {
        "type": "string",
        "defaultValue": "[resourceGroup().location]",
        "metadata": {
          "description": "The location where the resources will be deployed."
        }
      },
      "vaultName": {
        "type": "string",
        "metadata": {
          "description": "The name of the keyvault that contains the secret."
        }
      },
      "secretName": {
        "type": "string",
        "metadata": {
          "description": "The name of the secret."
        }
      },
      "vaultResourceGroupName": {
        "type": "string",
        "metadata": {
          "description": "The name of the resource group that contains the keyvault."
        }
      },
      "vaultSubscription": {
        "type": "string",
        "defaultValue": "[subscription().subscriptionId]",
        "metadata": {
          "description": "The name of the subscription that contains the keyvault."
        }
      }
  },
  "resources": [
    {
      "type": "Microsoft.Resources/deployments",
      "apiVersion": "2025-04-01",
      "name": "dynamicSecret",
      "properties": {
        "mode": "Incremental",
        "expressionEvaluationOptions": {
          "scope": "inner"
        },
        "template": {
          "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
          "contentVersion": "1.0.0.0",
          "parameters": {
            "adminLogin": {
              "type": "string"
            },
            "adminPassword": {
              "type": "securestring"
            },
            "location": {
              "type": "string"
            }
          },
          "variables": {
            "sqlServerName": "[concat('sql-', uniqueString(resourceGroup().id, 'sql'))]"
          },
          "resources": [
            {
              "type": "Microsoft.Sql/servers",
              "apiVersion": "2024-05-01-preview",
              "name": "[variables('sqlServerName')]",
              "location": "[parameters('location')]",
              "properties": {
                "administratorLogin": "[parameters('adminLogin')]",
                "administratorLoginPassword": "[parameters('adminPassword')]"
              }
            }
          ],
          "outputs": {
            "sqlFQDN": {
              "type": "string",
              "value": "[reference(variables('sqlServerName')).fullyQualifiedDomainName]"
            }
          }
        },
        "parameters": {
          "location": {
            "value": "[parameters('location')]"
          },
          "adminLogin": {
            "value": "ghuser"
          },
          "adminPassword": {
            "reference": {
              "keyVault": {
                "id": "[resourceId(parameters('vaultSubscription'), parameters('vaultResourceGroupName'), 'Microsoft.KeyVault/vaults', parameters('vaultName'))]"
              },
              "secretName": "[parameters('secretName')]"
            }
          }
        }
      }
    }
  ]
}
```

## Next steps

- For general information about key vaults, see [What is Azure Key Vault?](/azure/key-vault/general/overview)
- For complete examples of referencing key secrets, see [key vault examples](https://github.com/rjmax/ArmExamples/tree/master/keyvaultexamples) on GitHub.
- For a Learn module that covers passing a secure value from a key vault, see [Manage complex cloud deployments by using advanced ARM template features](/training/modules/manage-deployments-advanced-arm-template-features/).
