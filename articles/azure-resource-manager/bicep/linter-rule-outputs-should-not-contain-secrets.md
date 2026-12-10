---
title: Linter rule - outputs should not contain secrets
description: Linter rule - outputs should not contain secrets
ms.topic: reference
ms.custom: devx-track-bicep
ms.date: 12/01/2026
---

# Linter rule - outputs should not contain secrets

This rule finds possible exposure of secrets in a template's outputs.

## Linter rule code

Use the following value in the [Bicep configuration file](bicep-config-linter.md) to customize rule settings:
​
`outputs-should-not-contain-secrets`

## Solution

Don't include sensitive values in an ordinary output. Examples include secure parameters of type secureString or secureObject, or results of [`list*`](./bicep-functions-resource.md#list) functions such as listKeys.
​
Ordinary output values are stored in deployment history, so a user with deployment-read permissions could gain access to information otherwise not available with read-only permission. With Bicep 0.35.1 or later, use `@secure()` on a string or object output when a parent module must consume a secret during deployment. See [Secure outputs](outputs.md#secure-outputs) for supported consumers and retrieval restrictions. Passing this rule doesn't prevent a downstream consumer from logging or otherwise disclosing the value.
​
The following example fails because it includes a secure parameter in an output value.

```bicep
@secure()
param secureParam string

output badResult string = 'this is the value ${secureParam}'
```

The following example fails because it uses a [`list*`](./bicep-functions-resource.md#list) function in an output.

```bicep
param storageName string
resource stg 'Microsoft.Storage/storageAccounts@2025-06-01' existing = {
  name: storageName
}

output badResult object = {
  value: stg.listKeys().keys[0].value
}
```

The following example fails because the output name contains 'password', indicating that it may contain a secret

```bicep
output accountPassword string = '...'
```

To fix it, remove the secret data from the ordinary output. You can output the resource ID and retrieve the secret when the resource needing it is created or updated, or use Key Vault for durable sharing. When a parent module needs the value during deployment, you can instead explicitly mark the output as secure:

```bicep
@secure()
param secureParam string

@secure()
output result string = secureParam
```

The following module-output fragment returns only the storage account ID, where `stg` is the storage account's symbolic name:

```bicep
output storageId string = stg.id
```

The following resource-property fragment shows how a parent can use that ID to retrieve a key without returning the key as an ordinary output:

```bicep
someProperty: listKeys(myStorageModule.outputs.storageId, '2021-09-01').keys[0].value
```

## Silencing false positives

Sometimes this rule alerts on template outputs that don't actually contain secrets. For instance, not all [`list*`](./bicep-functions-resource.md#list) functions actually return sensitive data. In these cases, you can disable the warning for this line by adding `#disable-next-line outputs-should-not-contain-secrets` before the line with the warning.

```bicep
#disable-next-line outputs-should-not-contain-secrets // Doesn't contain a password
output notAPassword string = '...'
```

It's good practice to add a comment explaining why the rule doesn't apply to this line.

## Next steps

For more information about the linter, see [Use Bicep linter](./linter.md).
