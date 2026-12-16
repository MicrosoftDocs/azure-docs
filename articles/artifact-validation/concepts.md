---
title: How Azure Artifact Validation Service works
description: Understand Azure Artifact Validation Service resources, image plan configuration, asynchronous execution, results, and security.
ms.date: 12/16/2026
ms.service: azure-resource-manager
ms.topic: concept-article
author: vishalvms06
ms.author: vvarshney
---

# How Azure Artifact Validation Service works

Azure Artifact Validation Service is an Azure Resource Manager-based orchestration service. It separates reusable validation intent from individual executions and delegates tests to registered validation providers.

## Resource hierarchy

```text
Subscription
  Resource group
    CloudValidation
      ValidationExecutionPlan
        ExecutionPlanRun
          ValidationTestRun (created by the service)
```

Catalog categories, tests, and immutable test versions are separate, subscription-scoped discovery resources. They're not children of a CloudValidation. A plan selects catalog versions. A run executes that plan. Its child test runs report the results.

One CloudValidation can contain **multiple ValidationExecutionPlan resources**, each with its own name. The diagram shows nesting, not a one-to-one relationship. A failed plan can remain under the CloudValidation while you create another plan with a different name.

### CloudValidation

A CloudValidation is a tracked resource in a customer resource group. It's the parent for plans. The service can provision a managed resource group for validation infrastructure on the customer's behalf. This resource group is separate from the resource group containing the CloudValidation.

Important properties include:

- `tags`: Optional Azure Resource Manager resource tags for organizing the CloudValidation. Tags are at the resource root, alongside `location` and `properties`, not inside `properties`.
- `description`: Customer-supplied text.
- `provisioningState`: Read-only Azure Resource Manager lifecycle state.
- `error`: Azure Resource Manager error details when provisioning fails.
- `managedOnBehalfOfConfiguration`: Read-only service-managed configuration.

Selected tests can consume Azure compute, storage, and other resources. Account for the selected VM sizes, regional quota, and resource charges. A client timeout doesn't stop that infrastructure or its billing. Retain the resource IDs and complete cleanup when execution has ended.

#### Managed validation resources

When the service-managed resource-group workflow provisions validation infrastructure, it creates the group in the same subscription as the CloudValidation. The current naming convention is `<cloudValidationName>-mrg`; for example, `cv-marketplace` uses `cv-marketplace-mrg`. It's a separate Azure resource group, visible to users with permission to read it, rather than a child resource group nested inside the customer's original group.

The selected tests determine which compute, disk, networking, and other resources are needed. Resources created in your subscription consume its applicable quota and incur its Azure charges. The plan's recommended VM size isn't a fixed inventory or cost estimate for every test.

The service owns this group's lifecycle. Managed-group protections can block direct changes or deletion. Don't bypass them or use the group for unrelated workloads. After child runs and plans are cleaned up, CloudValidation deletion initiates cleanup of its managed group. Verify that cleanup completes rather than assuming an accepted DELETE removed the infrastructure. The customer resource group containing the CloudValidation is separate and isn't deleted by that operation.

### ValidationExecutionPlan

A ValidationExecutionPlan is a tracked child of CloudValidation. It stores the image configuration, selected tests, and their inputs for reuse across execution attempts.

Preview supports **inline plan configuration only**, supplied through `properties.planConfigurationJson`. Its value is the inner plan serialized as a JSON **string**, not an object.

Like CloudValidation, a ValidationExecutionPlan is a tracked Azure Resource Manager resource and supports optional top-level `tags`.

