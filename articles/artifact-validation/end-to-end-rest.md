---
title: Follow the complete Azure Artifact Validation Service REST workflow
description: Discover a public validation test, create a VHD validation plan, run it, read all results, and clean up with Microsoft.PlatformValidation REST APIs.
ms.date: 12/16/2026
ms.service: azure-resource-manager
ms.topic: tutorial
author: vishalvms06
ms.author: vvarshney
---

# Follow the complete Azure Artifact Validation Service REST workflow

<a id="run-the-complete-azure-artifact-validation-service-rest-sample"></a>

This walkthrough uses **`Microsoft.PlatformValidation@2026-08-01-preview`** to connect catalog discovery, a reusable VM image plan, one execution attempt, and its detailed results:

1. Verify provider registration.
2. Discover a public validation test and immutable test version.
3. Create a CloudValidation.
4. Create a plan by using the inner `microsoft.platformvalidation/executionPlan.v0` schema.
5. Wait for CloudValidation and plan provisioning to succeed.
6. Start a uniquely named ExecutionPlanRun.
7. Poll the run resource until execution finishes.
8. Read the aggregate result and every ValidationTestRun page.
9. Check execution state, `overallResult`, counts, and child results.
10. Delete only resources owned by this workflow, waiting for each deletion before its parent.

The outer Azure Resource Manager API and inner plan schema are separate contracts. Swagger defines the Azure Resource Manager resources and `planConfigurationJson` string. It doesn't change the schema inside that string to match the provider namespace.

For the complete operation map and accepted and returned fields, see the [REST operation reference](rest-api-examples.md).

> [!IMPORTANT]
> Supply the VHD's plain HTTPS blob URL, without a SAS. Before submitting the plan, manually grant **Storage Blob Data Reader** on its container and **Storage Blob Delegator** on its storage account to the customer-tenant service principal for `platformvalidation-rp-prod-app`, as described in [Grant the application access to the VHD](#grant-the-application-access-to-the-vhd).

## Prerequisites

- An authenticated Azure Resource Manager REST client. The command snippets use Bash, Azure CLI, and `jq` 1.6 or later.
- An Azure public-cloud subscription.
- `Microsoft.PlatformValidation` registered in that subscription.
- A supported Azure Artifact Validation Service region.
- A fixed Linux VHD in Azure Blob Storage, addressed by its HTTPS blob URL without a SAS.
- Permission to create and read validation resources, plus an administrator who can grant the FPA the storage roles. Granting Azure roles requires `Microsoft.Authorization/roleAssignments/write` at the corresponding scope. Creating the enterprise application requires appropriate Microsoft Entra permissions.

Sign in and select your subscription explicitly:

```azurecli
az login
az account set --subscription "<subscription-id>"
```

## Configure the example

All HTTP paths use `https://management.azure.com`. Replace `{subscriptionId}` and `<preview-region>` with your values. The connected examples use `rg-validation`, `cv-marketplace`, `vm-boot-plan`, and `run-20261029-001`. Choose names you own and a fresh run name for every intentional execution.

Responses are illustrative excerpts, not evidence that the test is available in every preview subscription. The article omits echoed plan configuration, snapshots, effective inputs, and identity metadata.

Register the provider and create the resource group if needed, using the same subscription as the REST URLs:

```azurecli
az provider register --namespace Microsoft.PlatformValidation --subscription "<subscription-id>" --wait
az group create --name rg-validation --location "<preview-region>" --subscription "<subscription-id>" --output none
```

