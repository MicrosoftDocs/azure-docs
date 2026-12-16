---
title: Bicep functions - resources
description: Describes the functions to use in a Bicep file to retrieve values about resources.
ms.topic: reference
ms.custom:
  - devx-track-bicep
  - build-2025
ms.date: 12/14/2026
---

# Resource functions for Bicep

This article describes the Bicep functions for getting resource values.

To get values from the current deployment, see [Deployment value functions](./bicep-functions-deployment.md).

## The `this` namespace

The `this` namespace provides functions for runtime resource state discovery within a resource definition. These functions allow your template to adapt its configuration based on whether a resource already exists in the environment.

- [`this.exists()`](#exists): Returns a bool value indicating whether the resource currently exists.
- [`this.existingResource()`](#existingresource): Returns the object representation of the resource if it exists, or null if it does not.

These functions are generally available in Bicep CLI 0.48.1 or later and emit [language version 2.0](../templates/syntax.md#languageversion-20). For version history, see [Bicep feature availability](./feature-availability.md#feature-matrix).

You can only use `this.exists()` and `this.existingResource()` inside a non-`existing` resource body, and only in properties evaluated at runtime (for example, inside `properties`). They can't be used outside a resource body (such as in variables, outputs, or module parameters), inside an `existing` resource declaration, or in deployment-start properties such as `name`.

## exists

`this.exists()`

Returns a bool value indicating whether the resource currently exists in Azure. This function is evaluated during deployment and is intended for use within resource property assignments to handle conditional logic without requiring separate existing resource declarations. For how `this.exists()` compares with `@onlyIfNotExists()`, see [Create a resource only if it's missing](./resilient-optional-resources.md#pattern-create-a-resource-only-if-its-missing).

Namespace: [this](#the-this-namespace)

### Example

```bicep
resource stg 'Microsoft.Storage/storageAccounts@2026-04-01' = {
  name: 'mystorageaccount'
  location: 'eastus'
  sku: {
    name: 'Standard_LRS'
  }
  kind:  'StorageV2'
  properties:{
    accessTier: this.exists() ? this.existingResource()!.properties.accessTier : 'Cold'
  }
}
```

## existingResource

`this.existingResource()`

Returns the object representation of the resource if it exists, or `null` if it doesn't. This function pairs with [`this.exists()`](#exists). While `exists()` returns a simple boolean, `existingResource()` returns the actual resource object. To read nested properties when the resource might not exist, use the [safe-dereference operator (`.?`)](./operator-safe-dereference.md) with a fallback. Use the [null-forgiving operator (`!`)](./operator-null-forgiving.md) only inside a `this.exists()` check, as in the [`exists` example](#exists). The `!` operator removes the compiler warning but adds no runtime check; if the resource doesn't exist, unguarded `this.existingResource()!` access fails the deployment. For more patterns, see [Handle optional resources and transient failures](./resilient-optional-resources.md).

Namespace: [this](#the-this-namespace)

### Example

```bicep
resource stg 'Microsoft.Storage/storageAccounts@2026-04-01' = {
  name: 'mystorageaccount'
  location: 'eastus'
  sku: {
    name: 'Standard_LRS'  }
  kind:  'StorageV2'
  properties:{
    accessTier: this.existingResource().?properties.accessTier ?? 'Cold'
  }
}
```

## extensionResourceId

`extensionResourceId(resourceId, resourceType, resourceName1, [resourceName2], ...)`

Returns the resource ID for an [extension resource](../management/extension-resource-types.md). An extension resource is a resource type that you apply to another resource to add to its capabilities.

Namespace: [az](bicep-functions.md#namespaces-for-functions).

The first argument must be the fully qualified resource ID of the resource that the extension resource applies to. This requirement is especially important when you deploy a tenant-level resource from a lower scope, such as a subscription or resource group. A value that resolves at tenant scope can fail when the deployment starts from a lower scope.

You can use the `extensionResourceId` function in Bicep files, but you typically don't need it. Instead, use the symbolic name for the resource and access the `id` property. The `id` property returns the fully qualified resource ID.

The basic format of the resource ID returned by this function is:

```json
{scope}/providers/{extensionResourceProviderNamespace}/{extensionResourceType}/{extensionResourceName}
```

The scope segment varies by the resource being extended.

When you apply the extension resource to a **resource**, the resource ID is returned in the following format:

```json
/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/{baseResourceProviderNamespace}/{baseResourceType}/{baseResourceName}/providers/{extensionResourceProviderNamespace}/{extensionResourceType}/{extensionResourceName}
```

When you apply the extension resource to a **resource group**, the format is:

```json
/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/{extensionResourceProviderNamespace}/{extensionResourceType}/{extensionResourceName}
```

When you apply the extension resource to a **subscription**, the format is:

```json
/subscriptions/{subscriptionId}/providers/{extensionResourceProviderNamespace}/{extensionResourceType}/{extensionResourceName}
```

When you apply the extension resource to a **management group**, the format is:

```json
/providers/Microsoft.Management/managementGroups/{managementGroupName}/providers/{extensionResourceProviderNamespace}/{extensionResourceType}/{extensionResourceName}
```

A custom policy definition deployed to a management group is implemented as an extension resource. To create and assign a policy, deploy the following Bicep file to a management group.

```bicep
targetScope = 'managementGroup'

@description('An array of the allowed locations, all other locations will be denied by the created policy.')
param allowedLocations array = [
  'australiaeast'
  'australiasoutheast'
  'australiacentral'
]

resource policyDefinition 'Microsoft.Authorization/policyDefinitions@2025-03-01' = {
  name: 'locationRestriction'
  properties: {
    policyType: 'Custom'
    mode: 'All'
    parameters: {}
    policyRule: {
      if: {
        not: {
          field: 'location'
          in: allowedLocations
        }
      }
      then: {
        effect: 'deny'
      }
    }
  }
}

resource policyAssignment 'Microsoft.Authorization/policyAssignments@2025-03-01' = {
  name: 'locationAssignment'
  properties: {
    policyDefinitionId: policyDefinition.id
  }
}
```

---

Built-in policy definitions are tenant level resources. For an example of deploying a built-in policy definition, see [tenantResourceId](#tenantresourceid).

## getRoleAssignmentName

`getRoleAssignmentName(inputs)`

Returns a deterministic GUID to use as the name of an Azure role assignment, based on the assignment scope, Microsoft Entra principal ID, and role definition ID.

This function requires Bicep CLI version 0.48.1 or later. For other version requirements, see [Bicep feature availability](./feature-availability.md#feature-matrix).

Namespace: [az](bicep-functions.md#namespaces-for-functions).

### Parameters

| Parameter | Required | Type | Description |
|:--- |:--- |:--- |:--- |
| inputs | Yes | object | An object containing the `scope`, `principalId`, and `roleDefinitionId` properties described in the following table. |

The `inputs` object has these required properties:

| Property | Type | Description |
|:--- |:--- |:--- |
| scope | string | The resource ID of the scope at which the role assignment is created. Use a resource, resource group, subscription, or management group ID, or `/` for tenant scope. |
| principalId | string | The Microsoft Entra object ID of the user, group, or service principal to assign the role to. Must be a valid GUID. For a managed identity, use its principal ID, not its Azure resource ID or client ID. |
| roleDefinitionId | string | A fully qualified `Microsoft.Authorization/roleDefinitions` resource ID. A role definition GUID alone isn't valid. |

### Return value

A string containing the deterministic role assignment GUID. The same normalized inputs produce the same name.

### Remarks

The function normalizes its inputs before generating the GUID:

- Converts the scope to lowercase and removes trailing slashes.
- Normalizes the principal ID GUID to lowercase.
- Extracts the final segment of the role definition resource ID and normalizes that GUID to lowercase.

For a scope without trailing slashes and GUIDs in their standard hyphenated format, the result is equivalent to the following expression:

```bicep
guid(
  toLower(scope),
  toLower(principalId),
  toLower(split(roleDefinitionId, '/')[^1]))
```

Consequently, differences in input casing don't change the generated name. Subscription-, management-group-, and tenant-scoped role definition resource IDs with the same role definition GUID also produce the same name for the same scope and principal.

Use the same scope, principal ID, and role definition ID in the role assignment resource as you pass to this function. The function generates a name; it doesn't create a role assignment or look up an existing assignment.

When you use the result as a resource name, the inputs must be available at the start of the deployment. For example, you can't directly use the `principalId` property of a managed identity created in the same Bicep file. To use this function in that case, create the role assignment in a module and pass the identity's principal ID as a module parameter.

> [!IMPORTANT]
> The generated name can differ from names created with an existing `guid()` expression or another naming convention. Don't change the name of an existing role assignment without planning the migration. Azure role assignment names are immutable, and deploying the same scope, principal, and role under a different name can fail with `RoleAssignmentExists`. Keep the existing name, or delete the old assignment before deploying the replacement.

### Examples

The following example generates a name for a role assignment at resource group scope:

```bicep
output roleAssignmentName string = getRoleAssignmentName({
  scope: '/subscriptions/11111111-1111-1111-1111-111111111111/resourceGroups/myRg'
  principalId: '22222222-2222-2222-2222-222222222222'
  roleDefinitionId: '/subscriptions/11111111-1111-1111-1111-111111111111/providers/Microsoft.Authorization/roleDefinitions/33333333-3333-3333-3333-333333333333'
})
```

The output is `eec47c62-a9a9-54dd-b8d8-f9e2839fab35`.

The following example grants a service principal the **Storage Blob Data Reader** role on an existing storage account. The `scope` property of the resource takes the storage account's symbolic name, while the function's `scope` input takes its resource ID.

```bicep
param storageAccountName string
param principalId string

resource storageAccount 'Microsoft.Storage/storageAccounts@2025-06-01' existing = {
  name: storageAccountName
}

resource blobReaderRole 'Microsoft.Authorization/roleDefinitions@2022-04-01' existing = {
  scope: subscription()
  name: '2a2b9908-6ea1-4ae2-8e65-a410df84e7d1'
}

resource roleAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  scope: storageAccount
  name: getRoleAssignmentName({
    scope: storageAccount.id
    principalId: principalId
    roleDefinitionId: blobReaderRole.id
  })
  properties: {
    roleDefinitionId: blobReaderRole.id
    principalId: principalId
    principalType: 'ServicePrincipal'
  }
}
```

For more information, see [Use Bicep to create Azure RBAC resources](scenarios-rbac.md).

## getSecret

`keyVaultName.getSecret(secretName, [secretVersion])`

Returns a secret from an Azure Key Vault. Use this function to pass a secret to a secure string parameter of a Bicep module.

> [!NOTE]
> Use the `az.getSecret(subscriptionId, resourceGroupName, keyVaultName, secretName, [secretVersion])` function in `.bicepparam` files to retrieve key vault secrets. For more information, see [getSecret](./bicep-functions-parameters-file.md#getsecret).

You can only use the `getSecret` function from within the `params` section of a module. You can only use it with a `Microsoft.KeyVault/vaults` resource.

```bicep
module sql './sql.bicep' = {
  name: 'deploySQL'
  params: {
    adminPassword: keyVault.getSecret('vmAdminPassword')
    // Or pin to a specific secret version:
    // adminPassword: keyVault.getSecret('vmAdminPassword', '1234567890abcdef1234567890abcdef')
  }
}
```

You get an error if you attempt to use this function in any other part of the Bicep file. You also get an error if you use this function with string interpolation, even when used in the params section.

Use the function only with a module parameter that has the `@secure()` decorator.

The key vault must have `enabledForTemplateDeployment` set to `true`. The deployment principal needs the [Azure RBAC](../../role-based-access-control/overview.md) action `Microsoft.KeyVault/vaults/deploy/action` on the vault, in addition to permissions for the deployment and its target resources. This RBAC action authorizes ARM to retrieve the secret; it's distinct from direct secret data-plane access. For more information, see [Key Vault permission boundaries](key-vault-parameter.md#understand-the-permission-boundaries).

A [namespace qualifier](bicep-functions.md#namespaces-for-functions) isn't needed because the function is used with a resource type.

### Parameters

| Parameter | Required | Type | Description |
|:--- |:--- |:--- |:--- |
| secretName | Yes | string | The name of the secret stored in a key vault. |
| secretVersion | No | string | The version of the secret stored in the key vault. If omitted, the latest version of the secret is used. |

### Return value

The secret value for the secret name.

### Example

The following Bicep file is used as a module. It has an `adminPassword` parameter defined with the `@secure()` decorator.

```bicep
param sqlServerName string
param adminLogin string

@secure()
param adminPassword string

resource sqlServer 'Microsoft.Sql/servers@2024-11-01-preview' = {
  ...
}
```

The following Bicep file consumes the preceding Bicep file as a module. The Bicep file references an existing key vault, and calls the `getSecret` function to retrieve the key vault secret, and then passes the value as a parameter to the module.

```bicep
param sqlServerName string
param adminLogin string

param subscriptionId string
param kvResourceGroup string
param kvName string

resource keyVault 'Microsoft.KeyVault/vaults@2025-05-01' existing = {
  name: kvName
  scope: resourceGroup(subscriptionId, kvResourceGroup )
}

module sql './sql.bicep' = {
  name: 'deploySQL'
  params: {
    sqlServerName: sqlServerName
    adminLogin: adminLogin
    adminPassword: keyVault.getSecret('vmAdminPassword')
  }
}
```

<a id="listkeys"></a>
<a id="list"></a>

## list*

`resourceName.list([apiVersion], [functionValues])`

You can call a list function for any resource type with an operation that starts with `list`. Some common usages are `list`, `listKeys`, `listKeyValue`, and `listSecrets`.

The syntax for this function varies by the name of the list operation. The returned values also vary by operation. For resource types that model `list*` operations in their type definitions (such as `Microsoft.Storage/storageAccounts`), Bicep provides typed completions and property validation; for operations not modeled in the type definition, Bicep falls back to an untyped wildcard overload.

With [Bicep CLI version 0.4.X or higher](./install.md), you call the list function by using the [accessor operator](operators-access.md#function-accessor). For example, `storageAccount.listKeys()`.

A [namespace qualifier](bicep-functions.md#namespaces-for-functions) isn't needed because the function is used with a resource type.

### Parameters

| Parameter | Required | Type | Description |
|:--- |:--- |:--- |:--- |
| apiVersion | No | string | If you don't provide this parameter, the API version for the resource is used. Only provide a custom API version when you need the function to be run with a specific version. Use the format, **yyyy-mm-dd**. |
| functionValues | No | object | An object that has values for the function. Only provide this object for functions that support receiving an object with parameter values, such as `listAccountSas` on a storage account. An example of passing function values is shown in this article. |

### Valid uses

Use the `list` functions in resource properties designed to handle secrets. Don't return sensitive results in ordinary outputs: those values are stored in deployment history and are readable by users with deployment-read access. With Bicep 0.35.1 or later, a module can return a sensitive result through an output marked `@secure()` for its parent to consume. See [Secure outputs](outputs.md#secure-outputs) for supported consumers and retrieval restrictions. Use Key Vault for durable sharing across independent deployments.

When you use a `list` function with an [iterative `for` loop](loops.md), you can call it inside the loop body for runtime resource properties. You can't use it in the collection or `range()` expression being iterated over, because the loop count must be known at the start of the deployment before the `list` function is resolved.

If you use a `list` function in a resource that is conditionally deployed, the function is evaluated even if the resource isn't deployed. You get an error if the `list` function refers to a resource that doesn't exist. Use the [conditional expression **?:** operator](./operators-logical.md#conditional-expression--) to make sure the function is only evaluated when the resource is being deployed.

The [`use-recognized-resource-type`](./linter-rule-use-recognized-resource-type.md) linter rule flags any referenced resource that uses an unrecognized or invalid resource type.

### Return value

The returned object varies by the `list` function you use. For example, the `listKeys` function for a storage account returns the following format:

```json
{
  "keys": [
    {
      "keyName": "key1",
      "permissions": "Full",
      "value": "{value}"
    },
    {
      "keyName": "key2",
      "permissions": "Full",
      "value": "{value}"
    }
  ]
}
```

Other `list` functions have different return formats. Consult the operation's REST API reference for its response schema. Don't put secret-bearing results in ordinary outputs just to inspect their format.

### List example

The following example deploys a storage account and then calls `listKeys` on that storage account. The key is used when setting a value for [deployment scripts](../templates/deployment-script-template.md).

```bicep
resource storageAccount 'Microsoft.Storage/storageAccounts@2025-06-01' = {
  name: 'dscript${uniqueString(resourceGroup().id)}'
  location: location
  kind: 'StorageV2'
  sku: {
    name: 'Standard_LRS'
  }
}

resource dScript 'Microsoft.Resources/deploymentScripts@2023-08-01' = {
  name: 'scriptWithStorage'
  location: location
  ...
  properties: {
    azCliVersion: '2.89.1'
    storageAccountSettings: {
      storageAccountName: storageAccount.name
      storageAccountKey: storageAccount.listKeys().keys[0].value
    }
    ...
  }
}
```

The next fragment shows a `list` function that takes a parameter object—in this case, `listAccountSas`. Pass an object with an expiry time in the future (for example, computed from `utcNow()` using `dateTimeAdd()`):

```bicep
param sasExpiry string = dateTimeAdd(utcNow('u'), 'PT1H')
param accountSasProperties object = {
  signedServices: 'b'
  signedPermission: 'r'
  signedExpiry: sasExpiry
  signedResourceTypes: 's'
}

// Inside a resource property that expects a SAS token:
// sasToken: storageAccount.listAccountSas('2025-06-01', accountSasProperties).accountSasToken
```

### Implementations

The following table shows possible uses of `list*` functions.

| Resource type | Function name |
| ------------- | ------------- |
| Microsoft.Addons/supportProviders | listsupportplaninfo |
| Microsoft.AnalysisServices/servers | [listGatewayStatus](/rest/api/analysisservices/servers/listgatewaystatus) |
| Microsoft.ApiManagement/service/authorizationServers | [listSecrets](/rest/api/apimanagement/current-ga/authorization-server/list-secrets) |
| Microsoft.ApiManagement/service/gateways | [listKeys](/rest/api/apimanagement/current-ga/gateway/list-keys) |
| Microsoft.ApiManagement/service/identityProviders | [listSecrets](/rest/api/apimanagement/current-ga/identity-provider/list-secrets) |
| Microsoft.ApiManagement/service/namedValues | [listValue](/rest/api/apimanagement/current-ga/named-value/list-value) |
| Microsoft.ApiManagement/service/openidConnectProviders | [listSecrets](/rest/api/apimanagement/current-ga/openid-connect-provider/list-secrets) |
| Microsoft.ApiManagement/service/subscriptions | [listSecrets](/rest/api/apimanagement/current-ga/subscription/list-secrets) |
| Microsoft.AppConfiguration/configurationStores | [ListKeys](/rest/api/appconfiguration/stable/configuration-stores/list-keys) |
| Microsoft.AppPlatform/Spring | [listTestKeys](/rest/api/azurespringapps/services/list-test-keys) |
| Microsoft.Automation/automationAccounts | [listKeys](/rest/api/automation/keys/listbyautomationaccount) |
| Microsoft.Batch/batchAccounts | [listkeys](/rest/api/batchmanagement/batchaccount/getkeys) |
| Microsoft.BatchAI/workspaces/experiments/jobs | listoutputfiles |
| Microsoft.BotService/botServices/channels | [listChannelWithKeys](https://github.com/Azure/azure-rest-api-specs/blob/master/specification/botservice/resource-manager/Microsoft.BotService/stable/2020-06-02/botservice.json#L553) |
| Microsoft.Cache/redis | [listKeys](/rest/api/redis/redis/list-keys) |
| Microsoft.CognitiveServices/accounts | [listKeys](/rest/api/aiservices/accountmanagement/accounts/list-keys) |
| Microsoft.ContainerRegistry/registries | [listCredentials](/rest/api/containerregistry/registries/listcredentials) |
| Microsoft.ContainerRegistry/registries | [listUsages](/rest/api/containerregistry/registries/listusages) |
| Microsoft.ContainerRegistry/registries/agentpools | listQueueStatus |
| Microsoft.ContainerRegistry/registries/buildTasks | listSourceRepositoryProperties |
| Microsoft.ContainerRegistry/registries/buildTasks/steps | listBuildArguments |
| Microsoft.ContainerRegistry/registries/taskruns | listDetails |
| Microsoft.ContainerRegistry/registries/webhooks | [listEvents](/rest/api/containerregistry/webhooks/listevents) |
| Microsoft.ContainerRegistry/registries/runs | [listLogSasUrl](/rest/api/containerregistry/runs/getlogsasurl) |
| Microsoft.ContainerRegistry/registries/tasks | [listDetails](/rest/api/containerregistry/tasks/getdetails) |
| Microsoft.ContainerService/managedClusters | [listClusterAdminCredential](/rest/api/aks/managedclusters/listclusteradmincredentials) |
| Microsoft.ContainerService/managedClusters | [listClusterMonitoringUserCredential](/rest/api/aks/managedclusters/listclustermonitoringusercredentials) |
| Microsoft.ContainerService/managedClusters | [listClusterUserCredential](/rest/api/aks/managedclusters/listclusterusercredentials) |
| Microsoft.ContainerService/managedClusters/accessProfiles | [listCredential](/rest/api/aks/managedclusters/getaccessprofile) |
| Microsoft.DataBox/jobs | listCredentials |
| Microsoft.DataFactory/datafactories/gateways | listauthkeys |
| Microsoft.DataFactory/factories/integrationruntimes | [listauthkeys](/rest/api/datafactory/integrationruntimes/listauthkeys) |
| Microsoft.DataLakeAnalytics/accounts/storageAccounts/Containers | [listSasTokens](/rest/api/datalakeanalytics/storageaccounts/listsastokens) |
| Microsoft.DataShare/accounts/shares | [listSynchronizations](/rest/api/datashare/2020-09-01/shares/listsynchronizations) |
| Microsoft.DataShare/accounts/shareSubscriptions | [listSourceShareSynchronizationSettings](/rest/api/datashare/2020-09-01/sharesubscriptions/listsourcesharesynchronizationsettings) |
| Microsoft.DataShare/accounts/shareSubscriptions | [listSynchronizationDetails](/rest/api/datashare/2020-09-01/sharesubscriptions/listsynchronizationdetails) |
| Microsoft.DataShare/accounts/shareSubscriptions | [listSynchronizations](/rest/api/datashare/2020-09-01/sharesubscriptions/listsynchronizations) |
| Microsoft.Devices/iotHubs | [listkeys](/rest/api/iothub/iothubresource/listkeys) |
| Microsoft.Devices/iotHubs/iotHubKeys | [listkeys](/rest/api/iothub/iothubresource/getkeysforkeyname) |
| Microsoft.Devices/provisioningServices/keys | [listkeys](/rest/api/iot-dps/iotdpsresource/listkeysforkeyname) |
| Microsoft.Devices/provisioningServices | [listkeys](/rest/api/iot-dps/iotdpsresource/listkeys) |
| Microsoft.DevTestLab/labs | [ListVhds](/rest/api/dtl/labs/listvhds) |
| Microsoft.DevTestLab/labs/schedules | [ListApplicable](/rest/api/dtl/schedules/listapplicable) |
| Microsoft.DevTestLab/labs/users/serviceFabrics | [ListApplicableSchedules](/rest/api/dtl/servicefabrics/listapplicableschedules) |
| Microsoft.DevTestLab/labs/virtualMachines | [ListApplicableSchedules](/rest/api/dtl/virtualmachines/listapplicableschedules) |
| Microsoft.DocumentDB/databaseAccounts | [listKeys](/rest/api/cosmos-db-resource-provider/2021-11-15-preview/database-accounts/list-keys?tabs=HTTP) |
| Microsoft.DocumentDB/databaseAccounts/notebookWorkspaces | [listConnectionInfo](/rest/api/cosmos-db-resource-provider/2023-03-15-preview/notebook-workspaces/list-connection-info?tabs=HTTP) |
| Microsoft.DomainRegistration | [listDomainRecommendations](/rest/api/appservice/domains/listrecommendations) |
| Microsoft.DomainRegistration/topLevelDomains | [listAgreements](/rest/api/appservice/topleveldomains/listagreements) |
| Microsoft.EventGrid/domains | [listKeys](/rest/api/eventgrid/controlplane/domains/list-shared-access-keys) |
| Microsoft.EventGrid/topics | [listKeys](/rest/api/eventgrid/controlplane/topics/list-shared-access-keys) |
| Microsoft.EventHub/namespaces/authorizationRules | [listkeys](/rest/api/eventhub) |
| Microsoft.EventHub/namespaces/disasterRecoveryConfigs/authorizationRules | [listkeys](/rest/api/eventhub) |
| Microsoft.EventHub/namespaces/eventhubs/authorizationRules | [listkeys](/rest/api/eventhub) |
| Microsoft.ImportExport/jobs | [listBitLockerKeys](/rest/api/storageimportexport/bitlockerkeys/list) |
| Microsoft.Kusto/Clusters/Databases | [ListPrincipals](/rest/api/azurerekusto/databases/listprincipals) |
| Microsoft.LabServices/labs/users | [list](/rest/api/labservices/users/list-by-lab) |
| Microsoft.LabServices/labs/virtualMachines | [list](/rest/api/labservices/virtual-machines/list-by-lab) |
| Microsoft.Logic/integrationAccounts/agreements | [listContentCallbackUrl](/rest/api/logic/agreements/listcontentcallbackurl) |
| Microsoft.Logic/integrationAccounts/assemblies | [listContentCallbackUrl](/rest/api/logic/integrationaccountassemblies/listcontentcallbackurl) |
| Microsoft.Logic/integrationAccounts | [listCallbackUrl](/rest/api/logic/integrationaccounts/getcallbackurl) |
| Microsoft.Logic/integrationAccounts | [listKeyVaultKeys](/rest/api/logic/integrationaccounts/listkeyvaultkeys) |
| Microsoft.Logic/integrationAccounts/maps | [listContentCallbackUrl](/rest/api/logic/maps/listcontentcallbackurl) |
| Microsoft.Logic/integrationAccounts/partners | [listContentCallbackUrl](/rest/api/logic/partners/listcontentcallbackurl) |
| Microsoft.Logic/integrationAccounts/schemas | [listContentCallbackUrl](/rest/api/logic/schemas/listcontentcallbackurl) |
| Microsoft.Logic/workflows | [listCallbackUrl](/rest/api/logic/workflows/listcallbackurl) |
| Microsoft.Logic/workflows | [listSwagger](/rest/api/logic/workflows/listswagger) |
| Microsoft.Logic/workflows/runs/actions | [listExpressionTraces](/rest/api/logic/workflowrunactions/listexpressiontraces) |
| Microsoft.Logic/workflows/runs/actions/repetitions | [listExpressionTraces](/rest/api/logic/workflowrunactionrepetitions/listexpressiontraces) |
| Microsoft.Logic/workflows/triggers | [listCallbackUrl](/rest/api/logic/workflowtriggers/listcallbackurl) |
| Microsoft.Logic/workflows/versions/triggers | [listCallbackUrl](/rest/api/logic/workflowversions/listcallbackurl) |
| Microsoft.MachineLearning/webServices | [listkeys](/rest/api/machinelearning/webservices/listkeys) |
| Microsoft.MachineLearning/Workspaces | listworkspacekeys |
| Microsoft.MachineLearningServices/workspaces/computes | [listKeys](/rest/api/azureml/compute/list-keys) |
| Microsoft.MachineLearningServices/workspaces/computes | [listNodes](/rest/api/azureml/compute/list-nodes) |
| Microsoft.MachineLearningServices/workspaces | [listKeys](/rest/api/azureml/workspaces/list-keys) |
| Microsoft.Maps/accounts | [listKeys](/rest/api/maps-management/accounts/listkeys) |
| Microsoft.Media/mediaservices/assets | listContainerSas |
| Microsoft.Media/mediaservices/assets | listStreamingLocators |
| Microsoft.Media/mediaservices/streamingLocators | listContentKeys |
| Microsoft.Media/mediaservices/streamingLocators | listPaths |
| Microsoft.Network/applicationSecurityGroups | listIpConfigurations |
| Microsoft.NotificationHubs/Namespaces/authorizationRules | [listkeys](/rest/api/notificationhubs/namespaces/listkeys) |
| Microsoft.NotificationHubs/Namespaces/NotificationHubs/authorizationRules | [listkeys](/rest/api/notificationhubs/notificationhubs/listkeys) |
| Microsoft.OperationalInsights/workspaces | [list](/rest/api/loganalytics/workspaces/list) |
| Microsoft.OperationalInsights/workspaces | listKeys |
| Microsoft.PolicyInsights/remediations | [listDeployments](/rest/api/policy/remediations/listdeploymentsatresourcegroup) |
| Microsoft.RedHatOpenShift/openShiftClusters | [listCredentials](/rest/api/openshift/standard/open-shift-clusters/list-credentials) |
| Microsoft.Relay/namespaces/disasterRecoveryConfigs/authorizationRules | listkeys |
| Microsoft.Search/searchServices | [listAdminKeys](/rest/api/searchmanagement/2021-04-01-preview/admin-keys/get) |
| Microsoft.Search/searchServices | [listQueryKeys](/rest/api/searchmanagement/2021-04-01-preview/query-keys/list-by-search-service) |
| Microsoft.SignalRService/SignalR | [listkeys](/rest/api/signalr/signalr/listkeys) |
| Microsoft.Storage/storageAccounts | [listAccountSas](/rest/api/storagerp/storageaccounts/listaccountsas) |
| Microsoft.Storage/storageAccounts | [listkeys](/rest/api/storagerp/storageaccounts/listkeys) |
| Microsoft.Storage/storageAccounts | [listServiceSas](/rest/api/storagerp/storageaccounts/listservicesas) |
| Microsoft.StorSimple/managers/devices | [listFailoverSets](/rest/api/storsimple/devices/listfailoversets) |
| Microsoft.StorSimple/managers/devices | [listFailoverTargets](/rest/api/storsimple/devices/listfailovertargets) |
| Microsoft.StorSimple/managers | [listActivationKey](/rest/api/storsimple/managers/getactivationkey) |
| Microsoft.StorSimple/managers | [listPublicEncryptionKey](/rest/api/storsimple/managers/getpublicencryptionkey) |
| Microsoft.Synapse/workspaces/integrationRuntimes | [listAuthKeys](/rest/api/synapse/integrationruntimeauthkeys/list) |
| Microsoft.Web/connectionGateways | ListStatus |
| microsoft.web/connections | listconsentlinks |
| Microsoft.Web/customApis | listWsdlInterfaces |
| microsoft.web/locations | listwsdlinterfaces |
| microsoft.web/apimanagementaccounts/apis/connections | listconnectionkeys |
| microsoft.web/apimanagementaccounts/apis/connections | listsecrets |
| microsoft.web/sites/backups | [list](/rest/api/appservice/webapps/listbackups) |
| Microsoft.Web/sites/config | [list](/rest/api/appservice/webapps/listconfigurations) |
| microsoft.web/sites/functions | [listkeys](/rest/api/appservice/webapps/listfunctionkeys)
| microsoft.web/sites/functions | [listsecrets](/rest/api/appservice/webapps/listfunctionsecrets) |
| microsoft.web/sites/hybridconnectionnamespaces/relays | [listkeys](/rest/api/appservice/appserviceplans/listhybridconnectionkeys) |
| microsoft.web/sites | [listsyncfunctiontriggerstatus](/rest/api/appservice/webapps/listsyncfunctiontriggers) |
| microsoft.web/sites/slots/functions | [listsecrets](/rest/api/appservice/webapps/listfunctionsecretsslot) |
| microsoft.web/sites/slots/backups | [list](/rest/api/appservice/webapps/listbackupsslot) |
| Microsoft.Web/sites/slots/config | [list](/rest/api/appservice/webapps/listconfigurationsslot) |
| microsoft.web/sites/slots/functions | [listsecrets](/rest/api/appservice/webapps/listfunctionsecretsslot) |

To determine which resource types have a list operation, use the following options:

* View the [REST API operations](/rest/api/) for a resource provider, and look for list operations. For example, storage accounts have the [listKeys operation](/rest/api/storagerp/storageaccounts).
* Use the [Get-​AzProvider​Operation](/powershell/module/az.resources/get-azprovideroperation) PowerShell cmdlet. The following example gets all list operations for storage accounts:

  ```powershell
  Get-AzProviderOperation -OperationSearchString "Microsoft.Storage/*" | where {$_.Operation -like "*list*"} | FT Operation
  ```

* Use the following Azure CLI command to filter only the list operations:

  ```azurecli
  az provider operation show --namespace Microsoft.Storage --query "resourceTypes[?name=='storageAccounts'].operations[].name | [?contains(@, 'list')]"
  ```

## managementGroupResourceId

`managementGroupResourceId([managementGroupId], resourceType, resourceName1, [resourceName2], ...)`

Returns the unique identifier for a resource deployed at the management group level.

Namespace: [az](bicep-functions.md#namespaces-for-functions).

The `managementGroupResourceId` function is available in Bicep files, but you typically don't need it. Instead, use the symbolic name for the resource and access the `id` property.

### Parameters

| Parameter | Required | Type | Description |
|:--- |:--- |:--- |:--- |
| managementGroupId | No | string | The unique identifier of the target management group (not its display name). If omitted, the current deployment's management group is used (valid only in management group deployments). Provide this parameter when referencing a resource in another management group or from another deployment scope. |
| resourceType | Yes | string | The resource type including the resource provider namespace. |
| resourceName1 | Yes | string | The name of the resource. |
| resourceName2, ... | No | string | Additional name segments for child resources. |

The identifier is returned in the following format:

```json
/providers/Microsoft.Management/managementGroups/{managementGroupName}/providers/{resourceType}/{resourceName}
```

### Remarks

Use this function to get the resource ID for resources that are [deployed to the management group](deploy-to-management-group.md) rather than a resource group. The returned ID differs from the value returned by the [resourceId](#resourceid) function by not including a subscription ID and a resource group value.

### managementGroupResourceID example

The following template creates and assigns a policy definition at the current management group scope. It uses the `managementGroupResourceId` function to get the resource ID for the policy definition.

```bicep
targetScope = 'managementGroup'

@description('An array of the allowed locations, all other locations will be denied by the created policy.')
param allowedLocations array = [
  'australiaeast'
  'australiasoutheast'
  'australiacentral'
]

var policyDefinitionName = 'LocationRestriction'

resource policyDefinition 'Microsoft.Authorization/policyDefinitions@2025-03-01' = {
  name: policyDefinitionName
  properties: {
    policyType: 'Custom'
    mode: 'All'
    parameters: {}
    policyRule: {
      if: {
        not: {
          field: 'location'
          in: allowedLocations
        }
      }
      then: {
        effect: 'deny'
      }
    }
  }
}

resource location_lock 'Microsoft.Authorization/policyAssignments@2025-03-01' = {
  name: 'location-lock'
  properties: {
    policyDefinitionId: managementGroupResourceId('Microsoft.Authorization/policyDefinitions', policyDefinitionName)
  }
  dependsOn: [
    policyDefinition
  ]
}
```

To reference a policy definition in a different management group (or from another deployment scope), pass its management group ID as the first argument:

```bicep
param targetManagementGroupId string

output policyDefId string = managementGroupResourceId(targetManagementGroupId, 'Microsoft.Authorization/policyDefinitions', 'LocationRestriction')
```

## pickZones

`pickZones(providerNamespace, resourceType, location, [numberOfZones], [offset])`

Determines whether a resource type supports zones for a region. This function **only supports zonal resources**. Zone redundant services return an empty array. For more information, see [Azure services that support availability zones](/azure/reliability/availability-zones-service-support).

Namespace: [az](bicep-functions.md#namespaces-for-functions).

### Parameters

| Parameter | Required | Type | Description |
|:--- |:--- |:--- |:--- |
| providerNamespace | Yes | string | The resource provider namespace for the resource type to check for zone support. |
| resourceType | Yes | string | The resource type to check for zone support. |
| location | Yes | string | The region to check for zone support. |
| numberOfZones | No | integer | The number of logical zones to return. The default is 1. The number must be a positive integer from 1 to 3. Use 1 for single-zoned resources. For multi-zoned resources, the value must be less than or equal to the number of supported zones. |
| offset | No | integer | The offset from the starting logical zone. The function returns an error if offset plus numberOfZones exceeds the number of supported zones. |

### Return value

An array with the supported zones. When you use the default values for `offset` and `numberOfZones`, a resource type and region that supports zones returns the following array:

```json
[
  "1"
]
```

When you set the `numberOfZones` parameter to 3, it returns:

```json
[
  "1",
  "2",
  "3"
]
```

When the resource type or region doesn't support zones, the function returns an empty array.

```json
[
]
```

### Remarks

Azure Availability Zones fall into two categories - zonal and zone-redundant. Use the `pickZones` function to return an availability zone for a zonal resource. For zone redundant services (ZRS), the function returns an empty array. Zonal resources typically have a `zones` property at the top level of the resource definition. To determine the category of support for availability zones, see [Azure services that support availability zones](/azure/reliability/availability-zones-service-support).

To determine if a given Azure region or location supports availability zones, call the `pickZones` function with a zonal resource type, such as `Microsoft.Network/publicIPAddresses`. If the response isn't empty, the region supports availability zones.

### pickZones example

The following Bicep file shows three results for using the `pickZones` function.

```bicep
output supported array = pickZones('Microsoft.Compute', 'virtualMachines', 'westus2')
output notSupportedRegion array = pickZones('Microsoft.Compute', 'virtualMachines', 'westus')
output notSupportedType array = pickZones('Microsoft.Cdn', 'profiles', 'westus2')
```

The output from the preceding examples returns three arrays.

| Name | Type | Value |
| ---- | ---- | ----- |
| supported | array | [ "1" ] |
| notSupportedRegion | array | [] |
| notSupportedType | array | [] |

Use the response from `pickZones` to decide whether to provide null for zones or assign virtual machines to different zones.

## providers

**The providers function is deprecated in Bicep.** Don't use it. If you used this function to get an API version for the resource provider, provide a specific API version in your Bicep file. Using a dynamically returned API version can break your template if the properties change between versions.

The [providers operation](/rest/api/resources/providers) is still available through the REST API. You can use it outside of a Bicep file to get information about a resource provider.

Namespace: [az](bicep-functions.md#namespaces-for-functions).

## reference

`reference(resourceName or resourceIdentifier, [apiVersion], ['Full'])`

Returns an object that represents a resource's runtime state. The output and behavior of the `reference` function depend heavily on how each resource provider (RP) implements its PUT and GET responses.

Namespace: [az](bicep-functions.md#namespaces-for-functions).

### Parameters

| Parameter | Required | Type | Description |
|:--- |:--- |:--- |:--- |
| resourceName or resourceIdentifier | Yes | string | The name or fully qualified resource ID of the resource. Provide the resource ID (for example, `storageAccount.id`) when referencing a resource outside the current template, when the name is ambiguous, or when passing a runtime resource name in Bicep. |
| apiVersion | No | string | API version of the specified resource (for example, `'2025-06-01'`). **Required** when referencing a resource that isn't provisioned in the same template or when passing a resource ID. |
| `'Full'` | No | string | Pass `'Full'` to return the complete resource object (including top-level fields such as `id`, `location`, `identity`, and `properties`). If omitted, only the resource's `properties` object is returned. |

### Return value

An object representing either the resource's `properties` object (by default) or the full resource envelope (when `'Full'` is specified). For more details on ARM `reference()` behavior, see [reference function in ARM templates](../templates/template-functions-resource.md#reference).

### Remarks

Bicep files provide access to the `reference` function, although you typically don't need it. Instead, use the symbolic name of the resource (for example, `storageAccount.properties`).

Because `reference()` is evaluated at runtime, you can use it in runtime contexts such as resource `properties`, outputs, and inlined variables, but **not** in deployment-start properties such as a resource's `name`, `location`, `scope`, or `zones` (or in loop counts). The same rule generally applies to runtime properties accessed through a symbolic name, whereas compile-time/deployment-start properties such as `name`, `id`, `type`, and `apiVersion` can be accessed without emitting `reference()`.

If you reference a conditionally deployed resource, make sure the expression is guarded with a [conditional expression (`?:`)](./operators-logical.md#conditional-expression--) so it's only evaluated when the resource is deployed.

The following example deploys a storage account. The first two outputs return the same `properties` object—notice that `reference()` takes the resource's `id` and `apiVersion` rather than the Bicep symbolic name as a literal string:

```bicep
param storageAccountName string = uniqueString(resourceGroup().id)
param location string = resourceGroup().location

resource storageAccount 'Microsoft.Storage/storageAccounts@2025-06-01' = {
  name: storageAccountName
  location: location
  kind: 'Storage'
  sku: {
    name: 'Standard_LRS'
  }
}

output storageObjectSymbolic object = storageAccount.properties
output storageObjectReference object = reference(storageAccount.id, storageAccount.apiVersion)
output storageName string = storageAccount.name
output storageLocation string = storageAccount.location
```

To get a property from an existing resource that you didn't deploy in the template, use the `existing` keyword:

```bicep
param storageAccountName string

resource storageAccount 'Microsoft.Storage/storageAccounts@2025-06-01' existing = {
  name: storageAccountName
}

// use later in template as often as needed
output blobAddress string = storageAccount.properties.primaryEndpoints.blob
```

To reference a resource that's nested inside a parent resource, use the [nested accessor](operators-access.md#nested-resource-accessor) (`::`). You only use this syntax when you're accessing the nested resource from outside of the parent resource.

```bicep
vNet1::subnet1.properties.addressPrefix
```

If you attempt to reference a resource that doesn't exist, you get the `NotFound` error and your deployment fails. The [`use-recognized-resource-type`](./linter-rule-use-recognized-resource-type.md) linter rule flags any referenced resource that uses an unrecognized or invalid resource type.

## resourceId

`resourceId([subscriptionId], [resourceGroupName], resourceType, resourceName1, [resourceName2], ...)`

Returns the unique identifier of a resource.

Namespace: [az](bicep-functions.md#namespaces-for-functions).

The `resourceId` function is available in Bicep files, but you typically don't need it. Instead, use the symbolic name for the resource and access the `id` property.

Use this function when the resource name is ambiguous or not provisioned within the same Bicep file. The format of the returned identifier varies based on whether the deployment happens at the scope of a resource group, subscription, management group, or tenant.

For example:

```bicep
param storageAccountName string
param location string = resourceGroup().location

resource storageAccount 'Microsoft.Storage/storageAccounts@2025-06-01' = {
  name: storageAccountName
  location: location
  kind: 'Storage'
  sku: {
    name: 'Standard_LRS'
  }
}

output storageID string = storageAccount.id
```

To get the resource ID for a resource that isn't deployed in the Bicep file, use the existing keyword.

```bicep
param storageAccountName string

resource storageAccount 'Microsoft.Storage/storageAccounts@2025-06-01' existing = {
  name: storageAccountName
}

output storageID string = storageAccount.id
```

For more information, see the [JSON template resourceId function](../templates/template-functions-resource.md#resourceid).

## roleDefinitions

`roleDefinitions(roleName)`

Returns information about the specified role definition, including `id` and `roleDefinitionId`. It's a name-based helper for Azure RBAC role assignments. Instead of requiring you to hardcode the GUID of a custom or built-in role definition (like Contributor, Reader, and others), it lets you provide the custom or built-in role’s display name, and the function resolves the corresponding role definition information at deployment time.

Namespace: [az](bicep-functions.md#namespaces-for-functions).

### Parameters

| Parameter | Required | Type | Description |
|:--- |:--- |:--- |:--- |
| roleName | Yes | string | The display name of the role definition. |

### Return value

An object representing the role definition, with `id` (the role definition resource ID) and `roleDefinitionId` properties. Because role names are resolved at deployment time by Azure Resource Manager rather than validated at compile time, verify that the display name uniquely matches an existing role definition in your target scope (or use an explicit role definition GUID with `subscriptionResourceId()` / `tenantResourceId()` when ambiguity is possible).

### Examples

The following Bicep code creates a deterministic Azure RBAC role assignment that grants a specified principal the **Storage Blob Data Reader** built-in role at the deployment scope by resolving the role definition by name at deployment time.

```bicep
@description('Specifies the role definition ID used in the role assignment.')
param roleDefinitionName string = 'Storage Blob Data Reader'

@description('Specifies the principal ID assigned to the role.')
param principalId string

var roleAssignmentName= guid(principalId, roleDefinitionName, resourceGroup().id)
resource roleAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: roleAssignmentName
  properties: {
    roleDefinitionId: roleDefinitions(roleDefinitionName).id
    principalId: principalId
  }
}

```

For more information, see the [JSON template resourceId function](../templates/template-functions-resource.md#roledefinitions).

## subscriptionResourceId

`subscriptionResourceId([subscriptionId], resourceType, resourceName1, [resourceName2], ...)`

Returns the unique identifier for a resource deployed at the subscription level.

Namespace: [az](bicep-functions.md#namespaces-for-functions).

The `subscriptionResourceId` function is available in Bicep files, but typically you don't need it. Instead, use the symbolic name for the resource and access the `id` property.

The identifier is returned in the following format:

```json
/subscriptions/{subscriptionId}/providers/{resourceProviderNamespace}/{resourceType}/{resourceName}
```

### Remarks

Use this function to get the resource ID for resources that are [deployed to the subscription](deploy-to-subscription.md) rather than a resource group. The returned ID differs from the value returned by the [resourceId](#resourceid) function by not including a resource group value.

### subscriptionResourceId example

The following Bicep file assigns a built-in role at resource group scope. It uses the `subscriptionResourceId` function to get the resource ID for built-in roles. (To deploy the template at subscription scope instead, add `targetScope = 'subscription'` and replace `resourceGroup().id` with `subscription().id` in the `guid()` call.)

```bicep
@description('Principal Id')
param principalId string

@allowed([
  'Owner'
  'Contributor'
  'Reader'
])
@description('Built-in role to assign')
param builtInRoleType string

var roleDefinitionId = {
  Owner: {
    id: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '8e3af657-a8ff-443c-a75c-2fe8c4bcb635')
  }
  Contributor: {
    id: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'b24988ac-6180-42a0-ab88-20f7382dd24c')
  }
  Reader: {
    id: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'acdd72a7-3385-48ef-bd42-f606fba81ae7')
  }
}

resource roleAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(resourceGroup().id, principalId, roleDefinitionId[builtInRoleType].id)
  properties: {
    roleDefinitionId: roleDefinitionId[builtInRoleType].id
    principalId: principalId
  }
}
```

## tenantResourceId

`tenantResourceId(resourceType, resourceName1, [resourceName2], ...)`

Returns the unique identifier for a resource deployed at the tenant level.

Namespace: [az](bicep-functions.md#namespaces-for-functions).

The `tenantResourceId` function is available in Bicep files, but typically you don't need it. Instead, use the symbolic name for the resource and access the `id` property.

The identifier is returned in the following format:

```json
/providers/{resourceProviderNamespace}/{resourceType}/{resourceName}
```

Built-in policy definitions are tenant level resources. To deploy a policy assignment that references a built-in policy definition, use the `tenantResourceId` function.

```bicep
@description('Specifies the ID of the policy definition or policy set definition being assigned.')
param policyDefinitionID string = '0a914e76-4921-4c19-b460-a2d36003525a'

@description('Specifies the name of the policy assignment, can be used defined or an idempotent name as the defaultValue provides.')
param policyAssignmentName string = guid(policyDefinitionID, resourceGroup().name)

resource policyAssignment 'Microsoft.Authorization/policyAssignments@2025-03-01' = {
  name: policyAssignmentName
  properties: {
    policyDefinitionId: tenantResourceId('Microsoft.Authorization/policyDefinitions', policyDefinitionID)
  }
}
```

## toLogicalZone

`toLogicalZone(subscriptionId, location, physicalZone)`

Returns the logical availability zone (for example, `1`, `2`, or `3`) that corresponds to a physical availability zone for a specified subscription in a given Azure region.

Namespace: [az](bicep-functions.md#namespaces-for-functions)

### Parameters

| Parameter | Required | Type | Description |
|:--- |:--- |:--- |:--- |
| subscriptionId | Yes | string | The ID of the Azure subscription, such as `aaaa0a0a-bb1b-cc2c-dd3d-eeeeee4e4e4e`. |
| location | Yes | string | The Azure region that supports availability zones, such as `westus2`. |
| physicalZone | Yes | string | The physical availability zone identifier (for example, a data center-specific identifier like `westus2-az1`). |

### Return value

A string representing the logical availability zone (for example, `1`, `2`, or `3`) that corresponds to the specified physical zone in the given region and subscription. If the physical zone is invalid or not supported, the function returns an empty string (`''`).

### Remarks

* The `toLogicalZone` function retrieves the logical zone mapping based on the subscription's zone configuration in the specified region.
* Physical zones represent fixed physical locations in a region, while the mapping from logical zone numbers (`1`, `2`, `3`) to physical zones can differ between subscriptions. Use the [`toPhysicalZone`](#tophysicalzone) function to reverse this mapping.
* The function requires that the region supports availability zones. For a list of supported regions, see [Azure services that support availability zones](/azure/reliability/availability-zones-service-support).
* Because `toLogicalZone` is evaluated at runtime, you can't assign its result directly to a deployment-start property such as a resource's `zones` property in the same Bicep file (`BCP120`). To configure `zones` using a mapped value, evaluate `toLogicalZone` in a parent template and pass the result as a parameter to a child module.
* This function is useful for aligning physical zone deployments with logical zone configurations in templates, especially for cross-subscription or multi-region scenarios.

### Examples

The following example retrieves the logical zone for a physical zone in West US 2 for a specific subscription:

```bicep
param subscriptionId string = 'aaaa0a0a-bb1b-cc2c-dd3d-eeeeee4e4e4e'
param physicalZone string = 'westus2-az1'

output logicalZone string = toLogicalZone(subscriptionId, 'westus2', physicalZone)
```

Illustrative output (assuming physical zone `westus2-az1` maps to logical zone `1` for the subscription):

| Name | Type | Value |
| ---- | ---- | ----- |
| logicalZone | String | `1` |

Because `toLogicalZone` is a runtime function, pass its result into a child module parameter when setting a VM's `zones` property:

```bicep
// vm.bicep
param location string
param logicalZone string

resource vm 'Microsoft.Compute/virtualMachines@2025-04-01' = {
  name: 'myVM'
  location: location
  zones: logicalZone != '' ? [logicalZone] : []
  properties: {
    // VM properties
  }
}
```

```bicep
// main.bicep
param subscriptionId string = 'aaaa0a0a-bb1b-cc2c-dd3d-eeeeee4e4e4e'
param physicalZone string = 'westus2-az1'
param location string = 'westus2'

var logicalZone = toLogicalZone(subscriptionId, location, physicalZone)

module vmModule './vm.bicep' = {
  name: 'deployVm'
  params: {
    location: location
    logicalZone: logicalZone
  }
}

output logicalZone string = logicalZone
```

Illustrative output (assuming physical zone `westus2-az1` maps to logical zone `1` for the subscription):

| Name | Type | Value |
| ---- | ---- | ----- |
| logicalZone | String | `1` |

## toLogicalZones

`toLogicalZones(subscriptionId, location, physicalZones)`

Returns the logical availability zones (for example, `1`, `2`, or `3`) corresponding to physical availability zones for a specified subscription in a given Azure region. To convert a single physical zone, use the [`toLogicalZone`](#tologicalzone) function.

Namespace: [az](bicep-functions.md#namespaces-for-functions)

### Parameters

| Parameter | Required | Type | Description |
|:--- |:--- |:--- |:--- |
| subscriptionId | Yes | string | The ID of the Azure subscription, such as `aaaa0a0a-bb1b-cc2c-dd3d-eeeeee4e4e4e`. |
| location | Yes | string | The Azure region that supports availability zones, such as `westus2`. |
| physicalZones | Yes | array | An array of physical zone names to convert to logical zones (for example, a data center-specific identifier like `westus2-az1`, `westus2-az2`, ...). |

### Return value

An array of logical zone names corresponding to the provided physical zones (for example, `["1", "2", "3"]`).

### Remarks

The `toLogicalZones` function maps physical zone names to their logical zone equivalents for a specified Azure subscription and region. This mapping is useful for configuring or querying resources based on logical zones within an Azure region. Ensure that `subscriptionId` is valid, `location` supports availability zones, and every element in `physicalZones` is a valid physical zone identifier for that region; invalid inputs can produce unmapped entries or deployment errors depending on the service response.

### Examples

The following example retrieves the logical zones for a list of physical zones in West US 2 for a specific subscription:

```bicep
param subscriptionId string = 'aaaa0a0a-bb1b-cc2c-dd3d-eeeeee4e4e4e'
param physicalZones array = ['westus2-az1', 'westus2-az2', 'westus2-az3']

output logicalZones array = toLogicalZones(subscriptionId, 'westus2', physicalZones)
```

Illustrative output (assuming `westus2-az1`, `westus2-az2`, and `westus2-az3` map to logical zones `1`, `2`, and `3` for the subscription):

| Name | Type | Value |
| ---- | ---- | ----- |
| logicalZones | array | ["1","2","3"] |

## toPhysicalZone

`toPhysicalZone(subscriptionId, location, logicalZone)`

Returns the physical availability zone identifier, such as a data center-specific identifier like `westus2-az1`, that corresponds to a logical availability zone for a specified subscription in a given Azure region.

Namespace: [az](bicep-functions.md#namespaces-for-functions)

### Parameters

| Parameter | Required | Type | Description |
|:--- |:--- |:--- |:--- |
| subscriptionId | Yes | string | The ID of the Azure subscription, such as `aaaa0a0a-bb1b-cc2c-dd3d-eeeeee4e4e4e`. |
| location | Yes | string | The Azure region that supports availability zones, such as `westus2`. |
| logicalZone | Yes | string | The logical availability zone, such as `1`, `2`, or `3`. |

### Return value

A string representing the physical availability zone identifier, such as `westus2-az1`, that corresponds to the specified logical zone in the given region and subscription. If the logical zone is invalid or not supported, the function returns an empty string (`''`).

### Remarks

* The `toPhysicalZone` function retrieves the physical zone mapping based on the subscription's zone configuration in the specified region.
* Physical zones represent fixed physical locations in a region, while logical zone numbers (`1`, `2`, `3`) are mapped per subscription and can refer to different physical zones across subscriptions.
* Use the `toLogicalZone` function to reverse this mapping and convert a physical zone to its logical equivalent.
* The function requires that the region supports availability zones. For a list of supported regions, see [Azure services that support availability zones](/azure/reliability/availability-zones-service-support).
* If the logical zone doesn't exist or isn't mapped for the subscription, the function returns an empty string.
* This function is useful for scenarios that require physical zone identifiers, such as logging, auditing, or cross-subscription zone alignment in multiregion deployments.

### Examples

The following example retrieves the physical zone for a logical zone in West US 2 for a specific subscription:

```bicep
param subscriptionId string = 'aaaa0a0a-bb1b-cc2c-dd3d-eeeeee4e4e4e'
param logicalZone string = '1'

output physicalZone string = toPhysicalZone(subscriptionId, 'westus2', logicalZone)
```

Illustrative output (assuming logical zone `1` maps to `westus2-az1` for the subscription):

| Name | Type | Value |
| ---- | ---- | ----- |
| physicalZone | String | `westus2-az1` |

The following example uses `toPhysicalZone` to log the physical zone for a virtual machine deployment:

```bicep
param subscriptionId string = 'aaaa0a0a-bb1b-cc2c-dd3d-eeeeee4e4e4e'
param logicalZone string = '1'
param location string = 'westus2'

var physicalZone = toPhysicalZone(subscriptionId, location, logicalZone)

resource vm 'Microsoft.Compute/virtualMachines@2025-04-01' = {
  name: 'myVM'
  location: location
  zones: [logicalZone]
  properties: {
    // VM properties
  }
}

output physicalZone string = physicalZone
```

Illustrative output (assuming logical zone `1` maps to `westus2-az1` for the subscription):

| Name | Type | Value |
| ---- | ---- | ----- |
| physicalZone | String | `westus2-az1` |

## toPhysicalZones

`toPhysicalZones(subscriptionId, location, logicalZones)`

Returns the physical availability zone identifiers (for example, a data center-specific identifier like `westus2-az1`) corresponding to logical availability zones for a specified subscription in a given Azure region. To convert a single logical zone, use the [`toPhysicalZone`](#tophysicalzone) function.

Namespace: [az](bicep-functions.md#namespaces-for-functions)

### Parameters

| Parameter | Required | Type | Description |
|:--- |:--- |:--- |:--- |
| subscriptionId | Yes | string | The ID of the Azure subscription, such as `aaaa0a0a-bb1b-cc2c-dd3d-eeeeee4e4e4e`. |
| location | Yes | string | The Azure region that supports availability zones, such as `westus2`. |
| logicalZones | Yes | string[] | The logical availability zones (for example, `['1', '2', '3']`) to convert to physical zones. |

### Return value

An array of physical zone names (for example, `["westus2-az1", "westus2-az2", "westus2-az3"]`) corresponding to the provided logical zones.

### Remarks

The `toPhysicalZones` function maps logical zone names to their physical zone equivalents for a specified Azure subscription and region. This mapping is useful for deploying or configuring resources in specific physical zones within an Azure region. Ensure that `subscriptionId` is valid, `location` supports availability zones, and every element in `logicalZones` is a valid logical zone for that region; invalid inputs can produce unmapped entries or deployment errors depending on the service response.

### Examples

The following example retrieves the physical zones for a list of logical zones in West US 2 for a specific subscription:

```bicep
param subscriptionId string = 'aaaa0a0a-bb1b-cc2c-dd3d-eeeeee4e4e4e'
param logicalZones array = ['1', '2', '3']

output physicalZones array = toPhysicalZones(subscriptionId, 'westus2', logicalZones)
```

Illustrative output (assuming logical zone `1` maps to `westus2-az1`, logical zone `2` maps to `westus2-az2`, and logical zone `3` maps to `westus2-az3` for the subscription):

| Name | Type | Value |
| ---- | ---- | ----- |
| physicalZones | array | ["westus2-az1","westus2-az2","westus2-az3"] |

## Next steps

* To get values from the current deployment, see [Deployment value functions](./bicep-functions-deployment.md).
* To iterate a specified number of times when creating a type of resource, see [Iterative loops in Bicep](loops.md).
