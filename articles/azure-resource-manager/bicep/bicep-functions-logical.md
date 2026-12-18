---
title: Bicep functions - logical
description: Describes the functions to use in a Bicep file to determine logical values.
ms.topic: reference
ms.custom: devx-track-bicep
ms.date: 12/14/2026
---

# Logical functions for Bicep

Bicep provides the `bool` function for converting values to a boolean.

Most of the logical functions in Azure Resource Manager templates are replaced with [logical operators](./operators-logical.md) in Bicep.

## bool

`bool(arg1)`

Converts the parameter to a boolean.

Namespace: [sys](bicep-functions.md#namespaces-for-functions).

### Parameters

| Parameter | Required | Type | Description |
|:--- |:--- |:--- |:--- |
| arg1 |Yes |string, int, or bool |The value to convert to a boolean. Case-insensitive strings `"true"` and `"false"` (with optional leading or trailing whitespace) convert to `true` and `false`, respectively; other strings (such as `'foo'` or `'1'`) fail with a conversion error at deployment time (or with `BCP338` when evaluated in a `.bicepparam` file). Integer `0` converts to `false`, and all other integers convert to `true`. Boolean values are returned unchanged. |

### Return value

A boolean of the converted value.

### Examples

The following example shows how to use `bool` with a string or integer.

```bicep
output trueString1 bool = bool('true')
output trueString2 bool = bool('trUe')
output falseString1 bool = bool('false')
output falseString2 bool = bool('falSe')
output trueInt2 bool = bool(2)
output trueInt1 bool = bool(1)
output trueIntNeg1 bool = bool(-1)
output falseInt0 bool = bool(0)
```

The output from the preceding example with the default values is:

| Name | Type | Value |
| ---- | ---- | ----- |
| trueString1 | Bool | true |
| trueString2 | Bool | true |
| falseString1 | Bool | false |
| falseString2 | Bool | false |
| trueInt2 | Bool | true |
| trueInt1 | Bool | true |
| trueIntNeg1 | Bool | true |
| falseInt0 | Bool | false |

## Next steps

* For other actions involving logical values, see [logical operators](./operators-logical.md).