Confirm subscription availability and any required preview enrollment as described in [provider registration](setup.md#5-register-the-resource-provider). Don't send a PUT request to an existing CloudValidation or plan merely to reuse it. A PUT request can replace its configuration. Read it first, verify ownership and configuration, and update it only intentionally.

Use a private local working directory for payload files. Set the validation region and the non-secret VHD blob URL. Don't supply a SAS or another credential:

```bash
umask 077
export PLATFORM_VALIDATION_LOCATION="<preview-region>"
export PLATFORM_VALIDATION_VHD_URI="https://<storage-account>.blob.core.windows.net/<container>/image.vhd"
```

### Grant the application access to the VHD

For a plain VHD URL without a SAS signature, the storage account must be in the **same Microsoft Entra tenant as the validation subscription**. The service uses that tenant to generate a user-delegation SAS; storage role assignments in a different tenant don't satisfy this requirement. See [Prepare the VHD](setup.md#9-prepare-the-vhd).

Use the following Azure Artifact Validation Service application:

| Identity | Value |
| -------- | ----- |
| Application name | `platformvalidation-rp-prod-app` |
| Application (client) ID | `5194fa9f-2200-4c6f-915d-9503d9668942` |

This application ID is a public identifier, not a credential. It identifies the service application across tenants and doesn't grant access by itself. Each tenant has its own enterprise application (service principal) with a different **object ID**. Grant access to that app's **local service-principal object ID**, not to the application ID, an app-registration object in another tenant, or your own signed-in user.

To find and verify the service principal in the Azure portal:

1. Switch to the Microsoft Entra tenant containing the VHD storage account and validation subscription.
1. Go to **Microsoft Entra ID** > **Enterprise applications** > **All applications**.
1. Set **Application type** to **All applications** and search for `platformvalidation-rp-prod-app`.
1. Open the application and verify that **Application ID** is `5194fa9f-2200-4c6f-915d-9503d9668942` before granting access. Don't select an application solely by display name.

Alternatively, an authorized tenant administrator can inspect the service principal by using Azure CLI. Set `PLATFORM_VALIDATION_APPLICATION_ID` to the published application ID in the same Bash session:

```bash
set -euo pipefail
export PLATFORM_VALIDATION_APPLICATION_ID="5194fa9f-2200-4c6f-915d-9503d9668942"
```

Then sign in to the storage tenant, select the storage subscription, and inspect the enterprise application by application ID:

```azurecli
az login --tenant "<storage-tenant-id>"
az account set --subscription "<storage-subscription-id>"
az ad sp show --id "$PLATFORM_VALIDATION_APPLICATION_ID" --query "{displayName:displayName,appId:appId,objectId:id}" --output json
```

Check that the returned `appId` matches the published application ID, `5194fa9f-2200-4c6f-915d-9503d9668942`. Stop on a mismatch, failed lookup, or missing object ID. If the service principal is confirmed absent, ask a tenant administrator to add the enterprise application by using the existing application ID, subject to your tenant's approval policy:

```azurecli
az ad sp create --id "$PLATFORM_VALIDATION_APPLICATION_ID" --query "{displayName:displayName,appId:appId,objectId:id}" --output json
```

Don't create a new app registration or client secret. An authorization failure isn't proof the enterprise application is absent; have the administrator resolve that failure before continuing.

Using the local object ID returned earlier, assign the two roles. These Bash commands modify access when **you run them**; have an authorized administrator review the identity and scopes first.

```bash
set -euo pipefail
: "${PLATFORM_VALIDATION_APPLICATION_ID:?Set the published service application ID shown above first}"
RESOLVED_SP="$(az ad sp show --id "$PLATFORM_VALIDATION_APPLICATION_ID" --query '{appId:appId,objectId:id}' --output json)"
jq -e --arg appId "$PLATFORM_VALIDATION_APPLICATION_ID" \
  '(.appId | ascii_downcase) == ($appId | ascii_downcase)' <<< "$RESOLVED_SP" >/dev/null
FPA_OBJECT_ID="$(jq -er '.objectId | select(type == "string" and length > 0)' <<< "$RESOLVED_SP")"
STORAGE_SUBSCRIPTION_ID="<storage-subscription-id>"
STORAGE_RESOURCE_GROUP="<storage-resource-group>"
STORAGE_ACCOUNT="<storage-account>"
VHD_CONTAINER="<container>"

STORAGE_SCOPE="/subscriptions/${STORAGE_SUBSCRIPTION_ID}/resourceGroups/${STORAGE_RESOURCE_GROUP}/providers/Microsoft.Storage/storageAccounts/${STORAGE_ACCOUNT}"
CONTAINER_SCOPE="${STORAGE_SCOPE}/blobServices/default/containers/${VHD_CONTAINER}"

az role assignment create \
  --assignee-object-id "$FPA_OBJECT_ID" \
  --assignee-principal-type ServicePrincipal \
  --role "Storage Blob Data Reader" \
  --scope "$CONTAINER_SCOPE" \
  --subscription "$STORAGE_SUBSCRIPTION_ID" \
  --output none

az role assignment create \
  --assignee-object-id "$FPA_OBJECT_ID" \
  --assignee-principal-type ServicePrincipal \
  --role "Storage Blob Delegator" \
  --scope "$STORAGE_SCOPE" \
  --subscription "$STORAGE_SUBSCRIPTION_ID" \
  --output none
```

Reader access is scoped to the VHD container; delegation-key permission is scoped to the storage account because it doesn't take effect at container scope. Repeat the appropriate grant for any additional containers or accounts holding data-disk VHDs. Don't grant subscription-wide access or make the blobs publicly readable.

Confirm both grants for the same service principal, including inherited assignments:

```bash
az role assignment list \
  --scope "$CONTAINER_SCOPE" \
  --include-inherited \
  --subscription "$STORAGE_SUBSCRIPTION_ID" \
  --query "[?principalId=='${FPA_OBJECT_ID}'].{role:roleDefinitionName,scope:scope,principalId:principalId}" \
  --output table
```

Allow time for RBAC propagation before starting validation. A role-assignment listing confirms configuration, not end-to-end blob access; storage networking restrictions still apply. Keep access available throughout execution. If an administrator performed the grant in a separate session, return to your validation subscription and sign-in context before continuing.

### Limit and revoke access

You can remove the **Storage Blob Data Reader** and **Storage Blob Delegator** assignments created for validation once all dependent runs finish. If you prefer time-bound access, arrange scheduled removal by using your organization's access-management tooling or automation. The `az role assignment create` commands earlier don't set an expiry.

Choose an access window that covers the expected validation duration and retries, with a buffer for delays. A client timeout doesn't mean validation ended. Don't remove shared assignments that other runs still require; revocation can take time to propagate and doesn't cancel a running validation.

## Understand the requests

### 1. Discover the catalog contract

The catalog is subscription-scoped and read-only for customers. Discover categories and tests before selecting a version:

```http
GET /subscriptions/{subscriptionId}/providers/Microsoft.PlatformValidation/validationTestCategories?api-version=2026-08-01-preview
GET /subscriptions/{subscriptionId}/providers/Microsoft.PlatformValidation/validationTests?api-version=2026-08-01-preview
GET /subscriptions/{subscriptionId}/providers/Microsoft.PlatformValidation/validationTests/compute-vmimagevalidation-vm-boot-test?api-version=2026-08-01-preview
GET /subscriptions/{subscriptionId}/providers/Microsoft.PlatformValidation/validationTests/compute-vmimagevalidation-vm-boot-test/versions?api-version=2026-08-01-preview
GET /subscriptions/{subscriptionId}/providers/Microsoft.PlatformValidation/validationTests/compute-vmimagevalidation-vm-boot-test/versions/1.0.0?api-version=2026-08-01-preview
```

The parent test describes current and latest version links. Read the selected immutable version's `inputs`, including required flags, types, defaults, and allowed values. Don't assume the latest version has the same contract. The VM-boot example pins:

```text
/providers/Microsoft.PlatformValidation/validationTests/compute-vmimagevalidation-vm-boot-test/versions/1.0.0
```

Catalog REST reads are subscription-scoped, but this plan uses a provider-relative `testRef`. Don't replace its `Microsoft.PlatformValidation` namespace with an internal provider alias.

Use the example only when both the test and its selected version are returned for your subscription and the version's input contract matches. Otherwise, select an available test and adapt the plan. Don't keep unrelated inputs.

The three catalog LISTs support `$filter`. Supported predicates include:

| Goal | Collection | Filter expression |
| ---- | ---------- | ----------------- |
| Find a test by name | `validationTests` | `name eq 'compute-vmimagevalidation-vm-boot-test'` |
| Find tests in a category | `validationTests` | `properties/categoryIds/any(c: c eq '<category-name>')` |
| Find child categories | `validationTestCategories` | `properties/parentCategoryId eq '<parent-category-name>'` |
| Select a version | `validationTests/{testName}/versions` | `name eq '1.0.0'` |

Use category **names**, not full Azure Resource Manager IDs. For a top-level category, first discover its child categories, then match tests using those child names. URL-encode the expression as the `$filter` query value. Don't use `audience eq 'Public'`; audience visibility isn't a supported filter predicate. A rejected expression returns `400 InvalidFilter`. Follow the supported syntax in the error rather than repeatedly retrying it.

Follow `nextLink` unchanged until it is absent, even when `value` is empty. Don't alter the filter or continuation token between pages. In PowerShell, escape the literal `$` when constructing `$filter` in a double-quoted string. When using Windows `az.cmd`, preserve the entire URL as one argument so `&` doesn't split the command.

### 2. Create the CloudValidation

```http
PUT /subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace?api-version=2026-08-01-preview
Content-Type: application/json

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

A create operation can return `201` with `Azure-AsyncOperation`. The resource might be initially accepted but not ready:

```json
{
  "id": "/subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace",
  "name": "cv-marketplace",
  "location": "<preview-region>",
  "properties": {
    "description": "VM image validation workspace",
    "provisioningState": "Accepted"
  }
}
```

Poll the exact `Azure-AsyncOperation` URL returned by this PUT, or `Location` if that header is absent. Honor `Retry-After`; a numeric value is seconds. Otherwise, use bounded backoff with a finite client deadline. Keep signed operation URLs out of logs.

After operation success, GET the original CloudValidation URL. Alternatively, observe provisioning with that resource GET:

```http
GET /subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace?api-version=2026-08-01-preview
```

Successful GET excerpt:

```json
{
  "properties": {
    "provisioningState": "Succeeded"
  }
}
```

**Wait for `Succeeded` before creating the plan.** Stop on `Failed` or `Canceled`; `Accepted` isn't completion.

### 3. Build the plan document

Save the following **inner plan** as `plan.json` in your private working directory. It selects one VM-boot test. Match `osType`, `vmGenerationType`, `architectureType`, and VM size to the actual VHD and selected test; the illustrated image is Linux, Generation 1, X64.

```json
{
  "apiVersion": "microsoft.platformvalidation/executionPlan.v0",
  "kind": "ExecutionPlan",
  "metadata": {
    "name": "vm-boot-plan"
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
          "sourceVhdUri": "https://<storage-account>.blob.core.windows.net/<container>/image.vhd"
        },
        "dataDiskImages": []
      },
      "additionalProperties": {}
    }
  },
  "authoring": {
    "steps": [
      {
        "name": "vm-boot-test",
        "type": "test",
        "testRef": "/providers/Microsoft.PlatformValidation/validationTests/compute-vmimagevalidation-vm-boot-test/versions/1.0.0",
        "parameters": {}
      }
    ]
  }
}
```

The catalog describes inputs in `inputs`, but the inner plan supplies values through step `parameters`. Keep `{}` only if the selected VM-boot version requires no additional step inputs.

For a Linux multi-test plan, add distinct steps with versioned references and the parameters required by each test. Complete [test-specific LISA onboarding](setup.md#additional-setup-for-lisalinux-quality-tests) first. A Linux quality-suite step can look like this **if discovery confirms this version and contract**:

```json
{
  "name": "linux-quality",
  "type": "test",
  "testRef": "/providers/Microsoft.PlatformValidation/validationTests/compute-vmimagevalidation-linux-quality-validation/versions/1.0.0",
  "parameters": {
    "concurrency": 1,
    "testSuite": [
      {
        "testNames": ["smoke_test", "validate_netvsc_reload"]
      }
    ]
  }
}
```

For Windows, use a Windows VHD and matching image settings, and discover Windows-compatible tests and their required inputs. Don't copy the Linux suite inputs or assume every example test is publicly available.

### 4. Create the ValidationExecutionPlan

```http
PUT /subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace/validationExecutionPlans/vm-boot-plan?api-version=2026-08-01-preview
Content-Type: application/json

