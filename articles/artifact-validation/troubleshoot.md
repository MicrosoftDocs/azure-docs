---
title: Troubleshoot Azure Artifact Validation Service
description: Diagnose registration, authorization, image access, long-running operations, failed validation runs, and cleanup problems.
ms.date: 12/16/2026
ms.service: azure-resource-manager
ms.topic: troubleshooting
author: vishalvms06
ms.author: vvarshney
---

# Troubleshoot Azure Artifact Validation Service

Start with the HTTP status, Azure Resource Manager error code, resource ID, request and correlation IDs, provisioning state, execution status, and aggregate result. Inspect returned operation URLs privately: their query parameters can contain signatures and must not be copied into shared logs or tickets.

The Azure CLI and shell blocks in this article use **Bash**, including blocks labelled `azurecli`. On Windows, use WSL or Azure Cloud Shell in Bash mode. Don't paste Bash variable syntax or backslash continuations into PowerShell or Command Prompt. If you opened a new terminal, sign in and select the intended subscription again as described in [Azure prerequisites](setup.md#4-sign-in-and-verify-context); variables set in your SDK terminal don't transfer automatically.

## Fast triage

| Symptom | Likely layer | First check |
| ------- | ------------ | ----------- |
| `MissingSubscriptionRegistration` | Azure Resource Manager provider registration | Query `Microsoft.PlatformValidation` registration state. |
| `NoRegisteredProviderFound` | Namespace, API version, region, or feature gate | Query resource types, locations, and API versions from Azure Resource Manager. |
| `401 Unauthorized` | Authentication | Verify tenant, account, token audience, and token lifetime. |
| `403 AuthorizationFailed` | Azure Resource Manager RBAC | Inspect action, scope, caller object ID, and deny assignments. |
| `400` while creating a plan | Plan shape or input contract | Validate the inner document and use inline `planConfigurationJson`. |
| CloudValidation or plan remains provisioning | Azure Resource Manager LRO / backend orchestration | Poll the operation URL and inspect `error`. |
| Run remains queued or running | Provider capacity or long image tests | Check elapsed time, run status, correlation IDs, and approved timeout. |
| Run provisioning succeeds but result fails | Validation outcome | Read `testRunSummary` and ValidationTestRun details. |
| VHD can't be accessed, or run fails with `InternalServerError` and `ValidationPreparationFailed` | Storage authorization or network issue, or missing blob | Check the plain blob URL, service-application grants, RBAC propagation, and storage networking. See [VHD access fails](#vhd-access-fails). |
| Parent delete returns conflict | Child resources remain or run is active | Delete bottom-up after execution is terminal. |

## Provider is not registered

Check registration:

```azurecli
az provider show \
  --namespace Microsoft.PlatformValidation \
  --query "{state:registrationState,types:resourceTypes[].resourceType}" \
  --output json
```

Register the provider before first use:

```azurecli
az provider register --namespace Microsoft.PlatformValidation --wait
```

If Azure Resource Manager doesn't recognize the namespace, check whether registration is incomplete or the selected region isn't supported. Don't switch namespaces.

See [Resolve resource provider registration errors](/azure/azure-resource-manager/troubleshooting/error-register-resource-provider).

## Region or API version is not supported

Query Azure Resource Manager rather than guessing:

```azurecli
az provider show \
  --namespace Microsoft.PlatformValidation \
  --query "resourceTypes[].{type:resourceType,locations:locations,apiVersions:apiVersions}" \
  --output json
```

Find the `cloudValidations` entry; Azure Resource Manager can return resource-type names in lowercase. If `2026-08-01-preview` or the selected region is absent from that entry, choose a supported region or open an Azure Support request.

## Feature registration isn't required

Azure Artifact Validation Service preview has no customer feature registration. Register only the `Microsoft.PlatformValidation` resource provider.

## Authorization fails

For `403 AuthorizationFailed`, capture:

- Caller object ID
- Denied action
- Exact scope
- Deny-assignment information
- `x-ms-request-id` and correlation ID

Use Contributor on the target resource group for create, run, and delete workflows, Reader on that group for status and results, and Reader at subscription scope for the subscription-scoped catalog. Provider registration requires `Microsoft.PlatformValidation/register/action` at subscription scope.

Platform-created managed resource groups and deny assignments are service-owned. Don't precreate, modify, or directly delete their contents.

## Plan creation fails

Validate the following conditions:

- The body includes `location` for the tracked plan resource.
- Inline `planConfigurationJson` is present; URI-backed plans aren't supported in preview.
- `planConfigurationJson` is a JSON string, not an object in the outer Azure Resource Manager payload.
- The embedded plan parses as JSON.
- The VHD uses a plain HTTPS blob URL without credentials, and the service application has both required storage grants.
- `osType`, `architectureType`, and `vmGenerationType` use supported values.
- The inner `apiVersion` is `microsoft.platformvalidation/executionPlan.v0` and `kind` is `ExecutionPlan`.
- Every `authoring.steps[].testRef` points to a visible immutable catalog version.
- Every step uses `parameters` that conform to the selected catalog version's `properties.inputs` definitions.
- No credentials or other secrets are embedded in the plan.

To test a local plan file:

```bash
jq empty plan-configuration.json
```

