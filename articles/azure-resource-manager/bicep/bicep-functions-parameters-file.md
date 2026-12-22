---
title: Bicep functions for Bicep parameters files 
description: Learn about the functions that can be used in Bicep parameters files.
ms.topic: reference
ms.date: 12/14/2026
ms.custom: devx-track-bicep
---

# Bicep functions for Bicep parameters files

This article describes the Bicep functions that are specific to [Bicep parameters files (`.bicepparam`)](./parameter-files.md). You can also use supported general `sys` functions in `.bicepparam` files, subject to compile-time evaluation restrictions.

These functions are evaluated at different times. `readEnvironmentVariable()` is evaluated when the parameters file is compiled, so the value is fixed in the generated parameters JSON. `getSecret()` and `externalInput()` are resolved when the deployment is submitted. For how these phases relate to imports, file functions, and resource values, see [When Bicep values are evaluated](./evaluation-phases.md).

## externalInput

`externalInput(name, [config])`

This function allows you to define inputs that should be supplied by external tools when a deployment is initiated, instead of requiring them to be known when you compile.

Available in Bicep version 0.37.4 and later.

Namespace: [sys](bicep-functions.md#namespaces-for-functions).

### Parameters

| Parameter | Required | Type | Description |
|:--- |:--- |:--- |:--- |
| name | Yes | string | The name of the input provided by the external tool. Must be a compile-time constant expression. |
| config | No | any | The optional configuration for the input. The configuration is specific to the external tool you are requesting an input from. Must be a compile-time constant expression. |

### Return value

The actual value retrieved from the external source at deployment time.

### Example

The following `.bicepparam` file requests input from a fictitious tool named `someTool`, which can provide an input named `myInput`.

```bicep
using './main.bicep'

// without configuration
param foo = externalInput('someTool.myInput')

// with string configuration
param bar = externalInput('someTool.myInput', 'Indy')

// with complex configuration
param baz = externalInput('someTool.myInput', {
  name: 'Indy'
  legs: 3
})
```

## getSecret

`getSecret(subscriptionId, resourceGroupName, keyVaultName, secretName, [secretVersion])`

This function returns a secret from an [Azure Key Vault](/azure/key-vault/secrets/about-secrets). Use this function to pass a secret to a Bicep file's secure string parameter.

> [!NOTE]
> You can also use the [keyVaultName.getSecret(secretName, [secretVersion])](./bicep-functions-resource.md#getsecret) function from within a `.bicep` file.

```bicep
using './main.bicep'

param secureUserName = getSecret('exampleSubscription', 'exampleResourceGroup', 'exampleKeyVault', 'exampleSecretUserName')
param securePassword = getSecret('exampleSubscription', 'exampleResourceGroup', 'exampleKeyVault', 'exampleSecretPassword')
```

You must assign `getSecret()` directly to a `param` statement. You get an error if you assign it to a variable, use it inside string interpolation, or embed it in a larger expression.

A [namespace qualifier](bicep-functions.md#namespaces-for-functions) (`az`) can be used, but it's optional since the function is available from the _default_ Azure namespace.

### Parameters

| Parameter | Required | Type | Description |
|:--- |:--- |:--- |:--- |
| subscriptionId | Yes | string | The ID of the subscription that has the key vault resource |
| resourceGroupName | Yes | string | The name of the resource group that has the key vault resource |
| keyVaultName | Yes | string | The name of the key vault |
| secretName | Yes | string | The name of the secret stored in the key vault |
| secretVersion | No | string | The version of the secret stored in the key vault |

### Return value

The value for the secret.

### Example

The following `.bicepparam` file has a `securePassword` parameter that has the latest value of the _\<secretName\>_ secret:

```bicep
using './main.bicep'

param securePassword = getSecret('exampleSubscription', 'exampleResourceGroup', 'exampleKeyVault', 'exampleSecretPassword')
```

The following `.bicepparam` file has a `securePassword` parameter that has the value of the _\<secretName\>_ secret, pinned to a specific secret version:

```bicep
using './main.bicep'

param securePassword = getSecret('exampleSubscription', 'exampleResourceGroup', 'exampleKeyVault', 'exampleSecretPassword', 'exampleSecretVersion')
```

## readEnvironmentVariable

`readEnvironmentVariable(variableName, [defaultValue])`

This function returns the value of the environment variable or sets a default value if the environment variable doesn't exist. Variable loading occurs during compilation and not at runtime.

Namespace: [sys](bicep-functions.md#namespaces-for-functions).

### Parameters

| Parameter | Required | Type | Description |
|:--- |:--- |:--- |:--- |
| variableName | Yes | string | The name of the variable. Must be a compile-time constant expression. |
| defaultValue | No | string | A default string value to be used if the environment variable doesn't exist. Must be a compile-time constant expression. If omitted and the environment variable isn't set, compilation fails with `BCP427`. |

### Return value

The string value of the environment variable, or `defaultValue` if the environment variable isn't set. If the environment variable isn't set and no `defaultValue` is provided, compilation fails with `BCP427`.

### Remarks

The following command sets the environment variable only for the PowerShell process in which it's executed. If the variable isn't set in the environment where Visual Studio Code runs and no `defaultValue` is provided, compilation fails with `BCP427`:

```PowerShell
$env:testEnvironmentVariable = "Hello World!"
```

To set the environment variable at the user level, run the following command:

```powershell
[System.Environment]::SetEnvironmentVariable('testEnvironmentVariable','Hello World!', 'User')
```

To set the environment variable at the machine level, run the following command:

```powershell
[System.Environment]::SetEnvironmentVariable('testEnvironmentVariable','Hello World!', 'Machine')
```

For more information, see [Environment.SetEnvironmentVariable Method](/dotnet/api/system.environment.setenvironmentvariable).

### Examples

The following examples show how to retrieve the values of environment variables:

```bicep
using './main.bicep'

param adminPassword = readEnvironmentVariable('admin_password')
param boolfromEnvironmentVariables = bool(readEnvironmentVariable('boolVariableName','false'))
```

## Next steps

For more information about Bicep parameters files, see [Create parameters files for Bicep deployment](./parameter-files.md).
