---
title: When Bicep values are evaluated
description: Learn when Bicep imports, file functions, parameter files, deployment-start expressions, and runtime resource values are evaluated, and how that affects composing Bicep files.
ms.topic: concept-article
ms.custom: devx-track-bicep
ms.date: 12/09/2026
---

# When Bicep values are evaluated

A Bicep deployment evaluates values at several different times. Some values are copied into the compiled JSON template on your computer. Others are resolved by Azure Resource Manager when the deployment starts, or only after a resource is deployed. Many Bicep errors that appear when you combine imports, modules, parameters files, and template specs occur because a value is needed before it's available.

This article explains each evaluation phase, shows where common Bicep features fall, and describes how to fix compositions that need a value too early.

## Evaluation phases

### Compile

The Bicep CLI compiles your files on your computer when you run `bicep build`, `bicep build-params`, or `bicep publish`. Azure CLI and Azure PowerShell also call the Bicep CLI when you pass them a `.bicep` or `.bicepparam` file. During compilation, Bicep resolves `import` statements, `load*()` file functions, and registry (`br:`) modules, and checks types. In `.bicepparam` files, it also evaluates `readEnvironmentVariable()`, variables, and expressions built from them.

The results are embedded in the generated JSON. If you later change a source file, environment variable, or registry module, a template or template spec that's already compiled doesn't change.

### Parameter resolution

When you submit a deployment, the deployment tool and Resource Manager resolve parameter values from a parameters file or the command line. This phase includes `externalInput()` values and the Key Vault references that `getSecret()` creates in a `.bicepparam` file. A parameter value can't refer to resources or functions from the Bicep file it configures.

### Deployment start

Before any resources in the deployment are created, Resource Manager evaluates parameter default values and functions such as `resourceGroup()`, `subscription()`, `deployment()`, `environment()`, and `uniqueString()`. The identifier properties (`id`, `name`, `type`, and `apiVersion`) of resources declared in the file are also available.

