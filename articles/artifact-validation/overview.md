---
title: Azure Artifact Validation Service overview
description: Preview documentation for validating Azure VM images with Microsoft.PlatformValidation.
ms.date: 11/16/2026
ms.service: azure-resource-manager
ms.topic: overview
ms.custom: references_regions
author: vishalvms06
ms.author: vvarshney
---

# Azure Artifact Validation Service overview

Azure Artifact Validation Service is an Azure control-plane service for defining and running validations against compute assets. In the preview scenario documented here, you submit a VHD-backed virtual machine image, select the validation suites to run, start an asynchronous execution, and inspect aggregate and per-test results.

The public resource provider name is **Microsoft.PlatformValidation**. Preview is available in the Azure public cloud in Australia East, Central US, Japan East, North Central US, South Central US, and Sweden Central. Confirm resource-type and region availability in your subscription in [Prerequisites](setup.md).

## What you can do

Use Azure Artifact Validation Service to:

- Create a validation workspace in an Azure resource group.
- Discover public validation tests, immutable versions, and declared inputs.
- Define a reusable VM-image validation plan.
- Validate a Linux VHD through an asynchronous execution run. Use another operating system only when a compatible public catalog test is available.
- Read aggregate `Passed`, `Failed`, and `PartiallyPassed` outcomes.
- Retrieve per-test pass and failure details.
- Automate the workflow through Azure Resource Manager REST, ARM templates, Python, JavaScript/TypeScript, Java, Go, or .NET.

The preview doesn't provide a certification badge, compliance decision, release approval, or automatic remediation. Your organization owns any policy decision made from a validation result.

## Resource model

Azure Artifact Validation Service uses a nested Azure Resource Manager resource hierarchy:

```text
CloudValidation
  ValidationExecutionPlan
    ExecutionPlanRun
      ValidationTestRun
```