{
  "location": "<preview-region>",
  "properties": {
    "description": "Linux VHD VM-boot validation plan",
    "planConfigurationJson": "<serialized plan document>"
  }
}
```

The preceding request shows the outer Azure Resource Manager body. Replace `<serialized plan document>` by using a JSON serializer, not manual escaping. This command fills the plain VHD blob URL from the environment and serializes the inner document exactly once:

```bash
: "${PLATFORM_VALIDATION_LOCATION:?Set the validation region first}"
: "${PLATFORM_VALIDATION_VHD_URI:?Set the VHD blob URL without a SAS first}"
jq --arg location "$PLATFORM_VALIDATION_LOCATION" '
  .parameters.certificationPackageReference.storageProfile.osDiskImage.sourceVhdUri = env.PLATFORM_VALIDATION_VHD_URI
  | {
      location: $location,
      properties: {
        description: "Linux VHD VM-boot validation plan",
        planConfigurationJson: tojson
      }
    }
' plan.json > plan-body.json
```

Submit `plan-body.json` as the request body without printing it. If a supplied payload already contains `location` and `properties.planConfigurationJson`, it is an outer request body: **don't wrap it again**. Preview supports inline plan JSON only.

An initial plan response can show a nonterminal provisioning state. For example, an accepted response excerpt can contain:

```json
{
  "properties": {
    "provisioningState": "Accepted"
  }
}
```

`Accepted` isn't ready to run. The state enums are extensible; don't treat an unfamiliar state as success. Poll the plan's own returned operation URL, not the CloudValidation operation URL, or GET the plan:

```http
GET /subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace/validationExecutionPlans/vm-boot-plan?api-version=2026-08-01-preview
```

Successful GET excerpt, with echoed plan JSON omitted:

```json
{
  "id": "/subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace/validationExecutionPlans/vm-boot-plan",
  "name": "vm-boot-plan",
  "location": "<preview-region>",
  "properties": {
    "description": "Linux VHD VM-boot validation plan",
    "provisioningState": "Succeeded"
  }
}
```

**Wait for plan `provisioningState: Succeeded` before creating a run.** Stop on failure or a client deadline; don't submit a child against a plan that is still provisioning.

### 5. Start an ExecutionPlanRun

```http
PUT /subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace/validationExecutionPlans/vm-boot-plan/executionPlanRuns/run-20261029-001?api-version=2026-08-01-preview
Content-Type: application/json

