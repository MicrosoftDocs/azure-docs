---
title: "Quickstart: Validate a Linux VHD"
titleSuffix: Azure Artifact Validation Service
description: Discover a public validation test, submit a Linux VHD plan, and follow the connected Azure Artifact Validation Service request and response flow.
ms.date: 12/16/2026
ms.service: azure-resource-manager
ms.topic: quickstart
ms.custom: references_regions
author: vishalvms06
ms.author: vvarshney
---

# Quickstart: Validate a Linux VHD

In this quickstart, you create a CloudValidation, submit a reusable ValidationExecutionPlan, start an ExecutionPlanRun, and read its service-created ValidationTestRun results. The connected example validates a Linux fixed VHD with one VM-boot test.

For Windows read-only discovery and result inspection, see the [PowerShell 7 examples](how-to-rest.md#powershell-7-discovery-and-inspection).

## Endpoint and supported regions

| Setting | Preview value |
| ------- | -------------------- |
| Azure Resource Manager endpoint | `https://management.azure.com` |
| Resource provider | `Microsoft.PlatformValidation` |
| REST API version | `2026-08-01-preview` |

Use the same public Azure Resource Manager endpoint for all supported regions. Set the resource's `location` to one of these values:

| Region | `location` |
| ------ | ---------- |
| Australia East | `australiaeast` |
| Central US | `centralus` |
| Japan East | `japaneast` |
| North Central US | `northcentralus` |
| South Central US | `southcentralus` |
| Sweden Central | `swedencentral` |

This quickstart uses South Central US. Preview isn't available in sovereign clouds. Internal canary endpoints aren't the public endpoint.

## Prerequisites

- An Azure public-cloud subscription and permission to register the provider, create or use a resource group, and manage its validation resources.
- Bash, Azure CLI, and `jq` 1.6 or later. Use Azure Cloud Shell in Bash mode or a Bash environment with the Linux Azure CLI; these aren't PowerShell commands.
- A fixed Linux VHD in Azure Blob Storage, supplied as a plain HTTPS blob URL without a SAS or other credentials.
- Storage access granted to the service application as described in the following section, and storage networking that permits the required access. RBAC doesn't bypass firewall or private-endpoint restrictions.

### Grant access to the VHD

The Azure Artifact Validation Service application is `platformvalidation-rp-prod-app`, with application (client) ID `5194fa9f-2200-4c6f-915d-9503d9668942`. Verify this application ID before granting access; don't select an application solely by display name. The VHD storage account must belong to the **same Microsoft Entra tenant as the validation subscription**. An authorized administrator must grant the application's service principal in that tenant these roles:

| Role | Scope |
| ---- | ----- |
| **Storage Blob Data Reader** | Each container containing an OS or data-disk VHD used by the plan |
| **Storage Blob Delegator** | Each corresponding storage account, not just its container |

Assign both roles to the application's **service-principal object ID in the storage tenant**, not to the application ID or the user submitting validation. To set up the tenant and run CLI commands, see [Grant the application access to the VHD](end-to-end-rest.md#grant-the-application-access-to-the-vhd). Allow time for role propagation, then return to the validation tenant and subscription before proceeding.

Keep the image and grants available until all dependent runs finish. You can revoke the grants afterward or arrange time-bound access through scheduled removal; standard Azure RBAC grants don't expire automatically. Don't remove shared grants or revoke access merely because a client stopped waiting.

<a id="downloadable-request-payloads"></a>

## Inline request payloads

Create the local JSON files from the inline bodies and commands below; no source download is required. The plan configuration is an inner document serialized into the outer Azure Resource Manager request body exactly once. Use a fresh plan name when changing test selection and a fresh run name for each intentional execution.

## Set variables

Run the following blocks in the same Bash session, using a private local working directory outside the repository for payload files. Replace the subscription and VHD URL placeholders. Choose resource names you own and change `LOCATION` if needed.

```bash
set -euo pipefail
umask 077

SUBSCRIPTION_ID="<subscription-id>"
ARM_ENDPOINT="https://management.azure.com"
API_VERSION="2026-08-01-preview"
LOCATION="southcentralus"
RESOURCE_GROUP="rg-validation"
CLOUD_VALIDATION="cv-marketplace"
PLAN_NAME="vm-boot-plan"
RUN_NAME="run-$(date -u +%Y%m%d%H%M%S)"
TEST_NAME="compute-vmimagevalidation-vm-boot-test"
TEST_VERSION="1.0.0"
export PLATFORM_VALIDATION_VHD_URI="https://<storage-account>.blob.core.windows.net/<container>/image.vhd"

CATALOG_URL="${ARM_ENDPOINT}/subscriptions/${SUBSCRIPTION_ID}/providers/Microsoft.PlatformValidation"
CLOUD_VALIDATION_ID="/subscriptions/${SUBSCRIPTION_ID}/resourceGroups/${RESOURCE_GROUP}/providers/Microsoft.PlatformValidation/cloudValidations/${CLOUD_VALIDATION}"
PLAN_ID="${CLOUD_VALIDATION_ID}/validationExecutionPlans/${PLAN_NAME}"
RUN_ID="${PLAN_ID}/executionPlanRuns/${RUN_NAME}"

az login
az account set --subscription "$SUBSCRIPTION_ID"
az provider register --namespace Microsoft.PlatformValidation --subscription "$SUBSCRIPTION_ID" --wait
az provider show --namespace Microsoft.PlatformValidation --subscription "$SUBSCRIPTION_ID" --query registrationState --output tsv
```

Confirm provider registration is `Registered` and check [preview availability and enrollment](setup.md#5-register-the-resource-provider) for the subscription.

Use a fresh run name for every intentional execution attempt. Although the API accepts PUT updates to non-terminal runs, this walkthrough doesn't reuse existing runs. The API rejects terminal-state updates. See [run PUT semantics](reference.md#public-operation-matrix). Don't PUT an existing CloudValidation or plan merely to reuse it. Read it first and update its configuration only intentionally.

## Create the resource group

Create a dedicated resource group if you don't already have one for validation:

```bash
az group create --name "$RESOURCE_GROUP" --location "$LOCATION" --subscription "$SUBSCRIPTION_ID" --output none
```

## Verify the catalog test

Discover categories and tests, and then inspect the selected test and immutable version:

```bash
az rest --method get --url "${CATALOG_URL}/validationTestCategories?api-version=${API_VERSION}" --output json
az rest --method get --url "${CATALOG_URL}/validationTests?api-version=${API_VERSION}" --output json
az rest --method get --url "${CATALOG_URL}/validationTests/${TEST_NAME}?api-version=${API_VERSION}" --output json
az rest --method get --url "${CATALOG_URL}/validationTests/${TEST_NAME}/versions?api-version=${API_VERSION}" --output json
az rest --method get --url "${CATALOG_URL}/validationTests/${TEST_NAME}/versions/${TEST_VERSION}?api-version=${API_VERSION}" --output json
```

For every LIST, follow `nextLink` unchanged until it's absent, including after an empty page. The commands make one request each; they don't automatically collect subsequent pages. For filtering and paging guidance, see [catalog discovery](end-to-end-rest.md#1-discover-the-catalog-contract).

Use the VM-boot example only if this test and version are available to your subscription and the version's declared `inputs` match the example. Read the required flags, types, defaults, and allowed values. If the version is absent or requires different inputs, stop and select a compatible version and plan. Don't silently substitute an unrelated test.

Discovery URLs are subscription-scoped. The plan's versioned `testRef` in [Create the plan document](#create-the-plan-document) uses a provider-root catalog reference.

## Understand the connected examples

The request and response examples use `rg-validation`, `cv-marketplace`, `vm-boot-plan`, and `run-20261030-001`. Replace `{subscriptionId}` and use your actual generated run name when sending requests. The Bash commands use the variables in [Set variables](#set-variables).

The JSON responses are **illustrative resource excerpts**, not a live execution or a duration estimate. They omit echoed plan configuration, snapshots, effective inputs, and identity metadata. CLI `--query` expressions intentionally print smaller summaries than those resource excerpts.

Wait for CloudValidation provisioning to reach `Succeeded` before creating a plan, and for plan provisioning to reach `Succeeded` before creating a run. `az rest` sends one request; it doesn't wait for an asynchronous operation to finish.

## Create the CloudValidation

**PUT URL** (use the same URL for GET):

```http
PUT https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace?api-version=2026-08-01-preview
```

**Request body** (`cloudvalidation.json`):

```json
{
  "location": "southcentralus",
  "tags": {
    "environment": "preview"
  },
  "properties": {
    "description": "Linux VHD validation workspace"
  }
}
```

Generate and submit that body by using your selected region:

```bash
jq -n --arg location "$LOCATION" \
  '{location:$location,tags:{environment:"preview"},properties:{description:"Linux VHD validation workspace"}}' \
  > cloudvalidation.json

az rest --method put --url "${ARM_ENDPOINT}${CLOUD_VALIDATION_ID}?api-version=${API_VERSION}" \
  --headers "Content-Type=application/json" --body @cloudvalidation.json \
  --query "{id:id,state:properties.provisioningState,errorCode:properties.error.code}" --output json
```

**Initial response excerpt:**

```json
{
  "id": "/subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace",
  "name": "cv-marketplace",
  "type": "Microsoft.PlatformValidation/cloudValidations",
  "location": "southcentralus",
  "properties": {
    "description": "Linux VHD validation workspace",
    "provisioningState": "Accepted"
  }
}
```

`Accepted` means submission, not completion. When a REST client exposes response headers, poll the complete `Azure-AsyncOperation` URL returned by this PUT request, or `Location` if that header is absent. Use the URL unchanged, including its query string, and keep signed operation URLs out of logs. Honor `Retry-After`; otherwise use a bounded delay, such as 30 seconds, between checks.

For an `Azure-AsyncOperation` URL obtained from the response, an optional CLI request is:

```bash
read -rsp "Returned Azure-AsyncOperation URL: " OPERATION_URL
printf '\n'
az rest --method get --url "$OPERATION_URL" \
  --query "{resourceId:resourceId,status:status,errorCode:error.code}" --output json
```

**Successful operation response excerpt:**

```json
{
  "resourceId": "/subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace",
  "status": "Succeeded",
  "properties": null
}
```

An operation's `status` is separate from the resource's `properties.provisioningState`. A `Location` polling endpoint can return an empty body; don't assume every polling response is JSON. Don't enable verbose or debug logging just to obtain signed headers.

With Azure CLI, use the resource GET instead to observe provisioning:

```bash
az rest --method get --url "${ARM_ENDPOINT}${CLOUD_VALIDATION_ID}?api-version=${API_VERSION}" \
  --query "{id:id,state:properties.provisioningState,errorCode:properties.error.code}" --output json
```

**Successful CloudValidation GET excerpt:**

```json
{
  "properties": {
    "description": "Linux VHD validation workspace",
    "provisioningState": "Succeeded"
  }
}
```

Repeat GET within a finite client deadline until provisioning is `Succeeded`. Stop on `Failed` or `Canceled`; missing or unfamiliar states aren't success. Don't create a plan while the parent is still provisioning.

## Create the plan document

Save this **inner document** as `plan-configuration.json` in your private working directory:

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
        "name": "vm-boot-test",
        "type": "test",
        "testRef": "/providers/Microsoft.PlatformValidation/validationTests/compute-vmimagevalidation-vm-boot-test/versions/1.0.0",
        "parameters": {}
      }
    ]
  }
}
```

Keep the `<https-vhd-uri>` placeholder in this template; the next command fills it from `PLATFORM_VALIDATION_VHD_URI`. That value must be a plain HTTPS blob URL without a SAS or credentials.

Match `osType`, `vmGenerationType`, `architectureType`, and VM size to the image and test. `V1` is BIOS and `V2` is UEFI; use `X64` or `ARM64` only when supported by the selected test and VM size. The illustrated image is Linux, Generation 1, X64.

The inner schema is `microsoft.platformvalidation/executionPlan.v0` with `kind: ExecutionPlan`, independently of the outer Azure Resource Manager API version. The catalog calls input definitions `inputs`, but step values go under **`parameters`**, not `inputs`. Keep the empty object only if the selected VM-boot version requires no additional step inputs.

For a separate Linux quality-suite scenario, first complete [test-specific LISA onboarding](setup.md#additional-setup-for-lisalinux-quality-tests). The corresponding step can look like this if discovery confirms the version and inputs:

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

Use a separate plan name for that scenario and update its catalog selection and expected results. The connected responses in the following sections remain for the one-step VM-boot plan. See the [Linux check descriptions](faq.md#what-do-the-two-linux-checks-in-the-example-do) for the example check names.

## Create the ValidationExecutionPlan

**Prerequisite:** The CloudValidation must have `properties.provisioningState: Succeeded`.

**PUT URL** (use the same URL for GET):

```http
PUT https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace/validationExecutionPlans/vm-boot-plan?api-version=2026-08-01-preview
```

**Request body** (`plan-body.json`), showing the inner document serialized as a string:

```json
{
  "location": "southcentralus",
  "properties": {
    "description": "Linux VHD VM-boot validation plan",
    "planConfigurationJson": "{\"apiVersion\":\"microsoft.platformvalidation/executionPlan.v0\",\"kind\":\"ExecutionPlan\",\"metadata\":{\"name\":\"vm-boot-plan\"},\"parameters\":{\"certificationPackageReference\":{\"osType\":\"Linux\",\"vmGenerationType\":\"V1\",\"architectureType\":\"X64\",\"recommendedVMSizes\":[\"Standard_D4s_v3\"],\"storageProfile\":{\"osDiskImage\":{\"sourceVhdUri\":\"<https-vhd-uri>\"},\"dataDiskImages\":[]},\"additionalProperties\":{}}},\"authoring\":{\"steps\":[{\"name\":\"vm-boot-test\",\"type\":\"test\",\"testRef\":\"/providers/Microsoft.PlatformValidation/validationTests/compute-vmimagevalidation-vm-boot-test/versions/1.0.0\",\"parameters\":{}}]}}"
  }
}
```

Generate this outer body with your actual image URL, region, plan name, and verified test reference. Don't escape the JSON manually.

```bash
jq --arg location "$LOCATION" --arg planName "$PLAN_NAME" \
  --arg testRef "/providers/Microsoft.PlatformValidation/validationTests/${TEST_NAME}/versions/${TEST_VERSION}" '
  .metadata.name = $planName
  | .parameters.certificationPackageReference.storageProfile.osDiskImage.sourceVhdUri = env.PLATFORM_VALIDATION_VHD_URI
  | .authoring.steps[0].testRef = $testRef
  | {
      location: $location,
      properties: {
        description: "Linux VHD VM-boot validation plan",
        planConfigurationJson: tojson
      }
    }