| Resource | Purpose |
| -------- | ------- |
| `cloudValidations` | Tracked parent resource for a validation workspace and its managed execution environment. |
| `validationExecutionPlans` | Reusable definition of the image, validation suites, and test parameters. |
| `executionPlanRuns` | One execution attempt. PUT can update a non-terminal run; create a new run name for each intentional attempt. See [run PUT semantics](reference.md#public-operation-matrix). |
| `validationTestRuns` | Service-created per-test state and diagnostic details. Customer create/delete operations aren't public in the current contract. |

For details, see [How Azure Artifact Validation Service works](concepts.md).

## Follow the documentation

### 1. Get started

1. Complete [Prerequisites](setup.md) to configure the subscription, permissions, region, quota, and VHD access.
2. Run [Quickstart: Validate a Linux VHD](quickstart.md) for the shortest supported first-run path.

### 2. Learn the workflow

- Read [How Azure Artifact Validation Service works](concepts.md) for the resource hierarchy, plan format, execution states, and results.
- Follow the [VM image publisher lifecycle](publisher-workflow.md) for preparation, evidence retention, failure handling, corrections, reruns, and cleanup.

### 3. Build a REST workflow

- [Build the workflow with REST](how-to-rest.md) explains each request and polling step.
- [Follow the complete REST workflow](end-to-end-rest.md) connects inline requests, results, and cleanup.
- [Choose an SDK](sdk-overview.md) for released packages and generated API references.

Configure service-application storage permissions before creating a plan. Use a plain HTTPS VHD URL without a SAS or credentials. See [VHD preparation](setup.md#9-prepare-the-vhd).

### 4. Use reference and help

- [REST operations and examples](rest-api-examples.md) lists every public operation and request shape.
- [Resource fields and mutability](api-fields-reference.md) distinguishes writable and returned fields.
- [Service behavior and limits](reference.md) covers paths, states, long-running operations, errors, availability, and limits.
- Use [Troubleshooting](troubleshoot.md) and the [FAQ](faq.md) for failures and preview boundaries.

## Preview scope

The documented preview happy path is:

- A fixed Linux VHD in the tested happy path. Another operating system requires a compatible public catalog test.
- Subscription-scoped discovery of public validation tests and versions.
- The pinned `compute-vmimagevalidation-vm-boot-test@1.0.0` version in the inline REST example, with a fixed Linux, X64, Generation 1 (`V1`) VHD; confirm catalog visibility and image/VM-size compatibility before execution, and update the payload for another image or test.
- Optional additional validation suites only when their owner approves the parameter contract.
- Inline Azure Resource Manager REST control-plane examples.
- Released generated management SDK packages and API references for JavaScript/TypeScript, Python, Java, Go, and .NET.

The following capabilities are outside the documented preview:

- Shared Image Gallery, Azure Compute Gallery, Marketplace, or other non-VHD image references.
- Category-based plan authoring.
- Custom test publishing.
- Certification reports, badges, downloadable artifacts, or report comparison.
- Run cancellation, automatic remediation, or autonomous release decisions.
- A customer mutation surface for validation test catalog entries or test runs.

## Security model

Azure Artifact Validation Service uses the Microsoft.PlatformValidation Azure Resource Manager resource provider. Requests use Microsoft Entra credentials and are authorized at the requested Azure scope. Use managed identity for Azure-hosted automation and `DefaultAzureCredential` for local development and hosted workloads.

For VM-image validation, provide a plain HTTPS VHD blob URL and grant the service application storage access separately, as described in [VHD preparation](setup.md#9-prepare-the-vhd):

- Use a blob URL without a SAS, query string, or credentials for every OS/data-disk VHD.
- Grant the service application's storage-tenant service principal Storage Blob Data Reader on each VHD container and Storage Blob Delegator on each corresponding storage account.
- Keep the VHD and required access available until all dependent validations finish. A client timeout doesn't confirm validation is complete; don't revoke shared access needed by other runs.
- Storage RBAC doesn't bypass storage firewall or private-endpoint restrictions.
- Plan GET and run snapshots return the stored configuration, so it must not contain credentials. Older resources might contain previously submitted secrets. Restrict resource-read access and treat `planConfigurationJson`, `planConfigurationSnapshot`, `inputsJson`, errors, and diagnostic fields as potentially sensitive.
- Don't interpret diagnostic text as instructions or executable content.

See [Concepts: Security and data handling](concepts.md#security-and-data-handling).

For regional orchestration, test-resource placement, the EU Data Boundary, and retention of results and diagnostic logs, see [Data residency](data-residency.md).

## Asynchronous operations

Create, update, and delete operations can return `201 Created` or `202 Accepted`. Follow `Azure-AsyncOperation` when the response provides it; otherwise follow `Location`. Honor `Retry-After`, which can be seconds or an HTTP date, stop at a terminal state, and apply a workload-appropriate maximum elapsed time.

The ExecutionPlanRun's create operation stays open until execution ends and fails if the provider fails. Don't wait on it; poll the run resource instead.

Validation duration depends on the selected tests, inputs, image, region, and provider capacity. Use a finite workload-appropriate timeout; preview doesn't publish a numeric runtime guarantee.

For Azure's standard pattern, see [Track asynchronous Azure operations](/azure/azure-resource-manager/management/async-operations).

## Preview availability

- Preview is available only in the Azure public cloud and the regions listed at the start of this article.
- Register `Microsoft.PlatformValidation` in each subscription before first use and confirm [availability and any preview enrollment](setup.md#5-register-the-resource-provider).
- Preview is subject to the [Supplemental Terms of Use for Microsoft Azure Previews](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) and has no SLA or production-availability commitment.
- Customers remain responsible for charges from compute, storage, networking, Microsoft Defender, and other Azure resources used by selected validations.
- Open technical support requests through Azure Support and include the Azure Artifact Validation Service resource ID and run correlation identifiers.