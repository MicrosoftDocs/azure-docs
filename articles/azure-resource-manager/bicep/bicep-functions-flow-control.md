---
title: Bicep functions - flow control
description: Describes the functions that influence execution flow.
ms.topic: reference
ms.custom: devx-track-bicep
ms.date: 12/14/2026
---

# Flow control functions for Bicep

Bicep provides the `fail` function for influencing execution flow.

The `fail` function is primarily used for enforcing constraints and terminating evaluation based on logical conditions. It usually works within short-circuiting expressions like [?? (coalesce operator)](./operators-logical.md#coalesce-) and [?: (ternary operator)](./operators-logical.md#conditional-expression--). For more information, see [Logical operators](./operators-logical.md).

## fail

`fail(arg1)`

Raises a runtime error with the provided message and terminates deployment or parameter-file evaluation when evaluated. Typically, use `fail` inside short-circuiting expressions—operations that stop evaluation as soon as the outcome is determined—so the failure is triggered only when a constraint isn't met.

Namespace: [sys](bicep-functions.md#namespaces-for-functions).

### Parameters

| Parameter | Required | Type | Description |
|:--- |:--- |:--- |:--- |
| arg1 |Yes |string|A descriptive error message that explains why the failure occurred.|

### Return value

`never`. The `fail` function never returns a value because it terminates evaluation. In Bicep's type system, `never` is assignable to any type, which allows expressions such as `x != 0 ? y / x : fail(...)` to type-check as `int`.

### Examples

The following example shows how to use `fail`.

```bicep
anObjectParameter.?name ?? anObjectParameter.?id ?? fail('Expected anObjectParameter to have either a .name or a .id property')
```

Here, the coalesce operator (??) ensures that if **.name** exists, execution stops immediately. If **.name** is null or undefined, **.id** is checked. If both are missing, `fail` is triggered, preventing further execution.

```bicep
x != 0 ? y / x : fail('x cannot be zero because it will be used as a divisor')
```

In this case, the ternary operator (? :) checks if **x** is nonzero before performing division. If **x** is **0**, `fail` is invoked, stopping execution before an invalid operation occurs.

## Next steps

* For other actions involving logical values, see [logical operators](./operators-logical.md).
