---
title: Azure Artifact Validation Service behavior and limits
description: Resource paths, operations, properties, statuses, results, and limits for Microsoft.PlatformValidation.
ms.date: 11/16/2026
ms.service: azure-resource-manager
ms.topic: reference
ms.custom: references_regions
author: vishalvms06
ms.author: vvarshney
---

# Azure Artifact Validation Service behavior and limits

This article summarizes the `Microsoft.PlatformValidation@2026-08-01-preview` contract used by the inline REST examples in this documentation set.

## Common variables

```text
{subscriptionId}       Azure subscription ID
{resourceGroupName}    Customer resource group
{cloudValidationName}  CloudValidation resource name
{planName}             ValidationExecutionPlan resource name
{runName}              Unique ExecutionPlanRun name
{testRunName}          Service-created ValidationTestRun name
{validationTestName}   Subscription-scoped catalog test name
{version}              Immutable validation test version
```

Base endpoint:

```text
https://management.azure.com
```

Every request includes:

```text
?api-version=2026-08-01-preview
```

## Resource paths

### CloudValidation

```text
/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}
/providers/Microsoft.PlatformValidation/cloudValidations/{cloudValidationName}
```

### ValidationExecutionPlan

```text
{cloudValidationId}/validationExecutionPlans/{planName}
```

### ExecutionPlanRun

```text
{validationExecutionPlanId}/executionPlanRuns/{runName}
```

### ValidationTestRun

```text
{executionPlanRunId}/validationTestRuns/{testRunName}
```

### ValidationTest and version

```text
/subscriptions/{subscriptionId}/providers/Microsoft.PlatformValidation
/validationTests/{validationTestName}
/validationTests/{validationTestName}/versions/{version}
```

### ValidationTestCategory

```text
/subscriptions/{subscriptionId}/providers/Microsoft.PlatformValidation
/validationTestCategories/{validationTestCategoryName}
```

## Public operation matrix

| Resource | GET | PUT | PATCH | DELETE | LIST |
| -------- | --- | --- | ----- | ------ | ---- |
| CloudValidation | Yes | Async create/replace | Async update | Async | By resource group and subscription |
| ValidationExecutionPlan | Yes | Async create/replace | Async update | Async | Under CloudValidation |
| ExecutionPlanRun | Yes | Async create/update; terminal-state updates rejected | No public operation | Async | Under ValidationExecutionPlan |
| ValidationTestRun | Yes | No | No | No | Under ExecutionPlanRun |
| ValidationTest | Yes | No | No | No | By subscription |
| ValidationTestVersion | Yes | No | No | No | Under ValidationTest |
| ValidationTestCategory | Yes | No | No | No | By subscription |

ExecutionPlanRun PUT is a create-or-update operation. PUT to an existing run is accepted as an update while its `properties.provisioningState` is non-terminal, subject to normal request validation. Updates are rejected when that provisioning state is `Succeeded`, `Failed`, or `Canceled`; this check is distinct from execution `properties.status`. A PUT update is not a request for another execution attempt.

Use a new run name for each intentional execution attempt. After a lost response or client timeout, GET the same run ID to reconcile the outcome rather than resubmitting PUT. The documented workflow uses fresh run names, even where the API allows an update.

Public customer operations for ValidationTestRun and catalog resources are GET and LIST only.

## Resource properties

### CloudValidation

| Property | Access | Description |
| -------- | ------ | ----------- |
| `location` | Create | Azure region for the tracked resource. |
| `tags` | Read/write | Standard Azure Resource Manager tags. |
| `properties.description` | Read/write | Customer description. |
| `properties.provisioningState` | Read-only | Azure Resource Manager resource lifecycle. |
| `properties.error` | Read-only | Standard Azure Resource Manager ErrorDetail on failure. |
| `properties.managedOnBehalfOfConfiguration` | Read-only | Service-managed execution environment information. |

### ValidationExecutionPlan

| Property | Access | Description |
| -------- | ------ | ----------- |
| `location` | Create | Azure region for the tracked resource. |
| `tags` | Read/write | Standard Azure Resource Manager tags. |
| `properties.description` | Read/write | Customer description. |
| `properties.planConfigurationJson` | Read/write | Required on create; the entire inner plan serialized as a JSON string, not an object. |
| `properties.provisioningState` | Read-only | Azure Resource Manager resource lifecycle. |
| `properties.error` | Read-only | Standard Azure Resource Manager ErrorDetail on failure. |

Preview supports inline `properties.planConfigurationJson` only. A PATCH that supplies it replaces the entire serialized plan document. GET and run snapshots can return that configuration, so it must not contain credentials and should not be logged by default.

For VHD validation, supply a plain HTTPS blob URL in `sourceVhdUri`. Grant the service application's storage-tenant service principal **Storage Blob Data Reader** on the VHD container and **Storage Blob Delegator** on its storage account. See [Grant the application access to the VHD](end-to-end-rest.md#grant-the-application-access-to-the-vhd). No customer-generated SAS is required.

### ExecutionPlanRun

