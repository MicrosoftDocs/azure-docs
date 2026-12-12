---
title: Decompile a JSON Azure Resource Manager template to Bicep
description: Learn the commands for decompiling JSON Azure Resource Manager templates to Bicep files.
ms.topic: how-to
ms.custom: devx-track-bicep, devx-track-arm-template
ms.date: 07/14/2026
---

# Decompile a JSON Azure Resource Manager template to Bicep

This article describes how to decompile Azure Resource Manager templates (ARM templates) to Bicep files. You must have the [Bicep CLI](./install.md#visual-studio-code-and-bicep-extension) installed to run the conversion commands.

> [!NOTE]
> From Visual Studio Code, you can directly create resource declarations by importing from existing resources. For more information, see [Bicep commands](./visual-studio-code.md#bicep-commands).
>
> Visual Studio Code enables you to paste JSON as Bicep. It automatically runs the `decompile` command. For more information, see [Paste JSON as Bicep](./visual-studio-code.md#paste-json-as-bicep-command).

Decompiling an ARM template helps you get started with Bicep development. If you have a library of ARM templates and want to use Bicep for future development, you can decompile them to Bicep. However, you might need to revise the Bicep file to implement best practices.

The decompiler is designed with the following goals:

- **Accuracy over completeness.** The decompiler only produces Bicep that faithfully represents the original template. If it can't convert part of a template accurately, it fails with an error instead of generating Bicep that might behave differently.
- **One-time migration.** Use the decompiler to migrate a template from JSON to Bicep once. After you decompile, treat the Bicep file as your source of truth, and make future changes in Bicep. The decompiler isn't designed for repeatedly converting the same template back and forth between JSON and Bicep.

This article shows how to run the `decompile` command in Azure CLI. If you're using the standalone Bicep CLI, pass the file as a positional argument instead of using `--file`. For example, `az bicep decompile --file main.json` becomes `bicep decompile main.json`. For more information, see [Bicep CLI commands](./bicep-cli.md#decompile).

## Decompile from JSON to Bicep

To decompile an ARM template JSON to Bicep, use:

```azurecli
az bicep decompile --file main.json
```

This command creates a file named **main.bicep** in the same directory as **main.json**. If **main.bicep** exists in the same directory, use the `--force` switch to overwrite the existing Bicep file.

You can also decompile ARM template JSON to Bicep from Visual Studio Code by using the `Decompile into Bicep` command in Visual Studio Code. For more information, see [Decompile into Bicep](./visual-studio-code.md#decompile-into-bicep-command).

> [!CAUTION]
> Not every JSON ARM template can be represented accurately in Bicep. When an accurate conversion isn't possible, decompilation fails rather than produce an incorrect Bicep file. When decompilation succeeds, you might still need to fix warnings and errors in the generated Bicep file. [Create an issue](https://github.com/Azure/bicep/issues) to report any issues or inaccurate conversions.

The decompile and [build](bicep-cli.md#build) commands produce templates that are functionally equivalent, but not identical. Converting a template from JSON to Bicep and then back to JSON can produce a template with different syntax than the original template. When deployed, the converted templates produce the same results. Because the decompiler is intended for a one-time migration, don't rely on round-tripping between JSON and Bicep to keep the two formats in sync.

## Fix conversion issues

> [!NOTE]
> Bicep identifiers, including parameter names, can only contain letters, digits, and underscores. Periods are supported in ARM template JSON parameter names but not in Bicep. If an ARM template uses periods in parameter names, the decompiler replaces the periods with underscores. For example, a parameter named `Security.Authentication.AAD.Tenant` becomes `Security_Authentication_AAD_Tenant`. Review decompiled parameter names and update any references in your templates and parameter files.

Suppose you have the following ARM template:

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "storageAccountType": {
      "type": "string",
      "defaultValue": "Standard_LRS",
      "allowedValues": [
        "Standard_LRS",
        "Standard_GRS",
        "Standard_ZRS",
        "Premium_LRS"
      ],
      "metadata": {
        "description": "Storage Account type"
      }
    },
    "location": {
      "type": "string",
      "defaultValue": "[resourceGroup().location]",
      "metadata": {
        "description": "Location for all resources."
      }
    }
  },
  "variables": {
    "storageAccountName": "[concat('store', uniquestring(resourceGroup().id))]"
  },
  "resources": [
    {
      "type": "Microsoft.Storage/storageAccounts",
      "apiVersion": "2025-06-01",
      "name": "[variables('storageAccountName')]",
      "location": "[parameters('location')]",
      "sku": {
        "name": "[parameters('storageAccountType')]"
      },
      "kind": "StorageV2",
      "properties": {}
    }
  ],
  "outputs": {
    "storageAccountName": {
      "type": "string",
      "value": "[variables('storageAccountName')]"
    }
  }
}
```

When you decompile it, you get:

```bicep
@allowed([
  'Standard_LRS'
  'Standard_GRS'
  'Standard_ZRS'
  'Premium_LRS'
])
@description('Storage Account type')
param storageAccountType string = 'Standard_LRS'

@description('Location for all resources.')
param location string = resourceGroup().location

var storageAccountName = 'store${uniqueString(resourceGroup().id)}'

resource storageAccount 'Microsoft.Storage/storageAccounts@2025-06-01' = {
  name: storageAccountName
  location: location
  sku: {
    name: storageAccountType
  }
  kind: 'StorageV2'
  properties: {}
}

output storageAccountName string = storageAccountName
```

The decompiled file works, but it has some names that you might want to change. The variable `var storageAccountName_var` has an unusual naming convention. You can change it to:

```bicep
var uniqueStorageName = 'store${uniqueString(resourceGroup().id)}'
```

To rename across the file, right-click the name, and then select **Rename symbol**. You can also use the **F2** hotkey.

The resource has a symbolic name that you might want to change. Instead of `storageAccountName` for the symbolic name, use `exampleStorage`.

```bicep
resource exampleStorage 'Microsoft.Storage/storageAccounts@2025-06-01' = {
```

The complete file is:

```bicep
@allowed([
  'Standard_LRS'
  'Standard_GRS'
  'Standard_ZRS'
  'Premium_LRS'
])
@description('Storage Account type')
param storageAccountType string = 'Standard_LRS'

@description('Location for all resources.')
param location string = resourceGroup().location

var uniqueStorageName = 'store${uniqueString(resourceGroup().id)}'

resource exampleStorage 'Microsoft.Storage/storageAccounts@2025-06-01' = {
  name: uniqueStorageName
  location: location
  sku: {
    name: storageAccountType
  }
  kind: 'StorageV2'
  properties: {}
}

output storageAccountName string = uniqueStorageName
```

## Export template and convert

> [!NOTE]
> You can use the Azure portal to export Bicep files. For more information, see [Use Azure portal to export a Bicep file](./export-bicep-portal.md).

You can export the template for a resource group and then pass it directly to the `decompile` command. The following examples show how to decompile an exported template:

# [Azure CLI](#tab/azure-cli)

```azurecli
az group export --name "your_resource_group_name" > main.json
az bicep decompile --file main.json
```

# [Azure PowerShell](#tab/azure-powershell)

```azurepowershell
Export-AzResourceGroup -ResourceGroupName "your_resource_group_name" -Path ./main.json
bicep decompile main.json
```

# [Azure portal](#tab/azure-portal)

- [Export the template](../templates/export-template-portal.md) in the Azure portal.
- Run `bicep decompile <filename>` in the downloaded file.

---

## Side-by-side view

[Bicep Playground](https://aka.ms/bicepdemo) allows you to view equivalent ARM templates and Bicep files side by side. You can select **Sample Template** to see both versions, or select **Decompile** to upload your own ARM template and view the equivalent Bicep file.

## Next steps

To learn about all Bicep CLI commands, see [Bicep CLI commands](bicep-cli.md).
