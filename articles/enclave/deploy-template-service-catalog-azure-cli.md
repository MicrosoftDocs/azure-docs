---
title: Deploy a template from the service catalog using Azure CLI
titleSuffix: Azure Enclave
description: Learn how to discover catalog services, resolve installed template spec versions, and deploy a service by using Azure CLI.
author: aserfass-msft
ms.author: aserfass
ms.service: azure-enclave
ai-usage: ai-assisted
ms.topic: how-to
ms.date: 12/07/2026
---

# Quickstart: Deploy a service catalog template by using Azure CLI

In this quickstart, you:

- Discover offered catalog services and active versions.
- Create or update a `serviceCatalogs` resource.
- Resolve an installed service template spec version from the catalog.
- Deploy that exact template spec version by using Azure CLI.

> [!NOTE]
>
> This sample deployment is for demonstration and doesn't represent all production hardening guidance.

## Before you begin

- This quickstart assumes a basic understanding of networking and Azure Enclave concepts. For more information, see [Concepts and best practices of Azure Enclave](./best-practices.md).
- You need an Azure account with an active subscription. If you don't have one, [create an account for free](https://azure.microsoft.com/free/).
- You need Azure CLI installed (or use [Azure Cloud Shell](https://portal.azure.com/#cloudshell/)). For more information, see [Azure CLI documentation](/cli/azure/).
- You need a [community](./what-community.md), [enclave](./what-enclave.md), [workload](./what-workload.md), and at least one [workload resource group](./what-workload.md#workload-resource-group).

## Prerequisites and permissions

Before deploying, confirm that you:

- Enabled the required [maintenance mode](./maintenance-mode.md) (for example, `General`) and included the deploying principal (for example, your user account or security group):
  - Use `General` mode for standard workload deployments.
  - Use `Advanced` mode when your deployment requires changes to enclave-managed resources or policy-protected infrastructure.
- Have permission to read Azure Enclave catalog resources (`catalogServices` and `serviceCatalogs`).
- Have permission to deploy at the template scope (`subscription` or `resource group`).
- Have required permissions on target scopes referenced by parameters (for example workload resource groups, VNets/subnets, private DNS zones, Key Vault, and managed identities).

## Use PowerShell syntax in this article

The commands in this article use PowerShell variable syntax.

## Set variables

```powershell
$subscriptionId = "<subscription-id>"
$catalogResourceGroup = "<catalog-resource-group>"
$workloadResourceGroup = "<workload-resource-group>"
$catalogName = "<service-catalog-name>"
$catalogLocation = "<catalog-resource-location>"
$metadataLocation = "<deployment-metadata-location>"
$apiVersion = "2026-11-01-preview"

# Example only: choose a value that exists in your catalogServices list.
$serviceName = "keyVaultV2"
```

## Discover offered services (`catalogServices`)

List all offered services and active versions:

```powershell
az rest --method get --uri "https://management.azure.com/subscriptions/$subscriptionId/providers/Microsoft.Mission/catalogServices?api-version=$apiVersion"
```

Get one service from the live list:

```powershell
az rest --method get --uri "https://management.azure.com/subscriptions/$subscriptionId/providers/Microsoft.Mission/catalogServices/$serviceName?api-version=$apiVersion"
```

> [!IMPORTANT]
> Use service names returned by `catalogServices` (for example `storageAccountV2`). Don't use hardcoded legacy names that might not exist in your subscription.

## Create the service catalog and select all offered services

When you create `serviceCatalogs`, omit `properties.services` to select all currently offered services.

```powershell
$catalogCreateBody = @{
  location = $catalogLocation
  properties = @{}
} | ConvertTo-Json -Depth 10

az rest --method put --uri "https://management.azure.com/subscriptions/$subscriptionId/resourceGroups/$catalogResourceGroup/providers/Microsoft.Mission/serviceCatalogs/$catalogName?api-version=$apiVersion" --body $catalogCreateBody
```

## Wait for catalog provisioning to finish

```powershell
do {
  Start-Sleep -Seconds 10
  $catalog = az rest --method get --uri "https://management.azure.com/subscriptions/$subscriptionId/resourceGroups/$catalogResourceGroup/providers/Microsoft.Mission/serviceCatalogs/$catalogName?api-version=$apiVersion" | ConvertFrom-Json
  $state = $catalog.properties.provisioningState
  Write-Host "Catalog provisioningState: $state"
} while ($state -eq "Creating" -or $state -eq "Updating")

if ($state -ne "Succeeded") {
  throw "Service catalog provisioning did not succeed. Final state: $state"
}
```

## Resolve the installed template spec version from the catalog

Deploy from the version already installed in your service catalog, not by independently picking the newest offered version:

```powershell
$catalogUri = "https://management.azure.com/subscriptions/$subscriptionId/resourceGroups/$catalogResourceGroup/providers/Microsoft.Mission/serviceCatalogs/$catalogName?api-version=$apiVersion"

$templateSpecVersionId = az rest --method get --uri $catalogUri `
  --query "properties.services[?serviceName=='$serviceName'].join('/', [templateSpecId, 'versions', version]) | [0]" `
  --output tsv

if ($LASTEXITCODE -ne 0 -or [string]::IsNullOrWhiteSpace($templateSpecVersionId)) {
  throw "Could not resolve an installed service template version for $serviceName."
}

Write-Host "Resolved template spec version: $templateSpecVersionId"
```

## Determine deployment scope and required parameters

Read the installed template spec version, inspect the template schema, and list required parameters:

```powershell
$templateSpecVersion = az rest --method get --uri "https://management.azure.com$templateSpecVersionId?api-version=2022-02-01" | ConvertFrom-Json

$schema = $templateSpecVersion.properties.mainTemplate.'$schema'
$templateParams = $templateSpecVersion.properties.mainTemplate.parameters.PSObject.Properties.Name

Write-Host "Template schema: $schema"
Write-Host "Template parameters: $($templateParams -join ', ')"
```

- If `$schema` contains `subscriptionDeploymentTemplate`, deploy with `az deployment sub`.
- If `$schema` contains `deploymentTemplate`, deploy with `az deployment group`.

Create a parameter file (for example `service.parameters.json`) that supplies all required values for your selected template version. Include IDs and configuration values that the portal otherwise prepopulates, such as enclave/workload IDs, existing workload or resource group flags, VNet/subnet, DNS selection, and region-specific settings.

> [!IMPORTANT]
> Explicitly set the template's own resource location parameters in `service.parameters.json`. The deployment command `--location` controls deployment metadata location, not the template's resource location parameters.

## Deploy the selected template spec version

Run validate and what-if before create.

### Subscription-scoped template

```powershell
$deploymentName = "svc-$serviceName-$(Get-Date -Format 'yyyyMMddHHmmss')"

az deployment sub validate `
  --subscription $subscriptionId `
  --location $metadataLocation `
  --template-spec $templateSpecVersionId `
  --parameters "@service.parameters.json"

az deployment sub what-if `
  --subscription $subscriptionId `
  --location $metadataLocation `
  --template-spec $templateSpecVersionId `
  --parameters "@service.parameters.json"

az deployment sub create `
  --subscription $subscriptionId `
  --name $deploymentName `
  --location $metadataLocation `
  --template-spec $templateSpecVersionId `
  --parameters "@service.parameters.json" `
  --no-prompt true
```

### Resource-group-scoped template

```powershell
$deploymentName = "svc-$serviceName-$(Get-Date -Format 'yyyyMMddHHmmss')"

az deployment group validate `
  --subscription $subscriptionId `
  --resource-group $workloadResourceGroup `
  --template-spec $templateSpecVersionId `
  --parameters "@service.parameters.json"

az deployment group what-if `
  --subscription $subscriptionId `
  --resource-group $workloadResourceGroup `
  --template-spec $templateSpecVersionId `
  --parameters "@service.parameters.json"

az deployment group create `
  --subscription $subscriptionId `
  --resource-group $workloadResourceGroup `
  --name $deploymentName `
  --template-spec $templateSpecVersionId `
  --parameters "@service.parameters.json" `
  --no-prompt true
```

## Verify the deployment

Validate both the deployment record and resulting Azure resources.

Subscription scope:

```powershell
az deployment sub show --subscription $subscriptionId --name $deploymentName --query properties.provisioningState -o tsv
```

Resource group scope:

```powershell
az deployment group show --subscription $subscriptionId --resource-group $workloadResourceGroup --name $deploymentName --query properties.provisioningState -o tsv
```

Then confirm expected resources in the target resource group:

```powershell
az resource list --subscription $subscriptionId --resource-group $workloadResourceGroup --output table
```

## Cleanup

- Delete resources deployed from template.
- Delete service catalog resource.

Delete the service catalog only when you no longer need it:

```powershell
az rest --method delete --uri "https://management.azure.com/subscriptions/$subscriptionId/resourceGroups/$catalogResourceGroup/providers/Microsoft.Mission/serviceCatalogs/$catalogName?api-version=$apiVersion"
```

## Related content

- [What is the service catalog?](./what-service-catalog.md)
- [Service catalog services and deployment guides](./list-service-catalog-templates.md)
- [Azure Enclave API reference](https://aka.ms/ae/api)
