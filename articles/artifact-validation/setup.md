---
title: Azure Artifact Validation Service prerequisites
description: Prepare an Azure subscription, identity, region, image, quota, and tools before running Azure Artifact Validation Service.
ms.date: 12/16/2026
ms.service: azure-resource-manager
ms.topic: how-to
ms.custom: references_regions
author: vishalvms06
ms.author: vvarshney
---

# Azure Artifact Validation Service prerequisites

Complete these one-time and per-image checks before creating Azure Artifact Validation Service resources with `Microsoft.PlatformValidation@2026-08-01-preview`.

The documented REST workflow uses a plain HTTPS VHD URL and separately configured service-application storage access.

> [!IMPORTANT]
> **Shell selection:** All Azure CLI and shell blocks in this article use **Bash**, including blocks labelled `azurecli`. On Windows, use WSL or Azure Cloud Shell in Bash mode for these commands. Don't paste Bash `export` commands, loops, or backslash continuations into PowerShell or Command Prompt. Environment variables don't carry between shells or terminals. Sign in, select your subscription, and configure the values again in each terminal.

## 1. Check availability

Azure Artifact Validation Service preview is documented for the Azure public cloud in these regions. Confirm availability for the resource types in your subscription before proceeding:

- Australia East
- Central US
- Japan East
- North Central US
- South Central US
- Sweden Central

Azure Government, Azure operated by 21Vianet, and other sovereign clouds aren't supported in preview. Choose a service region, source image location, and test-resource region that meet your geographic requirements. Azure Resource Manager rejects unsupported service locations rather than substituting another region. See [Data residency](data-residency.md) for the EU Data Boundary, diagnostic-log handling, and retention.

## 2. Choose the subscription and region

Use an Azure public-cloud subscription and one of the supported regions. A separate nonproduction validation subscription can simplify cost, quota, RBAC, and temporary-resource isolation.

Record these values:

```bash
export AZURE_SUBSCRIPTION_ID="<subscription-id>"
export PLATFORM_VALIDATION_LOCATION="southcentralus"
export PLATFORM_VALIDATION_RESOURCE_GROUP="rg-validation"
```

Use a different supported region when required by your workload.

## 3. Install tools

Install [Azure CLI](/cli/azure/install-azure-cli) for the local sign-in, subscription, provider-registration, and verification commands in this guide. Azure-hosted SDK applications can use managed identity or workload identity without installing Azure CLI.

Verify the common tools:

```azurecli
az version
```