Resource names, locations, scopes, `if` conditions, `for` collections, and user-defined function bodies must be computable in this phase. `utcNow()` and `newGuid()` are deployment-start functions that are valid only in parameter default values. For more information, see [utcNow](./bicep-functions-date.md#utcnow) and [newGuid](./bicep-functions-string.md#newguid).

### Runtime

After a referenced resource or module deployment completes, Resource Manager and resource providers return runtime values. These values include resource properties such as `storage.properties.primaryEndpoints`, the results of `reference()`, `listKeys()`, and other `list*()` functions, non-identifier properties of `existing` resources (such as `properties`, `location`, or `sku`), and module outputs. You can use runtime values in resource properties and outputs, but not in values that must be known at deployment start.

## Where common features are evaluated

### Imports

The compiler resolves an `import` from a local file or registry at compile time and copies the exported declarations into the importing template. Resource Manager evaluates exported expressions in the importing deployment's context, so an exported `resourceGroup().location` returns the importing deployment's resource group. For more information, see [Imports](./bicep-import.md).

### File functions

`loadTextContent()`, `loadJsonContent()`, `loadYamlContent()`, `loadFileAsBase64()`, and `loadDirectoryFileInfo()` run at compile time, and the compiler embeds the file content in the template. The file path must be a compile-time constant ([BCP032](./bicep-core-diagnostics.md#BCP032)). The compiler escapes strings in loaded JSON that begin with `[` so they stay literal. For more information, see [File functions](./bicep-functions-files.md).

### Parameters file functions

The compiler evaluates `readEnvironmentVariable()` when it compiles the `.bicepparam` file, using the environment of the computer that runs the compiler. This function isn't available in `.bicep` files.

`getSecret()` compiles to a Key Vault reference. Resource Manager retrieves the secret when the deployment starts, so the deploying identity needs the Azure RBAC action `Microsoft.KeyVault/vaults/deploy/action` on the vault. For more information, see [Key Vault permission boundaries](./key-vault-parameter.md#understand-the-permission-boundaries).

`externalInput()` compiles to an `externalInputs()` expression that the deployment tool resolves when you start the deployment. For more information, see [externalInput](./bicep-functions-parameters-file.md#externalinput).

### Parameter default values

Resource Manager evaluates a default value at deployment start, and only when you don't supply a value. A default can reference other parameters and deployment-start functions, but not variables or resources ([BCP072](./bicep-core-diagnostics.md#BCP072)).

### Variables

Resource Manager evaluates a variable in the earliest phase in which all its inputs are available, either deployment start or runtime. You can't use a variable that reads a runtime property where a deployment-start value is required.

### User-defined functions

Resource Manager evaluates function bodies at deployment start. Functions can't use `reference()`, `list*()`, or runtime properties of resources ([BCP341](./bicep-core-diagnostics.md#BCP341)). For more information, see [User-defined functions](./user-defined-functions.md#limitations).

### Resource and module names, locations, and scopes

Resource Manager must be able to calculate the `name`, `location`, and `scope` of resources and modules at deployment start. Runtime values cause [BCP120](./bicep-core-diagnostics.md#BCP120).

### Conditions and loops

Resource Manager must be able to calculate `if` conditions and `for` collections at deployment start. Runtime values cause [BCP177](./bicep-core-diagnostics.md#BCP177) or [BCP178](./bicep-core-diagnostics.md#BCP178).

### Other resource properties

Most other resource properties accept runtime values. A reference to another resource's runtime property creates an implicit dependency.

### Module outputs and outputs

Module outputs are available at runtime, after the module deployment completes. The module's `name` is the only property available at deployment start. Outputs are evaluated after the resources in the deployment complete.

## Compose Bicep files

The mechanism you use to combine files determines when the other file's content is read.

`import` statements, local modules, and registry (`br:`) modules are resolved at compile time. Bicep compiles a local module into a nested deployment in the parent template, and restores a registry module to the local cache before embedding its template. Recompile the parent file to pick up changes, and pin a registry module's version or digest to control which content is compiled. A `.bicepparam` file with `using './main.bicep'` or `using 'br:...'` is also validated against the referenced template at compile time.

Template spec references are resolved at deployment time instead. For a template spec module (`module m 'ts:...'`) or a `.bicepparam` file with `using 'ts:...'`, the compiled output contains the template spec version ID, and Resource Manager reads that version when the deployment runs.

When you create a template spec from a `.bicep` file, the Bicep file, its imports, local and registry modules, and `load*()` content are compiled at publish time. Deployment-start and runtime expressions are evaluated each time the template spec is deployed. For more information, see [Template specs](./template-specs.md#create-template-spec).

Each module is a separate nested deployment. A runtime value from one module becomes an ordinary parameter of the next module, so the second module can use it anywhere that accepts a deployment-start value.

## Example: values from several files

The following files combine an import, a JSON file, a parameters file, and modules. Save them in the same folder.

`naming.json`:

```json
{
  "prefix": "contoso"
}
```

`shared.bicep`:

```bicep
@export()
@description('Naming settings shared by every deployment.')
var naming = loadJsonContent('naming.json')

@export()
func storageName(prefix string, seed string) string => toLower('${prefix}${uniqueString(seed)}')
```

`storage.bicep`:

```bicep
param storageAccountName string
param location string = resourceGroup().location

resource storage 'Microsoft.Storage/storageAccounts@2025-06-01' = {
  name: storageAccountName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
}

output blobEndpoint string = storage.properties.primaryEndpoints.blob
```

`container.bicep`:

```bicep
param storageAccountName string
param containerName string

resource storage 'Microsoft.Storage/storageAccounts@2025-06-01' existing = {
  name: storageAccountName
}

resource blobService 'Microsoft.Storage/storageAccounts/blobServices@2025-06-01' existing = {
  parent: storage
  name: 'default'
}

resource container 'Microsoft.Storage/storageAccounts/blobServices/containers@2025-06-01' = {
  parent: blobService
  name: containerName
}
```

`main.bicep`:

```bicep
import { naming, storageName } from 'shared.bicep'

param environment string
param deployContainer bool = true

var accountName = storageName('${naming.prefix}${environment}', resourceGroup().id)

module storage 'storage.bicep' = {
  name: 'storage-${environment}'
  params: {
    storageAccountName: accountName
  }
}

module container 'container.bicep' = if (deployContainer) {
  name: 'container-${environment}'
  params: {
    storageAccountName: accountName
    containerName: 'logs'
  }
  dependsOn: [
    storage
  ]
}

output blobEndpoint string = storage.outputs.blobEndpoint
```

`main.bicepparam`:

```bicep
using 'main.bicep'

param environment = readEnvironmentVariable('DEPLOY_ENV', 'dev')
```

The values are evaluated as follows:

| Value | Phase | Why |
| --- | --- | --- |
| `naming` | Compile | `loadJsonContent()` reads `naming.json`, and `import` copies the result into `main.bicep`. |
| `environment` | Compile | `readEnvironmentVariable()` reads `DEPLOY_ENV` when the parameters file is compiled. If you run `bicep build-params` in one environment and deploy the generated JSON elsewhere, the first environment's value is used. |
| `accountName` | Deployment start | It depends on a parameter, an imported value, `resourceGroup().id`, and a function that uses only deployment-start values. It can be used as a resource name. |
| `deployContainer` condition | Deployment start | It's a parameter. A condition based on `storage.outputs.blobEndpoint` would produce BCP177. |
| `storage.outputs.blobEndpoint` | Runtime | The storage provider returns the endpoint after the account is created. |

## Fix a value that isn't available yet

When the compiler reports BCP120, BCP177, BCP178, or BCP341, the message lists the properties of the referenced resource that are available at deployment start. Use one of these approaches:

- **Build the value from deployment-start inputs.** Pass the same parameter to both resources, or use a resource's `id` or `name` instead of a runtime property.
- **Use the runtime value only in properties.** Most resource properties accept runtime values.
- **Pass the value to a module.** A module parameter is known when the module's nested deployment starts, even if the parent computed it from a runtime value.

The following role assignment fails because its name uses the managed identity's `principalId`, which is assigned at runtime:

```bicep
resource readerAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(storage.id, identity.properties.principalId, blobDataReader) // BCP120
  scope: storage
  properties: {
    roleDefinitionId: blobDataReader
    principalId: identity.properties.principalId
    principalType: 'ServicePrincipal'
  }
}
```

The identity's resource ID is available at deployment start and is still unique to the identity. Use it in the name and keep the runtime `principalId` in `properties`:

```bicep
param location string = resourceGroup().location
param storageAccountName string

var blobDataReader = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '2a2b9908-6ea1-4ae2-8e65-a410df84e7d1')

resource identity 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: 'app-identity'
  location: location
}

resource storage 'Microsoft.Storage/storageAccounts@2025-06-01' existing = {
  name: storageAccountName
}

resource readerAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(storage.id, identity.id, blobDataReader)
  scope: storage
  properties: {
    roleDefinitionId: blobDataReader
    principalId: identity.properties.principalId
    principalType: 'ServicePrincipal'
  }
}
```

## Related content

- [Bicep file structure and syntax](./file.md)
- [Imports](./bicep-import.md)
- [Bicep functions for parameters files](./bicep-functions-parameters-file.md)
- [Bicep modules](./modules.md)
- [Template specs](./template-specs.md)