{
  "properties": {
    "description": "Run the Linux VHD VM-boot validation plan"
  }
}
```

Use a new run resource name for each intentional execution attempt. Although PUT can update a run with nonterminal provisioning state, this walkthrough doesn't reuse an existing run. Terminal-state updates are rejected. See [run PUT semantics](reference.md#public-operation-matrix). GET the proposed run ID first: proceed with a new run only after a confirmed not-found response, not after an authorization error or timeout.

The create response acknowledges submission; it might not yet contain execution status, test IDs, or a summary. The run's create operation can stay open until execution ends. Start observing the run with GET while that operation is pending.

If the PUT response is lost, GET the **same run ID**. If the run exists, monitor it with GET; don't repeat PUT. Don't start another run or delete the hierarchy while acceptance is uncertain.

### 6. Read aggregate and per-test results

```http
GET {executionPlanRunId}?api-version=2026-08-01-preview
GET {executionPlanRunId}/validationTestRuns?api-version=2026-08-01-preview
```

In this step, `{executionPlanRunId}` is the full Azure Resource Manager ID returned for the run, not just its name. For the connected example it is:

```text
/subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace/validationExecutionPlans/vm-boot-plan/executionPlanRuns/run-20261029-001
```

Keep these values distinct:

- `provisioningState`: Azure Resource Manager resource provisioning.
- `status`: execution lifecycle.
- `testRunSummary.overallResult`: `Passed`, `Failed`, or `PartiallyPassed`.

Continue observing `Queued` or `Running` within a finite deadline. For `Succeeded` or `Completed`, inspect the summary and children. `Failed` and `TimedOut` require investigation. `Unknown`, missing, or unrecognized values aren't a pass and don't establish that cleanup is safe.

Successful run GET excerpt:

```json
{
  "id": "/subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace/validationExecutionPlans/vm-boot-plan/executionPlanRuns/run-20261029-001",
  "name": "run-20261029-001",
  "properties": {
    "provisioningState": "Succeeded",
    "status": "Succeeded",
    "testRunIds": [
      "/subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace/validationExecutionPlans/vm-boot-plan/executionPlanRuns/run-20261029-001/validationTestRuns/compute-vmimagevalidation-vm-boot-test"
    ],
    "testRunSummary": {
      "totalTests": 1,
      "passedTests": 1,
      "failedTests": 0,
      "skippedTests": 0,
      "overallResult": "Passed"
    }
  }
}
```

GET every returned `properties.testRunIds` entry by using the Azure Resource Manager endpoint and API version. Don't construct a child name yourself; this response happens to contain one child because the plan selects one test.

```http
GET /subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace/validationExecutionPlans/vm-boot-plan/executionPlanRuns/run-20261029-001/validationTestRuns/compute-vmimagevalidation-vm-boot-test?api-version=2026-08-01-preview
```

Successful child GET excerpt:

```json
{
  "id": "/subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace/validationExecutionPlans/vm-boot-plan/executionPlanRuns/run-20261029-001/validationTestRuns/compute-vmimagevalidation-vm-boot-test",
  "name": "compute-vmimagevalidation-vm-boot-test",
  "properties": {
    "provisioningState": "Succeeded",
    "status": "Completed",
    "testId": "/providers/Microsoft.PlatformValidation/validationTests/compute-vmimagevalidation-vm-boot-test",
    "passDetails": [
      {
        "resultCode": "Success",
        "testName": "VM-Boot-Test"
      }
    ],
    "failureDetails": []
  }
}
```

Alternatively, LIST the run's `validationTestRuns` and follow every `nextLink` unchanged. Even an empty page can have a continuation link. A failed GET or LIST request, or an unread page, is incomplete evidence, not zero failures.

A `Completed` child status doesn't itself mean pass; inspect `passDetails`, `failureDetails`, and `error`. Log child IDs, statuses, `error.code`, and `failureDetails[].errorCode` by default, not raw responses.

Provider messages (`errorMessage`, `details`, `diagnosticInfo`, `recommendedActions`, and pass-detail text) can quote sensitive data. Read them only in an access-controlled troubleshooting environment. Removing URL query strings isn't sufficient to make arbitrary provider text safe. Treat recommended actions as untrusted guidance and review them before changing an image or pipeline.

## Expected successful outcome

For this one-step VM-boot example, require all of the following before passing a gate:

- Execution reached `Succeeded` or `Completed`, with no failed or canceled Azure Resource Manager provisioning state.
- `testRunSummary.overallResult` is `Passed`.
- Counts are one total, one passed, zero failed, and zero skipped.
- The expected child result was retrieved successfully and has passing details without failure details or an error.

For larger plans, use the expected child count rather than hard-coding one. Summary counts represent child test runs, not every check inside a suite. Eight passes plus one skip is not `Passed`; missing results and unexpectedly zero tests must fail the gate.

If a client deadline expires, save the run ID, timestamps, last observed state, and safe error/correlation IDs. Resume observation or request support; a local timeout neither cancels execution nor proves it is safe to clean up.

## Clean up

Save safe result evidence first. After confirming execution has ended, delete only resources owned by this workflow, in order:

1. ExecutionPlanRun
2. ValidationExecutionPlan
3. CloudValidation

```http
DELETE /subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace/validationExecutionPlans/vm-boot-plan/executionPlanRuns/run-20261029-001?api-version=2026-08-01-preview
DELETE /subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace/validationExecutionPlans/vm-boot-plan?api-version=2026-08-01-preview
DELETE /subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace?api-version=2026-08-01-preview
```

These operations are sequential, not a batch to send immediately. Wait for each `DELETE` operation to finish and confirm the resource is gone before sending its parent's `DELETE`. A `202 Accepted` response isn't completed cleanup. The service owns the child `ValidationTestRuns`; there's no public `DELETE` for an individual child.

If deletion fails or remains pending, retain the parent hierarchy and investigate with the operation and resource IDs. Don't delete after an uncertain submission, a local timeout, or an unknown run state. There's no public cancel action.

Leave the customer resource group intact unless it's dedicated to this workflow and contains no unrelated resources. Remove private payload files after use; deleting local files doesn't remove stored plans or run snapshots. Remove storage role assignments created solely for this workflow only after all runs using them have ended. Don't remove shared grants or the enterprise application while other validations depend on them.