---
title: Azure Artifact Validation Service preview FAQ
description: Frequently asked questions about Azure Artifact Validation Service, VM-image support, SDKs, results, security, and preview limitations.
ms.date: 12/16/2026
ms.service: azure-resource-manager
ms.topic: faq
ms.custom: references_regions
author: vishalvms06
ms.author: vvarshney
---

# Azure Artifact Validation Service preview FAQ

<a id="azure-artifact-validation-service-public-preview-faq"></a>

Find answers to common questions about Azure Artifact Validation Service preview, including supported images and regions, setup, SDKs, validation results, security, and service limitations.

## Which resource provider does the service use?

The customer-facing product name is **Azure Artifact Validation Service**. Its Azure Resource Manager resource provider namespace remains `Microsoft.PlatformValidation`. Use that namespace in provider registration, REST requests, ARM templates, and SDK integrations.

<a id="what-can-i-validate-in-public-preview"></a>

## What can I validate in preview?

Discover the tests available to your subscription and pin an immutable version with inputs matching your image. The [end-to-end example](end-to-end-rest.md) shows a Linux fixed VHD and a single VM-boot test. Linux multi-test and Windows plans follow the same resource lifecycle, but need their own compatible image and test inputs. A sample payload doesn't establish that every referenced test is available in preview.

Azure Compute Gallery, Marketplace, and other non-VHD image sources aren't part of preview.

## Which regions are supported?

Azure Artifact Validation Service preview is available in Australia East, Central US, Japan East, North Central US, South Central US, and Sweden Central. Confirm resource-type and region availability in your subscription in [Prerequisites](setup.md). It's not available in Azure Government, Azure operated by 21Vianet, or other sovereign clouds.

## Does resource location guarantee data residency?

Resource location selects the regional service endpoint that orchestrates validation; it doesn't select every provider's test-resource region or move your source image. Align all three locations with your requirements. Sweden Central validation resources store and process customer content, configuration, and results in the EU. Service diagnostics use region-scoped Geneva storage, and audit logs can contain personal data. See [Data residency](data-residency.md).

## Which API version should I use?

