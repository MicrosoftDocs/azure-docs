---
title: Learn best practices when developing Bicep files
description: Describes practices to follow when creating your Bicep files so they work well and are easy to maintain.
ms.topic: article
ms.custom: devx-track-bicep
ms.date: 12/14/2026
---
# Best practices for Bicep

This article recommends practices to follow when developing your Bicep files. These practices make your Bicep file easier to understand and use.

## Parameters

* Use good naming for parameter declarations. Good names make your templates easy to read and understand. Make sure you're using clear, descriptive names, and be consistent in your naming.

* Parameter names must be valid Bicep identifiers: they can contain letters, digits, and underscores, but not periods or other special characters. Unlike ARM template JSON, Bicep doesn't support periods in parameter names. If you're migrating from ARM templates, be aware that parameter names containing periods are renamed with underscores during decompilation. For example, a parameter named `Security.Authentication.AAD.Tenant` becomes `Security_Authentication_AAD_Tenant`.

* Think carefully about the parameters your template uses. Try to use parameters for settings that change between deployments. Variables and hard-coded values can be used for settings that don't change between deployments.

* Be mindful of the default values you use. Make sure the default values are safe for anyone to deploy. For example, consider using low-cost pricing tiers and SKUs so that someone deploying the template to a test environment doesn't incur a large cost unnecessarily.

* Use the `@allowed` decorator sparingly. If you use this decorator too broadly, you might block valid deployments. As Azure services add SKUs and sizes, your allowed list might not be up to date. For example, allowing only Premium v3 SKUs might make sense in production, but it prevents you from using the same template in non-production environments.

* It's a good practice to provide descriptions for your parameters. Try to make the descriptions helpful, and provide any important information about what the template needs the parameter values to be.

  You can also use `//` comments to add notes within your Bicep files.

* You can put parameter declarations anywhere in the template file, although it's usually a good idea to put them at the top of the file so your Bicep code is easy to read.

* It's a good practice to specify the minimum and maximum character length for parameters that control naming. These limitations help avoid errors later during deployment.

* Default to [Bicep parameters files (`.bicepparam`)](parameter-files.md) instead of ARM JSON parameter files for type checking, IntelliSense, and Bicep expression support.

* Never hardcode secrets in `.bicep` or `.bicepparam` files. Mark sensitive `string` or `object` parameters with `@secure()`, and retrieve secrets from Azure Key Vault (for example, by using `getSecret()` in `.bicepparam` files). For more information, see [Manage secrets in Bicep](scenarios-secrets.md) and [Use Key Vault to pass secure parameter values](key-vault-parameter.md).

For more information about Bicep parameters, see [Parameters in Bicep](parameters.md).

## Variables

* When you define a variable, the [data type](data-types.md) is optional. Bicep infers the type from the resolved value. However, you can define explicit variable types (`var x MyType = ...`). Explicit types are useful when exporting variables with `@export()` or when enforcing a user-defined or union type.

* Use variables to factor out repeated or complex expressions, such as naming formulas, shared configuration objects, or conditional logic. This approach keeps your resource definitions readable and easier to maintain.

For more information about Bicep variables, see [Variables in Bicep](variables.md).

## Types

* Prefer [user-defined data types](user-defined-data-types.md) over open `object` and `array` types for parameters and outputs. This choice provides compile-time validation and IntelliSense. Add `@description()` decorators to non-obvious properties.

* Use resource-derived types (`resourceInput<'type@version'>` and `resourceOutput<'type@version'>`) when a module intentionally mirrors a resource's schema. Use a focused user-defined type when exposing a smaller, stable abstraction.

## Names

* Use lower camel case for names, such as `myVariableName` or `myResource`.