| Property | Access | Description |
| -------- | ------ | ----------- |
| `properties.description` | PUT create/update | Customer description; updates require non-terminal provisioning state. |
| `properties.status` | Read-only | Validation execution lifecycle. |
| `properties.error` | Read-only | Error details for failed, timed-out, or unknown execution. |
| `properties.startedAt` | Read-only | Execution start timestamp. |
| `properties.completedAt` | Read-only | Execution completion timestamp. |
| `properties.reportedAt` | Read-only | Result-reported timestamp. |
| `properties.testRunSummary` | Read-only | Aggregate result and counts. |
| `properties.planConfigurationSnapshot` | Read-only | Serialized plan captured at trigger time; sensitive by default. |
| `properties.testRunIds` | Read-only | Azure Resource Manager IDs of service-created test runs. |
| `properties.provisioningState` | Read-only | Azure Resource Manager resource lifecycle. |

### TestRunSummary

| Property | Type | Description |
| -------- | ---- | ----------- |
| `totalTests` | integer | Total reported child test runs for catalog steps. |
| `passedTests` | integer | Passed child test runs. |
| `failedTests` | integer | Failed child test runs. |
| `skippedTests` | integer | Skipped child test runs. |
| `overallResult` | string | `Passed`, `Failed`, or `PartiallyPassed`; future values are possible. |
| `message` | string | Human-readable summary from the service/provider. |

Counts do not represent every check inside a provider suite. A one-step Linux suite can execute several checks within one child test run. In a completed, nonempty summary, `Passed` requires all expected children to pass; `PartiallyPassed` means some passed but not all, including a mix of passed and skipped children. If none passed, the current aggregation returns `Failed`, including an all-skipped run. Missing results or an unexpected zero total must not pass a release gate.

### ValidationTestRun

| Property | Access | Description |
| -------- | ------ | ----------- |
| `properties.status` | Read-only | Per-test lifecycle. |
| `properties.error` | Read-only | Standard error when status is `Error`. |
| `properties.provisioningState` | Read-only | Azure Resource Manager resource lifecycle. |
| `properties.startedAt`, `completedAt`, `reportedAt` | Read-only | Test timestamps. |
| `properties.testId` | Read-only | Referenced validation-test resource ID. |
| `properties.inputsJson` | Read-only | Serialized test inputs; potentially sensitive. |
| `properties.passDetails` | Read-only | Up to 100 pass-detail items. |
| `properties.failureDetails` | Read-only | Up to 100 failure-detail items. |

Failure detail fields include `errorCode`, `errorMessage`, `details`, `diagnosticInfo`, and `recommendedActions`. Treat all provider-authored strings as untrusted data.

### ValidationTest

Read-only properties include `displayName`, `description`, `audience`, `provisioningState`, `overallState`, `categoryIds`, `owners`, `inputs`, `testStoreUri`, `currentVersion`, `latestPublishedVersion`, and `lastPublishedAt`.

### ValidationTestVersion

An immutable version exposes display metadata, audience, provisioning state, `overallState`, categories, owners, declared inputs, a SHA-256 `contentHash`, and `testStoreUri`.

For tests and versions, `overallState` describes the catalog definition lifecycle: `Draft`, `Active`, `Published`, or `Disabled`. It is separate from Azure Resource Manager `provisioningState` and audience visibility, and is not an execution result. Clients must tolerate missing or future values.

### ValidationTestCategory

Read-only properties include `displayName`, `description`, `audience`, `provisioningState`, `parentCategoryId`, and publisher owners. Categories have at most two hierarchy levels.

## Status values

All status unions are extensible. Clients must tolerate unknown strings.

### CloudValidation provisioning state

The contract includes standard Azure Resource Manager provisioning states plus:

- `Creating`
- `Updating`
- `Disabling`
- `Deleting`
- `Accepted`

### ValidationExecutionPlan provisioning state

- Standard Azure Resource Manager provisioning states
- `Creating`
- `Updating`

### ExecutionPlanRun provisioning state

- Standard Azure Resource Manager provisioning states
- `Creating`
- `Running`
- `Waiting`
- `Processing`

### ExecutionPlanRun status

- `Succeeded`
- `Queued`
- `Running`
- `Completed`
- `Failed`
- `TimedOut`
- `Unknown`

Continue observing `Queued` and `Running` within a finite client deadline. For `Succeeded` or `Completed`, evaluate `testRunSummary.overallResult` and every child result before passing a gate. `Failed` and `TimedOut` require investigation. `Unknown`, missing, or unrecognized values are not a pass and do not establish that execution has ended or cleanup is safe; retain the hierarchy while investigating.

### ValidationTestRun status

- `NotRunning`
- `Scheduled`
- `Ready`
- `Running`
- `Completed`
- `Stopped`
- `Error`

## List responses

Azure Resource Manager list operations return:

```json
{
  "value": [],
  "nextLink": "https://management.azure.com/..."
}
```

Follow `nextLink` exactly as returned until it is absent. Do not construct skip tokens.

