---
title: Bicep null-forgiving operator
description: Describes Bicep null-forgiving operator.
ms.topic: reference
ms.custom: devx-track-bicep
ms.date: 12/02/2026
---

# Bicep null-forgiving operator

The unary postfix `!` operator is the null-forgiving, or null-suppression, operator. It's used to suppress all nullable warnings for the preceding expression. The null-forgiving operator has no effect at run time. It only affects the compiler's static flow analysis by changing the null state of the expression. At run time, expression `x!` evaluates to the result of the underlying expression `x`.

## Null-forgiving

`expression!`

The null-forgiving operator asserts to the compiler that a value isn't null. It changes the assigned type of the value from `null | <type>` to `<type>`. It doesn't check the value, provide a fallback, or prevent a deployment failure. If the value is `null` during deployment, the expression still evaluates to `null`, and any operation that requires a non-null value fails.

Use `!` only when another rule, such as a parameter constraint or an enclosing condition, guarantees that the value isn't null. If the value can be null, use the [safe-dereference operator](./operator-safe-dereference.md) with a fallback, or guard the access with a condition. For a comparison of these approaches, see [Handle optional resources and transient failures](./resilient-optional-resources.md#compare-null-handling-operators).

The following example produces warning [BCP321](./diagnostics/bcp321.md), because `first()` returns `null` for an empty array:

```bicep
param inputString string

output outString string = first(skip(split(inputString, '/'), 1))
```

The warning message is:

```error
Expected a value of type "string" but the provided value is of type "null | string".
```

The following example uses the null-forgiving operator to remove the warning. It doesn't change the emitted template. If `inputString` doesn't contain `/`, the expression still returns `null`, and the deployment fails because the output requires a string:

```bicep
param inputString string

output outString string = first(skip(split(inputString, '/'), 1))!
```

To handle the missing value instead, provide a fallback:

```bicep
param inputString string

output outString string = first(skip(split(inputString, '/'), 1)) ?? ''
```

## Next steps

- To choose between null assertions, safe dereference, conditions, and existing-resource checks, see [Handle optional resources and transient failures](./resilient-optional-resources.md).
- To run the examples, use Azure CLI or Azure PowerShell to [deploy a Bicep file](./quickstart-create-bicep-use-visual-studio-code.md#deploy-the-bicep-file).
- To create a Bicep file, see [Quickstart: Create Bicep files with Visual Studio Code](./quickstart-create-bicep-use-visual-studio-code.md).
- For information about how to resolve Bicep type errors, see [Any function for Bicep](./bicep-functions-any.md).
