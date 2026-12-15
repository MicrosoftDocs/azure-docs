---
title: Outputs in Bicep
description: Learn how to define output values in Bicep.
ms.topic: article
ms.custom: devx-track-bicep
ms.date: 12/09/2026
---

# Outputs in Bicep

This article describes how to define output values in a Bicep file. You use outputs when you need to return values from deployed resources. You're limited to 64 outputs in a Bicep file. For more information, see [Template limits](../templates/best-practices.md#template-limits).

## Define outputs

The syntax for defining an output value is:

```bicep
output <name> <data-type or type-expression> = <value>
```

An output can have the same name as a parameter, variable, module, or resource. Each output value must resolve to one of the [data types](data-types.md) or [user-defined data types](./user-defined-data-types.md) in Bicep.

The following example shows how to return a property from a deployed resource. In the example, `publicIP` is the symbolic name for a public IP address that's deployed in the Bicep file. The output value gets the fully qualified domain name for the public IP address:

```bicep
output hostname string = publicIP.properties.dnsSettings.fqdn
```

The next example shows how to return outputs of different types:

```bicep
output stringOutput string = deployment().name
output integerOutput int = length(environment().authentication.audiences)
output booleanOutput bool = contains(deployment().name, 'demo')
output arrayOutput array = environment().authentication.audiences
output objectOutput object = subscription()
```

If you need to output a property that has a hyphen in the name, use brackets around the name instead of dot notation. For example, use  `['property-name']` instead of `.property-name`.

```bicep
var user = {
  'user-name': 'Test Person'
}

output stringOutput string = user['user-name']
```

The following example shows how to use type expression:

```bicep
param foo 'a' | 'b' = 'a'

output out 'a' | 'b' = foo
```

## Use decorators

Decorators are written in the format `@expression` and are placed above output declarations. The following table shows the available decorators for outputs:

