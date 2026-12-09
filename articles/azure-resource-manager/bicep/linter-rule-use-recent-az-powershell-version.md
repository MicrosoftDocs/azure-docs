---
title: Linter rule - use recent AZ PowerShell version for deployment scripts
description: Linter rule - use recent AZ PowerShell version for deployment scripts
ms.topic: reference
ms.custom: devx-track-bicep
ms.date: 12/07/2026
---

# Linter rule - use recent AZ PowerShell version for deployment scripts

This rule checks for Az PowerShell versions below 15.0 (default minimum in Bicep CLI v0.49.2 and later). It is recommended to use Az PowerShell version 16.2.

## Linter rule code

Use the following value in the [Bicep configuration file](bicep-config-linter.md) to customize rule settings:

`use-recent-az-powershell-version`

## Solution

The following example doesn't pass this test because the `azPowerShellVersion` value is `14.0`:

```bicep
param location string = resourceGroup().location
 
resource deploymentScript 'Microsoft.Resources/deploymentScripts@2023-08-01' = {
  name: 'inlinePS'
  location: location
  kind: 'AzurePowerShell'
  properties: {
    azPowerShellVersion: '14.0'
    scriptContent: '''
      $output = 'Hello world!'
      $DeploymentScriptOutputs = @{}
      $DeploymentScriptOutputs['text'] = $output
    '''
    retentionInterval: 'PT1H'
  }
}
 
output result string = deploymentScript.properties.outputs.text
```

Fix the problem by using version 15.0 or later:

```bicep
param location string = resourceGroup().location
 
resource deploymentScript 'Microsoft.Resources/deploymentScripts@2023-08-01' = {
  name: 'inlinePS'
  location: location
  kind: 'AzurePowerShell'
  properties: {
    azPowerShellVersion: '16.2'
    scriptContent: '''
      $output = 'Hello world!'
      $DeploymentScriptOutputs = @{}
      $DeploymentScriptOutputs['text'] = $output
    '''
    retentionInterval: 'PT1H'
  }
}
 
output result string = deploymentScript.properties.outputs.text
```

## Next steps

Learn more in [Use Bicep linter](./linter.md).
