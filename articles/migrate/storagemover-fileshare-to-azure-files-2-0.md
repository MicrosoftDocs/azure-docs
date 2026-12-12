---
title: "File share migration with Azure Storage Mover (2.0) reference"
description: "Create or validate target Azure file shares, configure Storage Mover source access and copy behavior, and sign off migration completion. (2.0)"
author: snehithm
ms.author: snmuvva
ms.date: 12/10/2026
ms.service: azure-migrate
ms.topic: reference
---

# File share migration with Azure Storage Mover reference (version 2.0)

Use `storagemover-filesharemigrate` to copy SMB shares or NFS exports to Azure Files through Azure Storage Mover. Version 2.0 can create a share in an existing storage account or validate an existing share supplied before its target step. It doesn't create storage accounts.

## Method at a glance

| Attribute | Value |
| --- | --- |
| Method | Azure Files Migration - Storage Mover (`storagemover-filesharemigrate`) |
| Based on method version | 2.0 |
| Source workload type | File share |
| Source environments | SMB and NFS file servers or NAS devices |
| Source versions supported | [Storage Mover supported source protocols and destinations](../storage-mover/service-overview.md#supported-sources-and-targets) |
| Target Azure service | Azure Files |
| Approvals | Required [Sign off file share migration completion](#approval-completion) before [Update file share migration status in Azure Catalyst](#step-validateandsignoff) |
| Outside the wave workflow | Yes. See [Work outside Azure Catalyst wave migrations](#work-outside-azure-catalyst-wave-migrations). |

## Prerequisites

You must configure all required inputs before wave execution. Azure Catalyst prefills some inputs based on discovery and assessments. Any optional inputs provided must also be valid. 

### Source

- Have discovered SMB shares or NFS exports using a [supported source-to-target pairing](../storage-mover/service-overview.md#supported-sources-and-targets). This reference covers SMB and NFS migration to Azure Files.
- Ensure that the assigned agent can resolve and reach the source and read the selected share or export. For NAS sources, identify the data-serving interface address.
- For SMB, prepare the credential vault and both username/password secrets. Credential metadata validation doesn't read secret values or prove successful authentication.

### Target

- Have a protocol-compatible storage account with appropriate Files Provisioned v2 capacity, IOPS, and bandwidth for `Create`. For `Validate`, have an existing file share available before target validation, including a share created by an earlier deployment.
- The Storage Mover resource and target accounts must use the same Microsoft Entra tenant. Cross-subscription targets are possible within that tenant. See [deployment planning](../storage-mover/deployment-planning.md).
- Give the Azure Catalyst project identity management access to Storage Mover and the selected destination: file-share read/write access for `Create`, or read access for `Validate`.
- Grant the assigned agent's Azure Arc machine managed identity **Storage File Data Privileged Contributor** on the target account or share. For SMB, also grant **Key Vault Secrets User** on the credential vault. Equivalent inherited or custom access must provide the required data actions. The method checks these assignments; it doesn't create them.

### Azure Catalyst and migration tools

- Have an existing Storage Mover resource and 1–10 registered, online agents with access to the source, target storage, required Azure endpoints, and SMB credential vault.
- Deploy agents using the [supported host and network configuration](../storage-mover/agent-deploy.md). Register `Microsoft.StorageMover` and `Microsoft.HybridCompute` as described in [deployment planning](../storage-mover/deployment-planning.md).

## Work outside Azure Catalyst wave migrations

- **Before wave execution:** Prepare agents, networking, credentials, permissions, and existing destination resources; configure every input, including any deployment-provided target reference and the copy mode.
- **Before copying production data:** Arrange source-write quiescence and the maintenance window required for consistent data. The workflow doesn't include a separate final-delta or source-quiescence approval step.
- **Before Sign off file share migration completion:** Validate copied content, permissions, failed-item results, and destination access.
- **At cutover and afterward:** Redirect applications and clients, verify their access, and manage source retirement and retained migration resources. Signing off doesn't perform these actions.

## Steps

The reference lists step scopes, dependencies, and configuration ownership. Approval steps are added when the wave execution plan is generated.

:::image type="complex" source="media/storagemover-fileshare-to-azure-files-2-0/storagemover-fileshare-to-azure-files-2-0.svg" alt-text="Flow chart of Storage Mover version 2.0 dependencies with create-or-validate target handling and completion approval." lightbox="media/storagemover-fileshare-to-azure-files-2-0/storagemover-fileshare-to-azure-files-2-0.svg":::
    1. Validate migration tool setup - Azure Storage Mover (`validateMigrationTool`): required, per wave, no dependencies.
    2. Validate source readiness - File share (`validateSourceReadiness`): required, per workload; depends on Validate migration tool setup - Azure Storage Mover.
    3. Create or validate target Azure file share (`createOrValidateTarget`): required, per workload; depends on Validate migration tool setup - Azure Storage Mover and Validate source readiness - File share.
    4. Validate target readiness - Azure file share (`validateTargetReadiness`): required, per workload; depends on Validate migration tool setup - Azure Storage Mover, Validate source readiness - File share, and Create or validate target Azure file share.
    5. Create migration job (`createMigrationJob`): required, per workload; depends on Validate source readiness - File share and Validate target readiness - Azure file share.
    6. Copy file share data (`dataSync`): required, per workload; depends on Create migration job.
    7. Sign off file share migration completion (`common.approval`): required generated approval, per workload; depends on Copy file share data.
    8. Update file share migration status in Azure Catalyst (`validateAndSignOff`): required, per workload; depends on Sign off file share migration completion.
:::image-end:::

| Step name | Step reference | Required? | Scope | Depends on | Description |
| --- | --- | --- | --- | --- | --- |
| [Validate migration tool setup - Azure Storage Mover](#step-validatemigrationtool) | `validateMigrationTool` | Required | Per wave | None | Validates Azure Catalyst project identity access, Azure Storage Mover, and the registered agents, and creates or reuses the project for this migration. |
| [Validate source readiness - File share](#step-validatesourcereadiness) | `validateSourceReadiness` | Required | Per workload | `validateMigrationTool` | Validates the source file share inputs and credential references, then creates or reuses its Azure Storage Mover source endpoint. Credential metadata checks do not read secret values or prove successful authentication. |
| [Create or validate target Azure file share](#step-createorvalidatetarget) | `createOrValidateTarget` | Required | Per workload | `validateMigrationTool`, `validateSourceReadiness` | Validates target access, then creates an Azure file share in the existing storage account or validates the existing file share selected by targetResourceAction. Does not create a storage account. |
| [Validate target readiness - Azure file share](#step-validatetargetreadiness) | `validateTargetReadiness` | Required | Per workload | `validateMigrationTool`, `validateSourceReadiness`, `createOrValidateTarget` | Validates agent access to the target Azure file share and creates or reuses its Azure Storage Mover target endpoint. |
| [Create migration job](#step-createmigrationjob) | `createMigrationJob` | Required | Per workload | `validateSourceReadiness`, `validateTargetReadiness` | Creates or reuses the Azure Storage Mover job definition using the source endpoint, target endpoint, assigned agent, and configured copy mode. |
| [Copy file share data](#step-datasync) | `dataSync` | Required | Per workload | `createMigrationJob` | Starts the Azure Storage Mover copy job and waits for it to complete, reporting progress and transferred-item results. |
| [Sign off file share migration completion](#approval-completion) | `common.approval` | Required | Per workload | `dataSync` | Validate the copied data and confirm the target file share is ready for use. Confirmation records the file share migration as complete in Azure Catalyst. |
| [Update file share migration status in Azure Catalyst](#step-validateandsignoff) | `validateAndSignOff` | Required | Per workload | [Sign off file share migration completion](#approval-completion) | Manually validate the copied data and target file share, then confirm migration completion to record the file share as migrated in Azure Catalyst. |

<a id="step-validatemigrationtool"></a>

### Validate migration tool setup - Azure Storage Mover

**Step reference:** `validateMigrationTool`. **Required. Scope:** Per wave. **Depends on:** None.

Validates Azure Migrate project identity access, Azure Storage Mover, and the registered agents, and creates or reuses the project for this migration.

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| `storageMoverArmId` | string | Always | Existing resource ID ending in `/providers/Microsoft.StorageMover/storageMovers/{name}`. Shared for the project. |
| `agentNames` | array of objects | Always | 1–10 registered, online agents available to the wave. Each entry requires `agentName`; no other entry members are allowed. |
| `agentNames[].agentName` | string | Each agent entry | 1–54 letters, digits, periods, underscores, or hyphens. |
| `storageMoverProjectName` | string | Optional | Existing project name, 1–64 letters, digits, underscores, or hyphens, beginning with a letter or digit. If omitted, a new project receives a name derived from the wave. |

<a id="step-validatesourcereadiness"></a>

### Validate source readiness - File share

**Step reference:** `validateSourceReadiness`. **Required. Scope:** Per workload. **Depends on:** `validateMigrationTool`.

Validates the source file share inputs and credential references, then creates or reuses its Azure Storage Mover source endpoint. Credential metadata checks do not read secret values or prove successful authentication.

Matching existing endpoints are reused. Review source details before execution, including the discovery-supplied protocol, which isn't an editable source selection.

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| `agentName` | string | Always | Assigned agent from the validated wave list. 1–54 letters, digits, periods, underscores, or hyphens. |
| `protocol` | string (enum) | Always | Discovery-supplied source protocol. Use `SMB` or `NFS` for the file-share scenarios described here. The accepted values also include `S3` and `MultiProtocol`; those aren't established Azure Files migration scenarios for this method, so don't use them for this workflow. |
| `sourceHost` | string | Always | Source hostname or IP address. For a NAS file share, provide the Data LIF address. |
| `sourcePath` | string | Always | SMB share name without host or subfolder, or absolute NFS export path. Review any discovery-supplied value. |
| `sourceCredentialKeyVaultId` | string | `protocol` is `SMB` | Existing vault resource ID ending in `/providers/Microsoft.KeyVault/vaults/{name}`. Secret values aren't read during metadata validation. |
| `sourceUsernameSecretUri` | string (URI) | `protocol` is `SMB`; paired with password reference whenever supplied | Versionless Key Vault secret URI containing the SMB username. Supply together with `sourcePasswordSecretUri`. |
| `sourcePasswordSecretUri` | string (URI) | `protocol` is `SMB`; paired with username reference whenever supplied | Versionless Key Vault secret URI containing the SMB password. Supply together with `sourceUsernameSecretUri`. |

<a id="step-createorvalidatetarget"></a>

### Create or validate target Azure file share

**Step reference:** `createOrValidateTarget`. **Required. Scope:** Per workload. **Depends on:** `validateMigrationTool` and `validateSourceReadiness`.

Validates target access, then creates an Azure file share in the existing storage account or validates the existing file share selected by targetResourceAction. Does not create a storage account.

Reuses [`protocol`](#step-validatesourcereadiness) when supplied to this step. `Create` prepares the share in an existing account; `Validate` reads the supplied share without creating it. Use provisioning settings supported by the selected Azure Files account and region; the numeric bounds below don't override service limits.

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| `targetResourceAction` | string (enum) | Always | `Create` creates the destination share; `Validate` uses an existing share. |
| `targetFileShareId` | string | `Validate` | Existing share resource ID ending in `/providers/Microsoft.Storage/storageAccounts/{account}/fileServices/default/shares/{share}`. |
| `targetStorageAccountId` | string | `Create` | Existing account resource ID ending in `/providers/Microsoft.Storage/storageAccounts/{name}`. |
| `targetFileShareName` | string | `Create` | 3–63 lowercase letters, digits, or hyphens; start and end with a letter or digit, without consecutive hyphens. Review any discovery-supplied value. |
| `targetFileShareQuotaGiB` | integer | `Create` | Files Provisioned v2 capacity in GiB, 1–2,147,483,647. Review the assessment-supplied value and current service limits. |
| `targetFileShareProvisionedIops` | integer | `Create` | Files Provisioned v2 IOPS, 1–2,147,483,647. Review the assessment-supplied value and current service limits. |
| `targetFileShareProvisionedBandwidthMibps` | integer | `Create` | Files Provisioned v2 bandwidth in MiB/s, 1–2,147,483,647. Review the assessment-supplied value and current service limits. |

<a id="step-validatetargetreadiness"></a>

### Validate target readiness - Azure file share

**Step reference:** `validateTargetReadiness`. **Required. Scope:** Per workload. **Depends on:** `validateMigrationTool`, `validateSourceReadiness`, and `createOrValidateTarget`.

Validates agent access to the target Azure file share and creates or reuses its Azure Storage Mover target endpoint.

Reuses [`protocol`](#step-validatesourcereadiness). No new customer configuration parameters. Uses the earlier validated agent, source-credential context, Storage Mover resource, and resolved destination share.

<a id="step-createmigrationjob"></a>

### Create migration job

**Step reference:** `createMigrationJob`. **Required. Scope:** Per workload. **Depends on:** `validateSourceReadiness` and `validateTargetReadiness`.

Creates or reuses the Azure Storage Mover job definition using the source endpoint, target endpoint, assigned agent, and configured copy mode.

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| `copyMode` | string (enum) | Always | `Additive` preserves target-only content and updates matching source files. `Mirror` makes the target match the source, including **deleting target files absent from the source**. No default is specified. |

<a id="step-datasync"></a>

### Copy file share data

**Step reference:** `dataSync`. **Required. Scope:** Per workload. **Depends on:** `createMigrationJob`.

Starts the Azure Storage Mover copy job and waits for it to complete, reporting progress and transferred-item results.

No new customer configuration parameters. Uses the prepared job definition, project, and assigned agent.

<a id="approval-completion"></a>

### Sign off file share migration completion

**Step reference:** `common.approval`. **Required generated approval step. Scope:** Per workload. **Depends on:** `dataSync`. Added when the wave execution plan is generated; no new customer configuration parameters.

Validate the copied data and confirm the target file share is ready for use. Confirmation records the file share migration as complete in Azure Migrate.

<a id="step-validateandsignoff"></a>

### Update file share migration status in Azure Catalyst

**Step reference:** `validateAndSignOff`. **Required. Scope:** Per workload. **Depends on:** [Sign off file share migration completion](#approval-completion).

Manually validate the copied data and target file share, then confirm migration completion to record the file share as migrated in Azure Catalyst.

No new customer configuration parameters.

## Results and completion

The selected Azure file share receives copied data. The copy reports job status, percentage progress, scanned/transferred/unchanged/failed item counts, and transferred/unchanged/total byte counts. Validate the destination and resolve failed items before approving completion.

The required approval and migration-status step record acceptance. Application redirection, user access verification, source retirement, and management of retained resources remain separate work.

## Related content

- [Storage Mover supported sources and targets](../storage-mover/service-overview.md#supported-sources-and-targets)
- [Plan a Storage Mover deployment](../storage-mover/deployment-planning.md)
- [Deploy a Storage Mover agent](../storage-mover/agent-deploy.md)