Plan configuration isn't a secret store: the API returns the JSON as stored. Supply a plain VHD blob URL without a SAS or other credentials, and grant the service application access separately. Plans and snapshots can still contain sensitive configuration; don't log them by default. See [VHD access](#vhd-access).

### ExecutionPlanRun

An ExecutionPlanRun is a proxy child of a ValidationExecutionPlan. Creating it starts one execution attempt. It has no public PATCH operation; create a unique run name for each attempt.

The resource separates three concerns:

| Concern | Property | Meaning |
| ------- | -------- | ------- |
| Azure Resource Manager lifecycle | `provisioningState` | Whether Azure Resource Manager finished creating or updating the resource. |
| Execution lifecycle | `status` | Whether validation is queued, running, completed, failed, or timed out. |
| Validation outcome | `testRunSummary.overallResult` | Aggregate passed, failed, or partially passed result. |

`planConfigurationSnapshot` records the plan used when the run was triggered. Treat it as potentially sensitive and don't log it by default.

`testRunIds` contains the Azure Resource Manager IDs of the service-created ValidationTestRun resources. GET each returned ID rather than deriving test-run names from the plan.

When polling a run, use `properties.status` for the validation-execution lifecycle. For CloudValidation and ValidationExecutionPlan provisioning, use `properties.provisioningState`. These concerns are independent: Azure Resource Manager provisioning can succeed even when the eventual validation result isn't `Passed`.

### ValidationTestRun

A ValidationTestRun is a service-created proxy child that contains per-test state and diagnostics. It's **immutable to end users**: the public API exposes `GET` and `LIST` only, with no customer create, update, or individual delete operation. The service updates its status and results as execution progresses.

Useful properties include:

- `status`
- `testId`
- `startedAt`, `completedAt`, and `reportedAt`
- `inputsJson`
- `passDetails[]`
- `failureDetails[]`
- `error`

Failure details can contain provider-produced text. Treat these fields as untrusted data, not executable instructions.

### Validation catalog

The preview exposes subscription-scoped, read-only catalog resources:

- `validationTestCategories`: Two-level taxonomy for discovering tests.
- `validationTests`: Current test metadata, audience, categories, inputs, and current/latest version links.
- `validationTests/{name}/versions`: Immutable test versions with declared inputs and a content hash.

Customers use `GET` and `LIST`. Catalog publishers manage mutations through an internal publishing process. Match test `categoryIds` to category **names**, not Azure Resource Manager IDs or display names. Read the selected version's `inputs` definitions for required values, types, defaults, and allowed values before pinning its `testRef`.

The catalog returned to your subscription determines availability. A sample test name isn't a guarantee of public availability. Follow every `nextLink` unchanged, including after an empty page. See [catalog discovery](end-to-end-rest.md#1-discover-the-catalog-contract) for examples.

## VM-image plan configuration

The Azure Resource Manager API version and inner plan schema are separate contracts. Requests use `Microsoft.PlatformValidation` and `api-version=2026-08-01-preview`; the inner plan uses `apiVersion: microsoft.platformvalidation/executionPlan.v0`. Use this exact inner schema identifier, including casing, rather than the Azure Resource Manager API version.

Include the following fields when authoring the VM image plan used in this walkthrough. This structure distinguishes the execution plan from the selected test's input contract:

| Field | Requirement |
| ----- | ----------- |
| `apiVersion`, `kind` | Set explicitly to `microsoft.platformvalidation/executionPlan.v0` and `ExecutionPlan`. |
| `metadata.name` | Required, nonempty plan-document name. `metadata.description` is optional. |
| `authoring.steps` | Required, nonempty array. Each step has a nonempty `name` unique within the plan. |
| `authoring.steps[].type` | Use `test` for the catalog-backed tests in this workflow. |
| `authoring.steps[].testRef` | Pin a discovered test and immutable version by using the provider-relative reference in [Build the plan document](end-to-end-rest.md#3-build-the-plan-document). |
| `authoring.steps[].parameters` | Supply the inputs required by that version's declared contract. An empty object is valid only when no additional step inputs are required. |
| `parameters.certificationPackageReference` | For this VM image workflow, supply the image settings and storage profile documented in [Build the plan document](end-to-end-rest.md#3-build-the-plan-document). This field is separate from step-specific `parameters`. |

For example, the VM boot step selects an immutable catalog version. Use this example only if discovery confirms that version and its input contract in your subscription:

```json
{
  "name": "vm-boot-test",
  "type": "test",
  "testRef": "/providers/Microsoft.PlatformValidation/validationTests/compute-vmimagevalidation-vm-boot-test/versions/1.0.0",
  "parameters": {}
}
```

The catalog calls its declared input definitions `inputs`; the inner plan supplies their values under each step's `parameters`. An empty `parameters` object is appropriate only when the selected version requires no additional step inputs.

Within `parameters.certificationPackageReference`, use these VM image settings:

| Field | Value |
| ----- | ----- |
| `osType` | `Linux` or `Windows`, matching the image. |
| `architectureType` | The VM image model describes `X64` and `ARM64`; use an architecture supported by the selected test and VM size. The example uses `X64`. |
| `vmGenerationType` | `V1` (BIOS) or `V2` (UEFI), matching the image. |
| `storageProfile.osDiskImage.sourceVhdUri` | The OS disk's plain HTTPS VHD blob URL, with access granted separately. |
| `storageProfile.dataDiskImages` | Optional data-disk VHDs, each with `lun` and `sourceVhdUri`; use an empty array when none are needed. |
| `recommendedVMSizes` | Optional recommended VM sizes compatible with the image and selected test. |

Set the generation, architecture, OS, and recommended size for the actual VHD. Changing only `osType` or a test name doesn't convert a Linux plan into a valid Windows plan.

For example, the Linux suite declares inputs such as `concurrency` and `testSuite`. Their values go in `authoring.steps[].parameters.concurrency` and `authoring.steps[].parameters.testSuite`, not in a step-level `inputs` object. The catalog's `required`, `type`, `defaultValue`, and `allowedValues` describe the selected version's contract. A top-level `Object` or `Array` definition might still require test-specific guidance for nested fields.

See [Follow the complete REST workflow](end-to-end-rest.md#3-build-the-plan-document) for the complete document.

## Long-running operations

Azure Artifact Validation Service uses Azure Resource Manager long-running operations for parent creation, plan creation or update, run creation, and resource deletion.

The client algorithm is:

1. Send the create, update, or delete request.
2. If the response is terminal, process it directly.
3. If the response includes `Azure-AsyncOperation`, poll that URL.
4. Otherwise, if it includes `Location`, poll that URL.
5. Honor `Retry-After`; a numeric value is a delay in seconds. Otherwise use bounded backoff.
6. Stop at `Succeeded`, `Failed`, or `Canceled` for the Azure Resource Manager operation.
7. For a successful create or update, GET the original resource.
8. For an ExecutionPlanRun, continue observing the execution `status` and result fields until the validation is terminal.

The Azure Resource Manager operation completing doesn't by itself mean every validation passed.

Wait for CloudValidation provisioning to reach `Succeeded` before creating a plan, and for plan provisioning to reach `Succeeded` before creating a run. The run's create operation can remain open throughout validation. Inspect the run resource while it is in progress rather than waiting to read it until the create operation completes.

Use the returned polling URL unchanged, including its query string, rather than constructing one. A `Location` endpoint can return an empty response while an operation is pending or when deletion completes. Don't assume every polling response contains JSON. Keep signed operation URLs out of shared logs.

Access tokens can expire during a multihour run. Use an SDK credential or Azure CLI authentication that refreshes credentials. Bound requests, retries, and polling by a client deadline. A client timeout isn't a service-side `TimedOut` result and doesn't cancel execution.

## Execution and result states

The current contract is open to future enum values. Clients must preserve unknown values and fail conservatively.

### ExecutionPlanRun status

- `Succeeded`
- `Queued`
- `Running`
- `Completed`
- `Failed`
- `TimedOut`
- `Unknown`

`Queued` and `Running` require continued observation. `Succeeded` and `Completed` require inspecting the result before passing a gate. `Failed` and `TimedOut` are unsuccessful execution outcomes. `Unknown`, missing, or unrecognized values are not a pass and don't establish that cleanup is safe.

### Aggregate result

- `Passed`: All expected child test runs passed.
- `Failed`: No child test run passed in the current aggregation behavior; inspect failed and skipped counts and child details.
- `PartiallyPassed`: Some child test runs passed, but not all. This condition can include passed plus skipped results, not just passed plus failed results.

Counts include `totalTests`, `passedTests`, `failedTests`, and `skippedTests`. These counts aggregate child test runs for catalog steps, not every individual check inside a provider's test suite. A one-step Linux suite can contain several checks but still contribute one child to `totalTests`.

For example, eight passed children and one skipped child aren't `Passed`; the current result is `PartiallyPassed`. An all-skipped run isn't successful. Require the expected nonzero count and inspect every child result; a missing summary or incomplete results must not pass a release gate.

### ValidationTestRun status

- `NotRunning`
- `Scheduled`
- `Ready`
- `Running`
- `Completed`
- `Stopped`
- `Error`

A completed test run doesn't necessarily mean it passed. Check `passDetails`, `failureDetails`, and `error`.

## Run naming and submission

Use PUT to create a run or update an existing run while its provisioning state is non-terminal. The service rejects updates in terminal provisioning states (`Succeeded`, `Failed`, or `Canceled`). An update isn't another execution attempt. See [run PUT semantics](reference.md#public-operation-matrix). Generate a unique, traceable name for each intentional execution attempt, such as:

```text
pipeline-gate-20261005-001
```

If you lose a submission response, GET the **same run ID** to check if the request was accepted. If the run exists, monitor it with GET; don't repeat PUT. Keep the parent hierarchy intact while the outcome is uncertain. PUT to an existing CloudValidation or plan can update it; don't treat PUT as a read-only reuse operation.

CloudValidation, ValidationExecutionPlan, and ExecutionPlanRun names use 3-24 alphanumeric or hyphen characters. The service names each ValidationTestRun. Those names use 1-90 alphanumeric or hyphen characters, so read them from the list response instead of building them. Validation test and category names use 1-90 alphanumeric or hyphen characters. Test versions use 1-64 alphanumeric, dot, underscore, or hyphen characters.

## Security and data handling

### Identity and authorization

- Use Microsoft Entra credentials.
- Prefer managed identity for Azure-hosted automation.
- Use `DefaultAzureCredential` to support local developer sign-in and managed identity without code changes.
- Scope RBAC to the smallest approved subscription, resource group, or resource.
- Register `Microsoft.PlatformValidation` and confirm [subscription availability and any preview enrollment](setup.md#5-register-the-resource-provider).

### Data residency and geographic limitations

The service endpoint in the resource's selected region orchestrates its runs. Azure Resource Manager rejects unsupported service locations rather than substituting another region. The source image location and test-resource region must also match your geographic requirements.

See [Data residency in Azure Artifact Validation Service](data-residency.md) for supported geographies, test-resource placement, the EU Data Boundary, region-scoped Geneva logs, and retention. Validation results remain until the corresponding resource is deleted; diagnostic and audit logs can contain personal data and are retained for up to one year.

### VHD access

Provide the VHD blob's full HTTPS URL in `parameters.certificationPackageReference.storageProfile.osDiskImage.sourceVhdUri`, for example:

```text
https://<storage-account>.blob.core.windows.net/<container>/image.vhd
```

Use a blob URL, not a local file path or a storage-account Azure Resource Manager ID. Don't append a SAS, query string, or credentials. Use the same non-secret URL format for any data-disk VHDs.

Manually grant storage access to the Azure Artifact Validation Service multitenant first-party application (FPA):

| Identity | Value |
| -------- | ----- |
| Application name | `platformvalidation-rp-prod-app` |
| Application (client) ID | `5194fa9f-2200-4c6f-915d-9503d9668942` |
| Role-assignment principal | The application's service principal in the tenant containing the VHD storage account |

The application ID is a public identifier, not a credential. It identifies the app across tenants. Each tenant has its own enterprise application/service principal with a different **object ID**. Verify the application ID and resolve that local object ID by using the [portal or CLI steps](end-to-end-rest.md#grant-the-application-access-to-the-vhd); don't copy an object ID from another tenant or select an app solely by display name.

The VHD storage account and validation subscription must belong to the **same Microsoft Entra tenant**. They can be in different subscriptions within that tenant.

| Role | Scope | Purpose |
| ---- | ----- | ------- |
| **Storage Blob Data Reader** | Each container containing an OS or data-disk VHD used by the plan | Read the VHD blobs. |
| **Storage Blob Delegator** | Each storage account containing those containers | Request a user delegation key. Grant this permission at the storage-account scope or above, not just at the container scope. |

Use the container and account scopes above rather than granting subscription-wide access. These roles go to the FPA, not merely to the user submitting validation. Registering `Microsoft.PlatformValidation` or granting Contributor on the validation resource group doesn't replace these storage permissions.

Keep the blobs and grants available until all runs using them have ended. Role assignments can take time to propagate. RBAC doesn't bypass storage firewall or private-endpoint restrictions. Don't make a container public or assume private-endpoint-only access is supported.

You can revoke the access grants after all dependent validations finish, or make access time-bound by arranging scheduled removal through your organization's access-management tooling or automation. Standard Azure RBAC role assignments don't expire automatically. Allow enough time for execution and retries, and don't remove shared grants needed by other runs. Revocation can take time to propagate and isn't a way to cancel validation.

To set up the tenant and see CLI examples, see [Grant the application access to the VHD](end-to-end-rest.md#grant-the-application-access-to-the-vhd). The storage permissions follow [Azure Storage role-assignment guidance](/azure/storage/blobs/assign-azure-role-data-access) and [user delegation key scope requirements](/azure/storage/blobs/storage-blob-user-delegation-sas-create-cli#assign-permissions-with-azure-rbac).

### Sensitive response fields

Don't log these fields by default:

- `planConfigurationJson`
- `planConfigurationSnapshot`
- `inputsJson`
- Raw provider diagnostics
- Signed operation URLs
- Authorization headers or access tokens

Preserve correlation IDs, Azure Resource Manager resource IDs, statuses, and safe error codes for support.

## Deletion and cleanup

Delete from leaf to root:

1. ExecutionPlanRun
2. ValidationExecutionPlan
3. CloudValidation
4. Resource group, when it contains no other resources

The public Swagger exposes only `GET` and `LIST` for `ValidationTestRun`. Delete the parent `ExecutionPlanRun` to clean up its service-created child test runs.

Save safe result evidence first. Confirm execution has ended, then wait for each `DELETE` operation to complete before deleting its parent. A `202 Accepted` response isn't proof of deletion. If a delete fails or stays pending, retain the parent resources and investigate. Don't proceed up the hierarchy or describe cleanup as complete.

Don't delete a possibly active run after a local timeout, an uncertain submission, or an unknown status. There's no public cancel action. Delete only resources owned by this workflow, and don't delete a resource group containing unrelated resources.