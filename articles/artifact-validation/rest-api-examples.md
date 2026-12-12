---
title: Azure Artifact Validation Service REST operation reference
description: Complete Microsoft.PlatformValidation REST operation map with accepted inputs, returned outputs, and request/response examples.
ms.date: 11/16/2026
ms.service: azure-resource-manager
ms.topic: reference
author: vishalvms06
ms.author: vvarshney
---

# Azure Artifact Validation Service REST operation reference

This reference describes the REST operations exposed by **`Microsoft.PlatformValidation@2026-08-01-preview`**, the inputs each operation accepts, and the outputs it returns.

Contract source: [Azure Artifact Validation Service 2026-08-01-preview Swagger](https://github.com/Azure/azure-rest-api-specs/blob/2f40414843c3098af00f7a2773c139d67363ce75/specification/platformvalidation/resource-manager/Microsoft.PlatformValidation/PlatformValidation/preview/2026-08-01-preview/platformvalidation.json).

For deployment resource schemas, see the [Microsoft.PlatformValidation Azure Resource Manager and Bicep reference](/azure/templates/microsoft.platformvalidation/allversions). For generated clients and package documentation, see [SDK documentation and API reference](sdk-overview.md#sdk-documentation-and-api-reference).

For a connected request/response walkthrough that composes these APIs, see the [Quickstart](quickstart.md) and [complete REST walkthrough](end-to-end-rest.md). The Bash examples below require Azure CLI signed in to the intended subscription; paging also requires `jq` 1.6 or later. Set `SUBSCRIPTION_ID` to your subscription ID and `RUN_ID` to the full Azure Resource Manager ID of the run being inspected.

## Common request inputs

All requests use:

| Input | Location | Required | Value |
| ----- | -------- | -------- | ----- |
| `Authorization` | Header | Yes | `Bearer <Microsoft Entra access token>` for the Azure Resource Manager audience |
| `Content-Type` | Header | For PUT/PATCH | `application/json` |
| `subscriptionId` | Path | For subscription/resource operations | Azure subscription GUID |
| `resourceGroupName` | Path | For execution resources | Existing Azure resource group name |
| `api-version` | Query | Yes | `2026-08-01-preview` |
| `$filter` | Query | Optional on LIST where declared | OData/catalog filter expression |

Base endpoint:

```text
https://management.azure.com
```

Use a fresh token during long-running polling:

```azurecli
TOKEN="$(az account get-access-token \
  --resource https://management.azure.com/ \
  --query accessToken \
  --output tsv)"
```

Never print or persist the token.

## Name inputs

| Input | Constraint |
| ----- | ---------- |
| `cloudValidationName` | 3-24 alphanumeric or hyphen characters |
| `validationExecutionPlanName` | 3-24 alphanumeric or hyphen characters |
| `executionPlanRunName` | 3-24 alphanumeric or hyphen characters |
| `validationTestRunName` | 1-90 alphanumeric or hyphen characters. Set by the service; read it from the list response. |
| `validationTestName` | 1-90 alphanumeric or hyphen characters |
| `validationTestCategoryName` | 1-90 alphanumeric or hyphen characters |
| `version` | 1-64 alphanumeric, dot, underscore, or hyphen characters |

## Complete operation map

The tables below cover all 25 operations exposed by the public Swagger: two provider/status operations, six catalog operations, six CloudValidation operations, five ValidationExecutionPlan operations, four ExecutionPlanRun operations, and two ValidationTestRun operations.

### Provider and operation status

| Operation | Method and path | Accepted inputs | Output |
| --------- | --------------- | --------------- | ------ |
| List provider operations | `GET /providers/Microsoft.PlatformValidation/operations` | `api-version` | Pageable Azure Resource Manager `OperationListResult` |
| Get async status | `GET /subscriptions/{subscriptionId}/providers/Microsoft.PlatformValidation/locations/{location}/operationStatuses/{operationId}` | Subscription, location, operation ID, API version | `OperationStatusResult` with `status` and optional `error` |

### Read-only validation catalog

| Operation | Method and path | Accepted inputs | Output |
| --------- | --------------- | --------------- | ------ |
| List categories | `GET /subscriptions/{subscriptionId}/providers/Microsoft.PlatformValidation/validationTestCategories` | Subscription, optional `$filter` | `value[]` of ValidationTestCategory plus optional `nextLink` |
| Get category | `GET .../validationTestCategories/{validationTestCategoryName}` | Category name | ValidationTestCategory |
| List tests | `GET /subscriptions/{subscriptionId}/providers/Microsoft.PlatformValidation/validationTests` | Subscription, optional `$filter` | `value[]` of ValidationTest plus optional `nextLink` |
| Get test | `GET .../validationTests/{validationTestName}` | Test name | ValidationTest |
| List versions | `GET .../validationTests/{validationTestName}/versions` | Test name, optional `$filter` | `value[]` of ValidationTestVersion plus optional `nextLink` |
| Get version | `GET .../validationTests/{validationTestName}/versions/{version}` | Test name and version | ValidationTestVersion |

Catalog mutation is not exposed to customers in this API version.

### CloudValidation

| Operation | Method and path | Accepted inputs | Output |
| --------- | --------------- | --------------- | ------ |
| List by subscription | `GET /subscriptions/{subscriptionId}/providers/Microsoft.PlatformValidation/cloudValidations` | Optional `$filter` | Pageable CloudValidation list |
| List by resource group | `GET /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.PlatformValidation/cloudValidations` | Optional `$filter` | Pageable CloudValidation list |
| Get | `GET .../cloudValidations/{cloudValidationName}` | Resource name | CloudValidation |
| Create or replace | `PUT .../cloudValidations/{cloudValidationName}` | CloudValidation body | `200` or `201`; create is an LRO |
| Update | `PATCH .../cloudValidations/{cloudValidationName}` | CloudValidationUpdate body | `200` or `202`; accepted update is an LRO |
| Delete | `DELETE .../cloudValidations/{cloudValidationName}` | Resource name | `202` with `Location`, or `204` if absent |

### ValidationExecutionPlan

| Operation | Method and path | Accepted inputs | Output |
| --------- | --------------- | --------------- | ------ |
| List | `GET .../cloudValidations/{cloudValidationName}/validationExecutionPlans` | Parent name, optional `$filter` | Pageable ValidationExecutionPlan list |
| Get | `GET .../validationExecutionPlans/{validationExecutionPlanName}` | Parent and plan names | ValidationExecutionPlan |
| Create or replace | `PUT .../validationExecutionPlans/{validationExecutionPlanName}` | ValidationExecutionPlan body | `200` or `201`; create is an LRO |
| Update | `PATCH .../validationExecutionPlans/{validationExecutionPlanName}` | ValidationExecutionPlanUpdate body | `200` or `202`; accepted update is an LRO |
| Delete | `DELETE .../validationExecutionPlans/{validationExecutionPlanName}` | Parent and plan names | `202` with `Location`, or `204` if absent |

### ExecutionPlanRun

| Operation | Method and path | Accepted inputs | Output |
| --------- | --------------- | --------------- | ------ |
| List | `GET .../validationExecutionPlans/{plan}/executionPlanRuns` | Parent names, optional `$filter` | Pageable ExecutionPlanRun list |
| Get | `GET .../executionPlanRuns/{executionPlanRunName}` | Full parent hierarchy and run name | ExecutionPlanRun |
| Create or update | `PUT .../executionPlanRuns/{executionPlanRunName}` | ExecutionPlanRun body; existing run must have non-terminal provisioning state | `200` or `201`; create is an LRO |
| Delete | `DELETE .../executionPlanRuns/{executionPlanRunName}` | Full run path | `202` with `Location`, or `204` if absent |

There is no public PATCH operation for a run. PUT accepts updates to non-terminal runs and rejects updates when `properties.provisioningState` is `Succeeded`, `Failed`, or `Canceled`. Use a unique name for each intentional execution; after an uncertain submission, reconcile with GET rather than repeating PUT. See [run PUT semantics](reference.md#public-operation-matrix).

### ValidationTestRun

| Operation | Method and path | Accepted inputs | Output |
| --------- | --------------- | --------------- | ------ |
| List | `GET .../executionPlanRuns/{run}/validationTestRuns` | Full parent hierarchy | Pageable ValidationTestRun list |
| Get | `GET .../validationTestRuns/{validationTestRunName}` | Full parent hierarchy and test-run name | ValidationTestRun |

ValidationTestRun resources are service-created. Customer PUT, PATCH, and DELETE operations are not exposed.

## Input and output models

### CloudValidation input

PUT accepts:

```json
{
  "location": "<preview-region>",
  "tags": {
    "environment": "preview"
  },
  "properties": {
    "description": "VM image validation workspace"
  }
}
```

| Field | Type | Required | Notes |
| ----- | ---- | -------- | ----- |
| `location` | string | Yes for create | Azure region enabled for the preview |
| `tags` | object of strings | No | Standard Azure Resource Manager tags |
| `properties.description` | string | No | Customer description |

PATCH accepts `tags` and `properties.description` without changing location.

CloudValidation output adds:

| Field | Type | Description |
| ----- | ---- | ----------- |
| `id`, `name`, `type` | string | Standard Azure Resource Manager identity |
| `location`, `tags` | string/object | Stored tracked-resource values |
| `systemData` | object | Created/modified identity and timestamps |
| `properties.provisioningState` | string | Azure Resource Manager lifecycle state |
| `properties.error` | ErrorDetail | Populated on failed/canceled provisioning |
| `properties.managedOnBehalfOfConfiguration` | object | Service-managed MOBO resources |

### ValidationExecutionPlan input

PUT accepts:

```json
{
  "location": "<preview-region>",
  "tags": {
    "owner-team": "platform-validation-user"
  },
  "properties": {
    "description": "Linux VHD validation plan",
    "planConfigurationJson": "<serialized microsoft.platformvalidation/executionPlan.v0 document>"
  }
}
```

| Field | Type | Required | Notes |
| ----- | ---- | -------- | ----- |
| `location` | string | Yes for create | Same enabled region used for the parent |
| `tags` | object of strings | No | Standard Azure Resource Manager tags |
| `properties.description` | string | No | Customer description |
| `properties.planConfigurationJson` | string | Yes for create | Entire inner plan serialized as a JSON string, not an object |

Preview supports inline `properties.planConfigurationJson` only. PATCH accepts tags, description, and this field; supplying it replaces the entire serialized plan document. The stored JSON is returned by GET and must not contain credentials. Treat the returned plan and run snapshot as potentially sensitive even without credentials.

Supply a plain HTTPS VHD blob URL without a SAS or other credentials. Grant the application's storage-tenant service principal **Storage Blob Data Reader** on the VHD container and **Storage Blob Delegator** on the storage account. Follow [Grant the application access to the VHD](end-to-end-rest.md#grant-the-application-access-to-the-vhd) for the application identity and commands.

Output adds `properties.provisioningState`, `properties.error`, and the standard tracked-resource fields.

### Plan document input

The inner plan schema is separate from the Azure Resource Manager API version. This illustrative Linux suite plan is usable only if discovery confirms the named test/version and its input contract:

```json
{
  "apiVersion": "microsoft.platformvalidation/executionPlan.v0",
  "kind": "ExecutionPlan",
  "metadata": {
    "name": "contoso-linux-cert"
  },
  "parameters": {
    "certificationPackageReference": {
      "osType": "Linux",
      "vmGenerationType": "V1",
      "architectureType": "X64",
      "recommendedVMSizes": [
        "Standard_D4s_v3"
      ],
      "storageProfile": {
        "osDiskImage": {
          "sourceVhdUri": "<https-vhd-uri>"
        },
        "dataDiskImages": []
      },
      "additionalProperties": {}
    }
  },
  "authoring": {
    "steps": [
      {
        "name": "linux-quality-validation",
        "type": "test",
        "testRef": "/providers/Microsoft.PlatformValidation/validationTests/compute-vmimagevalidation-linux-quality-validation/versions/1.0.0",
        "parameters": {
          "concurrency": 1,
          "testSuite": [
            {
              "testNames": [
                "smoke_test",
                "validate_netvsc_reload"
              ]
            }
          ]
        }
      }
    ]
  }
}
```

| Field | Type | Required | Notes |
| ----- | ---- | -------- | ----- |
| `apiVersion` | string | Set explicitly | `microsoft.platformvalidation/executionPlan.v0` |
| `kind` | string | Set explicitly | `ExecutionPlan` |
| `metadata.name` | string | Yes | Nonempty plan-document name |
| `parameters.certificationPackageReference` | object | Yes for VM-image scenario | Image OS, generation, architecture, VM sizes, storage profile |
| `authoring.steps` | array | Yes | One or more catalog-backed test steps |
| `authoring.steps[].name` | string | Yes | Nonempty, unique step name |
| `authoring.steps[].type` | string | Yes | `test` in this preview |
| `authoring.steps[].testRef` | Azure Resource Manager ID | Yes for documented flow | Pin a discovered immutable version |
| `authoring.steps[].parameters` | object | Per selected test contract | Values declared by the catalog version's `inputs` |

Replace `<https-vhd-uri>` with the plain VHD blob URL and match image generation, architecture, and VM size to the image and selected test. The catalog calls input definitions `inputs`; the inner plan uses step `parameters`. Execution dependencies, not array order, determine step ordering.

Catalog GET/LIST routes are subscription-scoped. The documented plan uses the provider-root `testRef` form `/providers/Microsoft.PlatformValidation/validationTests/{name}/versions/{version}`. See [VM-image plan configuration](concepts.md#vm-image-plan-configuration) for image fields and the [quickstart](quickstart.md#create-the-validationexecutionplan) for serializing the inner document into the Azure Resource Manager request body exactly once.

### ExecutionPlanRun input

PUT accepts a proxy-resource body with an optional description:

```json
{
  "properties": {
    "description": "Run the Linux VHD validation plan"
  }
}
```

Output is read-only except for the submitted description:

| Field | Type | Description |
| ----- | ---- | ----------- |
| `properties.status` | string | `Succeeded`, `Queued`, `Running`, `Completed`, `Failed`, `TimedOut`, or `Unknown` |
| `properties.error` | ErrorDetail | Present for failed/timed-out/unknown execution |
| `properties.startedAt`, `completedAt`, `reportedAt` | date-time | Execution timestamps |
| `properties.testRunSummary` | object | Aggregate counts, result, and message |
| `properties.planConfigurationSnapshot` | string | Plan captured at trigger time; sensitive by default |
| `properties.testRunIds` | Azure Resource Manager ID array | Service-created ValidationTestRun IDs |
| `properties.provisioningState` | string | Azure Resource Manager provisioning lifecycle |

`testRunSummary` counts child runs for catalog steps, not each check inside a provider suite. The following illustrates a nine-child plan, not the one-step Linux suite above:

```json
{
  "totalTests": 9,
  "passedTests": 8,
  "failedTests": 0,
  "skippedTests": 1,
  "overallResult": "PartiallyPassed",
  "message": "Eight child test runs passed; one child was skipped."
}
```

In the current aggregation, `Passed` requires all expected children to pass. Some passed but not all, including passed plus skipped, gives `PartiallyPassed`; none passed gives `Failed`, including all-skipped runs. A one-step Linux suite contributes one child even when it runs several checks. Missing results or an unexpected zero total must not pass a gate.

### ValidationTestRun output

Illustrative response excerpt; inspect the actual child's complete results for the selected test version:

```json
{
  "properties": {
    "status": "Completed",
    "provisioningState": "Succeeded",
    "startedAt": "2026-09-09T11:58:10Z",
    "completedAt": "2026-09-09T11:59:50Z",
    "reportedAt": "2026-09-09T11:59:55Z",
    "testId": "/providers/Microsoft.PlatformValidation/validationTests/compute-vmimagevalidation-linux-quality-validation",
    "inputsJson": "{\"concurrency\":1}",
    "passDetails": [
      {
        "resultCode": "Success",
        "testName": "smoke_test",
        "resultDetails": "The selected test completed successfully."
      }
    ],
    "failureDetails": []
  },
  "id": "<validation-test-run-resource-id>",
  "name": "compute-vmimagevalidation-linux-quality-validation",
  "type": "Microsoft.PlatformValidation/cloudValidations/validationExecutionPlans/executionPlanRuns/validationTestRuns"
}
```

| Field | Type | Description |
| ----- | ---- | ----------- |
| `status` | string | `NotRunning`, `Scheduled`, `Ready`, `Running`, `Completed`, `Stopped`, or `Error` |
| `provisioningState` | string | `Succeeded`, `Failed`, `Canceled`, or `Running` |
| `testId` | Azure Resource Manager ID | Catalog test used for this run |
| `inputsJson` | string | Serialized effective inputs; potentially sensitive |
| `passDetails` | array, max 100 | `resultCode`, `testName`, `resultDetails` |
| `failureDetails` | array, max 100 | `errorCode`, `errorMessage`, `details`, `diagnosticInfo`, `recommendedActions` |

Illustrative failed-test example; provider codes, diagnostic text, and remediation vary by test/version and are not a complete error-code contract:

```json
{
  "id": "<validation-test-run-resource-id>",
  "name": "compute-vmimagevalidation-linux-quality-validation",
  "properties": {
    "status": "Completed",
    "failureDetails": [
      {
        "errorCode": "LISA_VALIDATION_FAILED",
        "errorMessage": "Linux quality validation failed",
        "details": "The validate_netvsc_reload test did not complete successfully.",
        "diagnosticInfo": "<potentially-sensitive-provider-diagnostics>",
        "recommendedActions": [
          "Verify the image network driver and rerun with a new execution run name.",
          "Review the approved test documentation for the selected immutable test version."
        ]
      }
    ]
  }
}
```

Do not assume `status: Completed` means every test passed. Identify failures by inspecting `failureDetails` and use the parent run's `testRunSummary.overallResult` for the aggregate gate.

### Catalog outputs

ValidationTestCategory returns display name, description, audience (`Public` or `Internal`), provisioning state, optional parent category, owners, and standard Azure Resource Manager identity/system data.

ValidationTest returns display metadata, audience, categories, declared `inputs`, `testStoreUri`, `currentVersion`, `latestPublishedVersion`, and `lastPublishedAt`.

ValidationTestVersion returns an immutable snapshot with display metadata, audience, categories, declared inputs, `contentHash`, and `testStoreUri`.

## REST request and response examples

### List public tests

List the catalog visible to your subscription. Do not use an `audience` filter; it is not supported. For optional name/category predicates, see [catalog discovery](end-to-end-rest.md#1-discover-the-catalog-contract).

```azurecli
az rest --method get \
  --uri "https://management.azure.com/subscriptions/$SUBSCRIPTION_ID/providers/Microsoft.PlatformValidation/validationTests?api-version=2026-08-01-preview" \
  --output json
```

Illustrative output, subject to availability in your subscription:

```json
{
  "value": [
    {
      "id": "/subscriptions/<subscription-id>/providers/Microsoft.PlatformValidation/validationTests/compute-vmimagevalidation-linux-quality-validation",
      "name": "compute-vmimagevalidation-linux-quality-validation",
      "type": "Microsoft.PlatformValidation/validationTests",
      "properties": {
        "displayName": "Linux Quality Validation",
        "audience": "Public",
        "categoryIds": [
          "linux-quality-validations"
        ],
        "currentVersion": "/subscriptions/<subscription-id>/providers/Microsoft.PlatformValidation/validationTests/compute-vmimagevalidation-linux-quality-validation/versions/1.0.0"
      }
    }
  ],
  "nextLink": "<next-page-url>"
}
```

Follow `nextLink` exactly until it is absent.

### Get an immutable test version

```azurecli
az rest --method get \
  --uri "https://management.azure.com/subscriptions/$SUBSCRIPTION_ID/providers/Microsoft.PlatformValidation/validationTests/compute-vmimagevalidation-linux-quality-validation/versions/1.0.0?api-version=2026-08-01-preview" \
  --output json
```

Validate `properties.audience` and `properties.inputs` before using the version in a plan.

### Update CloudValidation metadata

```http
PATCH {cloudValidationId}?api-version=2026-08-01-preview
Content-Type: application/json

{
  "tags": {
    "cost-center": "platform-validation"
  },
  "properties": {
    "description": "Updated validation workspace description"
  }
}
```

PATCH can return `200` with the resource or `202` with `Location` and `Retry-After`.

### Update a plan

```http
PATCH {validationExecutionPlanId}?api-version=2026-08-01-preview
Content-Type: application/json

{
  "tags": {
    "environment": "preview"
  },
  "properties": {
    "description": "Updated Linux VHD validation plan",
    "planConfigurationJson": "<serialized updated plan>"
  }
}
```

Changing a plan does not mutate an existing run's snapshot. Create a new run name to execute the updated plan.

### List and get per-test results

```azurecli
az rest --method get \
  --uri "https://management.azure.com$RUN_ID/validationTestRuns?api-version=2026-08-01-preview" \
  --query "{value:value[].{id:id,name:name,status:properties.status,testId:properties.testId,errorCode:properties.error.code,failureCodes:properties.failureDetails[].errorCode},nextLink:nextLink}" \
  --output json

TEST_RUN_ID="<ARM ID from properties.testRunIds or the list response>"
az rest --method get \
  --uri "https://management.azure.com${TEST_RUN_ID}?api-version=2026-08-01-preview" \
  --query "{name:name,status:properties.status,passedTests:properties.passDetails[].testName,failureCodes:properties.failureDetails[].errorCode}" \
  --output json
```

The LIST above reads one page and preserves `nextLink`; follow it unchanged or use the loop below. GET every returned child ID rather than stopping at the first one.

The queries select identity, status, test names, and diagnostic codes rather than raw provider messages or effective inputs. Read detailed diagnostics only in an access-controlled troubleshooting environment, and treat them as untrusted text.

This self-contained Bash example follows every page, including empty pages with a `nextLink`, and prints only failed-child identifiers, statuses, and error codes. A failed request or malformed list response stops processing instead of being treated as an empty result:

```bash
set -euo pipefail
: "${RUN_ID:?Set the full execution plan run ARM ID first}"
next_link="https://management.azure.com$RUN_ID/validationTestRuns?api-version=2026-08-01-preview"
while [[ -n "$next_link" ]]; do
  page="$(az rest --method get --url "$next_link" --output json)"
  jq -e '(.value | type) == "array"' <<<"$page" > /dev/null
  jq '.value[] |
    select(.properties.status == "Error" or .properties.error != null or ((.properties.failureDetails // []) | length) > 0) |
    {
      id,
      name,
      status: .properties.status,
      errorCode: .properties.error.code,
      failureCodes: [.properties.failureDetails[]?.errorCode]
    }' <<<"$page"
  next_link="$(jq -r '.nextLink // empty' <<<"$page")"
done
```

No printed failures is not by itself a passing verdict: inspect the run state, summary, expected child count, and all child outcomes. Missing results or incomplete paging must not pass a release gate.

For the connected create, provisioning, execution, result, and cleanup flow, use the [quickstart](quickstart.md) and [REST walkthrough](end-to-end-rest.md). These examples use inline requests and don't require a source download. For field mutability and returned properties, see the [resource field reference](api-fields-reference.md).

## LRO outputs

Create responses can return `201` with:

```text
Azure-AsyncOperation: <complete-URL-returned-in-the-response>
Retry-After: 15
```

PATCH and DELETE can return `202` with:

```text
Location: <complete-URL-returned-in-the-response>
Retry-After: 15
```

Poll `Azure-AsyncOperation` when present, otherwise `Location`. Use the complete returned URL unchanged, including its query string; do not construct it or assume `Location` points to `operationStatuses`.

For an operation-status response with JSON, observe `status` until `Succeeded`, `Failed`, or `Canceled`. A `Location` operation-result endpoint can instead return an empty `202` while pending and an empty `200` or `204` on completion. Do not parse an empty body as JSON or assume every `Location` response has a `status` field.

Honor `Retry-After`, keep signed URLs out of logs, and bound polling by a client deadline. After successful creation or update, GET the original resource. The run's create operation can remain open throughout validation; observe the run resource while it is pending and evaluate its execution result separately.

Confirm execution has ended before deleting resources. Poll each DELETE to completion and confirm the resource is gone before deleting its parent. A pending, failed, or uncertain delete is not permission to proceed; a client timeout does not cancel execution.

## List output envelope

Every pageable operation returns:

```json
{
  "value": [],
  "nextLink": "<opaque next-page URL>"
}
```

Do not construct or modify skip tokens. Follow the returned URL.

## Error output

Errors use the standard Azure Resource Manager envelope:

```json
{
  "error": {
    "code": "<error-code>",
    "message": "<safe message>",
    "target": "<optional target>",
    "details": []
  }
}
```

Record HTTP status, error code, target, request/correlation IDs, and resource ID. Avoid logging bearer tokens, VHD query strings, plan configuration, plan snapshots, inputs, or raw diagnostics.