' plan-configuration.json > plan-body.json

az rest --method put --url "${ARM_ENDPOINT}${PLAN_ID}?api-version=${API_VERSION}" \
  --headers "Content-Type=application/json" --body @plan-body.json \
  --query "{id:id,state:properties.provisioningState,errorCode:properties.error.code}" --output json
```

Preview supports inline plan JSON only. If a supplied file already has `location` and `properties.planConfigurationJson`, it's an outer request body: **don't wrap it again**. Don't print the body; it still contains potentially sensitive configuration.

**Initial response excerpt** (echoed plan JSON omitted):

```json
{
  "id": "/subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace/validationExecutionPlans/vm-boot-plan",
  "name": "vm-boot-plan",
  "type": "Microsoft.PlatformValidation/cloudValidations/validationExecutionPlans",
  "location": "southcentralus",
  "properties": {
    "description": "Linux VHD VM-boot validation plan",
    "provisioningState": "Accepted"
  }
}
```

Poll the plan's own returned operation URL, not the CloudValidation operation URL, or repeat the following resource GET within a finite client deadline:

```bash
az rest --method get --url "${ARM_ENDPOINT}${PLAN_ID}?api-version=${API_VERSION}" \
  --query "{id:id,state:properties.provisioningState,errorCode:properties.error.code}" --output json