For the inline REST quickstart, install Bash and `jq` 1.6 or later. See [jq downloads](https://jqlang.org/download/) and [REST guidance](how-to-rest.md). The read-only Windows examples in that guide use PowerShell 7 and Azure CLI.

For SDK packages and generated API documentation, see [Choose an SDK](sdk-overview.md). Complete the Azure prerequisites before making service calls or starting a validation workload. Don't copy another customer's VHD or an internal test subscription or endpoint into your configuration.

## 4. Sign in and verify context

```azurecli
az login
az account set --subscription "$AZURE_SUBSCRIPTION_ID"
az account show \
  --query "{subscription:id, tenant:tenantId, user:user.name}" \
  --output table
```

For automation, use workload identity federation or managed identity. Don't place client secrets or bearer tokens in command lines, files, or logs.

Azure CLI supplies Microsoft Entra access tokens for Azure Resource Manager after sign-in. Subscription and resource-name environment variables are configuration, not credentials.

## 5. Register the resource provider

Register Azure Artifact Validation Service in the subscription before first use. Provider registration alone doesn't establish preview enrollment, resource-type availability, or catalog access. To confirm any required feature enrollment, contact Azure Support for the target subscription. Don't register legacy or private feature names based on internal examples.

```azurecli
az provider register \
  --namespace Microsoft.PlatformValidation \
  --wait

az provider show \
  --namespace Microsoft.PlatformValidation \
  --query "{state:registrationState, resourceTypes:resourceTypes[].resourceType}" \
  --output json
```

Provider registration requires the subscription-level `Microsoft.PlatformValidation/register/action` permission. Contributor and Owner roles include provider-registration permission. Don't depend on implicit registration by another deployment path.

The REST examples use `2026-08-01-preview`. Check `resourceTypes[].apiVersions` and `resourceTypes[].locations` in the provider response for CloudValidation, ValidationExecutionPlan, ExecutionPlanRun, ValidationTestRun, catalog tests, versions, and categories before using them. An advertised API version doesn't prove enrollment or successful access. If the required resource type or version is missing, stop and collect [support evidence](troubleshoot.md#collect-a-support-bundle) rather than substituting a version or namespace with a different contract.

<a id="6-run-the-safe-preflight"></a>

## 6. Verify dependent providers

Use the inline commands in this guide to verify authentication, provider registration, supported locations, and [catalog access](#11-verify-catalog-access). These checks don't establish VHD access, storage-network access, available quota, or successful execution.

Check dependent providers used by VM image validation:

```azurecli
for namespace in Microsoft.Resources Microsoft.Compute Microsoft.Network Microsoft.Storage; do
  az provider show \
    --namespace "$namespace" \
    --query "{namespace:namespace,state:registrationState}" \
    --output table
done
```

Register a dependent provider only if the selected catalog test requires it. Verify any preview enrollment separately as described in [provider registration](#5-register-the-resource-provider).

## 7. Confirm permissions

Grant each identity only the permissions it needs for its tasks:

| Task | Built-in role | Scope |
| ---- | ------------- | ----- |
| Register `Microsoft.PlatformValidation` | Contributor, or a custom role with `Microsoft.PlatformValidation/register/action` | Subscription |
| Create the resource group | Contributor | Subscription |
| Read the validation-test catalog | Reader | Subscription |
| Create, run, and delete Azure Artifact Validation Service resources | Contributor | Resource group |
| Read run status and results | Reader | Resource group |
| Upload the VHD | Storage Blob Data Contributor | Storage container |
| Allow the Azure Artifact Validation Service app to read VHDs | Storage Blob Data Reader | Each VHD container |
| Allow the Azure Artifact Validation Service app to obtain a user-delegation key | Storage Blob Delegator | Each corresponding storage account |

To run with the least privilege, have an administrator register the provider and create the resource group. Then, give the pipeline identity Contributor on that resource group and Reader on the subscription.

Users, service principals, and managed identities use the same Microsoft Entra authentication and Azure RBAC contract. Platform-created managed resource groups and deny assignments are service-owned. Don't modify or directly delete their contents.

The Azure Artifact Validation Service API exposes control-plane operations only. The caller's Azure Resource Manager permissions don't grant the service application access to the VHD. Assign the two service-application storage roles in the preceding table to the service application's service principal in the storage tenant, not to the caller or an application/client ID.

The service application is `platformvalidation-rp-prod-app`, with application (client) ID `5194fa9f-2200-4c6f-915d-9503d9668942`. Verify this application ID before granting access; don't resolve the application by display name alone. This is a public application identifier, not a credential.

Follow [Grant the application access to the VHD](end-to-end-rest.md#grant-the-application-access-to-the-vhd) to identify the tenant-local service principal object ID and have an authorized administrator review and apply the container/account grants. Storage grants require separate, authorized administration. Don't make the blobs publicly readable or generate a customer SAS for the plan.

### Additional setup for LISA/Linux quality tests

The VM-boot quickstart doesn't require LISA-specific setup. The LISA/Linux quality setup walkthrough isn't included here. If you select a LISA test, obtain the current test-specific onboarding and permissions requirements from the service team (or Azure Support if you don't have a direct team contact), and complete them before execution. Provider registration and VHD storage grants alone don't establish readiness for LISA tests. Don't create custom roles by guessing their permissions.

## 8. Prepare quota and test dependencies

Azure Artifact Validation Service doesn't request quota increases for you. Before starting a run:

1. Read the selected immutable `ValidationTestVersion` and its declared `inputs`.
2. Confirm the recommended VM sizes are available in the selected region.
3. Check regional compute-family vCPU quota and storage capacity needed by those tests.
4. Account for concurrency when estimating quota.
5. Confirm cost ownership and orphan-resource cleanup responsibilities.

Numeric runtime, concurrency, VHD size, request rate, and quota guarantees aren't published for preview. Confirm capacity for the VM sizes declared by the selected immutable test version before each run. For results, temporary test resources, and service diagnostic logs, see [Data retention and deletion](data-residency.md#data-retention-and-deletion).

Microsoft Defender for Cloud isn't a generic setup prerequisite in this guide. Malware and vulnerability validation tests can have Defender-backed dependencies and additional cost. Enable it only when the selected catalog test version's description requires it.

### Enable Microsoft Defender for malware and vulnerability scanning

For a selected malware or vulnerability validation test that requires Defender-backed scanning, have a subscription Owner configure **Microsoft Defender for Cloud** in the validation subscription. These subscription-level settings apply to both Windows and Linux VMs.

Follow the official setup documentation:

- [Enable Microsoft Defender for Servers - Vulnerability Assessment](/azure/defender-for-cloud/deploy-vulnerability-assessment-defender-vulnerability-management)
- [Enable Agentless Scanning for VMs](/azure/defender-for-cloud/enable-agentless-scanning-vms#enable-agentless-scanning-on-azure)

**Quick setup guide:**

Select the Defender plan based on the validation tests you want to run:

| Selected validation | Required plan |
| ------------------- | ------------- |
| Malware, with or without vulnerability validation | **Defender for Servers Plan 2** |
| Vulnerability validation only | **Defender CSPM** (Cloud Security Posture Management) or **Defender for Servers Plan 2** |

Defender CSPM supports agentless vulnerability assessment, but not agentless malware scanning.

1. In Azure Portal, open **Microsoft Defender for Cloud > Environment settings**, select the validation subscription, and open **Defender plans**. Enable the plan indicated above.
2. Open the enabled plan's **Settings & monitoring** and enable **Agentless scanning for machines**. For vulnerability validation, also ensure **Vulnerability assessment for machines** is enabled with **Microsoft Defender vulnerability management** selected. Save the settings.

> [!NOTE]
> Enabling Defender plans can incur charges for resources in the subscription. The first screenshot shows both Defender CSPM and Servers plan controls; you don't need to enable both plans. Choose the plan that supports your selected validations.

> [!NOTE]
> After enabling the Defender plan, allow **up to 24 hours** for Defender scanning to start. This time frame is the scan-start window, not an end-to-end validation completion estimate.

:::image type="content" source="images/defender-plans.png" alt-text="Screenshot of Microsoft Defender for Cloud Defender plans showing the Defender CSPM and Servers plan controls." border="true" lightbox="images/defender-plans.png":::
*Figure 1: Select the Defender plan required for your validations.*

:::image type="content" source="images/defender-scanning-settings.png" alt-text="Screenshot of Microsoft Defender for Cloud Settings and monitoring showing vulnerability assessment and agentless scanning controls." border="true" lightbox="images/defender-scanning-settings.png":::
*Figure 2: Configure vulnerability assessment settings and agentless scanning.*

## 9. Prepare the VHD

The inline VM-boot example uses a fixed **Linux Generation 1 (`V1`), X64 VHD** in an Azure Storage blob and `Standard_D4s_v3`. For another OS, architecture, VM generation, VM size, or test, update the plan to match the actual image and selected immutable test version before creating it. The workflow doesn't detect or convert images.

When you supply a plain VHD URL without a SAS signature, the VHD storage account must belong to the **same Microsoft Entra tenant as your validation subscription**. The service authenticates in that tenant to generate a user-delegation SAS. Grant the required storage permissions to the service application's service principal in that tenant. The storage and validation subscriptions can differ, but their tenants must match.

Obtain the VHD's **plain absolute HTTPS blob URL without a SAS, query string, or credentials** from the image owner. Set it as `PLATFORM_VALIDATION_VHD_URI` for the inline REST examples. The plan stores it in `parameters.certificationPackageReference.storageProfile.osDiskImage.sourceVhdUri`. Verify:

- The image OS, architecture, and VM generation match the plan.
- The blob and storage account are in a supported cloud/network configuration.
- The service application's storage-tenant service principal has Storage Blob Data Reader on each VHD container and Storage Blob Delegator on each corresponding storage account.
- The image and required grants remain available throughout validation, including delays and retries.
- The storage firewall permits the required service access. Private-endpoint-only VHD sources aren't supported in preview.
- The subscription has capacity for the recommended VM size.

Use the same non-secret URL format for data-disk VHDs. Plans and run snapshots return the stored configuration and can still contain sensitive metadata. Don't log them by default. Storage RBAC doesn't bypass network restrictions, and a role listing alone doesn't prove service-side image access. Keep the storage private without unnecessarily broad grants. A client timeout doesn't cancel execution.

### Example: stage a VHD in your own storage account

If the VHD isn't already in a suitable storage account, the following Bash example creates a private account and container, uploads a local fixed-size VHD as a page blob, and prints the plain URL. It uses Microsoft Entra authorization (`--auth-mode login`), so it also works when your organization disables shared-key access. You need Storage Blob Data Contributor on the account to upload. Then grant the service-application roles as described in [Grant the application access to the VHD](end-to-end-rest.md#grant-the-application-access-to-the-vhd).

```bash
set -euo pipefail
STORAGE_ACCOUNT="<globally-unique-lowercase-name>"
VHD_CONTAINER="vhds"
VHD_FILE="./image.vhd"   # Fixed-size VHD; size must be a multiple of 512 bytes.

az storage account create \
  --name "$STORAGE_ACCOUNT" \
  --resource-group "$PLATFORM_VALIDATION_RESOURCE_GROUP" \
  --location "$PLATFORM_VALIDATION_LOCATION" \
  --sku Standard_LRS --kind StorageV2 \
  --allow-blob-public-access false --allow-shared-key-access false --min-tls-version TLS1_2
az storage container create --auth-mode login --account-name "$STORAGE_ACCOUNT" --name "$VHD_CONTAINER"
az storage blob upload --auth-mode login --account-name "$STORAGE_ACCOUNT" \
  --container-name "$VHD_CONTAINER" --name "$(basename "$VHD_FILE")" --file "$VHD_FILE" --type page
echo "https://${STORAGE_ACCOUNT}.blob.core.windows.net/${VHD_CONTAINER}/$(basename "$VHD_FILE")"
```

Role assignments for the signed-in user and for the service application can take several minutes to propagate. To copy an existing VHD between storage accounts instead of uploading, use `az storage blob copy start` with a short-lived, read-only source URL. Never place that source SAS in the plan.

<a id="sdk-walkthrough-compatibility"></a>

### VHD URL compatibility

Use a plain HTTPS URL without a query string, SAS, embedded userinfo, or fragment for every OS/data-disk VHD. URL syntax alone doesn't prove the VHD exists or that the service can access it. Verify storage grants and network access separately; don't add a SAS to bypass missing service access.

## 10. Create the resource group and names

**Ensure that resource groups exist before you create validation resources.** Each user can create their own resource group in their selected subscription. You don't need a fixed shared resource group name. In the Azure portal, select **Resource groups** > **Create**, choose the subscription, enter a resource group name and supported region, and then select **Review + create**. Set `PLATFORM_VALIDATION_RESOURCE_GROUP` to that name. If the resource group already exists and is appropriate for validation, reuse it instead of creating another one.

Alternatively, create the resource group with Azure CLI as a separate setup operation:

```azurecli
az group create \
  --name "$PLATFORM_VALIDATION_RESOURCE_GROUP" \
  --location "$PLATFORM_VALIDATION_LOCATION" \
  --subscription "$AZURE_SUBSCRIPTION_ID"
```

Choose 3-24 character alphanumeric or hyphen names for the CloudValidation, plan, and run. Use a unique `ExecutionPlanRun` name for every intentional execution attempt. Although `PUT` can update a non-terminal run, the documented workflow doesn't reuse existing runs. Terminal-state updates are rejected. See [run PUT semantics](reference.md#public-operation-matrix).

## 11. Verify catalog access

```azurecli
az rest \
  --method get \
  --subscription "$AZURE_SUBSCRIPTION_ID" \
  --uri "https://management.azure.com/subscriptions/$AZURE_SUBSCRIPTION_ID/providers/Microsoft.PlatformValidation/validationTests?api-version=2026-08-01-preview" \
  --query "value[].{name:name,audience:properties.audience,currentVersion:properties.currentVersion}" \
  --output table
```

This step shows one page. Follow every returned `nextLink` unchanged, including after an empty page. The service controls catalog visibility. The service doesn't support the `audience eq 'Public'` filter. For supported name and category predicates, paging, and `InvalidFilter` guidance, see [catalog discovery](end-to-end-rest.md#1-discover-the-catalog-contract).

Next, `GET` the immutable version you want to use and verify its `inputs` and version ID. The default VM-boot example uses `compute-vmimagevalidation-vm-boot-test@1.0.0`. Confirm availability in your subscription before execution.

## Setup completion checklist

> [!div class="checklist"]
> * The subscription is in the Azure public cloud and the resource group uses a supported region.
> * `Microsoft.PlatformValidation` is registered and any required preview enrollment is confirmed.
> * Each identity has the roles in [Confirm permissions](#7-confirm-permissions) for its tasks.
> * The service application's ID matches the published application ID in [Confirm permissions](#7-confirm-permissions), and its tenant-local service-principal object ID was resolved for role assignments.
> * The VHD storage account and validation subscription belong to the same Microsoft Entra tenant.
> * Required providers report `Registered`.
> * `Microsoft.PlatformValidation@2026-08-01-preview` is visible.
> * The target catalog test and version are visible, and you understand the version's inputs.
> * The VHD matches the payload (Linux Gen1/X64 for the inline VM-boot example), its plain HTTPS blob URL contains no SAS or credentials, and the source isn't private-endpoint-only.
> * The service-application storage grants and network access remain available throughout validation.
> * You understand compute and storage quota and temporary-resource cost ownership.
> * Resource group and unique resource names are ready.
> * You understand Azure Support correlation evidence requirements.

Continue with the [Quickstart](quickstart.md) or [complete REST workflow](end-to-end-rest.md).

## Get support

Open technical issues through Azure Support. Select the affected subscription and Azure Artifact Validation Service resource, and include the safe correlation evidence described in [Troubleshooting](troubleshoot.md#collect-a-support-bundle).

Azure Artifact Validation Service has no SLA or production-availability commitment during preview. You're responsible for charges from compute, storage, networking, Microsoft Defender, and other Azure resources created or consumed in your subscription.