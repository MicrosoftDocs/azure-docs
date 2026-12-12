---
title: Virtual machine image publisher lifecycle
titleSuffix: Azure Artifact Validation Service
description: Prepare, validate, investigate, and rerun a VHD-backed virtual machine (VM) image with Azure Artifact Validation Service, including safe release evidence and cleanup.
ms.date: 11/16/2026
ms.service: azure-resource-manager
ms.topic: tutorial
author: vishalvms06
ms.author: vvarshney
---

# Virtual machine (VM) image publisher lifecycle

<a id="vm-image-publisher-lifecycle"></a>

This article connects the complete VM image publisher journey: prepare the Azure environment and VHD, select tests, create a reusable plan, run validation, interpret results, investigate failures, preserve safe release evidence, rerun after corrections, and clean up.

Azure Artifact Validation Service reports validation evidence. It doesn't issue a certification badge or make an automatic release decision.

## 1. Confirm that the image is in scope

The inline REST example validates a fixed Linux, Generation 1 (`V1`), X64 VHD stored in Azure Blob Storage by using `compute-vmimagevalidation-vm-boot-test@1.0.0`. Discover the selected version in the target subscription and update the plan to match the image and test before creating it. The workflow doesn't detect or convert images.

Record the image attributes that must match the selected test contract and plan:

- Operating system
- Architecture, such as `X64`
- VM generation: `V1` or `V2`
- Expected data-disk layout
- Candidate VM sizes requested by the plan

This workflow doesn't support Azure Compute Gallery, Marketplace image references, or private-endpoint-only VHD sources. Signing in to the control-plane API doesn't by itself grant access to the VHD.

## 2. Prepare the subscription and identity

Complete [Prerequisites](setup.md). Before continuing, verify:

- The subscription is in the Azure public cloud.
- The resource group uses a supported Azure Artifact Validation Service region.
- `Microsoft.PlatformValidation` is registered and any required preview enrollment is confirmed.
- The caller has Contributor on the target resource group. A read-only results consumer can use Reader.
- Required compute-family quota and storage capacity are available for the plan's VM sizes and disks.
- The team understands temporary-resource cost and cleanup ownership.