CloudValidation, ValidationExecutionPlan, and ExecutionPlanRun lists declare `$filter`. Catalog lists also support `$filter`, but not every returned property is filterable. For example, test lists support `name eq 'compute-vmimagevalidation-vm-boot-test'` and `properties/categoryIds/any(c: c eq '<category-name>')`. Filtering on `audience` is not supported. See [catalog discovery](end-to-end-rest.md#1-discover-the-catalog-contract) for supported predicates. ValidationTestRun does not declare a filter parameter.

## Long-running operations

Create, update, and delete can initially return `201` or `202`. Inspect response headers in this order:

1. `Azure-AsyncOperation`
2. `Location`, only when the first header is absent
3. `Retry-After`

Use the returned URL unchanged, including its query string. A JSON operation-status response reaches `Succeeded`, `Failed`, or `Canceled`. A `Location` operation-result endpoint can instead return an empty `202` while pending and an empty `200` or `204` on completion; do not assume every polling response contains JSON or points to `operationStatuses`.

Honor `Retry-After` and use a finite client deadline. After a successful create/update, GET the original resource to obtain its final representation. The run's create operation can remain open throughout validation; inspect the run resource while it is pending and evaluate execution `status`, `testRunSummary`, and child results separately. A client timeout does not cancel execution.

For deletion, confirm execution has ended, then delete runs, plans, and the CloudValidation in dependency order. Wait for each deletion to complete before deleting its parent. An accepted DELETE is not proof of completion; stop on failed or uncertain cleanup.

## Public VM-image plan shape

The inner document uses `apiVersion: microsoft.platformvalidation/executionPlan.v0` and `kind: ExecutionPlan`. These identifiers are independent of the outer `Microsoft.PlatformValidation@2026-08-01-preview` Azure Resource Manager API.

Use the [complete quickstart plan](quickstart.md#create-the-plan-document) and [serialized plan field reference](api-fields-reference.md#serialized-plan-fields) rather than deriving the inner schema from the Azure Resource Manager resource name. The catalog declares `inputs`; the inner plan supplies their values through `authoring.steps[].parameters`.

Serialize the inner document once and assign that string to `properties.planConfigurationJson`. Discover and pin the selected test version before authoring its inputs; the example does not guarantee availability for every subscription or image.

## Limits and availability

Verified contract limits:

| Resource/value | Constraint |
| -------------- | ---------- |
| CloudValidation, ValidationExecutionPlan, ExecutionPlanRun names | 3-24 alphanumeric or hyphen characters |
| ValidationTestRun name | 1-90 alphanumeric or hyphen characters; set by the service |
| ValidationTest and ValidationTestCategory names | 1-90 alphanumeric or hyphen characters |
| ValidationTestVersion name | 1-64 alphanumeric, dot, underscore, or hyphen characters |
| `passDetails` | Maximum 100 items |
| `failureDetails` | Maximum 100 items |

Preview doesn't publish numeric guarantees for plan size, page size, concurrent runs, request rate, VHD size, runtime, or quota. It is available in the Azure public cloud in Australia East, Central US, Japan East, North Central US, South Central US, and Sweden Central. Confirm resource-type and region availability in your subscription as described in [Prerequisites](setup.md). Preview has no SLA or production-availability commitment.

For supported geographies, EU data handling, result retention, temporary test-resource cleanup, and the diagnostic-log retention period of up to one year, see [Data residency](data-residency.md).

### Observed validation durations

These approximate observations were reported during preview documentation review on November 2, 2026. The underlying measurement dates, image versions, VM sizes, regions, sample counts, and provider load were not supplied; these are illustrative observations, not a reproducible benchmark.

| Validation | Approximate observed duration |
| ---------- | ----------------------------- |
| Windows Quality | 46 minutes |
| AITL (Linux quality) | 47 minutes |
| Defender Malware | 25.5 hours |
| Defender Vulnerability | 26 hours |
| ESRP Malware | 26 minutes |
| VHD Validation | 29 minutes |
| Boot Validation | 31 minutes |

These are not runtime guarantees, SLAs, or timeout limits. Duration varies with the image, inputs, region, quota, and provider capacity. Configure a finite client waiting budget, resume observation with GET after a timeout, and allow additional time for result collection and cleanup.

## Error shape

Failed Azure Resource Manager requests use the standard error envelope:

```json
{
  "error": {
    "code": "<code>",
    "message": "<safe message>",
    "target": "<optional target>",
    "details": []
  }
}
```

Preserve HTTP status, error code, target, `x-ms-request-id`, `x-ms-correlation-request-id`, and the affected resource ID. Do not log bearer tokens, VHD access data, or full plan/diagnostic payloads.

<a id="common-arm-error-codes"></a>

### Common Azure Resource Manager error codes

| Code/status | Typical meaning |
| ----------- | --------------- |
| `MissingSubscriptionRegistration` | Provider namespace is not registered. |
| `NoRegisteredProviderFound` | Namespace, API version, region, or feature enrollment is unavailable. |
| `AuthorizationFailed` / `403` | Caller lacks the required action at the target scope or a deny assignment applies. |
| `BadRequest` / `400` | Resource name, payload, plan schema, test reference, or test inputs are invalid. |
| `Conflict` / `409` | Resource state or child dependencies block the requested operation. |

Use [Troubleshooting](troubleshoot.md) to collect safe correlation evidence and choose a recovery path.