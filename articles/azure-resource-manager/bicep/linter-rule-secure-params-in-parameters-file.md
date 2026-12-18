---
title: Linter rule - secure params in parameters file
description: Linter rule - secure params in parameters file
ms.topic: reference
ms.custom: devx-track-bicep
ms.date: 12/01/2026
---

# Linter rule - secure params in parameters file

This rule finds parameter assignments in `.bicepparam` files where a non-secure parameter receives a value that references a `@secure()` parameter. Assigning a secure value to an insecure parameter exposes the secret in deployment history.

## Linter rule code

Use the following value in the [Bicep configuration file](bicep-config-linter.md) to customize rule settings:

`secure-params-in-parameters-file`

## Solution

Don't assign the value of a `@secure()` parameter to a parameter that lacks the `@secure()` decorator. Doing so stores the secret value in deployment history in plain text.

To fix the violation, either:

- Mark the target parameter with `@secure()` in the referenced Bicep template.
- Avoid passing secure values to insecure parameters entirely.

The rule applies only to `.bicepparam` files and checks direct references, string-interpolation references, and transitive references through variables.

Passing this rule isn't a guarantee of end-to-end secret safety. The `@secure()` decorator protects parameter values in deployment history; it doesn't encrypt source files or prevent scripts and downstream resources from exposing those values. The rule doesn't detect every hardcoded secret or every possible disclosure.

## Example

These examples read `DB_PASSWORD` from the environment of the process that compiles the parameters file, rather than hardcoding a password. Supply it through your deployment environment's secret-management mechanism.

### Violates this rule

The following example fails this test. The insecure parameter `connectionString` is assigned the value of the secure parameter `dbPassword`, which could expose it in deployment history.

`main.bicep`

```bicep
@secure()
param dbPassword string

param connectionString string
```

`main.bicepparam`

```bicep
using 'main.bicep'

param dbPassword = readEnvironmentVariable('DB_PASSWORD')
param connectionString = dbPassword
```

### Passes this rule

You can resolve this issue by adding the `@secure()` decorator to the target parameter in your Bicep template:

`main.bicep`

```bicep
@secure()
param dbPassword string

@secure()
param connectionString string
```

`main.bicepparam`

```bicep
using 'main.bicep'

param dbPassword = readEnvironmentVariable('DB_PASSWORD')
param connectionString = dbPassword
```

Reading a secret from an environment variable keeps the literal out of the source file, but `bicep build-params` writes the resolved value into the generated JSON parameters file as plain text, even when the target parameter is secure. Protect generated files and build output, and don't commit or publish them as pipeline artifacts. Don't print secret environment variables or enable shell tracing that reveals them. To use a Key Vault reference instead of writing a resolved secret into the parameters file, see [`az.getSecret`](bicep-functions-parameters-file.md#getsecret).

Review how both parameters are consumed: don't place secrets in resource names, tags, non-secure properties, or script logs and outputs. For more information, see [Secure parameters](parameters.md#secure-parameters) and [Use Bicep to manage secrets](scenarios-secrets.md).

## Next steps

For more information about the linter, see [Use Bicep linter](./linter.md).
