---
title: "Hyper-V server migration to Azure Virtual Machines (1.1) reference"
description: "Reference for Hyper-V host-based migration to Azure Virtual Machines (1.1), including approvals, prerequisites, and step-specific parameters."
author: snehithm
ms.author: snmuvva
ms.date: 12/10/2026
ms.service: azure-migrate
ms.topic: reference
---

# Hyper-V server migration to Azure Virtual Machines reference (version 1.1)

Use this method to rehost Hyper-V virtual machines on Azure Virtual Machines through host-based replication. The Azure Site Recovery provider and Recovery Services agent run on the Hyper-V hosts; no in-guest replication agent is required. Optional test migration creates a separate virtual machine for application checks while replication continues.

## Method at a glance

| Attribute | Value |
| --- | --- |
| Method | Hyper-V rehost (`azuremigrate-vmrehost-hyperv`) |
| Based on method version | 1.1 |
| Source workload type | Server |
| Source environments | Hyper-V |
| Source versions supported | [Hyper-V host and guest support matrix](migrate-support-matrix-hyper-v-migration.md) |
| Target Azure service | Azure Virtual Machines |
| Approvals | [Enable Replication](#step-enableMigration): [Enable Migration Approval Gate](#step-approval-enableMigration) (recommended)<br>[Perform test migration](#step-testMigration): [Approve test migration](#step-approval-testMigration) (required; when perform test migration is included)<br>[Clean up test migrated VM](#step-testMigrationCleanup): [Sign-off test migration](#step-approval-testMigrationCleanup) (required; when clean up test migrated vm is included)<br>[Perform final migration](#step-migration): [Approve final migration](#step-approval-migration) (required)<br>[Clean up replication](#step-cutover): [Approve replication clean up](#step-approval-cutover) (required) |
| Outside the wave workflow | Yes. See [Work outside Azure Catalyst wave migrations](#work-outside-azure-catalyst-wave-migrations). |

## Prerequisites

You must configure all required inputs before wave execution. Azure Catalyst prefills some inputs based on discovery and assessments. Any optional inputs provided must also be valid. 

### Source

- Discover the selected virtual machines through the registered Hyper-V replication site. Hosts and cluster nodes that own them must be healthy and connected.
- Meet the [Hyper-V host and virtual machine requirements](migrate-support-matrix-hyper-v-migration.md), including administrator access for provider installation, required .NET Framework, and outbound HTTPS connectivity.
- Check guest boot and disk compatibility. Virtual machines already replicating with Azure Site Recovery or Hyper-V Replica are not supported by this migration path; shared, passthrough, and encrypted disks also require a different plan.

### Target

- Prepare the destination resource group, virtual network, and subnet, and an existing cache storage account in the target region. The method creates the migrated virtual machine and managed disks, not these landing-zone resources.
- Ensure sufficient Azure Virtual Machines quota and regional capacity, permissions to create virtual machines and write managed disks, and compatibility between virtual machine size, disks, placement, and selected security options.
- If testing, prepare an existing test virtual network and subnet before execution; an isolated network is recommended.
- Prepare any selected availability set, capacity reservation group, encryption sets, or other referenced target resources before execution.

### Azure Catalyst and migration tools

- Install and register the Azure Site Recovery provider and Recovery Services agent on every selected host or owning cluster node before execution. Setup validates registration; it does not install or register these components.
- Use an existing Standard cache account in the project subscription and target region. Premium replication storage, when used, is separate.
- Authorize vault managed-identity configuration, replication policy and container pairing, and cache-account role assignments. Setup can enable the vault identity and create or reuse the policy, pairing, and Contributor and Storage Blob Data Contributor assignments on the cache account.

## Work outside Azure Catalyst wave migrations

- **Before wave execution:** prepare source and target resources, resolve compatibility issues, configure every input for the selected steps, and prepare any saved credentials, installation artifacts, and network access.
- **Before wave execution:** install and register the host provider and Recovery Services agent; resolve unhealthy or disconnected host registrations.
- **During execution, before test cleanup approval:** validate the test virtual machine and applications, and retain test results before the test virtual machine and associated resources are deleted.
- **During execution, before final migration approval:** validate any test results, clean up any test migration, and arrange source downtime and write quiescence. Input configuration is already complete.
- **After the Azure virtual machine is created, before replication cleanup approval:** validate application behavior, complete post-migration tasks, and move traffic to Azure. Replication cleanup is a point of no return.
- **After migration:** review retained source resources and retire them separately when appropriate. Do not treat replication cleanup as source-server decommissioning or SQL IaaS registration.

## Steps

The reference lists each step, scope, requiredness, direct dependencies, and accepted configuration. Approval steps are added when the wave execution plan is generated; you do not add them manually. Each approval step is per workload. Approvals associated with optional test or cleanup actions are required only when that action is included. The replication-start approval for Hyper-V is recommended rather than required.

:::image type="complex" source="media/azure-catalyst-virtual-machine-rehost-hyperv-1-1/azure-catalyst-virtual-machine-rehost-hyperv-1-1.svg" alt-text="Flow chart of Hyper-V migration and approval dependencies, version 1.1." lightbox="media/azure-catalyst-virtual-machine-rehost-hyperv-1-1/azure-catalyst-virtual-machine-rehost-hyperv-1-1.svg":::
1. Validate Hyper-V replication provider set up (`setup`): per appliance; required. Direct dependencies: none.
2. Validate source server replication readiness (`prepareEntity`): per workload; required. Direct dependencies: Validate Hyper-V replication provider set up (setup).
3. Enable Migration Approval Gate (`common.approval`): per workload; recommended. Direct dependencies: Validate source server replication readiness (prepareEntity).
4. Enable Replication (`enableMigration`): per workload; required. Direct dependencies: Enable Migration Approval Gate (common.approval; named approval instance).
5. Wait for initial replication to complete (`waitForInitialSyncCompletion`): per workload; required. Direct dependencies: Enable Replication (enableMigration).
6. Approve test migration (`common.approval`): per workload; required; when perform test migration is included. Direct dependencies: Wait for initial replication to complete (waitForInitialSyncCompletion).
7. Perform test migration (`testMigration`): per workload; optional. Direct dependencies: Approve test migration (common.approval; named approval instance).
8. Sign-off test migration (`common.approval`): per workload; required; when clean up test migrated vm is included. Direct dependencies: Perform test migration (testMigration).
9. Clean up test migrated VM (`testMigrationCleanup`): per workload; optional; paired with test migration. Direct dependencies: Sign-off test migration (common.approval; named approval instance).
10. Approve final migration (`common.approval`): per workload; required. Direct dependencies: Wait for initial replication to complete (waitForInitialSyncCompletion).
11. Perform final migration (`migration`): per workload; required. Direct dependencies: Approve final migration (common.approval; named approval instance).
12. Approve replication clean up (`common.approval`): per workload; required. Direct dependencies: Perform final migration (migration).
13. Clean up replication (`cutover`): per workload; required. Direct dependencies: Approve replication clean up (common.approval; named approval instance).
The test branch and final migration branch both start after initial replication completes. Skipping test migration also skips its paired cleanup and the approval steps for both optional actions. Cleanup belongs to the test branch, not an independent cleanup-only path. Final migration does not have a direct dependency on test migration or test cleanup; complete any test validation and cleanup before approving final migration.
:::image-end:::

| Step name | Step reference | Required? | Scope | Depends on | Description |
| --- | --- | --- | --- | --- | --- |
| 1. [Validate Hyper-V replication provider set up](#step-setup) | `setup` | Required | Per appliance | None | This step validates the Hyper-V host-based provider setup required to orchestrate server migrations. |
| 2. [Validate source server replication readiness](#step-prepareEntity) | `prepareEntity` | Required | Per workload | [Validate Hyper-V replication provider set up](#step-setup) | This step validates server-level inputs and prerequisites required to start replication. |
| 3. [Enable Migration Approval Gate](#step-approval-enableMigration) | `common.approval` | Recommended | Per workload | [Validate source server replication readiness](#step-prepareEntity) | Recommended: review source readiness and target configuration before starting replication and initial synchronization. |
| 4. [Enable Replication](#step-enableMigration) | `enableMigration` | Required | Per workload | [Enable Migration Approval Gate](#step-approval-enableMigration) | This step enables replication for the source virtual machine. |
| 5. [Wait for initial replication to complete](#step-waitForInitialSyncCompletion) | `waitForInitialSyncCompletion` | Required | Per workload | [Enable Replication](#step-enableMigration) | This step copies the virtual machine's disks to replica disks in Azure. Completes when the first full copy of the source virtual machine is replicated to Azure. |
| 6. [Approve test migration](#step-approval-testMigration) | `common.approval` | Required; when Perform test migration is included | Per workload | [Wait for initial replication to complete](#step-waitForInitialSyncCompletion) | Once you approve, the step will proceed to begin test migration. |
| 7. [Perform test migration](#step-testMigration) | `testMigration` | Optional | Per workload | [Approve test migration](#step-approval-testMigration) | This step creates a test virtual machine from the latest recovery point in the test network you select, so you can validate the applications on Azure. The source virtual machine keeps running and delta replication continues to synchronize the ongoing changes. |
| 8. [Sign-off test migration](#step-approval-testMigrationCleanup) | `common.approval` | Required; when Clean up test migrated VM is included | Per workload | [Perform test migration](#step-testMigration) | Once you sign-off, the step will proceed to begin cleanup of test virtual machine and associated resources. |
| 9. [Clean up test migrated VM](#step-testMigrationCleanup) | `testMigrationCleanup` | Optional; paired with test migration | Per workload | [Sign-off test migration](#step-approval-testMigrationCleanup) | This step removes the test virtual machine and associated resources without stopping replication. The source virtual machine remains ready for migration. |
| 10. [Approve final migration](#step-approval-migration) | `common.approval` | Required | Per workload | [Wait for initial replication to complete](#step-waitForInitialSyncCompletion) | Once you approve, the step will proceed to begin migration. If you performed a test migration, validate the test virtual machine and clean up the test migration. Plan the source virtual machine downtime before approving. |
| 11. [Perform final migration](#step-migration) | `migration` | Required | Per workload | [Approve final migration](#step-approval-migration) | This step syncs the latest changes on the source virtual machine and creates the Azure virtual machine from the latest recovery point. |
| 12. [Approve replication clean up](#step-approval-cutover) | `common.approval` | Required | Per workload | [Perform final migration](#step-migration) | Once you approve, cutover begins. Before approving, validate the Azure virtual machine and applications, finish post-migration tasks, and move traffic to Azure. This is a point of no return. |
| 13. [Clean up replication](#step-cutover) | `cutover` | Required | Per workload | [Approve replication clean up](#step-approval-cutover) | This step completes the migration process by stopping replication and cleaning up the replication state. |

In parameter paths, `[]` identifies an array item. Required members of an optional object or array item are required when that parent is supplied. Configure these values before wave execution.

<a id="step-setup"></a>

### Validate Hyper-V replication provider set up

**Step reference:** `setup`. **Status:** Required. **Scope:** Per appliance. **Depends on:** None.

This step validates the Hyper-V host-based provider setup required to orchestrate server migrations.

This step validates the registered hosts and existing cache storage. It can configure the vault identity, replication policy, container pairing, and cache permissions; host software installation and registration remain outside the workflow.

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| <a id="parameter-cachestorageaccountid"></a>`cacheStorageAccountId` | string | Required for this step | Existing Standard cache storage account in the target region. The method validates the account; it doesn't create it. Premium replication storage, if used, requires a separate account. The cache account belongs to the project subscription. A complete `Microsoft.Storage/storageAccounts` ARM ID, including nonempty subscription, resource group, and resource name; no child-resource suffix or trailing slash. |
| <a id="parameter-hypervhosts"></a>`hyperVHosts` | array of objects | Required for this step; populated by discovery | Discovery-populated hosts or cluster nodes that own the selected virtual machines. Each must already have the Azure Site Recovery provider and Recovery Services agent installed, registered, healthy, and connected. No host credentials or registration material are entered here. At least 1 item. Additional item members are allowed. Populated by discovery and not editable. Verify that the discovered selection matches the intended source; do not enter or replace it. |
| <a id="parameter-hypervhosts[].fqdn"></a>`hyperVHosts[].fqdn` | string | Read-only; when `hyperVHosts` is supplied | FQDN of a host or cluster node that owns a selected virtual machine. Format: hostname. Part of the noneditable discovered selection. |
| <a id="parameter-hypervsitename"></a>`hyperVSiteName` | string | Required for this step; populated by discovery | Discovery-populated name or friendly name of the existing Hyper-V replication site, not a discovery-site name. All selected virtual machines must belong to this registered site.  Populated by discovery and not editable. Verify that the discovered selection matches the intended source; do not enter or replace it. |

<a id="step-prepareEntity"></a>

### Validate source server replication readiness

**Step reference:** `prepareEntity`. **Status:** Required. **Scope:** Per workload. **Depends on:** [Validate Hyper-V replication provider set up](#step-setup).

This step validates server-level inputs and prerequisites required to start replication.

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| <a id="parameter-targetnetworkid"></a>`targetNetworkId` | string | Required for this step | Existing production virtual network for the migrated virtual machine, in the target region. A complete `Microsoft.Network/virtualNetworks` ARM ID, including nonempty subscription, resource group, and resource name; no child-resource suffix or trailing slash. |
| <a id="parameter-targetresourcegroupid"></a>`targetResourceGroupId` | string | Required for this step | Existing resource group for the migrated virtual machine, managed disks, and network interfaces. The subscription in this ID is the target subscription and can differ from the project subscription. A complete resource group ARM ID: `/subscriptions/<subscription>/resourceGroups/<group>`, with nonempty path segments and no trailing slash. |
| <a id="parameter-targetsubnetname"></a>`targetSubnetName` | string | Required for this step | Existing subnet in `targetNetworkId`. Per-interface `vmNics[].targetSubnetName` settings take precedence where supplied. |
| <a id="parameter-targetvmsize"></a>`targetVmSize` | string | Required for this step | Azure virtual machine size, which determines CPU and memory. Confirm regional availability, Azure Virtual Machines quota, disk limits, and compatibility with the chosen virtual machine security type.  Review the discovery or assessment suggestion before wave execution; this setting is editable. |
| <a id="parameter-istargetvmsecurebootenabled"></a>`isTargetVmSecureBootEnabled` | boolean | Optional | Enable or disable Secure Boot. New configurations default to enabled. If omitted during execution, the tool uses disabled for `Standard` or an absent security type and enabled for `TrustedLaunch` or `ConfidentialVM`. Confirm migration support before selecting a security configuration. Default: `true`. Review the discovery or assessment suggestion before wave execution; this setting is editable. |
| <a id="parameter-targetvmsecuritytype"></a>`targetVmSecurityType` | string (enum) | Optional | Target virtual machine security type; it can't be changed after replication starts. This security setting requires a Generation 2 source. Verify source generation, OS, target virtual machine size, region, and migration-service eligibility for the selected security type. The available choices do not establish support for every source-to-target combination. Allowed values: `Standard`, `TrustedLaunch`, `ConfidentialVM`. Review the discovery or assessment suggestion before wave execution; this setting is editable. |

Reuses these settings configured before execution:

| Parameter | First-use reference | Requirement here |
| --- | --- | --- |
| [`cacheStorageAccountId`](#parameter-cachestorageaccountid) | [Validate Hyper-V replication provider set up](#step-setup) | Saved setting; first-use requirements apply |

<a id="step-approval-enableMigration"></a>

### Enable migration approval gate

**Step reference:** `common.approval`. **Status:** Recommended. **Scope:** Per workload. **Depends on:** [Validate source server replication readiness](#step-prepareEntity).

Recommended: review source readiness and target configuration before starting replication and initial synchronization.

This approval step is added when the wave execution plan is generated. It authorizes [Enable Replication](#step-enableMigration). It accepts no new customer configuration parameters.

<a id="step-enableMigration"></a>

### Enable replication

**Step reference:** `enableMigration`. **Status:** Required. **Scope:** Per workload. **Depends on:** [Enable Migration Approval Gate](#step-approval-enableMigration).

This step enables replication for the source virtual machine.

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| <a id="parameter-disks"></a>`disks` | array of objects | Required for this step | Explicit source VHDs and target managed-disk settings. Exactly one entry must identify the OS disk; no all-disks defaults are supported. Disk identity, type, encryption, and size are fixed when replication starts. At least 1 item. Additional item members are allowed. Review the discovery or assessment suggestion before wave execution; this setting is editable. |
| <a id="parameter-disks[].vhdid"></a>`disks[].vhdId` | string | When `disks` is supplied | Discovered source VHD identity for the disk selected for replication; fixed when replication starts. |
| <a id="parameter-disks[].targetdiskname"></a>`disks[].targetDiskName` | string | Optional member | Name of the migrated managed disk. Configured before execution and applied by a later target-property update. Must contain a non-whitespace character. |
| <a id="parameter-disks[].isosdisk"></a>`disks[].isOSDisk` | boolean | When `disks` is supplied | Whether this is the operating-system disk. Exactly one explicit disk entry must be true. |
| <a id="parameter-disks[].disktype"></a>`disks[].diskType` | string (enum) | When `disks` is supplied | Target managed-disk storage type. Premium SSD v2 and Ultra Disk choices apply to data disks, not the OS disk. Disk type can't change after replication starts. Use only service-supported source/region/security combinations. Confirm migration availability before choosing `PremiumV2_LRS` or `UltraSSD_LRS`; the accepted values don't establish availability for every migration. Public Hyper-V support guidance describes Ultra Disk migration as out-of-band; use a supported migration disk type and plan any conversion after migration separately. Allowed values: `Standard_LRS`, `Premium_LRS`, `StandardSSD_LRS`, `PremiumV2_LRS`, `UltraSSD_LRS`, `StandardSSD_ZRS`, `Premium_ZRS`. |
| <a id="parameter-disks[].diskencryptionsetid"></a>`disks[].diskEncryptionSetId` | string | Optional member | Existing disk encryption set resource ID for this disk or the all-disks defaults. No virtual-machine-wide encryption default is applied. Can't change after replication starts. A complete `Microsoft.Compute/diskEncryptionSets` ARM ID, including nonempty subscription, resource group, and resource name; no child-resource suffix or trailing slash. |
| <a id="parameter-disks[].confidentialdiskencryptionsetid"></a>`disks[].confidentialDiskEncryptionSetId` | string | Optional member | Existing confidential disk encryption set resource ID. Only applicable when confidential OS-disk encryption is enabled. Use only the OS disk of a Generation 2 source with `targetVmSecurityType=ConfidentialVM` and a compatible target size. Can't change after replication starts. A complete `Microsoft.Compute/diskEncryptionSets` ARM ID, including nonempty subscription, resource group, and resource name; no child-resource suffix or trailing slash. |
| <a id="parameter-disks[].disksizeingb"></a>`disks[].diskSizeInGB` | integer | Optional member | Target managed-disk size in GiB, applied when replication starts; later property updates do not resize it. |
| <a id="parameter-disks[].iops"></a>`disks[].iops` | integer | Optional member | Provisioned disk IOPS, applied when replication starts; fixed afterward. Use a disk type and virtual machine size that support the requested performance. |
| <a id="parameter-disks[].throughputinmbps"></a>`disks[].throughputInMbps` | integer | Optional member | Provisioned disk throughput in MB/s, applied when replication starts; fixed afterward. |
| <a id="parameter-ostype"></a>`osType` | string (enum) | Required for this step | Confirm the operating-system family of this source virtual machine before wave execution: Windows or Linux. This source-family setting is required to enable replication; it is not a target OS upgrade selection. Allowed values: `Windows`, `Linux`. |
| <a id="parameter-targetvmname"></a>`targetVmName` | string | Required for this step | Azure virtual machine resource name; this doesn't rename the guest host. Use 1–63 letters, digits, or hyphens; start and end with a letter or digit.  Review the discovery or assessment suggestion before wave execution; this setting is editable. |
| <a id="parameter-availabilityoptions"></a>`availabilityOptions` | string (enum) | Optional | Initial target placement: `None` prohibits both `targetAvailabilityZone` and `targetAvailabilitySetId`; `Zone` requires the zone and prohibits the set; `AvailabilitySet` requires the set and prohibits the zone. Allowed values: `None`, `Zone`, `AvailabilitySet`. |
| <a id="parameter-enablerdpontargetoption"></a>`enableRdpOnTargetOption` | string | Optional | Controls whether the method opens RDP/SSH access on the target network security group. Keep Never to avoid opening these ports, and prepare approved remote access separately. Default: `"Never"`. |
| <a id="parameter-licensetype"></a>`licenseType` | string (enum) | Optional | Windows Server or Linux license selection for the migrated virtual machine. Use license benefits only when eligible. Allowed values: `NotSpecified`, `NoLicenseType`, `WindowsServer`, `LinuxServer`. Default: `"NoLicenseType"`. Review the discovery or assessment suggestion before wave execution; this setting is editable. |
| <a id="parameter-sqlserverlicensetype"></a>`sqlServerLicenseType` | string (enum) | Optional | SQL Server license selection. `PAYG` selects pay-as-you-go licensing; `AHUB` selects eligible Azure Hybrid Benefit. This method doesn't register the virtual machine with the SQL IaaS Agent extension. Allowed values: `NotSpecified`, `NoLicenseType`, `PAYG`, `AHUB`. Review the discovery or assessment suggestion before wave execution; this setting is editable. |
| <a id="parameter-tags"></a>`tags` | object | Optional | One Azure tag map applied to the migrated virtual machine, its managed disks, and network interfaces. Any property name is allowed; each value must be string. |
| <a id="parameter-targetavailabilitysetid"></a>`targetAvailabilitySetId` | string | `availabilityOptions=AvailabilitySet` | Existing availability set for initial target placement. Required with `availabilityOptions=AvailabilitySet`; prohibited with `None` or `Zone`. A complete `Microsoft.Compute/availabilitySets` ARM ID, including nonempty subscription, resource group, and resource name; no child-resource suffix or trailing slash. |
| <a id="parameter-targetavailabilityzone"></a>`targetAvailabilityZone` | integer (enum) | `availabilityOptions=Zone` | Initial target availability zone. Required with `availabilityOptions=Zone`; prohibited with `None` or `AvailabilitySet`. Allowed values: `1`, `2`, `3`. |
| <a id="parameter-targetcapacityreservationgroupid"></a>`targetCapacityReservationGroupId` | string | Optional | Existing capacity reservation group in the target subscription and region, compatible with the selected virtual machine size. A complete `Microsoft.Compute/capacityReservationGroups` ARM ID, including nonempty subscription, resource group, and resource name; no child-resource suffix or trailing slash. |
| <a id="parameter-userselectedosname"></a>`userSelectedOSName` | string | Optional | Fallback operating-system name only when discovery cannot determine the OS. Azure Catalyst normally supplies discovered source OS information; this is not a request to re-enter discovered values. |
| <a id="parameter-vmnics"></a>`vmNics` | array of objects | Optional | Production network-interface settings and optional test-network overrides, associated with discovered NIC IDs. One included interface must be primary. Test migration preserves production settings and applies test subnet/IP overrides only; production operations ignore test-only settings.  Each item permits only the listed members. Review the discovery or assessment suggestion before wave execution; this setting is editable. |
| <a id="parameter-vmnics[].nicid"></a>`vmNics[].nicId` | string | When `vmNics` is supplied | Discovered source network-interface ID used to associate these target settings with that interface. |
| <a id="parameter-vmnics[].isprimary"></a>`vmNics[].isPrimary` | boolean | Optional member | Whether this is the primary target interface. One included interface must be primary. |
| <a id="parameter-vmnics[].selectedformigration"></a>`vmNics[].selectedForMigration` | boolean | Optional member | Whether this interface is created on the migrated virtual machine. Default: `true`. |
| <a id="parameter-vmnics[].targetsubnetname"></a>`vmNics[].targetSubnetName` | string | Optional member | Production subnet in the target virtual network for this interface; overrides the top-level production subnet. |
| <a id="parameter-vmnics[].targetnicisdhcpassigned"></a>`vmNics[].targetNicIsDhcpAssigned` | boolean | Optional member | Whether to use dynamic private IP allocation on this production or test interface. If omitted, a supplied static IP still selects static allocation; do not assume the documented default overrides that choice. Default: `true`. |
| <a id="parameter-vmnics[].targetstaticipaddress"></a>`vmNics[].targetStaticIPAddress` | string | Optional member | Static private IP in the production subnet. Omission or an empty string requests dynamic allocation. |
| <a id="parameter-vmnics[].testsubnetname"></a>`vmNics[].testSubnetName` | string | Optional member | Nonblank subnet in the test virtual network for this interface; overrides the mandatory top-level test subnet. Ignored by production operations. |
| <a id="parameter-vmnics[].testnicisdhcpassigned"></a>`vmNics[].testNicIsDhcpAssigned` | boolean | Optional member | Whether to use dynamic private IP allocation on this production or test interface. If omitted, a supplied static IP still selects static allocation; do not assume the documented default overrides that choice. Default: `true`. |
| <a id="parameter-vmnics[].teststaticipaddress"></a>`vmNics[].testStaticIPAddress` | string | Optional member | Static private IP in the test subnet. Omit to preserve the saved test IP; an empty string requests dynamic allocation. Requires exactly one selected IP configuration on this interface. |
| <a id="parameter-vmnics[].recoverynetworksecuritygroupid"></a>`vmNics[].recoveryNetworkSecurityGroupId` | string | Optional member | Existing target network security group ARM ID for this interface. A complete `Microsoft.Network/networkSecurityGroups` ARM ID, including nonempty subscription, resource group, and resource name; no child-resource suffix or trailing slash. |
| <a id="parameter-vmnics[].enableacceleratednetworking"></a>`vmNics[].enableAcceleratedNetworking` | boolean | Optional member | Whether to enable accelerated networking on this interface; choose a compatible target virtual machine size. |

Reuses these settings configured before execution:

| Parameter | First-use reference | Requirement here |
| --- | --- | --- |
| [`hyperVSiteName`](#parameter-hypervsitename) | [Validate Hyper-V replication provider set up](#step-setup) | Optional |
| [`cacheStorageAccountId`](#parameter-cachestorageaccountid) | [Validate Hyper-V replication provider set up](#step-setup) | Saved setting; first-use requirements apply |
| [`targetNetworkId`](#parameter-targetnetworkid) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`targetResourceGroupId`](#parameter-targetresourcegroupid) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`targetSubnetName`](#parameter-targetsubnetname) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`targetVmSize`](#parameter-targetvmsize) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`isTargetVmSecureBootEnabled`](#parameter-istargetvmsecurebootenabled) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`targetVmSecurityType`](#parameter-targetvmsecuritytype) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |

<a id="step-waitForInitialSyncCompletion"></a>

### Wait for initial replication to complete

**Step reference:** `waitForInitialSyncCompletion`. **Status:** Required. **Scope:** Per workload. **Depends on:** [Enable Replication](#step-enableMigration).

This step copies the virtual machine's disks to replica disks in Azure. Completes when the first full copy of the source virtual machine is replicated to Azure.

Initial-copy progress alone is not sufficient: a usable recovery point must be available. Replication readiness continues to be monitored while later approvals are pending.

Reuses these settings configured before execution:

| Parameter | First-use reference | Requirement here |
| --- | --- | --- |
| [`disks`](#parameter-disks) | [Enable Replication](#step-enableMigration) | Optional |
| [`enableRdpOnTargetOption`](#parameter-enablerdpontargetoption) | [Enable Replication](#step-enableMigration) | Optional |
| [`hyperVSiteName`](#parameter-hypervsitename) | [Validate Hyper-V replication provider set up](#step-setup) | Optional |
| [`licenseType`](#parameter-licensetype) | [Enable Replication](#step-enableMigration) | Optional |
| [`sqlServerLicenseType`](#parameter-sqlserverlicensetype) | [Enable Replication](#step-enableMigration) | Optional |
| [`tags`](#parameter-tags) | [Enable Replication](#step-enableMigration) | Optional |
| [`targetAvailabilitySetId`](#parameter-targetavailabilitysetid) | [Enable Replication](#step-enableMigration) | `availabilityOptions=AvailabilitySet` |
| [`targetAvailabilityZone`](#parameter-targetavailabilityzone) | [Enable Replication](#step-enableMigration) | `availabilityOptions=Zone` |
| [`targetCapacityReservationGroupId`](#parameter-targetcapacityreservationgroupid) | [Enable Replication](#step-enableMigration) | Optional |
| [`targetVmName`](#parameter-targetvmname) | [Enable Replication](#step-enableMigration) | Optional |
| [`userSelectedOSName`](#parameter-userselectedosname) | [Enable Replication](#step-enableMigration) | Optional |
| [`vmNics`](#parameter-vmnics) | [Enable Replication](#step-enableMigration) | Optional |
| [`targetNetworkId`](#parameter-targetnetworkid) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`targetResourceGroupId`](#parameter-targetresourcegroupid) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`targetSubnetName`](#parameter-targetsubnetname) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`targetVmSize`](#parameter-targetvmsize) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |

<a id="step-approval-testMigration"></a>

### Approve test migration

**Step reference:** `common.approval`. **Status:** Required; when Perform test migration is included. **Scope:** Per workload. **Depends on:** [Wait for initial replication to complete](#step-waitForInitialSyncCompletion).

Once you approve, the step will proceed to begin test migration.

This approval step is added when the wave execution plan is generated. It authorizes [Perform test migration](#step-testMigration). It accepts no new customer configuration parameters.

<a id="step-testMigration"></a>

### Perform test migration

**Step reference:** `testMigration`. **Status:** Optional. **Scope:** Per workload. **Depends on:** [Approve test migration](#step-approval-testMigration).

This step creates a test virtual machine from the latest recovery point in the test network you select, so you can validate the applications on Azure. The source virtual machine keeps running and delta replication continues to synchronize the ongoing changes.

Include this optional step only with its test-network settings configured before execution. Validate the resulting test virtual machine yourself. Test subnet and IP overrides do not replace saved production networking.

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| <a id="parameter-testnetworkid"></a>`testNetworkId` | string | Required when test migration is included | Existing virtual network for the test virtual machine, in the target region. Required and nonblank when test migration is included; use a usable resource ID, not null. An isolated, non-production network is recommended. A complete `Microsoft.Network/virtualNetworks` ARM ID, including nonempty subscription, resource group, and resource name; no child-resource suffix or trailing slash. |
| <a id="parameter-testsubnetname"></a>`testSubnetName` | string | Required when test migration is included | Existing subnet in the test network. Required and nonblank when test migration is included, including when per-interface test subnet overrides are configured. Used for interfaces without an explicit test subnet override. At least 1 character. Must contain a non-whitespace character. |
| <a id="parameter-osupgradeversion"></a>`osUpgradeVersion` | string | Optional | Optional Windows Server target version for an operating-system upgrade during test or final migration. Windows-only; public migration tutorials identify this upgrade capability as preview. Verify availability, supported upgrade paths, and application compatibility before execution. |

Reuses these settings configured before execution:

| Parameter | First-use reference | Requirement here |
| --- | --- | --- |
| [`vmNics`](#parameter-vmnics) | [Enable Replication](#step-enableMigration) | Optional |

<a id="step-approval-testMigrationCleanup"></a>

### Sign off test migration

**Step reference:** `common.approval`. **Status:** Required; when Clean up test migrated VM is included. **Scope:** Per workload. **Depends on:** [Perform test migration](#step-testMigration).

Once you sign-off, the step will proceed to begin cleanup of test virtual machine and associated resources.

This approval step is added when the wave execution plan is generated. It authorizes [Clean up test migrated VM](#step-testMigrationCleanup). It accepts no new customer configuration parameters.

<a id="step-testMigrationCleanup"></a>

### Clean up test migrated VM

**Step reference:** `testMigrationCleanup`. **Status:** Optional; paired with test migration. **Scope:** Per workload. **Depends on:** [Sign-off test migration](#step-approval-testMigrationCleanup).

This step removes the test virtual machine and associated resources without stopping replication. The source virtual machine remains ready for migration.

This is the cleanup half of the optional test branch. If you skip test migration, this step and its approval are skipped automatically. When testing is performed, retain the results and complete its paired cleanup before final migration approval.

No new customer configuration parameters. This step uses the saved settings and replication results from preceding steps.

<a id="step-approval-migration"></a>

### Approve final migration

**Step reference:** `common.approval`. **Status:** Required. **Scope:** Per workload. **Depends on:** [Wait for initial replication to complete](#step-waitForInitialSyncCompletion).

Once you approve, the step will proceed to begin migration. If you performed a test migration, validate the test virtual machine and clean up the test migration. Plan the source virtual machine downtime before approving.

This approval step is added when the wave execution plan is generated. It authorizes [Perform final migration](#step-migration). It accepts no new customer configuration parameters.

<a id="step-migration"></a>

### Perform final migration

**Step reference:** `migration`. **Status:** Required. **Scope:** Per workload. **Depends on:** [Approve final migration](#step-approval-migration).

This step syncs the latest changes on the source virtual machine and creates the Azure virtual machine from the latest recovery point.

This action synchronizes the latest source changes before creating the production virtual machine. All target settings, including those applied by the final target-property update, were configured before execution and are not an invitation to edit an active run.

Reuses these settings configured before execution:

| Parameter | First-use reference | Requirement here |
| --- | --- | --- |
| [`disks`](#parameter-disks) | [Enable Replication](#step-enableMigration) | Optional |
| [`enableRdpOnTargetOption`](#parameter-enablerdpontargetoption) | [Enable Replication](#step-enableMigration) | Optional |
| [`licenseType`](#parameter-licensetype) | [Enable Replication](#step-enableMigration) | Optional |
| [`osUpgradeVersion`](#parameter-osupgradeversion) | [Perform test migration](#step-testMigration) | Optional |
| [`sqlServerLicenseType`](#parameter-sqlserverlicensetype) | [Enable Replication](#step-enableMigration) | Optional |
| [`tags`](#parameter-tags) | [Enable Replication](#step-enableMigration) | Optional |
| [`targetAvailabilitySetId`](#parameter-targetavailabilitysetid) | [Enable Replication](#step-enableMigration) | `availabilityOptions=AvailabilitySet` |
| [`targetAvailabilityZone`](#parameter-targetavailabilityzone) | [Enable Replication](#step-enableMigration) | `availabilityOptions=Zone` |
| [`targetCapacityReservationGroupId`](#parameter-targetcapacityreservationgroupid) | [Enable Replication](#step-enableMigration) | Optional |
| [`targetNetworkId`](#parameter-targetnetworkid) | [Validate source server replication readiness](#step-prepareEntity) | Optional |
| [`targetResourceGroupId`](#parameter-targetresourcegroupid) | [Validate source server replication readiness](#step-prepareEntity) | Optional |
| [`targetSubnetName`](#parameter-targetsubnetname) | [Validate source server replication readiness](#step-prepareEntity) | Optional |
| [`targetVmName`](#parameter-targetvmname) | [Enable Replication](#step-enableMigration) | Optional |
| [`targetVmSize`](#parameter-targetvmsize) | [Validate source server replication readiness](#step-prepareEntity) | Optional |
| [`userSelectedOSName`](#parameter-userselectedosname) | [Enable Replication](#step-enableMigration) | Optional |
| [`vmNics`](#parameter-vmnics) | [Enable Replication](#step-enableMigration) | Optional |

<a id="step-approval-cutover"></a>

### Approve replication clean up

**Step reference:** `common.approval`. **Status:** Required. **Scope:** Per workload. **Depends on:** [Perform final migration](#step-migration).

Once you approve, cutover begins. Before approving, validate the Azure virtual machine and applications, finish post-migration tasks, and move traffic to Azure. This is a point of no return.

This approval step is added when the wave execution plan is generated. It authorizes [Clean up replication](#step-cutover). It accepts no new customer configuration parameters.

<a id="step-cutover"></a>

### Clean up replication

**Step reference:** `cutover`. **Status:** Required. **Scope:** Per workload. **Depends on:** [Approve replication clean up](#step-approval-cutover).

This step completes the migration process by stopping replication and cleaning up the replication state.

No new customer configuration parameters. This step uses the saved settings and replication results from preceding steps.

## Results and completion

Successful final migration creates an Azure virtual machine from the replicated managed disks. Verify that migration completed successfully and that the destination virtual machine exists; virtual machine creation does not establish application readiness.

If test migration was included, validate application behavior and clean up its test resources through the paired cleanup step. Before approving production replication cleanup, validate the Azure virtual machine and applications, complete post-migration tasks, and move traffic to Azure. Successful replication cleanup stops replication and removes replication state; it is not source-server retirement.

## Related content

- [Migrate Hyper-V virtual machines](tutorial-migrate-hyper-v.md)
- [Hyper-V migration support matrix](migrate-support-matrix-hyper-v-migration.md)
