---
title: Azure Artifact Validation Service resource field reference
description: Complete writable and returned field reference for Microsoft.PlatformValidation 2026-08-01-preview resources and results.
ms.date: 11/16/2026
ms.service: azure-resource-manager
ms.topic: reference
author: vishalvms06
ms.author: vvarshney
---

# Azure Artifact Validation Service resource field reference

This topic lists the resource fields supported in the documented preview workflow for `Microsoft.PlatformValidation@2026-08-01-preview`. It distinguishes customer-writable fields from service-produced results.

Contract source: [Azure Artifact Validation Service Swagger](https://github.com/Azure/azure-rest-api-specs/blob/2f40414843c3098af00f7a2773c139d67363ce75/specification/platformvalidation/resource-manager/Microsoft.PlatformValidation/PlatformValidation/preview/2026-08-01-preview/platformvalidation.json).

## Writable resource fields

| Resource field | PUT create/replace | PATCH | Notes |
| -------------- | ------------------ | ----- | ----- |
| CloudValidation `location` | Required on create | No | Tracked-resource region |
| CloudValidation `tags` | Optional | Yes | String map |
| CloudValidation `properties.description` | Optional | Yes | Customer description |
| ValidationExecutionPlan `location` | Required on create | No | Tracked-resource region |
| ValidationExecutionPlan `tags` | Optional | Yes | String map |
| ValidationExecutionPlan `properties.description` | Optional | Yes | Customer description |
| ValidationExecutionPlan `properties.planConfigurationJson` | Required on create | Yes | Entire inner plan serialized as a JSON string, not an object |
| ExecutionPlanRun `properties.description` | Optional | No PATCH exists | PUT can update a non-terminal run; terminal provisioning states reject updates. Use a new name for each intentional execution; see [run PUT semantics](reference.md#public-operation-matrix). |

Preview supports inline `properties.planConfigurationJson` only. A plan PATCH that supplies this field replaces the entire serialized plan document; there is no field-level PATCH inside the JSON string. The stored JSON is returned by GET and must not contain credentials or other secrets.

No customer mutation operations exist for ValidationTestRun, ValidationTest, ValidationTestVersion, or ValidationTestCategory.

## Serialized plan fields

The Azure Resource Manager API version and inner plan schema are separate contracts. The documented VM-image workflow uses `microsoft.platformvalidation/executionPlan.v0` with `kind: ExecutionPlan`. Use this exact inner schema identifier, including casing; it is not the Azure Resource Manager API version `2026-08-01-preview`.

| Field | Requirement | Meaning |
| ----- | ----------- | ------- |
| `apiVersion` | Set explicitly | `microsoft.platformvalidation/executionPlan.v0` |
| `kind` | Set explicitly | `ExecutionPlan` |
| `metadata.name` | Required, nonempty | Plan-document name |
| `parameters.certificationPackageReference` | Required for documented VM-image flow | Image context shared by test steps |
| `.osType` | Required by documented flow | `Linux` or `Windows`, as supported by selected tests |
| `.vmGenerationType` | Scenario-defined | `V1` (BIOS) or `V2` (UEFI), matching the image |
| `.architectureType` | Required by documented flow | The VM-image model describes `X64` and `ARM64`; match the image, selected test, and VM size |
| `.recommendedVMSizes` | Scenario-defined | Candidate VM sizes used by validation |
| `.storageProfile.osDiskImage.sourceVhdUri` | Required for VHD flow | Plain HTTPS VHD blob URL without a SAS, query string, or credentials |
| `.storageProfile.dataDiskImages` | Optional array | Data-disk image definitions when the selected scenario supports them |
| `.additionalProperties` | Optional object | Scenario/provider additions approved by the selected contract |
| `authoring.steps` | Required, nonempty array | Catalog-backed test steps; array position does not determine execution order |
| `authoring.steps[].name` | Required, nonempty | Unique step name within the plan |
| `authoring.steps[].type` | Required | `test` in this preview example |
| `authoring.steps[].testRef` | Required for documented flow | Pin a discovered immutable `/providers/Microsoft.PlatformValidation/validationTests/{name}/versions/{version}` |
| `authoring.steps[].parameters` | Test-version-defined | Values must match the selected version's declared input contract |

Execution order follows step dependencies (`dependsOn`), not array position. Steps without dependencies can execute in parallel.

The serialized plan is not structurally expanded in the Azure Resource Manager Swagger. See [VM-image plan configuration](concepts.md#vm-image-plan-configuration) and the [complete plan example](end-to-end-rest.md#3-build-the-plan-document) for the documented inner shape. Discover the selected test version's authoritative input contract with ValidationTestVersion GET; do not assume every test supports every image setting.

Grant VHD access separately to the Azure Artifact Validation Service application's service principal in the storage tenant. See [Grant the application access to the VHD](end-to-end-rest.md#grant-the-application-access-to-the-vhd) for the required container/account roles. Use the same non-secret URL format for data-disk VHDs.

The catalog calls its declared input definitions `inputs`; the inner plan supplies their values under each step's `parameters`. Each declared catalog input contains:

| Field | Type | Meaning |
| ----- | ---- | ------- |
| `name` | string | Input name used under `authoring.steps[].parameters` |
| `definition.description` | string | Input purpose |
| `definition.type` | enum | `String`, `Integer`, `Number`, `Boolean`, `Object`, or `Array` |
| `definition.required` | boolean | Whether the caller must supply it |
| `definition.defaultValue` | string | Optional default representation |
| `definition.allowedValues` | string array | Optional allowed values |

## CloudValidation returned fields

| Field | Access | Meaning |
| ----- | ------ | ------- |
| `id`, `name`, `type`, `systemData` | Read-only | Standard Azure Resource Manager identity and audit data |
| `location`, `tags`, `properties.description` | Read/write as above | Stored inputs |
| `properties.provisioningState` | Read-only | Resource lifecycle |
| `properties.error` | Read-only | Failure/cancellation ErrorDetail |
| `properties.managedOnBehalfOfConfiguration` | Read-only | Service-managed execution resources |

## ValidationExecutionPlan returned fields

| Field | Access | Meaning |
| ----- | ------ | ------- |
| `id`, `name`, `type`, `systemData` | Read-only | Standard Azure Resource Manager identity and audit data |
| `location`, `tags`, writable properties | Read/write as above | Stored inputs |
| `properties.provisioningState` | Read-only | Plan resource lifecycle |
| `properties.error` | Read-only | Failure/cancellation ErrorDetail |

## ExecutionPlanRun returned fields

| Field | Access | Meaning |
| ----- | ------ | ------- |
| `id`, `name`, `type`, `systemData` | Read-only | Standard Azure Resource Manager identity and audit data |
| `properties.description` | PUT create/update input | Customer description; updates require non-terminal provisioning state |
| `properties.status` | Read-only | `Succeeded`, `Queued`, `Running`, `Completed`, `Failed`, `TimedOut`, or `Unknown` |
| `properties.error` | Read-only | Error for failed, timed-out, or unknown execution |
| `properties.startedAt`, `completedAt`, `reportedAt` | Read-only | Execution timestamps |
| `properties.testRunSummary` | Read-only | Aggregate counts, result, and message |
| `properties.planConfigurationSnapshot` | Read-only | Captured serialized plan; sensitive by default |
| `properties.testRunIds` | Read-only | ValidationTestRun Azure Resource Manager IDs |
| `properties.provisioningState` | Read-only | Azure Resource Manager provisioning lifecycle |

`testRunSummary` fields are `totalTests`, `passedTests`, `failedTests`, `skippedTests`, `overallResult`, and `message`. Result values are `Passed`, `Failed`, and `PartiallyPassed`.

## ValidationTestRun returned fields

| Field | Access | Meaning |
| ----- | ------ | ------- |
| `id`, `name`, `type`, `systemData` | Read-only | Standard Azure Resource Manager identity and audit data |
| `properties.status` | Read-only | `NotRunning`, `Scheduled`, `Ready`, `Running`, `Completed`, `Stopped`, or `Error` |
| `properties.error` | Read-only | Standard ErrorDetail when status is `Error` |
| `properties.provisioningState` | Read-only | `Succeeded`, `Failed`, `Canceled`, or `Running` |
| `properties.startedAt`, `completedAt`, `reportedAt` | Read-only | Test timestamps |
| `properties.testId` | Read-only | Catalog test Azure Resource Manager ID |
| `properties.inputsJson` | Read-only | Effective serialized inputs; potentially sensitive |
| `properties.passDetails` | Read-only, max 100 | Passed test details |
| `properties.failureDetails` | Read-only, max 100 | Failed test details and remediation guidance |

Pass detail fields are `resultCode`, `testName`, and `resultDetails`.

Failure detail fields are:

| Field | Meaning | Logging guidance |
| ----- | ------- | ---------------- |
| `errorCode` | Provider failure category | Safe bounded identifier |
| `errorMessage` | Human-readable failure | Treat as untrusted text |
| `details` | Detailed failure context | Treat as potentially sensitive |
| `diagnosticInfo` | Additional diagnostics | Omit by default; use access-controlled troubleshooting storage |
| `recommendedActions` | Suggested remediation strings | Review before acting; never execute automatically |

## Standard ErrorDetail

Resource and run errors use standard Azure Resource Manager ErrorDetail fields: `code`, `message`, `target`, nested `details`, and `additionalInfo`. Log bounded metadata such as status, code, target, request ID, and resource ID. Do not log access tokens, VHD query strings, plan JSON/snapshots, effective input JSON, or raw diagnostics.

## Catalog returned fields

| Resource | Read-only properties |
| -------- | -------------------- |
| ValidationTest | `displayName`, `description`, `audience`, `provisioningState`, `overallState`, `categoryIds`, `owners`, `inputs`, `testStoreUri`, `currentVersion`, `latestPublishedVersion`, `lastPublishedAt` |
| ValidationTestVersion | `displayName`, `description`, `audience`, `provisioningState`, `overallState`, `categoryIds`, `owners`, `inputs`, `contentHash`, `testStoreUri` |
| ValidationTestCategory | `displayName`, `description`, `audience`, `provisioningState`, `parentCategoryId`, `owners` |

For tests and versions, `overallState` is the catalog definition lifecycle (`Draft`, `Active`, `Published`, or `Disabled`), not Azure Resource Manager provisioning state or a validation outcome. Audience controls visibility separately. The field can be absent, and clients must tolerate future values.