---
title: "Server redeployment to Azure Virtual Machines (1.0) reference"
description: "Configure server redeployment staging, a new or existing Azure virtual machine, target OS and disks, staged file copying, final synchronization, and cleanup."
author: snehithm
ms.author: snmuvva
ms.date: 12/10/2026
ms.service: azure-migrate
ms.topic: reference
---

# Server redeployment to Azure Virtual Machines reference (version 1.0)

Use `azuremigrate-vmredeploy` to rebuild a server workload on a new or existing Azure virtual machine, copying selected file-system data through staging storage. The method configures target OS settings and data volumes, uploads and downloads files, reapplies requested permissions, and performs a final copy after source activity stops. It isn't a whole-machine disk-image migration: application deployment, compatibility validation, and workload transition require operator work.

## Method at a glance

| Attribute | Value |
| --- | --- |
| Method | Azure Catalyst VM Redeploy (`azuremigrate-vmredeploy`) |
| Based on method version | 1.0 |
| Source workload type | Server |
| Source environments | VMware, Hyper-V, and physical servers |
| Source versions supported | - |
| Target Azure service | Azure Virtual Machines |
| Approvals | Required [Approve final data copy](#approval-finalcopy) before [Perform final data copy](#step-finalsync); required [Sign off migration](#approval-signoff) before [Update VM Redeploy migration status](#step-signoff), independently of optional cleanup |
| Outside the wave workflow | Yes. See [Work outside Azure Catalyst wave migrations](#work-outside-azure-catalyst-wave-migrations). |

## Prerequisites

You must configure all required inputs before wave execution. Azure Catalyst prefills some inputs based on discovery and assessments. Any optional inputs provided must also be valid. 

### Source

- Have a discovered x64 Windows or Linux server with selected, readable files or directories. Source OS, architecture, shell, AzCopy, durable working-directory access, and free space are checked during readiness validation.
- Prepare a saved source OS account on the selected execution agent. VMware and Hyper-V also require a saved hypervisor account; physical sources must omit that account. On a Linux Azure Arc execution-agent host, these are locally saved account names.
- Ensure that the execution agent can reach the source using the applicable VMware guest-operations, PowerShell-remoting, or SSH route, and that source-to-staging connectivity works.
- Plan how to stop source activity and close open files before the final-copy approval. File copying alone doesn't provide application-consistent migration of an active workload.

### Target

- For `Create`, have the resource group, virtual network and subnet ready, sufficient regional Azure Virtual Machines quota, a compatible generalized Marketplace or Azure Compute Gallery image, and any required image-purchase entitlement. Staging and new target resources use the selected target region.
- For `Validate`, have an existing Azure virtual machine. This mode uses the existing image rather than rebuilding the virtual machine from a selected image.
- Use a SCSI-capable virtual machine size and a SCSI-backed target. NVMe-only sizes and NVMe-backed targets aren't supported by server redeployment 1.0.
- Prepare the destination disk capacity, networking, DNS, access to staging, and Azure Virtual Machine Agent required for [managed Run Command](/azure/virtual-machines/windows/run-command-managed). Make target package repositories reachable when requesting Linux packages.
- Give the migration identity permission to deploy or validate the selected resources and manage the temporary access assignments required by the execution agent and target virtual machine. Prepare access to any referenced images, managed identities, disk encryption sets, Key Vault secrets, monitoring resources, and backup resources.
- If joining a Windows domain, prepare domain connectivity and DNS, a unique target computer name, and a Key Vault reference to the domain-join credential. The target must be able to reach domain controllers.

### Azure Catalyst and migration tools

- Have a registered execution agent with a populated identity and capabilities for the chosen source route and Azure Virtual Machines Run Command. Deploy matching agent components and script catalog for this method.
- For staging, either select an existing account or configure account creation in an existing resource group. Account setup precedes container/share/directory preparation and agent-access validation; a newly created staging account doesn't need to exist before execution.
- Ensure that agent, source, and target connectivity can reach the applicable staging endpoints. Existing-account validation doesn't reconfigure its networking.
- Store passwords in Key Vault or saved run-as accounts. Enter only account/secret references or a Linux public key, never private keys or secret values.

## Work outside Azure Catalyst wave migrations

- **Before wave execution:** Prepare source and hypervisor accounts, agent components, target dependencies, staging choices, disk-layout consent, identity mappings, and all copy/verification/retention settings.
- **Before Approve final data copy:** Deploy and configure the application on the target virtual machine and validate compatibility and required functional steps. Manually stop source activity and close open files before approving.
- **Before Sign off migration:** Validate the target data, permissions, virtual machine, and application, then complete the workload transition to the target virtual machine.
- **After sign-off:** Preserve required migration reports before destructive cleanup. If cleanup was omitted, or it reports residue, arrange owner-managed cleanup. Retain or retire the source and retained staging account separately.

## Steps

The index shows requiredness, scope, direct dependencies, and exact step descriptions. Approval steps are added when the wave execution plan is generated. Input configuration is complete before execution; approvals are runtime decisions, not input-entry pauses.

:::image type="complex" source="media/azure-catalyst-server-redeploy-1-0/azure-catalyst-server-redeploy-1-0.svg" alt-text="Flow chart of server redeployment version 1.0 with separate upload and download steps, final-copy and sign-off approvals, and optional cleanup." lightbox="media/azure-catalyst-server-redeploy-1-0/azure-catalyst-server-redeploy-1-0.svg":::
    1. Set up staging storage account for VM Redeploy (`prepareMigrationStaging`): required, per workload, no dependencies.
    2. Validate source and target prerequisites (`validateEntityAccess`): required, per workload; depends on Set up staging storage account for VM Redeploy.
    3. Create or validate target Azure VM (`deployTargetVm`): required, per workload; depends on Validate source and target prerequisites.
    4. Configure OS and data disks (`configureOsAndDisks`): required, per workload; depends on Create or validate target Azure VM.
    5. Copy source data to staging (`copyToStaging`): required, per workload; depends on Configure OS and data disks.
    6. Download staged data to target VM (`copyToTarget`): required, per workload; depends on Copy source data to staging.
    7. Reapply data permissions (`reapplyPermissions`): required, per workload; depends on Download staged data to target VM.
    8. Approve final data copy (`common.approval`): required generated approval, per workload; depends on Reapply data permissions.
    9. Perform final data copy (`finalSync`): required, per workload; depends on Approve final data copy. Only copy items configured for final synchronization are recopied.
    10. Sign off migration (`common.approval`): required generated approval, per workload; depends on Perform final data copy. Required even when cleanup is omitted.
    11. Update VM Redeploy migration status (`signOff`): required, per workload; depends on Sign off migration.
    12. Clean up staging resources (`cleanup`): optional, per workload, included only when selected before execution; depends on Update VM Redeploy migration status. Its preconfigured retention policy controls staging-data retention.
:::image-end:::

| Step name | Step reference | Required? | Scope | Depends on | Description |
| --- | --- | --- | --- | --- | --- |
| [Set up staging storage account for VM Redeploy](#step-preparemigrationstaging) | `prepareMigrationStaging` | Required | Per workload | None | Creates the entity's staging storage account in the selected target region, or resolves its selected existing account without reconfiguring it. |
| [Validate source and target prerequisites](#step-validateentityaccess) | `validateEntityAccess` | Required | Per workload | `prepareMigrationStaging` | Validates Execution Agent and source readiness, prepares staging containers/shares/directories and agent access, and checks agent/source access to staging alongside the required target prerequisites. |
| [Create or validate target Azure VM](#step-deploytargetvm) | `deployTargetVm` | Required | Per workload | `validateEntityAccess` | Creates a target Azure virtual machine or validates the selected existing virtual machine using the preconfigured compute, storage, networking, availability, security, and identity settings. |
| [Configure OS and data disks](#step-configureosanddisks) | `configureOsAndDisks` | Required | Per workload | `deployTargetVm` | Configures the target virtual machine's OS and data disks according to the defined target configuration, including the required disks, partitions, volumes, and mount points or drive letter assignments. This prepares the virtual machine to receive the source data and applications. |
| [Copy source data to staging](#step-copytostaging) | `copyToStaging` | Required | Per workload | `configureOsAndDisks` | Copies the configured source directories and files to the migration staging location. Establishes the initial staged copy of the workload data, which is then transferred to the target virtual machine. |
| [Download staged data to target VM](#step-copytotarget) | `copyToTarget` | Required | Per workload | `copyToStaging` | Transfers the staged source data to the configured destination disks and paths to the target virtual machine. |
| [Reapply data permissions](#step-reapplypermissions) | `reapplyPermissions` | Required | Per workload | `copyToTarget` | Re-applies the captured file and folder permissions, ownership, and associated user or group identities to the transferred data on the target virtual machine. |
| [Approve final data copy](#approval-finalcopy) | `common.approval` | Required | Per workload | `reapplyPermissions` | Once you approve, the final data copy captures changes to the configured source paths and brings the target data up to date.<br>Before you approve, we recommend that you:<br>- Deploy and configure the application on the target virtual machine.<br>- Validate application and workload compatibility and complete required functional steps.<br>Manually stop source activity and close open files before approval to prevent further data changes. |
| [Perform final data copy](#step-finalsync) | `finalSync` | Required | Per workload | [Approve final data copy](#approval-finalcopy) | Performs the final synchronization of the configured source paths to capture changes made since the initial data transfer and bring the target data up to date. |
| [Sign off migration](#approval-signoff) | `common.approval` | Required, independently of cleanup | Per workload | `finalSync` | Validate the target virtual machine and application and complete the workload transition to the target virtual machine. Confirm when validation and transition are complete. Confirmation accepts the migration and authorizes staging cleanup if the preconfigured execution plan includes cleanup; the configured retention policy still applies. |
| [Update VM Redeploy migration status](#step-signoff) | `signOff` | Required | Per workload | [Sign off migration](#approval-signoff) | Confirm final validation and cutover of the target virtual machine and application to accept the migration before optional cleanup. |
| [Clean up staging resources](#step-cleanup) | `cleanup` | Optional; when included | Per workload | `signOff` | Removes workload-specific staging data and temporary migration resources after migration acceptance, according to the preconfigured retention policy. If this optional step was omitted from the execution plan, resources remain for manual cleanup. |

`[]` in parameter paths identifies array items. Required members of an optional object are required whenever that object is supplied.

<a id="step-preparemigrationstaging"></a>

### Set up staging storage account for VM Redeploy

**Step reference:** `prepareMigrationStaging`. **Required. Scope:** Per workload. **Depends on:** None.

Creates the entity's staging storage account in the selected target region, or resolves its selected existing account without reconfiguring it.

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| `stagingStorageAccountCreationMode` | string (enum) | Always | `Create` creates an account; `Validate` selects an existing account. The two configuration branches are mutually exclusive. |
| `targetAzureRegion` | string | Always | Region for staging and target placement. 1–64 lowercase letters or digits. Configure once before execution; an adopted staging account's actual location can differ from this selected region. |
| `newStagingStorageAccountSettings` | object | `Create`; prohibited with `Validate` | Requires `resourceGroupId` and `accountName`; optional `sku`. No extra members. |
| `newStagingStorageAccountSettings.resourceGroupId` | string | New-account settings supplied | Existing resource-group ID `/subscriptions/{subscription}/resourceGroups/{group}`; no whitespace, control characters, or byte-order mark. |
| `newStagingStorageAccountSettings.accountName` | string | New-account settings supplied | Globally unique account name, 3–24 lowercase letters or digits. |
| `newStagingStorageAccountSettings.sku` | string (enum) | Optional | `Standard_LRS` or `Standard_ZRS`. Default: `Standard_LRS`. |
| `stagingStorageAccount` | string | `Validate`; prohibited with `Create` | Existing storage-account resource ID, at most 2,048 characters, ending in `/providers/Microsoft.Storage/storageAccounts/{account}`; no whitespace, control characters, or byte-order mark. |

<a id="step-validateentityaccess"></a>

### Validate source and target prerequisites

**Step reference:** `validateEntityAccess`. **Required. Scope:** Per workload. **Depends on:** `prepareMigrationStaging`.

Validates Execution Agent and source readiness, prepares staging containers/shares/directories and agent access, and checks agent/source access to staging alongside the required target prerequisites.

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| `discoverySource` | string (enum) | Always | Discovery-supplied `VMware`, `HyperV`, or `Physical`. Review this customer-facing source classification; it isn't editable. VMware connection details are supplied automatically. |
| `executionAgentName` | string | Always | Registered agent name, 1–128 characters; no leading/trailing whitespace, control characters, `/`, `\`, `?`, `#`, or `%`; not `.` or `..`. Review the discovery-supplied selection. |
| `sourceVmRunAsAccount` | string | Always | Saved source OS account name on the selected agent, 1–256 characters with no leading/trailing whitespace or control characters. Local saved name for Linux Azure Arc agents; never a secret. |
| `hypervisorRunAsAccount` | string | VMware or Hyper-V; prohibited for physical sources | Saved vCenter/Hyper-V account name, 1–256 characters with no leading/trailing whitespace or control characters. Local saved name for Linux Azure Arc agents; never a secret. |
| `stagingCleanupPolicy` | string (enum) | Optional | Project-level retention choice: `DeleteRunOwnedData` (default) or `RetainAll`. Used by later cleanup through the prepared staging context. If cleanup isn't included, no cleanup runs. |

<a id="step-deploytargetvm"></a>

### Create or validate target Azure VM

**Step reference:** `deployTargetVm`. **Required. Scope:** Per workload. **Depends on:** `validateEntityAccess`.

Creates a target Azure virtual machine or validates the selected existing virtual machine using the preconfigured compute, storage, networking, availability, security, and identity settings.

`Create` requires the compute, disk, image, administrator, availability, and network settings listed below. `Validate` requires an existing virtual machine ID and prohibits creation-only resource-group, image, administrator, purchase-plan, and user-assigned-identity inputs. Other supplied target settings are validation expectations, not a request to rebuild the existing virtual machine.

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| `targetVmCreationMode` | string (enum) | Always | `Create` or `Validate`. |
| `targetVmResourceId` | string | `Validate`; prohibited with `Create` | Existing virtual machine resource ID, at most 2,048 characters, ending in `/providers/Microsoft.Compute/virtualMachines/{vm}`. No whitespace, control characters, byte-order mark, backslash, query, fragment, or percent characters in path segments. Target must be SCSI-backed. |
| `resourceGroup` | string | `Create`; prohibited with `Validate` | Existing target resource-group ID, without whitespace, control characters, or byte-order mark. |
| `vnet` | string | `Create`; optional validation expectation otherwise | Existing virtual-network resource ID in the selected target region; at most 2,048 characters; no whitespace, control characters, or byte-order mark. |
| `subnet` | string | `Create`; optional validation expectation otherwise | Subnet **name**, not resource ID, 1–80 letters, digits, underscores, periods, or hyphens; start with a letter or digit. |
| `availabilityOptions` | object | `Create`; optional otherwise | Requires `mode`; no extra members. See availability members below. |
| `targetVmName` | string | `Create`; optional otherwise | 1–64 letters, digits, or hyphens; start/end alphanumeric. Windows computer-name limit: 15 characters; Linux: 64. Use a unique name in the source domain. |
| `targetOsImageSource` | string (enum) | `Create`; prohibited with `Validate` | `Marketplace` requires `marketplaceOsImage` and prohibits the gallery ID; `Gallery` requires the gallery ID and prohibits Marketplace settings. Use a generalized image. |
| `marketplaceOsImage` | object | `Create` with `Marketplace`; prohibited with `Gallery` or `Validate` | Requires `publisher`, `offer`, `sku`, and `version`; no extra members. |
| `galleryOsImageVersionResourceId` | string | `Create` with `Gallery`; prohibited with `Marketplace` or `Validate` | Generalized Azure Compute Gallery image-version ID ending in `/providers/Microsoft.Compute/galleries/{gallery}/images/{image}/versions/{version}`, at most 2,048 characters. No whitespace, controls, byte-order mark, backslash, query, fragment, or percent characters in segments. |
| `purchasePlan` | object or null | When required by the chosen image; prohibited with `Validate` | Applicable to either Create image source; checked against image metadata. Non-null objects require `name`, `publisher`, and `product`; no extra members. Each is a nonempty string, without leading/trailing whitespace or control characters. |
| `targetVmSecurityType` | string (enum) | `Create`; optional otherwise | `Standard` or `TrustedLaunch`. Image and size must support the choice. |
| `secureBoot` | boolean | Optional, for `TrustedLaunch` | On by default for a new virtual machine; checked, not changed, on an existing virtual machine. |
| `targetVmSize` | string | `Create`; optional otherwise | 1–64 letters, digits, underscores, or hyphens. Review assessment selection and regional quota/availability. Must support SCSI; NVMe-only sizes aren't supported. |
| `targetDiskPlan` | object | `Create`; optional otherwise | Requires `osDisk` and `dataDisks`, with no extra members. See disk-plan members below. |
| `userAssignedManagedIdentities` | array of strings | Optional for `Create`; prohibited with `Validate` | At most 16 existing identity resource IDs ending in `/providers/Microsoft.ManagedIdentity/userAssignedIdentities/{name}`. Each at most 2,048 characters; no whitespace, controls, or byte-order mark. |
| `networkInterfaceConfiguration` | object | `Create`; optional otherwise | Requires `privateIpAllocation`; no extra members. See network members below. |
| `timeZone` | string | Optional | Windows time-zone ID or Linux IANA name, at most 128 characters; must contain a non-whitespace character and no controls. Omit to keep the current setting. Review discovery-supplied value. |
| `administratorUsername` | string | `Create`; prohibited with `Validate` | 1–64 letters, digits, periods, underscores, or hyphens. Review discovery-supplied value and the target OS administrator-name restrictions. |
| `administratorCredentialOrSshPublicKey` | object | `Create`; prohibited with `Validate` | Windows Key Vault password reference or Linux OpenSSH public key. Requires `kind`; no extra members. Never provide a private key. |
| `monitoringSettings` | object | Optional | Requires `dataCollectionRuleIds`; no extra members. References existing Azure Monitor resources. |
| `backupSettings` | object | Optional | Requires `recoveryServicesVaultId` and `backupPolicyId`; no extra members. References existing backup resources. |
| `tags` | object with string values | Optional | At most 49 tags. Names: at most 512 characters; values: at most 256 characters. Used to organize target resources and track costs. |

#### Availability and image members

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| `availabilityOptions.mode` | string (enum) | Parent supplied | `None`, `Zone`, or `AvailabilitySet`. |
| `availabilityOptions.availabilityZone` | string (enum) | Using `Zone` | `1`, `2`, or `3`; select a zone supported by the target size and region. |
| `availabilityOptions.availabilitySet` | string | Using `AvailabilitySet` | Existing availability-set resource ID, at most 2,048 characters, ending in `/providers/Microsoft.Compute/availabilitySets/{name}`; no whitespace, controls, or byte-order mark. |
| `marketplaceOsImage.publisher` | string | Parent supplied | Nonempty, at most 256 characters; no leading/trailing whitespace or control characters. |
| `marketplaceOsImage.offer` | string | Parent supplied | Nonempty, at most 256 characters; no leading/trailing whitespace or control characters. |
| `marketplaceOsImage.sku` | string | Parent supplied | Nonempty, at most 256 characters; no leading/trailing whitespace or control characters. |
| `marketplaceOsImage.version` | string | Parent supplied | Nonempty, at most 64 characters; no leading/trailing whitespace or control characters. `latest` resolves and pins a specific version at deployment. |
| `purchasePlan.name` | string | Non-null parent supplied | Purchase-plan name; nonempty, no leading/trailing whitespace or control characters. |
| `purchasePlan.publisher` | string | Non-null parent supplied | Purchase-plan publisher; nonempty, no leading/trailing whitespace or control characters. |
| `purchasePlan.product` | string | Non-null parent supplied | Purchase-plan product; nonempty, no leading/trailing whitespace or control characters. |

#### Disk-plan members

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| `targetDiskPlan.osDisk` | object | Parent supplied | Requires `targetDiskSize`, `targetDisksType`, and `caching`; no extra members. |
| `targetDiskPlan.osDisk.targetDiskSize` | integer | OS disk supplied | Requested OS disk size, 1–4,095 GiB. |
| `targetDiskPlan.osDisk.targetDisksType` | string (enum) | OS disk supplied | `Standard_LRS`, `StandardSSD_LRS`, `StandardSSD_ZRS`, `Premium_LRS`, `Premium_ZRS`, `PremiumV2_LRS`, or `UltraSSD_LRS`. Azure doesn't support Premium SSD v2 or Ultra Disk as OS disks; choose a supported OS disk type. |
| `targetDiskPlan.osDisk.caching` | string (enum) | OS disk supplied | `None`, `ReadOnly`, or `ReadWrite`, subject to disk-type support. |
| `targetDiskPlan.osDisk.diskEncryptionSetId` | string or null | Optional | Existing disk-encryption-set resource ID ending in `/providers/Microsoft.Compute/diskEncryptionSets/{name}`; no whitespace, controls, or byte-order mark. Omit or use null for platform-managed keys. |
| `targetDiskPlan.dataDisks` | array of objects | Parent supplied | At most 64 data disks; each requires `diskLun`, `targetDiskSize`, `targetDisksType`, and `caching`. No extra item members. |
| `targetDiskPlan.dataDisks[].diskLun` | integer | Each data disk | Unique LUN, 0–63. |
| `targetDiskPlan.dataDisks[].targetDiskSize` | integer | Each data disk | Requested size, 1–65,536 GiB, subject to the selected disk type's actual service limit. |
| `targetDiskPlan.dataDisks[].targetDisksType` | string (enum) | Each data disk | `Standard_LRS`, `StandardSSD_LRS`, `StandardSSD_ZRS`, `Premium_LRS`, `Premium_ZRS`, `PremiumV2_LRS`, or `UltraSSD_LRS`; check size, region, availability, and caching compatibility. |
| `targetDiskPlan.dataDisks[].caching` | string (enum) | Each data disk | `None`, `ReadOnly`, or `ReadWrite`. Ultra Disk doesn't support host caching. |
| `targetDiskPlan.dataDisks[].diskEncryptionSetId` | string or null | Optional | Existing disk-encryption-set resource ID, no whitespace, controls, or byte-order mark. Omit or use null for platform-managed keys. |
| `targetDiskPlan.dataDisks[].sourceDiskId` | string | Optional | Source disk identifier for traceability, not target selection; at most 512 characters, containing a non-whitespace character and no controls. |

See [Azure managed disk types and restrictions](/azure/virtual-machines/disks-types) before selecting disk sizes or storage types.

#### Network, administrator, monitoring, and backup members

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| `networkInterfaceConfiguration.privateIpAllocation` | string (enum) | Parent supplied | `Dynamic` or `Static`. |
| `networkInterfaceConfiguration.privateIpAddress` | string (IPv4) | `Static`; omit for `Dynamic` | Private IPv4 address in the selected subnet. |
| `networkInterfaceConfiguration.nsgId` | string or null | Optional | Existing network-security-group resource ID ending in `/providers/Microsoft.Network/networkSecurityGroups/{name}`; no whitespace, controls, or byte-order mark. |
| `networkInterfaceConfiguration.acceleratedNetworking` | boolean | Optional | Whether to enable accelerated networking; target size and image must support it. |
| `networkInterfaceConfiguration.dnsServers` | array of strings (IPv4) | Optional | At most eight unique private IPv4 DNS server addresses, in dotted-decimal notation with octets 0–255. |
| `administratorCredentialOrSshPublicKey.kind` | string (enum) | Parent supplied | `KeyVaultSecret` for Windows; `SshPublicKey` for Linux. |
| `administratorCredentialOrSshPublicKey.keyVaultId` | string | Windows secret reference | Existing vault resource ID ending in `/providers/Microsoft.KeyVault/vaults/{name}`; path segments must exclude whitespace, controls, byte-order mark, backslashes, query, fragment, and percent characters. |
| `administratorCredentialOrSshPublicKey.secretName` | string | Windows secret reference | 1–127 letters, digits, or hyphens. Supply the name, never the password. |
| `administratorCredentialOrSshPublicKey.publicKey` | string | Linux public-key reference | OpenSSH public key, at most 16,384 characters: `ssh-rsa`, `ssh-ed25519`, `ecdsa-sha2-nistp256`, `ecdsa-sha2-nistp384`, or `ecdsa-sha2-nistp521`, followed by a space-separated base64 key and optional comment. No control characters or line separators in the comment. Never a private key. |
| `monitoringSettings.dataCollectionRuleIds` | array of strings | Parent supplied | 1–30 existing rule resource IDs ending in `/providers/Microsoft.Insights/dataCollectionRules/{name}`; each at most 2,048 characters, no whitespace, controls, or byte-order mark. |
| `monitoringSettings.dataCollectionEndpointId` | string or null | Optional, if needed | Existing endpoint resource ID ending in `/providers/Microsoft.Insights/dataCollectionEndpoints/{name}`; no whitespace, controls, or byte-order mark. |
| `backupSettings.recoveryServicesVaultId` | string | Parent supplied | Existing vault resource ID ending in `/providers/Microsoft.RecoveryServices/vaults/{name}`, at most 2,048 characters; no whitespace, controls, or byte-order mark. |
| `backupSettings.backupPolicyId` | string | Parent supplied | Existing policy ID under the selected Recovery Services vault, ending in `/backupPolicies/{name}`; no whitespace, controls, or byte-order mark. |

<a id="step-configureosanddisks"></a>

### Configure OS and data disks

**Step reference:** `configureOsAndDisks`. **Required. Scope:** Per workload. **Depends on:** `deployTargetVm`.

Configures the target virtual machine's OS and data disks according to the defined target configuration, including the required disks, partitions, volumes, and mount points or drive letter assignments. This prepares the virtual machine to receive the source data and applications.

The step can configure host settings, domain membership, declared users/groups, prerequisites, and services, with restarts when required. It doesn't migrate accounts merely because file permissions refer to them. Formatting consent applies only to blank disks, not to reformatting existing file systems or authorizing arbitrary resize or disk replacement.

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| `sourceJoinState` | object | Optional for Windows; omit for Linux | Current source membership used for domain-account checks, not target membership. Requires `mode`; no extra members. |
| `sourceJoinState.mode` | string (enum) | Parent supplied | `Domain` or `Workgroup`. |
| `sourceJoinState.domainFqdn` | string | Source mode `Domain` | At most 255 characters; DNS labels 1–63 letters/digits/hyphens, beginning and ending alphanumeric, separated by periods. Doesn't set the target domain. |
| `sourceJoinState.workgroupName` | string | Optional for source `Workgroup` | At most 255 characters, containing a non-whitespace character and no controls. |
| `domainOrWorkgroup` | string (enum) | Always | Target membership: `Domain` or `Workgroup` on Windows; Linux supports `Workgroup` only. |
| `hostJoinConfiguration` | object | `Domain`; prohibited with `Workgroup` | Requires `domainFqdn` and `joinCredentialSecretReference`; optional `organizationalUnitDn`. No extra members. |
| `hostJoinConfiguration.domainFqdn` | string | Parent supplied | Domain DNS name, at most 255 characters, with at least two labels; labels 1–63 letters/digits/hyphens, starting and ending alphanumeric. |
| `hostJoinConfiguration.organizationalUnitDn` | string | Optional | Active Directory organizational-unit distinguished name, at most 1,024 characters. |
| `hostJoinConfiguration.joinCredentialSecretReference` | object | Parent supplied | Requires `keyVaultId` and `secretName`, with no extra members. References a JSON secret containing the domain-join username and password in an RBAC-enabled vault. |
| `hostJoinConfiguration.joinCredentialSecretReference.keyVaultId` | string | Credential reference supplied | Existing vault resource ID, at most 2,048 characters, ending in `/providers/Microsoft.KeyVault/vaults/{name}`. Segments exclude whitespace, controls, byte-order mark, backslash, query, fragment, and percent characters. |
| `hostJoinConfiguration.joinCredentialSecretReference.secretName` | string | Credential reference supplied | 1–127 letters, digits, or hyphens; secret name only. |
| `diskConfigurations` | array of objects | Optional | At most 64 selected target data disks. Each requires `diskLun`, `diskSize`, and `volumes`; no extra item members. See volume settings below. |
| `requiredLinuxGroups` | array of objects | Optional, Linux | At most 256 groups. Each requires `name` and `gid`; no extra members. |
| `requiredLinuxGroups[].name` | string | Each group | 1–32 lowercase letters, digits, underscores, or hyphens; first character lowercase letter or underscore. |
| `requiredLinuxGroups[].gid` | integer | Each group | Fixed group ID, 0–4,294,967,294. |
| `requiredLinuxUsers` | array of objects | Optional, Linux | At most 256 users. Each requires `name`, `uid`, and `primaryGroup`; no extra members. |
| `requiredLinuxUsers[].name` | string | Each user | 1–32 lowercase letters, digits, underscores, or hyphens, starting with a lowercase letter or underscore. Don't use existing system-account names. |
| `requiredLinuxUsers[].uid` | integer | Each user | Fixed user ID, 0–4,294,967,294. |
| `requiredLinuxUsers[].primaryGroup` | string | Each user | Group name, 1–32 lowercase letters, digits, underscores, or hyphens, starting with a lowercase letter or underscore. |
| `requiredWindowsFeatures` | array of objects | Optional, Windows | At most 128 feature objects; each requires `name`; no extra members. |
| `requiredWindowsFeatures[].name` | string | Each feature | 1–128 letters, digits, or hyphens; feature must be supported by the image. |
| `requiredWindowsFeatures[].includeManagementTools` | boolean | Optional | Include the feature's management tools. Default: `false`. |
| `requiredLinuxPackages` | array of objects | Optional, Linux | At most 256 package objects; each requires `name`; no extra members. |
| `requiredLinuxPackages[].name` | string | Each package | 1–128 characters: first letter/digit, then letters, digits, periods, plus signs, underscores, colons, or hyphens. Use package names from the target image's repositories, not URLs, files, or repository options. |
| `requiredServices` | array of objects | Optional | At most 128 service objects; each requires `name`; no extra members. Enables automatic startup and starts installed Windows or systemd services. |
| `requiredServices[].name` | string | Each service | 1–256 letters, digits, `@`, periods, underscores, colons, or hyphens. |

#### Disk and volume settings

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| `diskConfigurations[].diskLun` | integer | Each configured disk | Attached target data-disk LUN, 0–63. |
| `diskConfigurations[].sourceDiskId` | string | Optional | Traceability only, not disk selection; at most 512 characters, containing a non-whitespace character and no controls. |
| `diskConfigurations[].diskSize` | integer | Each configured disk | Expected disk size, at least 1 GiB. Checks the attached disk; doesn't resize it. |
| `diskConfigurations[].partitionStyle` | string (enum) | Optional | `GPT` is the only supported value for new formatting. |
| `diskConfigurations[].volumes` | array of objects | Each configured disk | 1–8 volumes; each requires `mode`, `volumeId`, and `fileSystem`. No extra members. All volumes on a disk must consistently use `Format` or `UseExisting`. |
| `diskConfigurations[].volumes[].mode` | string (enum) | Each volume | `Format` creates volumes on a blank disk; `UseExisting` validates and retains existing volumes. |
| `diskConfigurations[].volumes[].volumeId` | string | Each volume | Unique workload volume name, 1–64 letters, digits, periods, underscores, or hyphens, starting alphanumeric. Keep unchanged on retry. |
| `diskConfigurations[].volumes[].sizeGb` | integer or null | Optional | Volume size in GiB, at least 1 when an integer. Last volume uses remaining space; use null for a single volume. |
| `diskConfigurations[].volumes[].fileSystem` | string (enum) | Each volume | Windows: `NTFS`; Linux: `XFS` or `EXT4`. |
| `diskConfigurations[].volumes[].label` | string | Optional | No control characters. Maximum 32 characters for NTFS, 12 for XFS, or 16 for EXT4. |
| `diskConfigurations[].volumes[].driveLetter` | string | Windows; omit for Linux | Single letter `D`–`Z`, case-insensitive. |
| `diskConfigurations[].volumes[].mountPoint` | string | Linux; omit for Windows | Absolute Linux path, at most 4,096 characters. No `.` or `..` path segments, control characters, trailing whitespace, or trailing byte-order mark. |
| `diskConfigurations[].volumes[].allocationUnitBytes` | integer (enum) | Optional, new NTFS volume | `4096`, `8192`, `16384`, `32768`, or `65536` bytes. Default: `4096`. |
| `diskConfigurations[].volumes[].mountOptions` | array of strings | Optional, Linux; omit for Windows | At most 16 options; each 1–64 letters, digits, underscores, equals signs, commas, periods, or hyphens. `nofail` is always added. |
| `diskConfigurations[].consentActions` | object | Optional | Only `format` is allowed. Consent isn't permission to reformat an existing file system, resize, or swap a disk. |
| `diskConfigurations[].consentActions.format` | boolean | Required consent to format blank disks not created by this migration | Default: `false`. Existing file systems remain unchanged. |

<a id="step-copytostaging"></a>

### Copy source data to staging

**Step reference:** `copyToStaging`. **Required. Scope:** Per workload. **Depends on:** `configureOsAndDisks`.

Copies the configured source directories and files to the migration staging location. Establishes the initial staged copy of the workload data, which is then transferred to the target virtual machine.

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| `dataCopyPaths` | array of objects | Always | 1–100 copy items. Each requires all seven members below, even when a member has a documented default. No extra item members. |
| `dataCopyPaths[].transferItemId` | string | Each item | Unique workload copy-item name, 1–64 letters, digits, periods, underscores, or hyphens, starting alphanumeric. Keep unchanged on retry. |
| `dataCopyPaths[].sourcePath` | string | Each item | Absolute Windows drive path or Linux path, 1–4,096 characters; no controls, trailing whitespace, or trailing byte-order mark. Source can be a file or directory. |
| `dataCopyPaths[].targetPath` | string | Each item | Absolute Windows drive path or Linux path on a configured target volume, 1–4,096 characters; no controls, trailing whitespace, or trailing byte-order mark. Supply even when it matches the source path. |
| `dataCopyPaths[].includeInFinalSync` | boolean | Each item | Include the item in the final data copy. Documented default: `true`; configure explicitly with the other required members. |
| `dataCopyPaths[].verificationMode` | string (enum) | Each item | `StrongChecksum` (documented default) checks content; `SizeAndTimestamp` compares size and modification time. |
| `dataCopyPaths[].includePermissions` | string (enum) | Each item | `PreserveAsIs` (documented default) restores permissions/ownership; `None` skips them. Accounts aren't migrated. |
| `dataCopyPaths[].overwriteMode` | string (enum) | Each item | `IfSourceNewer` (documented default), `Always`, or `Never` controls replacement of destination files. |
| `transferLimits` | object | Optional | Only `capMbps` is allowed. Omit the object for uncapped transfer. |
| `transferLimits.capMbps` | integer or null | Optional | Bandwidth cap in megabits per second, at least 1 when specified; omit or use null for uncapped transfer. |

Initial copy can report residual file failures. Review failed-item evidence: only completed transfer items are eligible for download. Initial completion isn't acceptance of missing files or proof that final synchronization will succeed.

<a id="step-copytotarget"></a>

### Download staged data to target VM

**Step reference:** `copyToTarget`. **Required. Scope:** Per workload. **Depends on:** `copyToStaging`.

Transfers the staged source data to the configured destination disks and paths to the target virtual machine.

No new customer configuration parameters. Uses the earlier configured volume map, completed upload results, and immutable copy settings. Review download results and failed-item evidence before accepting the target.

<a id="step-reapplypermissions"></a>

### Reapply data permissions

**Step reference:** `reapplyPermissions`. **Required. Scope:** Per workload. **Depends on:** `copyToTarget`.

Re-applies the captured file and folder permissions, ownership, and associated user or group identities to the transferred data on the target virtual machine.

No new customer configuration parameters. Uses the earlier captured permission information, configured identities, download results, and copy settings. Permission restoration follows each item's `includePermissions` choice. Review warnings and read-back results; permission status can be `CompletedWithWarnings` or `NoneRequested`, not just `Completed`.

<a id="approval-finalcopy"></a>

### Approve final data copy

**Step reference:** `common.approval`. **Required generated approval step. Scope:** Per workload. **Depends on:** `reapplyPermissions`. Added when the wave execution plan is generated; no new customer configuration parameters.

Once you approve, the final data copy captures changes to the configured source paths and brings the target data up to date.
Before you approve, we recommend that you:

- Deploy and configure the application on the target virtual machine.
- Validate application and workload compatibility and complete required functional steps.

Manually stop source activity and close open files before approval to prevent further data changes.

<a id="step-finalsync"></a>

### Perform final data copy

**Step reference:** `finalSync`. **Required. Scope:** Per workload. **Depends on:** [Approve final data copy](#approval-finalcopy).

Performs the final synchronization of the configured source paths to capture changes made since the initial data transfer and bring the target data up to date.

No new customer configuration parameters. Uses the earlier copy settings and results. The final upload, download, permission reapplication, and validation apply to items whose preconfigured `includeInFinalSync` is `true`. If no item opts in, final data-transfer work isn't required; this doesn't remove the required final-copy approval or migration sign-off.

<a id="approval-signoff"></a>

### Sign off migration

**Step reference:** `common.approval`. **Required generated approval step. Scope:** Per workload. **Depends on:** `finalSync`. Added when the wave execution plan is generated; required even if cleanup isn't included. No new customer configuration parameters.

Validate the target virtual machine and application and complete the workload transition to the target virtual machine. Confirm when validation and transition are complete. Confirmation accepts the migration and authorizes staging cleanup if the preconfigured execution plan includes cleanup; the configured retention policy still applies.

<a id="step-signoff"></a>

### Update VM redeploy migration status

**Step reference:** `signOff`. **Required. Scope:** Per workload. **Depends on:** [Sign off migration](#approval-signoff).

Confirm final validation and cutover of the target virtual machine and application to accept the migration before optional cleanup.

No new customer configuration parameters.

<a id="step-cleanup"></a>

### Clean up staging resources

**Step reference:** `cleanup`. **Optional; include before execution if wanted. Scope:** Per workload. **Depends on:** `signOff`.

Removes workload-specific staging data and temporary migration resources after migration acceptance, according to the preconfigured retention policy. If this optional step was omitted from the execution plan, resources remain for manual cleanup.

No new customer configuration parameters. Cleanup uses the earlier retention decision and recorded resource ownership. With `RetainAll`, staging data is retained. Omitting cleanup retains staging data, temporary resources, and workload execution access for owner-managed cleanup.

> [!WARNING]
> **Run-owned staging data and access are removed**
>
> Under DeleteRunOwnedData the entity's staging container or share is deleted with its manifests and reports, and the target virtual machine's staging and Run Command grants are revoked. Source data, the target virtual machine and the staging account are never touched.

The destructive-cleanup warning requires acknowledgement. Preserve required reports before acknowledging that warning. Review cleanup warnings and the manual-cleanup result; source-unreachable, authentication, soft-delete-retention, or leftover Run Command conditions can require follow-up.

## Results and completion

The target virtual machine has the configured OS/data-volume layout and copied workload paths, with the requested permission treatment. Validate initial and final copy results, failed-item reports, permission read-back, and final-state results. Data-copy completion doesn't install or validate the application automatically.

Migration acceptance requires the final-copy approval, target validation and workload transition, migration sign-off approval, and migration-status step. Optional cleanup can finish as `Completed`, `CompletedWithWarnings`, or `CompletedWithManualCleanupRequired`; act on remaining residue. Neither successful migration nor cleanup deletes the source server, target virtual machine, or staging account.

## Related content

- [Azure managed disk types and restrictions](/azure/virtual-machines/disks-types)
- [Managed Run Command for Windows virtual machines](/azure/virtual-machines/windows/run-command-managed)