| Decorator | Apply to | Argument | Description |
| --------- | ---- | ----------- | ------- |
| [description](#description) | all | string | This provides descriptions for the output. |
| [discriminator](#discriminator) | object | string | Use this decorator to ensure the correct subclass is identified and managed. For more information, see [Custom-tagged union data type](./data-types.md#custom-tagged-union-data-type). |
| [maxLength](#length-constraints) | array, string | int | This provides the maximum length for string and array outputs, and the value is inclusive. |
| [maxValue](#integer-constraints) | int | int | This provides the maximum value for the integer output, and the value is inclusive. |
| [metadata](#metadata) | all | object | This provides custom properties to apply to the output and can include a description property that's equivalent to the description decorator. |
| [minLength](#length-constraints) | array, string | int | This provides the minimum length for string and array outputs, and the value is inclusive. |
| [minValue](#integer-constraints) | int | int | This provides the minimum value for the integer output, and the value is inclusive. |
| [sealed](#sealed) | object | none | Elevate [BCP089](./diagnostics/bcp089.md) from a warning to an error when a property name of a use-define data type is likely a typo. For more information, see [Elevate error level](./user-defined-data-types.md#elevate-error-level). |
| [secure](#secure-outputs) | string, object | none | Marks the output as secure. ARM doesn't save the value to deployment history. Consumers must still protect the value. |

Decorators are in the [`sys` namespace](bicep-functions.md#namespaces-for-functions). If you need to differentiate a decorator from another item with the same name, preface the decorator with `sys`. For example, if your Bicep file includes a parameter named `description`, you must add the `sys` namespace when using the **description** decorator.

```bicep
@sys.description('The name of the instance.')
param name string
@sys.description('The description of the instance to display.')
param description string
```

### Description

To add an explanation, add a description to output declarations. For example:

```bicep
@description('Conditionally output the endpoint.')
output endpoint string = deployStorage ? myStorageAccount.properties.primaryEndpoints.blob : ''
```

Markdown-formatted text can be used for the description text.

### Discriminator

See [Custom-tagged union data type](./data-types.md#custom-tagged-union-data-type).

### Integer constraints

You can set minimum and maximum values for integer outputs and one or both constraints.

```bicep
var thisMonth = 3

@minValue(1)
@maxValue(12)
output month int = thisMonth
```

### Length constraints

You can specify minimum and maximum lengths for string and array outputs. You can set one or both constraints. For strings, the length indicates the number of characters. For arrays, the length indicates the number of items in the array.

The following example declares two outputs. One output is for a storage account name that must have 3-24 characters. The other output is an array that must have from 1-5 items:

```bicep
var accountName = uniqueString(resourceGroup().id)
var appNames = [
  'SyncSphere'
  'DataWhiz'
  'FlowMatrix'
]

@minLength(3)
@maxLength(24)
output storageAccountName string = accountName

@minLength(1)
@maxLength(5)
output applicationNames array = appNames
```

### Metadata

If you have custom properties that you want to apply to an output, add a metadata decorator. Within the metadata, define an object with the custom names and values. The object you define for the metadata can contain properties of any name and type.

You might use this decorator to track information about the output that doesn't make sense to add to the [description](#description).

```bicep
var obj = {}
@description('Configuration values that are applied when the application starts.')
@metadata({
  source: 'database'
  contact: 'Web team'
})
output settings object = obj
```

When you provide a `@metadata()` decorator with a property that conflicts with another decorator, that decorator always takes precedence over anything in the `@metadata()` decorator. In turn, the conflicting property within the `@metadata()` value is redundant and will be replaced. For more information, see [Linter rule - no conflicting metadata](./linter-rule-no-conflicting-metadata.md).

### Sealed

See [Elevate error level](./user-defined-data-types.md#elevate-error-level).

### Secure outputs

By using Bicep version 0.35.1 and later, you can mark string or object outputs as secure. Azure Resource Manager doesn't save a secure output's value to deployment history or return it through the ordinary deployment-output retrieval commands. A parent Bicep file can consume a child module's secure output during deployment.

The following complete example can be saved as `secrets.bicep`. It demonstrates secure string and object outputs without hardcoding a secret:

```bicep
@secure()
param secretValue string

@secure()
output demoPassword string = secretValue

@secure()
output demoSecretObject object = {
  value: secretValue
}
```

The `@secure()` decorator is valid only for outputs of type string or object, as these align with the [secureString](../templates/syntax.md#outputs) and [secureObject](../templates/syntax.md#outputs) types in ARM templates. To pass arrays or numbers securely, wrap them in a secureObject or serialize them as a secureString.

#### Supported consumers and retrieval

A parent Bicep file can read a secure output only through a direct module reference, such as `producer.outputs.demoPassword` or, for a module collection, `producer[0].outputs.demoPassword`. Bicep compiles these references to `listOutputsWithSecureValues`. Indirect access through a module variable or a lambda, such as `map(producer, p => p.outputs.demoPassword)`, isn't supported and produces error [BCP426](./bicep-core-diagnostics.md#BCP426). If the parent re-exports the value, mark that output with `@secure()` too.

Deployment history, the Azure portal, and commands such as `az deployment group show` and `Get-AzResourceGroupDeployment` don't return secure output values. Pipeline tasks that capture deployment outputs don't receive them either. If a separate job, stage, or deployment needs the secret, store it in Key Vault instead.

Secure module outputs require Bicep 0.35.1 or later. The compiled template uses `languageVersion` 2.0 and deployments API version `2025-04-01` or later. For other version requirements, see [Bicep feature availability](./feature-availability.md#feature-matrix).

For example, save the following as `main.bicep` alongside `secrets.bicep`. It passes the secure module output to a Key Vault secret resource rather than printing it or returning an ordinary output:

```bicep
@secure()
param secretValue string

param vaultName string

module producer './secrets.bicep' = {
  name: 'produceSecret'
  params: {
    secretValue: secretValue
  }
}

resource vault 'Microsoft.KeyVault/vaults@2025-05-01' existing = {
  name: vaultName
}

resource storedSecret 'Microsoft.KeyVault/vaults/secrets@2025-05-01' = {
  parent: vault
  name: 'ExampleSecret'
  properties: {
    value: producer.outputs.demoPassword
  }
}
```

This example requires permission to deploy the module and write the Key Vault secret resource. It writes a secret resource rather than using `getSecret()`, so the [Key Vault parameter permissions](key-vault-parameter.md#understand-the-permission-boundaries) don't apply.

Secure outputs protect the value only up to the consumer. Don't log it, place it in an ordinary output or resource property, or publish it in build artifacts. For sharing across independent deployments or applications, see [Use Bicep to manage secrets](scenarios-secrets.md).

## Conditional output

When the value to return depends on a condition in the deployment, use the `?` operator.

```bicep
output <name> <data-type> = <condition> ? <true-value> : <false-value>
```

Typically, you use a conditional output when you've [conditionally deployed](conditional-resource-deployment.md) a resource. The following example shows how to conditionally return the resource ID for a public IP address based on whether a new one was deployed.

To specify a conditional output in Bicep, use the `?` operator. The following example returns either an endpoint URL or an empty string that depends on a condition:

```bicep
param deployStorage bool = true
param storageName string
param location string = resourceGroup().location

resource myStorageAccount 'Microsoft.Storage/storageAccounts@2025-06-01' = if (deployStorage) {
  name: storageName
  location: location
  kind: 'StorageV2'
  sku:{
    name:'Standard_LRS'
    tier: 'Standard'
  }
  properties: {
    accessTier: 'Hot'
  }
}

output endpoint string = deployStorage ? myStorageAccount.properties.primaryEndpoints.blob : ''
```

## Dynamic number of outputs

In some scenarios, you don't know a value's number of instances that you need to return when creating the template. You can use the `for` expression to return a variable number of values.

```bicep
output <name> <data-type> = [for <item> in <collection>: {
  ...
}]
```

The following example iterates over an array:

```bicep
param nsgLocation string = resourceGroup().location
param orgNames array = [
  'Contoso'
  'Fabrikam'
  'Coho'
]

resource nsg 'Microsoft.Network/networkSecurityGroups@2025-01-01' = [for name in orgNames: {
  name: 'nsg-${name}'
  location: nsgLocation
}]

output deployedNSGs array = [for (name, i) in orgNames: {
  orgName: name
  nsgName: nsg[i].name
  resourceId: nsg[i].id
}]
```

For more information about loops, see [Iterative loops in Bicep](loops.md).

## Outputs from modules

To get an output value from a module, use the following syntax:

```bicep
<module-name>.outputs.<property-name>
```

The following example shows how to retrieve a value from a module to set the IP address on a load balancer:

```bicep
module publicIP 'modules/public-ip-address.bicep' = {
  name: 'public-ip-address-module'
}

resource loadBalancer 'Microsoft.Network/loadBalancers@2025-01-01' = {
  name: loadBalancerName
  location: location
  properties: {
    frontendIPConfigurations: [
      {
        name: 'name'
        properties: {
          publicIPAddress: {
            id: publicIP.outputs.resourceId
          }
        }
      }
    ]
    // ...
  }
}
```

## Get output values

When the deployment succeeds, the results of the deployment automatically show non-secure output values. Secure output values aren't available through the following commands; see [Supported consumers and retrieval](#supported-consumers-and-retrieval).

You can use the Azure CLI or Azure PowerShell script to get output values from the deployment history.

# [Azure PowerShell](#tab/azure-powershell)

```azurepowershell-interactive
(Get-AzResourceGroupDeployment `
  -ResourceGroupName <resource-group-name> `
  -Name <deployment-name>).Outputs.resourceID.value
```

# [Azure CLI](#tab/azure-cli)

```azurecli-interactive
az deployment group show \
  -g <resource-group-name> \
  -n <deployment-name> \
  --query properties.outputs.resourceID.value
```

---

## Object sorting in outputs

[!INCLUDE [JSON object ordering](../../../includes/resource-manager-object-ordering-bicep.md)]

## Next steps

To learn about properties that are available for outputs, see [Bicep file structure and syntax](./file.md).