```

**Successful plan GET excerpt:**

```json
{
  "properties": {
    "description": "Linux VHD VM-boot validation plan",
    "provisioningState": "Succeeded"
  }
}
```

Wait for `Succeeded` before starting a run. Stop on failure or a client deadline; `Accepted` isn't ready for execution.

## Start an ExecutionPlanRun

**PUT URL** (use the same URL for GET):

```http
PUT https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace/validationExecutionPlans/vm-boot-plan/executionPlanRuns/run-20261030-001?api-version=2026-08-01-preview
```

**Request body** (`run-body.json`):

```json
{
  "properties": {
    "description": "Run the Linux VHD VM-boot validation plan"
  }
}
```

Generate and submit the body using your fresh `RUN_NAME`:

```bash
jq -n '{properties:{description:"Run the Linux VHD VM-boot validation plan"}}' > run-body.json

az rest --method put --url "${ARM_ENDPOINT}${RUN_ID}?api-version=${API_VERSION}" \
  --headers "Content-Type=application/json" --body @run-body.json \
  --query "{id:id,state:properties.provisioningState,status:properties.status,errorCode:properties.error.code}" --output json
```

**Initial response excerpt:**

```json
{
  "id": "/subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace/validationExecutionPlans/vm-boot-plan/executionPlanRuns/run-20261030-001",
  "name": "run-20261030-001",
  "type": "Microsoft.PlatformValidation/cloudValidations/validationExecutionPlans/executionPlanRuns",
  "properties": {
    "description": "Run the Linux VHD VM-boot validation plan",
    "provisioningState": "Accepted"
  }
}
```

`Accepted` acknowledges submission; execution status, test IDs, and results might not be populated yet. The run's create operation can remain open throughout validation. Start reading the run resource while it's pending instead of waiting for that operation to finish first.

If submission times out or its response is lost, retain `RUN_ID` and GET that **same ID**. If the run exists, monitor it with GET; don't repeat PUT. Don't generate another run name, delete the hierarchy, or revoke access while acceptance or execution is uncertain. An authorization error or failed GET isn't proof the run is absent.

## Read the run

```bash
az rest --method get --url "${ARM_ENDPOINT}${RUN_ID}?api-version=${API_VERSION}" \
  --query "{id:id,provisioningState:properties.provisioningState,status:properties.status,overallResult:properties.testRunSummary.overallResult,total:properties.testRunSummary.totalTests,passed:properties.testRunSummary.passedTests,failed:properties.testRunSummary.failedTests,skipped:properties.testRunSummary.skippedTests,testRunIds:properties.testRunIds,errorCode:properties.error.code}" \
  --output json
