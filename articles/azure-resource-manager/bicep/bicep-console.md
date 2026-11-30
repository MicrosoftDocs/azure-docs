---
title: Evaluate expressions with the Bicep console
description: Learn how to use the Bicep CLI console command to interactively evaluate Bicep expressions, functions, and user-defined types.
ms.topic: how-to
ms.date: 11/30/2026
ms.custom: devx-track-bicep
---

# Evaluate expressions with the Bicep console

The Bicep console is an interactive Read-Eval-Print Loop (REPL) environment for Bicep expressions. Use it to experiment with Bicep functions and expressions, especially when you author or test logic such as expressions, functions, and user-defined functions.

The console supports the following features:

* **Interactive expression evaluation**: Enter Bicep expressions and see their evaluated results immediately.
* **Variable declarations**: Define variables by using `var name = expression` syntax and reuse them in later expressions.
* **Multi-line input**: Enter complex multi-line expressions. The console detects when an expression is structurally complete.
* **Syntax highlighting**: See real-time syntax highlighting for input and output.

The console has these limitations:

* No support for expressions that require Azure context, such as `resourceGroup()`.
* No persistent state between console sessions.
* No completions support.

## Prerequisites

The [standalone Bicep CLI](./install.md#install-manually) v0.42.1 or later. The Azure CLI doesn't provide a console command.

## Start the console

Use the following command to start a Bicep console session:

```bicepcli
bicep console
```

To use a specific configuration file instead of automatic _bicepconfig.json_ discovery, add `--config <path>`. For more information, see [Specify a configuration file in the Bicep CLI](./bicep-config.md#specify-a-configuration-file-in-the-bicep-cli).

To exit the console, press `ESC` or use the `exit` command.

## Examples

### Simple expressions

```bicep
> 1 + 2
3

> 'Hello, ${'World!'}'
'Hello, World!'

> length(['a', 'b', 'c'])
3
```

### Variable declarations

```bicep
> var myName = 'John'
> var greeting = 'Hello, ${myName}!'
> greeting
'Hello, John!'
```

### Multi-line expressions

The console automatically detects when expressions are structurally complete:

```bicep
> var config = {
  name: 'myApp'
  version: '1.0.0'
  settings: {
    debug: true
    timeout: 30
  }
}
> config.settings.debug
true
```

### Lambdas

```bicep
> var users = [
  { name: 'Alice', age: 30 }
  { name: 'Bob', age: 25 }
]
> map(users, user => user.name)
['Alice', 'Bob']

> filter(users, user => user.age > 26)
[
  {
    age: 30
    name: 'Alice'
  }
]
```

### User-defined types and functions

```bicep
> type PersonType = {
  name: string
  age: int
}
> func sayHi(person PersonType) string => 'Hello ${person.name}, you are ${person.age} years old!'
> var alice = {
  name: 'Alice'
  age: 30
}
> [ sayHi(alice), sayHi({ name: 'Bob', age: 25 })]
[
  'Hello Alice, you are 30 years old!'
  'Hello Bob, you are 25 years old!'
]
```

### Load content from files

The Bicep console supports the [`load*()` functions](./bicep-functions-files.md#file-functions-for-bicep). The directory from which you run the `bicep console` command is used as the _current directory_ when evaluating the `load*()` functions.

The following example uses [`loadDirectoryFileInfo()`](./bicep-functions-files.md#loaddirectoryfileinfo) to load information about all Bicep files in a directory:

```bicep
> loadDirectoryFileInfo('./modules/', '*.bicep')
[
  {
    relativePath: 'C:/Bicep/modules/appService.bicep'
    baseName: 'appService.bicep'
    extension: '.bicep'
  }
]
```

## Pipe and redirect input and output

The console evaluates expressions provided through piping or redirected standard input, enabling scenarios like:

* Passing expression text via `echo`.
* Composing scripts that feed expressions into the console.
* Rapidly testing generated or transformed Bicep snippets.

**PowerShell**:

```powershell
# piped input
"parseCidr('10.144.0.0/20')" | bicep console
```

**Bash**:

```bash
# piped input
echo "parseCidr('10.144.0.0/20')" | bicep console
# stdin redirection from file content
bicep console < test.txt
```

Multi-line input is also supported:

```powershell
"{
foo: 'bar'
}.foo" | bicep console
```

The output is `'bar'`.

Output redirection is also supported:

```bash
echo "toObject([{name:'Evie', age:4},{name:'Casper', age:3}], x => x.name)" | bicep console > output.json
cat output.json
```

The output is:

```bicep
{
  Evie: {
    name: 'Evie'
    age: 4
  }
  Casper: {
    name: 'Casper'
    age: 3
  }
}
```

## Related content

* [Bicep CLI commands](./bicep-cli.md)
* [Bicep functions](./bicep-functions.md)
* [User-defined functions](./user-defined-functions.md)