Use [Verify catalog access](setup.md#11-verify-catalog-access) and the inline [catalog discovery guidance](end-to-end-rest.md#1-discover-the-catalog-contract).

## 3. Prepare secure VHD access

For VM-image validation, upload the matching fixed VHD to Azure Blob Storage and use its plain HTTPS blob URL without a SAS, query string, or credentials. See [VHD preparation](setup.md#9-prepare-the-vhd).

- Have an authorized administrator grant the service application's storage-tenant service principal Storage Blob Data Reader on each VHD container and Storage Blob Delegator on each corresponding storage account.
- Follow [Grant the application access to the VHD](end-to-end-rest.md#grant-the-application-access-to-the-vhd) for the application identity and scoped commands; don't grant access to the wrong principal or make blobs publicly readable.
- Confirm that storage firewall rules permit the required service access.
- Retain the image and grants until all dependent runs finish. A client timeout doesn't end execution, and RBAC assignments don't expire automatically.

The plain URL is serialized inside `planConfigurationJson` as `sourceVhdUri`. Plan GET and run snapshots return the stored configuration, so it must not contain credentials. Older resources might contain previously submitted secrets. Restrict resource-read access and omit complete plans, snapshots, and raw diagnostics from normal logs and release reports.

## 4. Discover and pin the validation contract

List public catalog tests, then GET the immutable version you intend to run. Don't assume a test name, version, or input schema is available in every subscription.

Verify:

- The selected immutable version is visible in the target subscription.
- You use the immutable version ID in `testRef`.
- Required inputs, allowed values, and defaults match the planned scenario.
- You record the returned `contentHash` with the selected version for traceability.

The canonical example pins:

```text
/providers/Microsoft.PlatformValidation/validationTests/compute-vmimagevalidation-vm-boot-test/versions/1.0.0
```

See the [REST operation reference](rest-api-examples.md#get-an-immutable-test-version) for catalog operations.

## 5. Create reusable validation resources

Create the hierarchy in the following order:

1. CloudValidation
2. ValidationExecutionPlan
3. ExecutionPlanRun

The plan describes the VHD and selected immutable test versions. Keep a stable plan name for the same validation intent, but use a unique run name for every intentional execution attempt.

Use one of these paths:

- [Quickstart](quickstart.md) for the shortest first-run path
- [Complete REST workflow](end-to-end-rest.md) for inline requests and lifecycle guidance
- [Released SDK packages and generated API references](sdk-overview.md) for customer integrations

<a id="6-separate-arm-provisioning-from-validation-execution"></a>

## 6. Separate Azure Resource Manager provisioning from validation execution

Creating a resource is an Azure Resource Manager long-running operation. For the CloudValidation and plan, a successful create means the resource exists.

The ExecutionPlanRun's create operation stays open until execution ends, which can take hours, and fails if the provider fails. Don't wait on it. Send the run PUT, then poll the ExecutionPlanRun resource:

| Signal | Purpose |
| ------ | ------- |
| `provisioningState` | Azure Resource Manager resource lifecycle |
| `status` | Validation execution lifecycle |
| `testRunSummary.overallResult` | Aggregate validation outcome |

Treat `Queued` and `Running` as nonterminal. Terminal execution statuses are `Succeeded`, `Completed`, `Failed`, and `TimedOut`. A missing `status` keeps polling; `Unknown`, an unexpected status, or a failed GET requires investigation. Provisioning success alone does not establish execution completion. Then evaluate the aggregate result and every child ValidationTestRun. A finished execution isn't necessarily a passed validation.

## 7. Evaluate the result

A release gate should require successful terminal execution and provisioning, a nonzero all-pass summary with consistent counts, complete expected child evidence, and any additional organizational policy checks. A successful LIST or GET alone is not a passing release gate.

Use [Confirm the outcome](quickstart.md#confirm-the-outcome) for the complete result requirements.

Possible aggregate values are:

- `Passed`
- `Failed`
- `PartiallyPassed`

Always follow every ValidationTestRun `nextLink`, including after an empty page, and GET each ID in `properties.testRunIds`. Missing, duplicate, unread, or active children cannot pass the gate. A child can have `status: Completed` and still contain `failureDetails`.

## 8. Investigate failures by layer

Start with the layer that failed:

| Observation | Likely problem | Next action |
| ----------- | -------------- | ----------- |
| Azure Resource Manager request failed or provisioning is `Failed` | Namespace, region, RBAC, payload, or service orchestration | Use the Azure Resource Manager error code and request IDs in [Troubleshooting](troubleshoot.md) |
| Run is `TimedOut` or remains queued/running | Provider capacity, test duration, or stalled orchestration | Preserve elapsed time and correlation IDs; open Azure Support when appropriate |
| Aggregate result is `Failed` or `PartiallyPassed` | One or more selected validations didn't pass | Inspect every failed/error ValidationTestRun |
| Test run has `status: Error` | Test infrastructure or provider execution error | Inspect Azure Resource Manager `error` and structured `failureDetails` |
| Test run is `Completed` with `failureDetails` | Test executed and found validation failures | Correct the image or plan input identified by the failure |

For each failed test, review:

- `testId`
- `error.code`
- `failureDetails[].errorCode`
- `failureDetails[].errorMessage`
- `failureDetails[].details`
- `failureDetails[].recommendedActions`

Treat provider-authored messages and recommended actions as untrusted guidance. Review them against the immutable test contract and your security/release policy before applying changes. Don't execute returned text as code.

## 9. Preserve safe release evidence

Azure Artifact Validation Service doesn't expose a report-generation or certification API in preview. If your release process needs an evidence record, create one in your own system from the safe API fields listed in this section.

Preserve:

- CloudValidation, plan, run, and test-run resource IDs
- Catalog test IDs and immutable versions
- Catalog version `contentHash`
- Run name and locally recorded UTC observation timestamps
- Execution status and aggregate result/counts
- Safe error codes and reviewed remediation notes
- `x-ms-request-id`, `x-ms-correlation-request-id`, and client request ID

Don't export:

- VHD SAS URI or query string
- `planConfigurationJson` or `planConfigurationSnapshot`
- `inputsJson`
- Access tokens or authorization headers
- Raw `diagnosticInfo` without an approved secure support path

Example safe summary (set `RUN_ID` to the full Azure Resource Manager ID returned for your run):

```azurecli
az rest \
  --method get \
  --uri "https://management.azure.com$RUN_ID?api-version=2026-08-01-preview" \
  --query "{id:id,status:properties.status,provisioningState:properties.provisioningState,result:properties.testRunSummary.overallResult,total:properties.testRunSummary.totalTests,passed:properties.testRunSummary.passedTests,failed:properties.testRunSummary.failedTests,skipped:properties.testRunSummary.skippedTests,errorCode:properties.error.code}" \
  --output json > platform-validation-run-summary.json
```

## 10. Correct and rerun

When validation doesn't pass:

1. Classify the issue as environment/access, plan/input, provider infrastructure, or image/test failure.
2. Correct the VHD or plan configuration.
3. Upload a new immutable VHD or update the secured source URI as appropriate.
4. Update or replace the plan when validation intent or inputs changed.
5. Create an ExecutionPlanRun with a new name for the new attempt. PUT updates to an existing non-terminal run aren't a restart mechanism. The service rejects terminal-state updates. See [run PUT semantics](reference.md#public-operation-matrix).
6. Preserve the relationship between the old and new run names in your release record.

Don't overwrite or reinterpret the authoritative result of the earlier run.

## 11. Clean up

Wait for execution to become terminal, preserve the required safe evidence, then delete bottom-up:

1. ExecutionPlanRun
2. ValidationExecutionPlan, when it won't be reused
3. CloudValidation, when it won't be reused
4. Resource group, when it contains no unrelated resources

Don't delete ValidationTestRun directly; it's service-created and customer read-only. Don't modify or directly delete service-owned managed-resource-group contents or deny assignments.

Verify that temporary resources were removed. Validation-resource cleanup doesn't delete the source VHD or revoke storage grants; never revoke shared access needed by other runs.

Remove only separately created storage grants that are no longer needed. Standard RBAC assignments don't expire automatically.

## 12. Operationalize the workflow

For CI/CD:

- Use workload identity federation or managed identity instead of client secrets.
- Pin catalog test versions and SDK package versions.
- Refresh credentials during multi-hour polling.
- Use a finite pipeline timeout without assuming a service runtime guarantee.
- Gate on complete passing run and child evidence, not Azure Resource Manager deployment success alone.
- Retain safe correlation evidence for Azure Support.
- Test both a passing image and a controlled failure before making the validation a release gate.

Continue with [Troubleshooting](troubleshoot.md) for detailed recovery paths or the [FAQ](faq.md) for preview boundaries.