* The [uniqueString() function](bicep-functions-string.md#uniquestring) is useful for creating unique resource names. When you provide the same parameters, it returns the same string every time. Passing in the resource group ID means the string is the same on every deployment to the same resource group, but different when you deploy to different resource groups or subscriptions. Note that `resourceGroup()` is only valid at resource-group scope; at other scopes, use a stable seed such as `subscription().id`, `managementGroup().id`, or `tenant().tenantId`. Avoid `deployment().name`, which changes whenever the deployment name changes. For more naming guidance, see [Naming pattern](patterns-name-generation.md).

* It's a good practice to use template expressions to create resource names, like in this example:

  ```bicep
  param shortAppName string = 'toy'
  param shortEnvironmentName string = 'prod'
  param appServiceAppName string = '${shortAppName}-${shortEnvironmentName}-${uniqueString(resourceGroup().id)}'
  ```

  Using template expressions to create resource names gives you several benefits:

  * Strings generated by `uniqueString()` aren't meaningful. It's helpful to use a template expression to create a name that includes meaningful information, such as a short descriptor of the project or environment name, as well as a random component to make the name more likely to be unique.

  * The `uniqueString()` function doesn't guarantee globally unique names. By adding additional text to your resource names, you reduce the likelihood of reusing an existing resource name.

  * Sometimes the `uniqueString()` function creates strings that start with a number. Some Azure resources, like storage accounts, don't allow their names to start with numbers. This requirement means it's a good idea to use string interpolation to create resource names. You can add a prefix to the unique string.

  * Many Azure resource types have rules about the allowed characters and length of their names. Embedding the creation of resource names in the template means that anyone who uses the template doesn't have to remember to follow these rules themselves.

* Avoid using `name` in a symbolic name. The symbolic name represents the resource, not the resource's name. For example, instead of the following syntax:

  ```bicep
  resource cosmosDBAccountName 'Microsoft.DocumentDB/databaseAccounts@2023-11-15' = {
  ```

  Use:

  ```bicep
  resource cosmosDBAccount 'Microsoft.DocumentDB/databaseAccounts@2023-11-15' = {
  ```

* Avoid distinguishing variables and parameters by the use of suffixes.

## Resource definitions

* Instead of embedding complex expressions directly into resource properties, use variables to contain the expressions. This approach makes your Bicep file easier to read and understand. It avoids cluttering your resource definitions with logic.

* Try to use resource properties as outputs, rather than making assumptions about how resources behave. For example, if you need to output the URL to an App Service app, use the `defaultHostname` property of the app instead of creating a string for the URL yourself. Sometimes these assumptions aren't correct in different environments, or the resources change the way they work. It's safer to have the resource tell you its own properties.

* Use a recent API version for each resource. New features in Azure services are sometimes available only in newer API versions. For production templates, generally prefer stable API versions unless you specifically need a preview feature.

* When possible, avoid using the [reference](./bicep-functions-resource.md#reference) and [resourceId](./bicep-functions-resource.md#resourceid) functions in your Bicep file. You can access any resource in Bicep by using the symbolic name. For example, if you define a storage account with the symbolic name `toyDesignDocumentsStorageAccount`, you can access its resource ID by using the expression `toyDesignDocumentsStorageAccount.id`. By using the symbolic name, you create an implicit dependency between resources.

* Prefer using implicit dependencies over explicit dependencies. Although the `dependsOn` resource property enables you to declare an explicit dependency between resources, it's usually possible to use the other resource's properties by using its symbolic name. This approach creates an implicit dependency between the two resources, and enables Bicep to manage the relationship itself.

* If the resource isn't deployed in the Bicep file, you can still get a symbolic reference to the resource using the `existing` keyword.

## Child resources

* Avoid nesting too many layers deep. Too much nesting makes your Bicep code harder to read and work with.

* Prefer the `parent` property with a symbolic reference (using `existing` when the parent resource is declared elsewhere) over deep nesting. Avoid constructing slash-delimited resource names for child resources—you lose the benefits that Bicep provides when it understands the relationships between your resources. For more information, see [Set name and type for child resources](child-resource-name-type.md).

## Modules

* For new [modules](modules.md), omit the `name` property so Bicep generates a deterministic, unique deployment name automatically (see [Linter rule - no module name](linter-rule-no-module-name.md)). Preserve existing explicit module names when deployment identity matters.

* Avoid breaking existing parameter or output contracts on shared modules without versioning the module or updating its callers.

## Null safety and optional resources

* Prefer the [safe-dereference operator (`.?`)](operator-safe-dereference.md) and coalesce operator (`??`) over the null-forgiving operator (`!`), which suppresses compiler warnings without adding a runtime check. Note that `a.?b ?? c` also falls back to `c` when `a.b` is explicitly `null`.

* On conditional resources or resources decorated with `@nullIfNotFound()`, test the resource symbol itself (`res != null`) rather than compile-time identifier properties like `res.id`. For more patterns, see [Handle optional resources and transient failures](resilient-optional-resources.md).

## Outputs

* Mark sensitive data in outputs by using the [@secure() decorator](outputs.md#secure-outputs), which prevents sensitive outputs from being logged or saved to deployment history. Otherwise, output values can be accessed by anyone who has access to the deployment history. Note that `@secure()` outputs require Bicep 0.35.1 or later, apply only to `string` and `object` types, and can only be consumed by a parent Bicep file through a direct module reference (such as `mod.outputs.secret`, not inside lambdas). They aren't returned by `az deployment group show`, `Get-AzResourceGroupDeployment`, or pipeline tasks—store secrets in Key Vault when external consumers need them.

* Instead of passing property values around through outputs, use the [existing keyword](existing-resource.md) to look up properties of resources that already exist. It's a best practice to look up keys from other resources in this way instead of passing them around through outputs. You'll always get the most up-to-date data.

For more information about Bicep outputs, see [Outputs in Bicep](outputs.md).

## Linting and pre-deployment validation

* Use `bicepconfig.json` to configure and enforce team [Bicep linter](linter.md) rules in CI.

* Preview changes before deploying by using [deployment snapshots](snapshots.md) or [what-if](deploy-what-if.md).

## Tenant scopes

You can't create policies or role assignments at the [tenant scope](deploy-to-tenant.md). However, if you need to grant access or apply policies across your whole organization, you can deploy these resources to the root management group.

## Next steps

* For an introduction to Bicep, see [Bicep quickstart](quickstart-create-bicep-use-visual-studio-code.md).
* For information about the parts of a Bicep file, see [Understand the structure and syntax of Bicep files](file.md).