```

Keep these fields separate:

| Field | Meaning |
| ----- | ------- |
| `properties.provisioningState` | Azure Resource Manager resource lifecycle, not the test verdict |
| `properties.status` | Execution lifecycle; continue observing `Queued` or `Running` |
| `properties.testRunSummary` | Aggregate verdict and counts |
| `properties.testRunIds` | Azure Resource Manager IDs of child ValidationTestRuns; GET every returned ID |

**Successful ExecutionPlanRun GET excerpt:**

```json
{
  "id": "/subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace/validationExecutionPlans/vm-boot-plan/executionPlanRuns/run-20261030-001",
  "name": "run-20261030-001",
  "type": "Microsoft.PlatformValidation/cloudValidations/validationExecutionPlans/executionPlanRuns",
  "properties": {
    "description": "Run the Linux VHD VM-boot validation plan",
    "provisioningState": "Succeeded",
    "status": "Succeeded",
    "testRunIds": [
      "/subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace/validationExecutionPlans/vm-boot-plan/executionPlanRuns/run-20261030-001/validationTestRuns/compute-vmimagevalidation-vm-boot-test"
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

`Succeeded` or `Completed` execution requires inspecting the result and children. `Failed` or `TimedOut` requires investigation. `Unknown`, missing, or unfamiliar states aren't a pass and don't establish that cleanup is safe.

Use a finite observation deadline appropriate to the selected test; these examples don't imply a duration estimate. A local timeout doesn't cancel execution or imply a service-side `TimedOut` result. Save the run ID, timestamps, state, and request/correlation IDs, then resume observation or request support.

## Read every ValidationTestRun

Use each returned `properties.testRunIds` entry, not a name derived from the plan. For the connected example, the child's URL is:

```http
GET https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace/validationExecutionPlans/vm-boot-plan/executionPlanRuns/run-20261030-001/validationTestRuns/compute-vmimagevalidation-vm-boot-test?api-version=2026-08-01-preview
```

**Successful ValidationTestRun GET excerpt:**

```json
{
  "id": "/subscriptions/{subscriptionId}/resourceGroups/rg-validation/providers/Microsoft.PlatformValidation/cloudValidations/cv-marketplace/validationExecutionPlans/vm-boot-plan/executionPlanRuns/run-20261030-001/validationTestRuns/compute-vmimagevalidation-vm-boot-test",
  "name": "compute-vmimagevalidation-vm-boot-test",
  "type": "Microsoft.PlatformValidation/cloudValidations/validationExecutionPlans/executionPlanRuns/validationTestRuns",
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

The following reads every returned child and stops on a failed request or missing IDs. It prints selected result fields, not raw provider diagnostics:

```bash
TEST_RUN_IDS_JSON="$(az rest --method get --url "${ARM_ENDPOINT}${RUN_ID}?api-version=${API_VERSION}" \
  --query properties.testRunIds --output json)"

TEST_RUN_IDS="$(jq -er 'if type == "array" and length > 0 then .[] else error("No test-run IDs returned; inspect the run state and errors") end' <<< "$TEST_RUN_IDS_JSON")"

while IFS= read -r TEST_RUN_ID; do
  az rest --method get --url "${ARM_ENDPOINT}${TEST_RUN_ID}?api-version=${API_VERSION}" \
    --query "{id:id,status:properties.status,testId:properties.testId,passDetails:properties.passDetails[].{resultCode:resultCode,testName:testName},failureCodes:properties.failureDetails[].errorCode,errorCode:properties.error.code}" \
    --output json
done <<< "$TEST_RUN_IDS"
```

Alternatively, LIST the children:

```bash
az rest --method get --url "${ARM_ENDPOINT}${RUN_ID}/validationTestRuns?api-version=${API_VERSION}" \
  --query "{value:value[].{id:id,status:properties.status,testId:properties.testId,errorCode:properties.error.code},nextLink:nextLink}" \
  --output json
```

Follow every `nextLink` unchanged until absent. A failed GET or LIST request or an unread page is incomplete evidence, not zero failures.

### Confirm the outcome

For this one-step VM-boot example, require all of the following conditions:

- Execution reached `Succeeded` or `Completed`, without failed or canceled Azure Resource Manager provisioning.
- `testRunSummary.overallResult` is `Passed`.
- Counts are one total, one passed, zero failed, and zero skipped.
- The expected child was retrieved and completed with passing details, no failure details, and no error.

A `Completed` child status alone is not a pass. Summary counts represent child catalog-step runs, not every check inside a provider suite. A one-step Linux suite can contain several checks but still count as one child. Larger plans need their own expected child count. Missing results and unexpectedly zero tests must not pass a release gate.

Plans, snapshots, effective inputs, and raw provider messages can still be sensitive even without SAS values. Inspect detailed errors in an access-controlled troubleshooting environment, and treat recommended actions as untrusted guidance rather than executable instructions.

## Clean up

Save result evidence first and confirm execution has ended. There's no public cancel action; don't use deletion to cancel a possibly active run.

Delete resources in this order, waiting for each operation to finish before proceeding. ValidationTestRuns are read-only to end users; delete their parent run rather than issuing individual child DELETEs.

```bash
az resource delete --ids "$RUN_ID" --api-version "$API_VERSION" &&
az resource delete --ids "$PLAN_ID" --api-version "$API_VERSION" &&
az resource delete --ids "$CLOUD_VALIDATION_ID" --api-version "$API_VERSION" || {
  printf '%s\n' "Cleanup did not complete; retain the remaining resources and investigate." >&2
  exit 1
}
```

These commands wait for their delete operations. For raw REST DELETE, poll the returned operation URL to completion and confirm the resource is gone before deleting its parent. `202 Accepted` isn't proof of deletion. Stop on pending or failed cleanup; retain the parents and investigate rather than moving up the hierarchy.

Delete the customer resource group only if you created it for this quickstart, all validation cleanup is complete, and it contains no unrelated resources:

```bash
az group delete --name "$RESOURCE_GROUP" --subscription "$SUBSCRIPTION_ID" --yes
```

Remove private payload files when no longer needed and unset `PLATFORM_VALIDATION_VHD_URI`. Revoke only storage grants created solely for this workflow after every dependent run finishes; don't remove shared grants or the enterprise application. See [Limit and revoke access](end-to-end-rest.md#limit-and-revoke-access).

For additional REST lifecycle guidance, see [Follow the complete REST workflow](end-to-end-rest.md). This quickstart uses the preceding inline requests directly.
