---
title: Build an Azure Artifact Validation Service workflow with REST
description: Use inline REST requests to discover tests, manage validation resources, and safely inspect results.
ms.date: 11/16/2026
ms.service: azure-resource-manager
ms.topic: how-to
author: vishalvms06
ms.author: vvarshney
---

# Build an Azure Artifact Validation Service workflow with REST

Use the public Azure Resource Manager endpoint `https://management.azure.com` and API version `2026-08-01-preview`. Complete [Prerequisites](setup.md), including provider registration and service-application access to the plain HTTPS VHD blob URL. Don't generate a SAS.

## Choose a workflow

- **Individual requests in Bash:** follow [Quickstart](quickstart.md), which contains connected CV -> VEP -> EPR -> VTR request and response examples.
- **Complete lifecycle guidance:** follow the [REST workflow](end-to-end-rest.md) for catalog inputs, provisioning, result checks, and cleanup.
- **PowerShell 7:** use the read-only discovery and inspection examples below alongside the [operation reference](rest-api-examples.md).

The Bash quickstart uses Azure CLI and `jq` 1.6 or later. Run it in Azure Cloud Shell in Bash mode or a Linux Bash environment. Create payload files from the inline examples; no source download is required.

## Create the CloudValidation

Use [Create the CloudValidation](quickstart.md#create-the-cloudvalidation). Confirm `provisioningState: Succeeded` before creating a plan. Reuse an existing workspace with GET rather than an unnecessary PUT.

## Create the validation plan

First, discover every selected immutable catalog version and its input definitions. The default example pins `compute-vmimagevalidation-vm-boot-test@1.0.0`.

Use the [inline plan document](quickstart.md#create-the-plan-document). The inner document uses:

- `apiVersion: microsoft.platformvalidation/executionPlan.v0`
- `kind: ExecutionPlan`
- `authoring.steps[].parameters` for values matching the catalog's `properties.inputs`

Preview supports inline `properties.planConfigurationJson` only. It's a serialized JSON string inside the outer Azure Resource Manager body. If your local file already contains that outer body, don't wrap it a second time.

Use [Create the ValidationExecutionPlan](quickstart.md#create-the-validationexecutionplan) and wait for provisioning success before starting a run.

## Start a run

Use [Start an ExecutionPlanRun](quickstart.md#start-an-executionplanrun). Use a new run name for every intentional execution attempt. The API permits PUT updates while a run's provisioning state is nonterminal, but use GET to establish that the proposed new name is absent before submitting it. An authorization error or timeout isn't proof of absence. Terminal-state updates are rejected; see [run PUT semantics](reference.md#public-operation-matrix).

Record the intended run ID before submission. If the PUT response is lost, reconcile that same ID with GET; don't submit another name or delete its parents.

## Poll execution

Use [Read the run](quickstart.md#read-the-run). `Queued` and `Running` are nonterminal; a missing execution status keeps polling. `Succeeded`, `Completed`, `Failed`, and `TimedOut` establish terminal execution, but aren't all passing outcomes. `Unknown`, an unexpected status, and a failed GET require investigation.

Azure Resource Manager provisioning success by itself doesn't establish a validation verdict. A client timeout stops local waiting, not service execution. Retain the run, its parents, and required VHD access while execution is uncertain.

## List per-test results

Use [Read every ValidationTestRun](quickstart.md#read-every-validationtestrun). Follow every `nextLink` unchanged, including after an empty page, and GET each ID in `properties.testRunIds`. A failed page or child GET means incomplete evidence, not zero failures.

Print only safe identifiers, counts, and error codes by default. `testRunSummary.message`, plan snapshots, and provider diagnostics can contain sensitive data. Read raw diagnostics only in a protected troubleshooting environment.

## Gate on the result

Use [Confirm the outcome](quickstart.md#confirm-the-outcome). A passing gate requires terminal successful execution and provisioning, a nonzero expected child count, all expected unique child IDs retrieved, a matching all-pass summary, and completed children with passing details and no failures or errors. Don't gate on `overallResult` alone.

For CI, implement and test complete polling, pagination, result verification, and guarded cleanup before using validation as a release gate. The inline inspection examples aren't an automated gate.

## PowerShell 7 discovery and inspection

These are read-only `az rest` examples. Sign in with `az login`, then set the subscription and public endpoint. Azure CLI acquires Azure Resource Manager tokens; don't copy bearer tokens into commands or logs.

On Windows, `az.cmd` needs literal URL quoting to preserve `&` in operation and pagination URLs. The helper adds transport quoting without changing the URL. Keep signed operation URLs private.

```powershell
$ErrorActionPreference = 'Stop'
$subscriptionId = '<subscription-id>'
$endpoint = 'https://management.azure.com'
$apiVersion = '2026-08-01-preview'
$catalogUrl = "$endpoint/subscriptions/$subscriptionId/providers/Microsoft.PlatformValidation"

function Get-AzRestUrlArgument([string]$Url) {
    if ($Url -match '["\r\n]') { throw 'Invalid URL characters.' }
    if ((Get-Command az).Source -like '*.cmd') {
        return '"' + $Url + '"'
    }
    return $Url
}

function Get-ValidationResource([string]$Url) {
    $result = & az rest --method get --url (Get-AzRestUrlArgument $Url) `
        --subscription $subscriptionId --resource "$endpoint/" --output json 2>$null
    if ($LASTEXITCODE -ne 0) {
        throw 'ARM GET failed. Stop; inspect authentication, permissions, and the resource in a protected session.'
    }
    return ($result -join "`n" | ConvertFrom-Json -Depth 100)
}

$filter = "properties/categoryIds/any(c: c eq '<child-category-name>')"
$nextLink = $catalogUrl + '/validationTests?api-version=' + $apiVersion +
    '&$filter=' + [uri]::EscapeDataString($filter)
while ($nextLink) {
    $page = Get-ValidationResource $nextLink
    if ($page.value -isnot [array]) { throw 'Invalid catalog page.' }
    $page.value | Select-Object name
    $nextLink = $page.nextLink
}
```

`'&$filter='` is single-quoted deliberately: PowerShell must not expand `$filter` as part of the query-parameter name. Use the child category's name, not its Azure Resource Manager ID or display name. To find child categories, query `validationTestCategories` with `properties/parentCategoryId eq '<parent-category-name>'`. A parent doesn't automatically include tests from its children. See [catalog discovery](end-to-end-rest.md#1-discover-the-catalog-contract) for supported grammar and `InvalidFilter` guidance.

To inspect an existing run, continue in the same session:

```powershell
$runId = '/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.PlatformValidation/cloudValidations/<cv-name>/validationExecutionPlans/<plan-name>/executionPlanRuns/<run-name>'
$run = Get-ValidationResource "$endpoint${runId}?api-version=$apiVersion"
$run.properties | Select-Object status, provisioningState
foreach ($testRunId in $run.properties.testRunIds) {
    $child = Get-ValidationResource "$endpoint${testRunId}?api-version=$apiVersion"
    [pscustomobject]@{
        Id = $child.id
        Status = $child.properties.status
        ErrorCode = $child.properties.error.code
        FailureCodes = @($child.properties.failureDetails | ForEach-Object { $_.errorCode })
    }
}
```

This inspection snippet isn't a completion poll or an automated pass gate. Missing child IDs don't mean success. Follow [Confirm the outcome](quickstart.md#confirm-the-outcome) and inspect every expected child before passing a gate.

## Clean up

Follow [Quickstart cleanup](quickstart.md#clean-up) only after confirming terminal execution and collecting complete child evidence. Delete the run, then an owned plan, then an owned workspace. Stop on any failed or pending deletion and confirm actual absence before deleting the parent.

Validation-resource cleanup doesn't revoke storage grants. Delete a resource group only if you own it and it contains no unrelated resources. Don't use deletion as cancellation, delete a ValidationTestRun directly, or assume a fixed deletion duration.