The REST examples target `2026-08-01-preview`. Verify that version is advertised for every required resource type in your subscription as described in [provider registration](setup.md#5-register-the-resource-provider).

## Do I need to register the provider or a feature?

Register `Microsoft.PlatformValidation` in each subscription before first use. Confirm any required preview enrollment with Azure Support for the target subscription; provider registration alone doesn't establish access.

```azurecli
az provider register --namespace Microsoft.PlatformValidation --subscription "<subscription-id>" --wait
az provider show --namespace Microsoft.PlatformValidation --subscription "<subscription-id>" --query registrationState --output tsv
```

Confirm the state is `Registered` before creating validation resources.

<a id="is-separate-enrollment-or-allowlisting-required"></a>

## Is separate enrollment or allow listing required?

Confirm enrollment requirements for your target subscription rather than assuming the preview is ungated. Register the resource provider, configure RBAC, and verify resource-type/version visibility and catalog access as described in [Prerequisites](setup.md). If blocked, collect the evidence described in [How do I get support?](#how-do-i-get-support); don't substitute a private namespace or register a legacy feature from an internal example.

## Is Microsoft Defender for Cloud required?

Not as a generic Azure Artifact Validation Service prerequisite. Malware and vulnerability validation tests can declare Defender-backed dependencies with separate permissions and cost implications. Enable Defender only when the immutable public test contract and onboarding guidance explicitly require it.

## Is there a .NET SDK?

Yes. The preview management package [`Azure.ResourceManager.PlatformValidation` version `1.0.0-beta.1`](https://www.nuget.org/packages/Azure.ResourceManager.PlatformValidation/1.0.0-beta.1) is available on NuGet. See [SDK documentation and API reference](sdk-overview.md#sdk-documentation-and-api-reference) for generated types and package guidance.

## Is there a Python SDK?

Yes. Use [`azure-mgmt-platformvalidation==1.0.0b1`](https://pypi.org/project/azure-mgmt-platformvalidation/1.0.0b1). See [SDK documentation and API reference](sdk-overview.md#sdk-documentation-and-api-reference) for `PlatformValidationMgmtClient` and package guidance.

JavaScript/TypeScript, Java, and Go preview packages are also released. See [Choose an Azure Artifact Validation Service SDK](sdk-overview.md) for exact versions and generated API references.

## Can I use Bicep now?

Bicep isn't a supported preview path because Azure Artifact Validation Service resource types aren't published in the Bicep type registry. Use the [inline Azure Resource Manager REST workflow](end-to-end-rest.md).

## Is an ExecutionPlanRun mutable?

The PUT method creates or updates a run. The API accepts updates while `properties.provisioningState` is non-terminal and rejects updates in `Succeeded`, `Failed`, or `Canceled` provisioning states. There's no public PATCH method. This behavior is separate from execution `properties.status`. For more information, see [run PUT semantics](reference.md#public-operation-matrix).

Use a unique run name for each intentional execution attempt. The documented workflow uses new run names rather than exercising PUT updates. After an uncertain submission, GET the same run ID to reconcile and resume monitoring instead of repeating PUT.

Even after cleanup, use a fresh name for the next execution rather than relying on name reuse. Keep the previous run ID with its result evidence so attempts remain distinguishable.

## Can I cancel a run?

No public cancel action is defined. Resource deletion isn't documented as run cancellation. Use a finite timeout and open an Azure Support request for a stuck operation.

## What should I do when my pipeline times out?

A local timeout means the client stopped waiting, not that the service stopped executing. Save the run ID, request/correlation IDs, last observed state, and timestamps; GET that run again to resume observation. Don't delete its parents, revoke image access while it might still be needed, or start another run solely because the client timed out.

If the submission response was lost, reconcile with GET by using the same run ID. `Unknown`, missing state, and unsuccessful GET requests don't prove the run is absent or finished. Use [Troubleshooting](troubleshoot.md#collect-a-support-bundle) if the state can't be established.

## How long does validation take?

It depends on the pinned tests, selected inputs, image, region, and provider capacity. Preview doesn't publish a numeric runtime guarantee. The catalog schema doesn't define a duration estimate. Consult the selected test's guidance rather than assuming every test provides one.

For illustrative preview observations and their measurement limitations, see [Observed validation durations](reference.md#observed-validation-durations). Don't use those estimates as timeout limits.

Bound individual requests and polling, refresh credentials during long runs, and allow time for result collection and cleanup separately.

<a id="what-does-a-successful-arm-deployment-mean"></a>

## What does a successful Azure Resource Manager deployment mean?

It means resource provisioning completed. It doesn't necessarily mean the image passed validation. Read:

- `properties.status`
- `properties.testRunSummary.overallResult`
- `properties.testRunIds`, then GET each returned ValidationTestRun ID for its details

## Which aggregate result values should I expect?

The public `2026-08-01-preview` Swagger defines:

- `Passed`
- `Failed`
- `PartiallyPassed`

Older designs used `Pass`, `Fail`, and `PartialPass`. Don't use those values with the current contract.

Check the counts and per-test details too. In the current aggregation, a mix of passed and skipped children is `PartiallyPassed`, and an all-skipped run isn't a pass. Missing results or an unexpected zero total must not pass a release gate.

## Does totalTests count every check inside a test suite?

No. The run summary counts child test runs for catalog steps. One Linux suite can execute several checks within one ValidationTestRun. Use that child's `passDetails` and `failureDetails` to inspect individual checks. `status: Completed` means the child finished, not that every check passed.

## How do I find the detailed test results?

GET the ExecutionPlanRun and follow every Azure Resource Manager ID in `properties.testRunIds`. You can also LIST its `validationTestRuns` and follow every `nextLink`, including after an empty page. Don't invent child names. A failed result request or an unread page means evidence is incomplete, not that there were zero failed tests.

## Where are test names, inputs, and error codes defined?

Read the selected immutable catalog version's `inputs`, including types, required flags, defaults, and allowed values. Suite-specific check names and diagnostics come from that test's contract and guidance, not from the generic Azure Artifact Validation Service resource schema. Changing only a test name or version while retaining another test's inputs can fail validation.

Keep safe error codes for support. Provider messages and recommended actions can contain sensitive data. Review them in a restricted environment rather than printing raw responses in build logs.

## What do the two Linux checks in the example do?

The example selects two named LISA checks. Their upstream descriptions provide the following context. The selected catalog version and its provider guidance remain authoritative for the version actually executed.

| Check | What the upstream LISA check exercises |
| ----- | ------------------------------------- |
| [`smoke_test`](https://github.com/microsoft/lisa/blob/58a033a25e00167d39fdff9567b56fae0a9a5dbd/lisa/microsoft/testsuites/core/provisioning.py) | Basic VM reachability over TCP/SSH, reboot behavior, and investigation of kernel-panic failures. |
| [`validate_netvsc_reload`](https://github.com/microsoft/lisa/blob/58a033a25e00167d39fdff9567b56fae0a9a5dbd/lisa/microsoft/testsuites/network/netinterface.py) | Repeated unloading and loading of the synthetic network driver (`hv_netvsc`). The upstream check skips when that driver is built into the kernel rather than loadable as a module. |

These checks aren't a complete list of valid `testNames`, nor do they guarantee that every check applies to every image. Use the supported check names for the pinned Linux suite version. A skipped check isn't a passing check.

If a result contains `LISA_VALIDATION_FAILED`, treat it as a provider diagnostic code, not an Azure Resource Manager provisioning state or a diagnosis of a particular image defect. To identify the failed check and remediation, inspect the affected child's failure details and the provider's guidance. The generic Azure Resource Manager schema doesn't define a complete provider error-code catalog.

## Is a validation result a certification?

No. The preview exposes validation results. It doesn't issue a certificate, compliance decision, release approval, Marketplace badge, or downloadable certification report.

## Can I author a plan with a validation category?

Not in the documented workflow. Categories are for discovery. Author plans with versioned `authoring.steps[].testRef` values and test-specific `parameters` that match the selected version's declared `inputs`. Use category names in `properties.categoryIds` for category membership, not category Azure Resource Manager IDs.

## Which API version belongs inside the plan?

The inner plan schema and Azure Resource Manager API are independently versioned. Set `apiVersion` to exactly `microsoft.platformvalidation/executionPlan.v0` inside the serialized plan, with `kind: ExecutionPlan` and step `parameters`. Azure Resource Manager URLs and catalog references use `Microsoft.PlatformValidation`, with REST API version `2026-08-01-preview`. The inner schema update doesn't change the Azure Resource Manager API version, plan kind, or parameter names.

## Can I list the validation test catalog?

Yes. The `2026-08-01-preview` version provides subscription-scoped GET and LIST APIs for validation tests, immutable versions, and categories. Customers consume these resources as read-only; publishers use an internal publishing process.

The catalog LIST APIs accept `$filter`, but not every OData expression or returned property is filterable. In particular, don't use `audience eq 'Public'`; use the supported name and category predicates illustrated in [catalog discovery](end-to-end-rest.md#1-discover-the-catalog-contract). Follow returned `nextLink` URLs without changing their query parameters.

## How does the service access my VHD?

Supply the VHD's plain HTTPS blob URL without a SAS, query string, or credentials in `parameters.certificationPackageReference.storageProfile.osDiskImage.sourceVhdUri`. Grant the service application's storage-tenant service principal **Storage Blob Data Reader** on each VHD container and **Storage Blob Delegator** on each corresponding storage account. Follow [Grant the application access to the VHD](end-to-end-rest.md#grant-the-application-access-to-the-vhd) for the application identity and scoped commands.

The service application is `platformvalidation-rp-prod-app`, with application (client) ID `5194fa9f-2200-4c6f-915d-9503d9668942`. Verify this application ID and resolve its tenant-local service-principal object ID before granting access. The storage account and validation subscription must belong to the same Microsoft Entra tenant; their subscription IDs can differ.

For the inline REST examples, enter the plain URL as `PLATFORM_VALIDATION_VHD_URI`; the JSON serialization command inserts it into the plan. Storage grants require separate, authorized administration, not a new app registration or client secret. An authorization error when looking up the enterprise application doesn't establish that it is absent; have an authorized tenant administrator resolve the error before continuing.

Keep the image and grants available throughout validation, including delays and retries. Storage firewall rules must also permit the required service access; RBAC doesn't bypass network restrictions. See [VHD preparation](setup.md#9-prepare-the-vhd) for image compatibility and access requirements.

## Do I need to generate or renew a VHD SAS?

No. The documented workflow uses a plain VHD URL with service-application grants configured separately. Don't put a customer-generated SAS, storage account key, application secret, or Azure Resource Manager access token in the plan.

Use a plain HTTPS VHD URL without SAS, query strings, userinfo, or fragments. Don't generate or renew a SAS to bypass missing service access. For an older SAS-bearing plan, removing the token from local settings doesn't remove it from the stored plan or run snapshot. A description-only PATCH doesn't change the VHD URL. See [VHD URL compatibility](setup.md#sdk-walkthrough-compatibility).

## Can I revoke access or make it time-bound?

After all dependent runs finish, remove only the separately created storage grants that are no longer needed. Standard Azure RBAC role assignments don't expire automatically; arrange scheduled removal through your organization's access-management tooling if time-bound access is required. Deleting validation resources doesn't revoke these grants or delete the source VHD.

Allow time for validation, retries, and delays. Don't revoke access just because your pipeline timed out, or remove shared grants still needed by other runs. Revocation can take time to propagate and doesn't cancel execution. See [Limit and revoke access](end-to-end-rest.md#limit-and-revoke-access).

## How do I supply the plan configuration?

Preview supports inline JSON in `properties.planConfigurationJson` only. Serialize the inner plan as a JSON string inside the Azure Resource Manager request body. The VHD blob URL inside the plan points to the image, not to the plan document itself.

## Is my plan configuration returned by the API?

Yes. A plan GET returns the stored inline JSON, and an ExecutionPlanRun can contain `planConfigurationSnapshot`. The configuration isn't a secret store: use a plain VHD URL and grant access separately. If you or another caller submitted a SAS or other credential, don't assume the API redacts it or that deleting local files removes the stored plan or snapshot. Restrict resource-read access and avoid dumping full plans, snapshots, or responses into logs, tickets, or release evidence even when they contain no credentials.

## What data should I log?

Log safe operational evidence:

- Resource IDs
- Status and result values
- Counts
- Error codes
- Request and correlation IDs
- Timing and region

Don't log access tokens, VHD query strings, signed operation URLs, plan configuration, inputs, or raw diagnostics by default.

## Can I delete ValidationTestRun resources?

No. ValidationTestRuns are immutable to end users. The public Swagger exposes GET and LIST only, while the service updates their execution state and results. After confirming execution has ended and saving results, delete the parent ExecutionPlanRun. Wait for its deletion to complete before deleting the plan, and then the CloudValidation. A pending or failed child deletion isn't permission to delete its parent. Keep resources whose state is uncertain and don't delete shared resources.

## What happens to the resource group used by validation?

The customer resource group containing the CloudValidation is distinct from its service-managed validation group. In the managed-group workflow, the service creates `<cloudValidationName>-mrg` in the same subscription, such as `cv-marketplace-mrg`. It also creates a `Microsoft.Resources/moboBrokers` resource named `<cloudValidationName>-mobobroker` in the customer resource group, next to the CloudValidation. Users with resource-group read permission can see both. Write operations by the Azure Artifact Validation Service application (`platformvalidation-rp-prod-app`) on the CloudValidation and its children also appear in the customer's activity log. These operations are service status updates, not customer requests. `managedOnBehalfOfConfiguration` is read-only service-managed configuration, not a setting to fill in from an example.

Selected tests can use billable Azure resources and regional quota in that subscription. The resource inventory depends on the tests. Don't directly alter or delete service-managed resources. After runs and plans are removed, delete the CloudValidation to initiate managed-group cleanup, and verify completion. A client timeout doesn't perform cleanup. See [Managed validation resources](concepts.md#managed-validation-resources) and [Deletion and cleanup](concepts.md#deletion-and-cleanup).

## What are the quotas, retention, pricing, and SLA?

The service keeps validation results until you delete the corresponding validation resource. The service removes temporary test resources and image copies that it creates for a run after the run finishes. The validation-resource hierarchy and managed group have a separate cleanup lifecycle. The service retains diagnostic logs, including audit logs that can contain personal data, for up to one year in region-scoped Geneva storage. See [Data retention and deletion](data-residency.md#data-retention-and-deletion).

The service doesn't publish numeric service-limit guarantees for preview. Azure Artifact Validation Service doesn't have an SLA or production-availability commitment. Preview is subject to the [Supplemental Terms of Use for Microsoft Azure Previews](https://azure.microsoft.com/support/legal/preview-supplemental-terms/). You're responsible for charges from Azure resources that selected validations use.

## How do I get support?

Open an Azure Support request for the affected subscription and Azure Artifact Validation Service resource. Include the safe support bundle described in [Troubleshooting](troubleshoot.md#collect-a-support-bundle).

If registration or catalog discovery fails before a validation resource exists, include the subscription, region, operation, timestamp, error code, and request/correlation IDs instead. Don't attach raw plans, snapshots, SAS values, or access tokens.