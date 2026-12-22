---
title: User-defined functions in Bicep
description: Describes how to define and use user-defined functions in Bicep.
ms.topic: article
ms.custom: devx-track-bicep
ms.date: 12/14/2026
---

# User-defined functions in Bicep

Within your Bicep file, you can create your own functions. These functions are available for use in your Bicep files. User-defined functions are separate from the [standard Bicep functions](./bicep-functions.md) that are automatically available within your Bicep files. Create your own functions when you have complicated expressions that are used repeatedly in your Bicep files. Using user-defined functions automatically enables [language version 2.0](../templates/syntax.md#languageversion-20) code generation.

[Bicep CLI version 0.26.X or higher](https://github.com/Azure/bicep/releases/tag/v0.26.54) is required to use this feature.

## Limitations

A function body is evaluated with values that are available at the start of the deployment. For more information, see [When Bicep values are evaluated](./evaluation-phases.md).

A function body can use the function's own arguments, other user-defined functions (including imported functions), and variables declared in the same file (Bicep CLI 0.30.X or later) or imported from another file (Bicep CLI 0.31.X or later). It can also call deployment-start functions such as `resourceGroup()`, `subscription()`, `deployment()`, and `uniqueString()`, and use the `id`, `name`, `type`, and `apiVersion` of resources declared in the file.

A function body can't reference the file's parameters directly ([BCP057](./bicep-core-diagnostics.md#BCP057)); pass the parameter value as an argument instead. It can't use the [reference](bicep-functions-resource.md#reference) function, any of the [list](bicep-functions-resource.md#list) functions, runtime resource properties such as `storage.properties.primaryEndpoints`, or variables whose values depend on them ([BCP341](./bicep-core-diagnostics.md#BCP341)). It also can't call `utcNow()` or `newGuid()`, which are valid only in parameter default values ([BCP065](./bicep-core-diagnostics.md#BCP065)).

Function arguments can't have default values.

Recursive and mutually recursive (cyclic) user-defined functions aren't supported ([BCP079](./bicep-core-diagnostics.md#BCP079), [BCP080](./bicep-core-diagnostics.md#BCP080)). For iterative transformations, use [lambda functions](./bicep-functions-lambda.md) or [iterative loops](./loops.md).

Bicep compiles user-defined functions to [ARM template user-defined functions](../templates/user-defined-functions.md) in a template that uses [language version 2.0](../templates/syntax.md#languageversion-20). The restrictions that apply to handwritten JSON templates that don't use language version 2.0 don't apply to Bicep files.

## Define functions

Use the `func` statement to define user-defined functions.

```bicep
@<decorator>(<argument>)
func <user-defined-function-name> (<argument-name> <data-type>, <argument-name> <data-type>, ...) <function-data-type> => <expression>
```

The following examples show how to define and use user-defined functions:

```bicep
func buildUrl(https bool, hostname string, path string) string => '${https ? 'https' : 'http'}://${hostname}${empty(path) ? '' : '/${path}'}'

func sayHelloString(name string) string => 'Hi ${name}!'

func sayHelloObject(name string) object => {
  hello: 'Hi ${name}!'
}

func nameArray(name string) array => [
  name
]

func addNameArray(name string) array => [
  'Mary'
  'Bob'
  name
]

output azureUrl string = buildUrl(true, 'microsoft.com', 'azure')
output greetingArray array = map(['Evie', 'Casper'], name => sayHelloString(name))
output greetingObject object = sayHelloObject('John')
output nameArray array = nameArray('John')
output addNameArray array = addNameArray('John')

```

The outputs from the preceding examples are:

| Name | Type | Value |
| ---- | ---- | ----- |
| azureUrl | String | https://microsoft.com/azure |
| greetingArray | Array | ["Hi Evie!","Hi Casper!"] |
| greetingObject | Object | {"hello":"Hi John!"} |
| nameArray | Array | ["John"] |
| addNameArray | Array | ["Mary","Bob","John"] |

You have the flexibility to invoke another user-defined function within a user-defined function. In the preceding example, with the function definition of `sayHelloString`, you can redefine the `sayHelloObject` function as:

```bicep
func sayHelloObject(name string) object => {
  hello: sayHelloString(name)
}
```

User-defined functions support using [user-defined data types](./user-defined-data-types.md).  For example:

```bicep
@minValue(0)
type positiveInt = int

func typedArg(input string[]) positiveInt => length(input)

param inArray array = [
  'Bicep'
  'ARM'
  'Terraform'
]

output elements positiveInt = typedArg(inArray)
```

The output from the preceding example is:

| Name | Type | Value |
| ---- | ---- | ----- |
| elements | positiveInt | 3 |

As of [Bicep CLI version 0.30.X](https://github.com/Azure/bicep/releases/tag/v0.30.3), user-defined functions can access variables defined in the same Bicep file. The following example demonstrates how a user-defined function can reference a variable:

```bicep
var greetingPrefix = 'Hello'

func greet(name string) string => '${greetingPrefix}, ${name}!'

output message string = greet('Azure')
```

The output from the preceding example is:

| Name    | Type   | Value           |
| ------- | ------ | --------------- |
| message | String | Hello, Azure!   |

Starting with [Bicep CLI version 0.31.X](https://github.com/Azure/bicep/releases/tag/v0.31.34), variables imported from other Bicep files are accessible within your user-defined functions, just like variables defined locally.

Suppose you have a Bicep file named `shared.bicep` that exports a variable:

```bicep
// shared.bicep
@export()
var sharedPrefix = 'Contoso'
```

You can import this variable into your main Bicep file and use it inside a user-defined function:

```bicep
import * as shared from './shared.bicep'

func makeResourceName(suffix string) string => '${shared.sharedPrefix}-${suffix}'

output resourceName string = makeResourceName('storage')
```

The output from the preceding example is:

| Name         | Type   | Value           |
| ------------ | ------ | --------------- |
| resourceName | String | Contoso-storage |

For more information on importing variables, see [Export variables, types, and functions](./bicep-import.md#export-variables-types-and-functions).

## Use decorators

Decorators are written in the format `@expression` and are placed above function declarations. The following table shows the available decorators for functions.

| Decorator | Argument | Description |
| --------- | ----------- | ------- |
| [description](#description) | string | Provide descriptions for the function. |
| [export](#export) | none | Indicates that the function is available for import by another Bicep file. |
| [metadata](#metadata) | object | Custom properties to apply to the function. Can include a description property that is equivalent to the description decorator. |

Decorators are in the [sys namespace](bicep-functions.md#namespaces-for-functions). If you need to differentiate a decorator from another item with the same name, preface the decorator with `sys`. For example, if your Bicep file includes a variable named `description`, you must add the sys namespace when using the **description** decorator.

### Description

To add explanation, add a description to function declaration. For example:

```bicep
@description('The say hello function.')
func sayHelloString(name string) string => 'Hi ${name}!'
```

Markdown-formatted text can be used for the description text.

### Export

Use `@export()` to share the function with other Bicep files. For more information, see [Export variables, types, and functions](./bicep-import.md#export-variables-types-and-functions).

### Metadata

If you have custom properties that you want to apply to a user-defined function, add a metadata decorator. Within the metadata, define an object with the custom names and values. The object you define for the metadata can contain properties of any name and type.

You might use this decorator to track information about the function that doesn't make sense to add to the [description](#description).

```bicep
@description('Formats a resource name with a standard prefix.')
@metadata({
  owner: 'Platform team'
  category: 'naming'
})
func formatResourceName(prefix string, suffix string) string => '${prefix}-${suffix}'
```

When you provide a `@metadata()` decorator with a property that conflicts with another decorator, that decorator always takes precedence over anything in the `@metadata()` decorator. So, the conflicting property within the `@metadata()` value is redundant and will be replaced. For more information, see [No conflicting metadata](./linter-rule-no-conflicting-metadata.md).

## Next steps

* To learn about the Bicep file structure and syntax, see [Understand the structure and syntax of Bicep files](./file.md).
* For a list of the available Bicep functions, see [Bicep functions](./bicep-functions.md).
