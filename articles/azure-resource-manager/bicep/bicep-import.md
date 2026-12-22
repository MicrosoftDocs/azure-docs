---
title: Imports in Bicep
description: This article describes how to import shared functionality and namespaces in Bicep.
ms.topic: article
ms.custom:
  - devx-track-bicep
ms.date: 06/08/2026
---

# Imports in Bicep

This article describes the syntax you use to export and import shared functionality and namespaces. Using compile-time imports automatically enables [language version 2.0](../templates/syntax.md#languageversion-20) code generation.

## Export variables, types, and functions

The `@export()` decorator indicates that another file can import a specific statement. This decorator is only valid on [`type`](./user-defined-data-types.md), [`var`](./variables.md), and [`func`](./user-defined-functions.md) statements. Variable statements marked with `@export()` must be compile-time constants.

> [!NOTE]
> You can't import parameter values by using the `import`statement. To reuse parameter values from another parameters file, use `extends` and access inherited values by using `base.<parameterName>`. For more information, see [Extend parameters file](./bicep-extend.md).

The syntax for exporting functionality for use in other Bicep files is:

```bicep
@export()
<statement_to_export>
```

## Import variables, types, and functions

Imports are resolved when the Bicep file is compiled. The imported declarations are copied into the importing template, and any expressions they contain, such as `resourceGroup().location`, are evaluated in the importing deployment. For more information, see [When Bicep values are evaluated](./evaluation-phases.md).

The syntax for importing functionality from another Bicep file is:

```bicep
import {<symbol_name>, <symbol_name>, ...} from '<bicep_file_name>'
```

With optional aliasing to rename symbols:

```bicep
import {<symbol_name> as <alias_name>, ...} from '<bicep_file_name>'
```

Using the wildcard import syntax:

```bicep
import * as <alias_name> from '<bicep_file_name>'
```

You can mix and match the preceding syntaxes. To access imported symbols by using the wildcard syntax, you must use the `.` operator: `<alias_name>.<exported_symbol>`.

Only statements that were [exported](#export-variables-types-and-functions) in the file being referenced are available for import.

You can use functionality that was imported from another file without restrictions. For example, you can use imported variables anywhere that a variable declared in-file would normally be valid.

Starting with [Bicep CLI version 0.31.X](https://github.com/Azure/bicep/releases/tag/v0.31.34), variables imported from other Bicep files are accessible within your user-defined functions, just like variables defined locally. For more information, see [User-defined functions](./user-defined-functions.md#define-functions).

### Example

*exports.bicep*

```bicep
@export()
type myObjectType = {
  foo: string
  bar: int
}

@export()
var myConstant = 'This is a constant value'

@export()
func sayHello(name string) string => 'Hello ${name}!'
```

*main.bicep*

```bicep
import * as myImports from 'exports.bicep'
import {myObjectType, sayHello} from 'exports.bicep'

param exampleObject myObjectType = {
  foo: myImports.myConstant
  bar: 0
}

output greeting string = sayHello('Bicep user')
output exampleObject myImports.myObjectType = exampleObject
```

## Import namespaces

The syntax for importing namespaces is:

```bicep
import 'az@1.0.0'
import 'sys@1.0.0'
```

Both `az` and `sys` are Bicep built-in namespaces. They're imported by default. For more information about the data types and the functions defined in `az` and `sys`, see [Data types](./data-types.md) and  [Bicep functions](./bicep-functions.md).

## Related content

- To learn about the Bicep data types, see [Data types](./data-types.md).
- To learn about the Bicep functions, see [Bicep functions](./bicep-functions.md).
- To learn about how to use the Kubernetes extension, see [Bicep Kubernetes extension](./bicep-kubernetes-extension.md).
- To go through a Kubernetes extension tutorial, see [Quickstart - Deploy Azure applications to Azure Kubernetes Services by using Bicep Kubernetes extension.](/azure/aks/learn/quick-kubernetes-deploy-bicep-kubernetes-extension).
- To learn about how to use the Microsoft Graph extension, see [Bicep files for Microsoft Graph](https://aka.ms/graphbicep).
