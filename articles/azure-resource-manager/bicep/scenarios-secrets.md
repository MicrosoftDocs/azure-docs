---
title: Use Bicep to manage secrets 
description: Learn how to use Bicep and Azure Key Vault to manage secrets.
ms.topic: article
ms.date: 12/01/2026
ms.custom:
  - devx-track-bicep
  - sfi-ropc-nochange
---

# Use Bicep to manage secrets 

Deployments often require secrets to be stored and propagated securely throughout your Azure environment. Bicep and Azure provide many features to assist you with managing secrets in your deployments.

## Avoid secrets where you can

It is possible to avoid using secrets altogether in many situations. [Many Azure resources enable managed identities](../../active-directory/managed-identities-azure-resources/overview.md) to authenticate and be authorized to access other resources within Azure and without you needing to handle or manage any credentials. Additionally, some Azure services can generate HTTPS certificates for you automatically, sparing you from handling certificates and private keys. Use managed identities and service-managed certificates wherever possible.

## Use secure parameters

When you need to provide secrets to your Bicep deployments as parameters, [use the `@secure()` decorator](parameters.md#secure-parameters). ARM doesn't store secure parameter values in deployment history or display them as parameter values in the Azure portal, Azure CLI, or Azure PowerShell. This feature doesn't encrypt source or generated parameter files, or prevent downstream consumers from exposing the value.

## Follow secrets across deployment boundaries

Secure handling is a property of the whole path, not a single decorator or a passing linter result. Review each boundary:

| Boundary | Recommended approach | What remains your responsibility |
| --- | --- | --- |
| Secret source to deployment parameter | Use a Key Vault parameter reference and a secure target parameter. | Keep literal secrets out of source, command history, and pipeline YAML. Environment-variable input is resolved into plain text by `bicep build-params`; protect generated JSON and logs. |
| Parent to child module | Declare the receiving parameter with `@secure()` and pass the secret only where needed. | A secure parameter doesn't protect resource names, tags, ordinary outputs, or arbitrary resource properties that use it. |
| Child module to parent | Use a secure output with Bicep 0.35.1 or later and direct module-output access. | Keep downstream module parameters and re-exported outputs secure. See [supported consumers and retrieval](outputs.md#supported-consumers-and-retrieval); deployment-history commands and ordinary pipeline output capture don't retrieve secure values. |
| Deployment to Key Vault | Store durable secrets in a vault and share non-secret identifiers. | Separate vault management, direct secret data access, and ARM parameter retrieval. See [Key Vault permission boundaries](key-vault-parameter.md#understand-the-permission-boundaries). |
| Deployment to script | Pass a secure parameter through `secureValue`, not a literal or ordinary environment-variable `value`. | Scripts can read the value and disclose it. Don't print it, trace it, or put it in script outputs. See [secured script environment variables](deployment-script-develop.md#pass-secured-strings-to-a-deployment-script). |
| Pipeline job, stage, or runtime application | Prefer that each authorized consumer reads from Key Vault using its own identity. | Direct reads need data-plane permission and network access. Don't assume ARM's `deploy/action` permission or output masking grants either. Protect logs, temporary files, and artifacts. |

## Choose outputs or Key Vault

Don't use ordinary Bicep outputs for secure data. Their values are stored in deployment history and are readable by anyone with deployment-read access.

For communication from a child module to its parent during deployment, [secure string or object outputs](outputs.md#secure-outputs) are supported with Bicep 0.35.1 or later. ARM doesn't store their values in deployment history. This doesn't stop a parent from disclosing a secret by placing it in a non-secure output or a script log.

For durable sharing across separate deployments, pipeline jobs, or applications, use Key Vault rather than trying to recover secure outputs from deployment history. Prefer managed identity for runtime access, and return only vault or secret identifiers. If you need a resource key only to configure another resource during deployment, consider looking it up dynamically.

## Look up secrets dynamically

Sometimes, you need to access a secret from one resource to configure another one. For example, you might have created a storage account in another deployment and need to access its primary key to configure an Azure Functions app. You can use the `existing` keyword to obtain a strongly typed reference to the pre-created storage account, and then use the storage account's `listKeys()` method to create a connection string with the primary key.

> The following example is part of a larger example. For a Bicep file that you can deploy, see the [complete file](https://raw.githubusercontent.com/Azure/azure-docs-bicep-samples/main/samples/scenarios-secrets/function-app.bicep).

```bicep
param location string = resourceGroup().location
param storageAccountName string
param functionAppName string = 'fn-${uniqueString(resourceGroup().id)}'

var appServicePlanName = 'MyPlan'
var applicationInsightsName = 'MyApplicationInsights'

resource storageAccount 'Microsoft.Storage/storageAccounts@2025-06-01' existing = {
  name: storageAccountName
}

var storageAccountConnectionString = 'DefaultEndpointsProtocol=https;AccountName=${storageAccount.name};EndpointSuffix=${environment().suffixes.storage};AccountKey=${listKeys(storageAccount.id, storageAccount.apiVersion).keys[0].value}'

resource functionApp 'Microsoft.Web/sites@2025-03-01' = {
  name: functionAppName
  location: location
  kind: 'functionapp'
  properties: {
    httpsOnly: true
    serverFarmId: appServicePlan.id
    siteConfig: {
      appSettings: [
        {
          name: 'APPINSIGHTS_INSTRUMENTATIONKEY'
          value: applicationInsights.properties.InstrumentationKey
        }
        {
          name: 'AzureWebJobsStorage'
          value: storageAccountConnectionString
        }
        {
          name: 'FUNCTIONS_EXTENSION_VERSION'
          value: '~3'
        }
        {
          name: 'FUNCTIONS_WORKER_RUNTIME'
          value: 'dotnet'
        }
        {
          name: 'WEBSITE_CONTENTAZUREFILECONNECTIONSTRING'
          value: storageAccountConnectionString
        }
      ]
    }
  }
}

resource appServicePlan 'Microsoft.Web/serverfarms@2025-03-01' = {
  name: appServicePlanName
  location: location
  sku: {
    name: 'Y1' 
    tier: 'Dynamic'
  }
}

resource applicationInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: applicationInsightsName
  location: location
  kind: 'web'
  properties: { 
    Application_Type: 'web'
    publicNetworkAccessForIngestion: 'Enabled'
    publicNetworkAccessForQuery: 'Enabled'
  }
}
```

Taking this approach can help you to avoid passing secrets into or out of your Bicep file and also to store secrets in a key vault.

## Use Key Vault

[Azure Key Vault](/azure/key-vault/general/overview) is designed to store and manage secure data. Use a key vault to manage your secrets, certificates, keys, and other data that needs to be protected and shared.

You can use Bicep to create and manage vaults and secrets. Define your vaults by creating a resource with the type [`Microsoft.KeyVault/vaults`](/azure/templates/microsoft.keyvault/vaults?tabs=bicep).

When you create a vault, explicitly choose its data-plane permission model and determine who and what can access its data. Creating or owning a vault doesn't automatically grant secret data access. If ARM will resolve a secret parameter reference, set `enabledForTemplateDeployment` to `true` and grant the deployment principal `Microsoft.KeyVault/vaults/deploy/action` on the vault. Applications or pipeline steps reading secrets directly instead need data-plane access. See [Key Vault permission boundaries](key-vault-parameter.md#understand-the-permission-boundaries).

### Add secrets to a key vault

Secrets are a [child resource](child-resource-name-type.md) and can be created by using the type [`Microsoft.KeyVault/vaults/secrets`](/azure/templates/microsoft.keyvault/vaults/secrets?tabs=bicep). The following example creates an RBAC-enabled vault and stores a secure parameter as a secret, rather than hardcoding the secret. The deployment principal needs permission to create the vault with this permission model and write the secret resource; runtime readers require separate data-plane role assignments.

```bicep
param location string = resourceGroup().location
param keyVaultName string = 'mykv${uniqueString(resourceGroup().id)}'

@secure()
param secretValue string

resource keyVault 'Microsoft.KeyVault/vaults@2025-05-01' = {
  name: keyVaultName
  location: location
  properties: {
    enabledForTemplateDeployment: true
    enableRbacAuthorization: true
    tenantId: tenant().tenantId
    sku: {
      name: 'standard'
      family: 'A'
    }
  }
}

resource keyVaultSecret 'Microsoft.KeyVault/vaults/secrets@2025-05-01' = {
  parent: keyVault
  name: 'MySecretName'
  properties: {
    value: secretValue
  }
}
```

> [!TIP]
> When you use automated deployment pipelines, it can sometimes be challenging to determine how to bootstrap key vault secrets for your deployments. For example, if you've been provided with an API key to use when communicating with an external API, then the secret needs to be added to a vault before it can be used in your deployments.
>
> When you work with secrets that come from a third party, you might need to manually add them to your vault before you can reference them for all subsequent uses.

### Use a key vault with modules

When you use Bicep modules, you can provide secure parameters by using [the `getSecret` function](bicep-functions-resource.md#getsecret).

You can also reference a key vault defined in another resource group by using the `existing` and `scope` keywords together. In the following example, the Bicep file is deployed to a resource group named _Networking_. The value for the module's parameter _mySecret_ is defined in a key vault named _contosonetworkingsecrets_, which is located in the _Secrets_ resource group:

```bicep
resource networkingSecretsKeyVault 'Microsoft.KeyVault/vaults@2025-05-01' existing = {
  scope: resourceGroup('Secrets')
  name: 'contosonetworkingsecrets'
}

module exampleModule 'module.bicep' = {
  name: 'exampleModule'
  params: {
    mySecret: networkingSecretsKeyVault.getSecret('mySecret')
  }
}
```

### Use a key vault in a .bicepparam file

When you use `.bicepparam` file format, you can provide secure values to parameters by using [the `getSecret` function](bicep-functions-parameters-file.md#getsecret).

Reference the key vault by providing the subscription ID, resource group name, and key vault name. You can get the value of the secret by providing the secret name. You can optionally provide the secret version; the latest version is used if you don't.

```bicep
using './main.bicep'

param secureUserName = az.getSecret('<subscriptionId>', '<resourceGroupName>', '<keyVaultName>', '<secretName>', '<secretVersion>')
param securePassword = az.getSecret('<subscriptionId>', '<resourceGroupName>', '<keyVaultName>', '<secretName>')
```

## Work with secrets in pipelines

The following best practices can help you to handle your secrets with caution when you use a pipeline to deploy your Azure resources:

- Avoid storing secrets in your code repository. For example, don't add secrets to parameters files or to pipeline definition YAML files.
- In GitHub Actions, use [encrypted secrets](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions) to store secure data. Use [secret scanning](https://docs.github.com/code-security/secret-scanning/about-secret-scanning) to detect any accidental commits of secrets.
- In Azure Pipelines, use [secret variables](/azure/devops/pipelines/process/variables#secret-variables) to store secure data.
- For ARM Key Vault parameter references, grant the deployment identity `Microsoft.KeyVault/vaults/deploy/action` on the vault. If a pipeline step reads the secret directly, grant that step's identity a data-plane role such as **Key Vault Secrets User** instead. Neither permission replaces permissions to deploy the target resources.
- Don't route secrets through ordinary deployment outputs, job outputs, or artifacts. Secure deployment outputs aren't available through ordinary output-capture paths. Use Key Vault when a separate job or stage needs the value.
- Log masking is a safeguard, not an end-to-end guarantee. Don't echo secrets, enable shell tracing or secret-bearing debug output, or publish resolved parameters files. Transformed values might not be masked. Restrict access to temporary files and remove them when no longer needed.

## Related resources

- Resource documentation:
  - [`Microsoft.KeyVault/vaults`](/azure/templates/microsoft.keyvault/vaults?tabs=bicep)
  - [`Microsoft.KeyVault/vaults/secrets`](/azure/templates/microsoft.keyvault/vaults/secrets?tabs=bicep)
- Azure features:
  - [Managed identities](../../active-directory/managed-identities-azure-resources/overview.md)
  - [Azure Key Vault](/azure/key-vault/general/overview)
- Bicep features:
  - [Secure parameters](parameters.md#secure-parameters)
  - [Reference existing resources in Bicep](existing-resource.md)
  - [The `getSecret` function](bicep-functions-resource.md#getsecret)
- Quickstart templates:
  - [Create a user-assigned managed identity and role assignments](https://github.com/Azure/azure-quickstart-templates/tree/master/modules/Microsoft.ManagedIdentity/user-assigned-identity-role-assignment/1.0)
  - [Create an Azure Key Vault and a secret](https://azure.microsoft.com/resources/templates/key-vault-create/)
  - [Create a Key Vault and a list of secrets](https://azure.microsoft.com/resources/templates/key-vault-secret-create/)
  - [Add custom domain and managed certificate with Front Door](https://github.com/Azure/azure-quickstart-templates/tree/master/quickstarts/microsoft.network/front-door-custom-domain)
- Azure Pipelines:
  - [Secret variables](/azure/devops/pipelines/process/variables#secret-variables)
- GitHub Actions:
  - [Using secrets in GitHub actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions)
  - [About secret scanning](https://docs.github.com/code-security/secret-scanning/about-secret-scanning)
