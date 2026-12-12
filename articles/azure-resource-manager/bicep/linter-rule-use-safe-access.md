---
title: Linter rule - Use the safe access (.?) operator
description: Use the safe access (.?) operator instead of checking object contents with the 'contains' function.
ms.topic: article
ms.custom: devx-track-bicep
ms.date: 12/07/2026
---

# Linter rule - use the safe access operator

This rule looks for the use of the [`contains()`](./bicep-functions-object.md#contains) function for checking property existence before access and suggests a shorter replacement that uses the [safe-dereference operator](./operator-safe-dereference.md) and the [coalesce operator (`??`)](./operators-logical.md#coalesce-).

The replacement isn't behavior-preserving in every case. The `contains()` form uses the default value only when the property is missing. The replacement also uses the default value when the property exists with an explicit `null` value. Before you accept the replacement, confirm that an explicit `null` should use the default value.

The specific patterns it's looking for are:

- Ternary operator to check for property access:

    ```bicep
    contains(<object>, '<property>') ? <object>.<property> : <default-value>
    ```

    The following replacement is suggested:

    ```bicep
    <object>.?<property> ?? <default-value>
    ```

- Ternary operator to check for variable-named property access:

    ```bicep
    contains(<object>, <property-name>) ? <object>[<property-name>] : <default-value>
    ```

    The following replacement is suggested:

    ```bicep
    <object>[?<property-name>] ?? <default-value>
    ```

## Linter rule code

To customize rule settings, use the following value in the [Bicep configuration file](./bicep-config-linter.md):

`use-safe-access`

## Solution

Select the editor code action to automatically refactor the code if an explicit `null` value should use the default value. If an explicit `null` value has a different meaning from a missing property, keep the `contains()` form and suppress the rule with `#disable-next-line use-safe-access`.

## Examples

### Named Property Access

The following example triggers the rule:

```bicep
param foo object
var test = contains(foo, 'bar') ? foo.bar : 'baz'
```

Accepting the code action results in the following Bicep:

```bicep
param foo object
var test = foo.?bar ?? 'baz'
```

### Variable Property Access

The following example triggers the rule:

```bicep
param foo object
param target string
var test = contains(foo, target) ? foo[target] : 'baz'
```

Accepting the code action results in the following Bicep:

```bicep
param foo object
param target string
var test = foo[?target] ?? 'baz'
```

### Non-issues

The following examples don't trigger the rule:

Difference between the property being checked and accessed:

```bicep
param foo object
var test = contains(foo, 'bar') ? foo.baz : 'baz'
```

Difference between the variable property being checked and accessed:

```bicep
param foo object
param target string
param notTarget string
var test = contains(foo, target) ? foo[notTarget] : 'baz'
```

## Next steps

For more information about the linter, see [Use Bicep linter](./linter.md).