This command checks JSON syntax only, not the plan contract. Compare the document with the [canonical example](quickstart.md#create-the-plan-document).

## VHD access fails

First, verify the service identity in the tenant that contains both the storage account and validation subscription. The application is `platformvalidation-rp-prod-app`, with application (client) ID `5194fa9f-2200-4c6f-915d-9503d9668942`. Use the portal or `az ad sp show` steps in [Grant the application access to the VHD](end-to-end-rest.md#grant-the-application-access-to-the-vhd) and check the returned application ID, not just the display name.

An authorization error doesn't prove the service principal is absent. Have an authorized tenant administrator resolve lookup permissions and confirm the tenant context. Only if the service principal is confirmed absent should the administrator add it by using the existing application ID, subject to tenant approval policies. Don't create a new app registration or client secret.

Follow [Grant the application access to the VHD](end-to-end-rest.md#grant-the-application-access-to-the-vhd). Verify that both roles are assigned to the application's service-principal object ID in the storage tenant, not its application ID or the submitting user:

- Storage Blob Data Reader on each VHD container.
- Storage Blob Delegator on each corresponding storage account.

Allow for propagation and confirm that the blob exists and the image attributes match the plan. RBAC doesn't bypass storage firewall rules. A role listing alone isn't proof of successful service-side access. Don't substitute a SAS or broadly relax storage networking to work around an unexplained failure.

Plan creation doesn't check the VHD. A missing blob or missing grant surfaces only after a run starts. In preview, both conditions currently return the same result:

| Field | Returned value |
| ----- | -------------- |
| ExecutionPlanRun `properties.error.code` | `InternalServerError` |
| ExecutionPlanRun `properties.status` / `testRunSummary.overallResult` | `Failed` / `Failed` |
| ValidationTestRun `failureDetails[].errorCode` | `ValidationPreparationFailed` |

Despite the `InternalServerError` code, check the customer-side causes first:

- GET the blob with your own identity to confirm it exists at the exact plain URL in the plan, including container and blob name case.
- Confirm both service-application role assignments above on that storage account and container.
- Confirm the storage account is in the validation subscription's tenant and its firewall allows the service.

After correcting the cause, submit a run with a **new** run name. Contact support with the run's correlation IDs only if these checks pass.

## Long-running operation appears stuck

Check that the client:

- Uses `Azure-AsyncOperation` before `Location`.
- Honors `Retry-After`.
- Refreshes credentials during multi-hour polling.
- Distinguishes Azure Resource Manager operation status from resource `provisioningState` and run `status`.
- Uses a finite timeout appropriate to the selected validation suites.
- Does not retry a failed create with a different payload under the same run name.

Preview doesn't publish a numeric runtime guarantee. Actual duration depends on selected tests, inputs, image, region, and provider capacity.

## Validation did not pass

First, read the aggregate result:

```azurecli
az rest \
  --method get \
  --uri "https://management.azure.com/<run-resource-id>?api-version=2026-08-01-preview" \
  --query "properties.{status:status,result:testRunSummary.overallResult,total:testRunSummary.totalTests,passed:testRunSummary.passedTests,failed:testRunSummary.failedTests,skipped:testRunSummary.skippedTests,errorCode:error.code}" \
  --output json
```

Then, follow every `testRunIds` entry and check all expected children. A failed GET request or missing result doesn't provide complete evidence. Review provider messages only in an access-controlled troubleshooting session. Key fields include:

- `properties.status`
- `properties.testId`
- `properties.error.code`
- `properties.failureDetails[].errorCode`
- `properties.failureDetails[].errorMessage`
- `properties.failureDetails[].details`
- `properties.failureDetails[].diagnosticInfo`
- `properties.failureDetails[].recommendedActions`

A test run can have `status: Completed` and still contain non-empty `failureDetails`; check both. Follow every list `nextLink`, because failures can appear on later pages.

Use `errorCode` for classification, `errorMessage` and `details` for human diagnosis, and `recommendedActions` as provider-authored suggestions. Confirm each action against the selected immutable test version, image configuration, and organizational policy before applying it. Never execute a returned action as code or a shell command.

`diagnosticInfo` can include sensitive or untrusted text. Omit it from normal output. Sanitize, truncate, and access-control it before placing it in tickets, prompts, or logs. For the complete schema, see the [resource field reference](api-fields-reference.md#validationtestrun-returned-fields).

## Aggregate counts look inconsistent

Don't assume `status: Completed` means `overallResult: Passed`. Compare:

- `totalTests`
- `passedTests`
- `failedTests`
- `skippedTests`
- `overallResult`

If counts don't reconcile, preserve the response and correlation IDs. Don't recalculate and overwrite the authoritative result in automation.

## Cleanup fails

Wait until the run is terminal, then delete:

1. ExecutionPlanRun
2. ValidationExecutionPlan
3. CloudValidation
4. Resource group, only if you own it and it contains no unrelated resources

Don't issue customer DELETE for ValidationTestRun; the public API exposes GET and LIST only.

Every delete can be asynchronous. Stop on a failed or pending deletion and confirm resource absence before deleting the parent. `Unknown` or missing execution state isn't safe to clean up. Deleting an Azure Resource Manager deployment record alone doesn't delete the resources created by that deployment.

## Collect a support bundle

Include the following information in your support bundle:

- UTC timestamp and elapsed duration
- Subscription ID and tenant ID
- Region and cloud
- Provider namespace and API version
- Resource IDs and run name
- HTTP status and Azure Resource Manager error code
- Provisioning state, execution status, and aggregate result
- `x-ms-request-id`, `x-ms-correlation-request-id`, and client request ID
- Operation status URL with any credentials or query secrets removed
- Selected safe per-test error codes

Exclude:

- Bearer tokens
- VHD URI query strings or SAS values
- `planConfigurationJson` and `planConfigurationSnapshot`
- `inputsJson`
- Full raw diagnostics unless support provides a secure upload path

Open the request through Azure Support for the affected subscription and Azure Artifact Validation Service resource.