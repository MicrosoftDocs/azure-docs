---
title: "Agent-based server migration to Azure Virtual Machines (1.1) reference"
description: "Reference for VMware and physical server agent-based migration to Azure Virtual Machines (1.1), including approvals, prerequisites, and step-specific parameters."
author: snehithm
ms.author: snmuvva
ms.date: 12/10/2026
ms.service: azure-migrate
ms.topic: reference
---

# Agent-based server migration to Azure Virtual Machines reference (version 1.1)

Use this method to rehost discovered VMware virtual machines and physical servers on Azure Virtual Machines through modernized agent-based replication. The Mobility service on each source server sends changes through an existing replication appliance to replica disks in Azure. Optional test migration creates a separate virtual machine for application checks while replication continues.

## Method at a glance

| Attribute | Value |
| --- | --- |
| Method | Modernized agent-based rehost (`azuremigrate-vmrehost-agentbased`) |
| Based on method version | 1.1 |
| Source workload type | Server |
| Source environments | VMware and physical servers |
| Source versions supported | [VMware agent-based requirements](migrate-support-matrix-vmware-migration.md#vmware-vsphere-requirements-agent-based) and [Mobility service OS support](../site-recovery/vmware-physical-azure-support-matrix.md#replicated-machines) |
| Target Azure service | Azure Virtual Machines |
| Approvals | [Enable Replication](#step-enableMigration): [Acknowledge mobility agent installation on source server](#step-approval-enableMigration) (required)<br>[Perform test migration](#step-testMigration): [Approve test migration](#step-approval-testMigration) (required; when perform test migration is included)<br>[Clean up test migrated VM](#step-testMigrationCleanup): [Sign-off test migration](#step-approval-testMigrationCleanup) (required; when clean up test migrated vm is included)<br>[Perform final migration](#step-migration): [Approve final migration](#step-approval-migration) (required)<br>[Clean up replication](#step-cutover): [Approve replication clean up](#step-approval-cutover) (required) |
| Outside the wave workflow | Yes. See [Work outside Azure Catalyst wave migrations](#work-outside-azure-catalyst-wave-migrations). |

## Prerequisites

You must configure all required inputs before wave execution. Azure Catalyst prefills some inputs based on discovery and assessments. Any optional inputs provided must also be valid. 

### Source

- Discover and register each source server through its replication appliance; resolve source readiness issues before replication.
- Prepare the Mobility service: either install and register it manually, or save an eligible installation account on the replication appliance and meet the push-installation prerequisites. Keep secret credential values outside wave inputs.
- Check the applicable source OS, disk, boot, and connectivity requirements in the linked support guidance. Complete any required guest changes before migration.

### Target

- Prepare the destination resource group, virtual network, and subnet, and an existing cache storage account in the target region. The method creates the migrated virtual machine and managed disks, not these landing-zone resources.
- Ensure sufficient Azure Virtual Machines quota and regional capacity, permissions to create virtual machines and write managed disks, and compatibility between virtual machine size, disks, placement, and selected security options.
- If testing, prepare an existing test virtual network and subnet before execution; an isolated network is recommended.
- Prepare any selected availability set, capacity reservation group, encryption sets, or other referenced target resources before execution.

### Azure Catalyst and migration tools

- Deploy and register a modernized replication appliance and keep its required components healthy. A discovery-only appliance is not a replacement for the replication appliance.
- For credential-based push installation, the appliance push installer and saved account must be usable; manual installation remains your responsibility for credentialless replication.

## Work outside Azure Catalyst wave migrations

- **Before wave execution:** prepare source and target resources, resolve compatibility issues, configure every input for the selected steps, and prepare any saved credentials, installation artifacts, and network access.
- **Before wave execution:** deploy/register the replication appliance and complete manual Mobility service installation and registration, or prepare the account, permissions, and connectivity for push installation.
- **During execution, before test cleanup approval:** validate the test virtual machine and applications, and retain test results before the test virtual machine and associated resources are deleted.
- **During execution, before final migration approval:** validate any test results, clean up any test migration, and arrange source downtime and write quiescence. Input configuration is already complete.
- **During execution, before final migration approval:** verify that the selected recovery point meets the data-loss tolerance. A source shutdown attempt does not guarantee a final replication cycle or select a newer point.
- **After the Azure virtual machine is created, before replication cleanup approval:** validate application behavior, complete post-migration tasks, and move traffic to Azure. Replication cleanup is a point of no return.
- **After migration:** review retained source resources and retire them separately when appropriate. Do not treat replication cleanup as source-server decommissioning or SQL IaaS registration.

## Steps

The reference lists each step, scope, requiredness, direct dependencies, and accepted configuration. Approval steps are added when the wave execution plan is generated; you do not add them manually. Each approval step is per workload. Approvals associated with optional test or cleanup actions are required only when that action is included.

:::image type="complex" source="media/azure-catalyst-server-rehost-agent-based-1-1/azure-catalyst-server-rehost-agent-based-1-1.svg" alt-text="Flow chart of agent-based migration and approval dependencies, version 1.1." lightbox="media/azure-catalyst-server-rehost-agent-based-1-1/azure-catalyst-server-rehost-agent-based-1-1.svg":::
1. Validate agent-based replication appliance setup (`setup`): per appliance; required. Direct dependencies: none.
2. Validate source server replication readiness (`prepareEntity`): per workload; required. Direct dependencies: Validate agent-based replication appliance setup (setup).
3. Acknowledge mobility agent installation on source server (`common.approval`): per workload; required. Direct dependencies: Validate source server replication readiness (prepareEntity).
4. Enable Replication (`enableMigration`): per workload; required. Direct dependencies: Acknowledge mobility agent installation on source server (common.approval; named approval instance).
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
| 1. [Validate agent-based replication appliance setup](#step-setup) | `setup` | Required | Per appliance | None | This step validates the shared appliance setup required to orchestrate agent-based server migrations. |
| 2. [Validate source server replication readiness](#step-prepareEntity) | `prepareEntity` | Required | Per workload | [Validate agent-based replication appliance setup](#step-setup) | This step validates server-level inputs and prerequisites required to start replication. |
| 3. [Acknowledge mobility agent installation on source server](#step-approval-enableMigration) | `common.approval` | Required | Per workload | [Validate source server replication readiness](#step-prepareEntity) | Confirm the Mobility agent is manually installed on source servers, or ensure prerequisites for automated push installation are met. See [https://learn.microsoft.com/en-us/azure/site-recovery/vmware-physical-mobility-service-overview](../site-recovery/vmware-physical-mobility-service-overview.md). |
| 4. [Enable Replication](#step-enableMigration) | `enableMigration` | Required | Per workload | [Acknowledge mobility agent installation on source server](#step-approval-enableMigration) | This step enables replication for the source server. |
| 5. [Wait for initial replication to complete](#step-waitForInitialSyncCompletion) | `waitForInitialSyncCompletion` | Required | Per workload | [Enable Replication](#step-enableMigration) | This step copies the server's disks to replica disks in Azure. Completes when the first full copy of the source server is replicated to Azure. |
| 6. [Approve test migration](#step-approval-testMigration) | `common.approval` | Required; when Perform test migration is included | Per workload | [Wait for initial replication to complete](#step-waitForInitialSyncCompletion) | Once you approve, the step will proceed to begin test migration. |
| 7. [Perform test migration](#step-testMigration) | `testMigration` | Optional | Per workload | [Approve test migration](#step-approval-testMigration) | This step creates a test virtual machine from the selected recovery point in the test network you select, so you can validate the applications on Azure. The source server keeps running and delta replication continues to synchronize the ongoing changes. |
| 8. [Sign-off test migration](#step-approval-testMigrationCleanup) | `common.approval` | Required; when `Clean up test migrated VM` is included | Per workload | [Perform test migration](#step-testMigration) | Once you sign-off, the step will proceed to begin cleanup of test virtual machine and associated resources. |
| 9. [Clean up test migrated VM](#step-testMigrationCleanup) | `testMigrationCleanup` | Optional; paired with test migration | Per workload | [Sign-off test migration](#step-approval-testMigrationCleanup) | This step removes the test virtual machine and associated resources without stopping replication. The source server remains ready for migration. |
| 10. [Approve final migration](#step-approval-migration) | `common.approval` | Required | Per workload | [Wait for initial replication to complete](#step-waitForInitialSyncCompletion) | Once you approve, the step will proceed to begin migration. If you performed a test migration, validate the test virtual machine and clean up the test migration. Plan the source server downtime before approving. |
| 11. [Perform final migration](#step-migration) | `migration` | Required | Per workload | [Approve final migration](#step-approval-migration) | This step creates the Azure virtual machine from the selected recovery point. |
| 12. [Approve replication clean up](#step-approval-cutover) | `common.approval` | Required | Per workload | [Perform final migration](#step-migration) | Once you approve, cutover begins. Before approving, validate the Azure virtual machine and applications, finish post-migration tasks, and move traffic to Azure. This is a point of no return. |
| 13. [Clean up replication](#step-cutover) | `cutover` | Required | Per workload | [Approve replication clean up](#step-approval-cutover) | This step completes the migration process by stopping replication and cleaning up the replication state. |

In parameter paths, `[]` identifies an array item. Required members of an optional object or array item are required when that parent is supplied. Configure these values before wave execution.

<a id="step-setup"></a>

### Validate agent-based replication appliance setup

**Step reference:** `setup`. **Status:** Required. **Scope:** Per appliance. **Depends on:** None.

This step validates the shared appliance setup required to orchestrate agent-based server migrations.

This step validates the existing appliance and its replication setup; it does not deploy the appliance or install the source Mobility service.

No new customer configuration parameters. This step uses the saved settings and replication results from preceding steps.

<a id="step-prepareEntity"></a>

### Validate source server replication readiness

**Step reference:** `prepareEntity`. **Status:** Required. **Scope:** Per workload. **Depends on:** [Validate agent-based replication appliance setup](#step-setup).

This step validates server-level inputs and prerequisites required to start replication.

Prepare the credential strategy, disks, security, and placement before execution. Disk type and encryption selections are fixed once replication starts. For custom recovery-point selection, configure the point ID before execution. No secret credential values are accepted here.

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| <a id="parameter-cachestorageaccountid"></a>`cacheStorageAccountId` | string | Required for this step | Existing cache storage account in the target region. The method validates the account; it doesn't create it. A complete `Microsoft.Storage/storageAccounts` ARM ID, including nonempty subscription, resource group, and resource name; no child-resource suffix or trailing slash. |
| <a id="parameter-credentialtype"></a>`credentialType` | string (enum) | Required for this step | How to install the Mobility service. `credentialbased` uses a saved account for push installation; `credentialless` requires manual installation and registration before replication. Select the strategy explicitly. Allowed values: `credentialless`, `credentialbased`. |
| <a id="parameter-targetnetworkid"></a>`targetNetworkId` | string | Required for this step | Existing production virtual network for the migrated virtual machine, in the target region. A complete `Microsoft.Network/virtualNetworks` ARM ID, including nonempty subscription, resource group, and resource name; no child-resource suffix or trailing slash. |
| <a id="parameter-targetresourcegroupid"></a>`targetResourceGroupId` | string | Required for this step | Existing resource group for the migrated virtual machine, managed disks, and network interfaces. A complete resource group ARM ID: `/subscriptions/<subscription>/resourceGroups/<group>`, with nonempty path segments and no trailing slash. |
| <a id="parameter-targetsubnetname"></a>`targetSubnetName` | string | Required for this step | Existing subnet in `targetNetworkId`. Per-interface `vmNics[].targetSubnetName` settings take precedence where supplied. At least 1 character. |
| <a id="parameter-targetvmname"></a>`targetVmName` | string | Required for this step | Azure virtual machine resource name; this does not rename the guest host. Use a name that complies with Azure Virtual Machines naming requirements. Public migration guidance limits virtual machine names to 1–63 characters; use that narrower range. At least 1 character. At most 64 characters. Review the discovery or assessment suggestion before wave execution; this setting is editable. |
| <a id="parameter-targetvmsize"></a>`targetVmSize` | string | Required for this step | Azure virtual machine size, which determines CPU and memory. Confirm regional availability, Azure Virtual Machines quota, disk limits, and compatibility with the chosen virtual machine security type. At least 1 character. Review the discovery or assessment suggestion before wave execution; this setting is editable. |
| <a id="parameter-credentialsfriendlyname"></a>`CredentialsFriendlyname` | string | `credentialType=credentialbased` | Friendly name of one saved source account on the selected replication appliance. Required for `credentialbased`; omit for `credentialless`. Match the saved display name without adding or removing whitespace; matching ignores case. Zero or multiple matches fail validation. Save the account and meet push-installation permissions and connectivity requirements before execution; do not enter a password here. At least 1 character. Must contain a non-whitespace character. |
| <a id="parameter-availabilityoptions"></a>`availabilityOptions` | string (enum) | Optional | Initial target placement: `None` prohibits both `targetAvailabilityZone` and `targetAvailabilitySetId`; `Zone` requires the zone and prohibits the set; `AvailabilitySet` requires the set and prohibits the zone. Allowed values: `None`, `Zone`, `AvailabilitySet`. |
| <a id="parameter-diskdefaults"></a>`diskDefaults` | object | When explicit `disks` is not used | Settings applied to all selected source disks. Supply either `diskDefaults` or explicit `disks`, never both. Configure the selected alternative before execution. No additional members are allowed. |
| <a id="parameter-diskdefaults.logstorageaccountid"></a>`diskDefaults.logStorageAccountId` | string | When `diskDefaults` is supplied | Existing cache storage account resource ID for this disk or the all-disks defaults. |
| <a id="parameter-diskdefaults.disktype"></a>`diskDefaults.diskType` | string (enum) | When `diskDefaults` is supplied | Storage type applied to all selected disks, including the OS disk. Choose an OS-disk-supported type; do not apply the data-disk-only Premium SSD v2 or Ultra Disk choice to all disks. This choice cannot change after replication starts. Check service support for the selected region and virtual machine security type. Allowed values: `Standard_LRS`, `Premium_LRS`, `StandardSSD_LRS`, `PremiumV2_LRS`, `UltraSSD_LRS`, `StandardSSD_ZRS`, `Premium_ZRS`. |
| <a id="parameter-diskdefaults.diskencryptionsetid"></a>`diskDefaults.diskEncryptionSetId` | string | Optional member | Existing disk encryption set resource ID for this disk or the all-disks defaults. No virtual-machine-wide encryption default is applied. Can't change after replication starts. A complete `Microsoft.Compute/diskEncryptionSets` ARM ID, including nonempty subscription, resource group, and resource name; no child-resource suffix or trailing slash. |
| <a id="parameter-diskdefaults.confidentialdiskencryptionsetid"></a>`diskDefaults.confidentialDiskEncryptionSetId` | string | Optional member | Existing confidential disk encryption set resource ID. Only applicable when confidential OS-disk encryption is enabled. Use a compatible confidential virtual machine and OS disk. Can't change after replication starts. A complete `Microsoft.Compute/diskEncryptionSets` ARM ID, including nonempty subscription, resource group, and resource name; no child-resource suffix or trailing slash. |
| <a id="parameter-diskdefaults.iops"></a>`diskDefaults.iops` | integer | Optional member | Provisioned disk IOPS, applied when replication starts; fixed afterward. Use a disk type and virtual machine size that support the requested performance. Minimum: 0. |
| <a id="parameter-diskdefaults.throughputinmbps"></a>`diskDefaults.throughputInMbps` | integer | Optional member | Provisioned disk throughput in Mbps, applied when replication starts; fixed afterward. Minimum: 0. |
| <a id="parameter-diskdefaults.disksizeingb"></a>`diskDefaults.diskSizeInGB` | integer | Optional member | Target managed-disk size in GiB, applied when replication starts; later property updates do not resize it. Minimum: 1. |
| <a id="parameter-disks"></a>`disks` | array of objects | When `diskDefaults` is not used | Explicit source disks and target managed-disk settings. Supply either `disks` or `diskDefaults`, never both; one alternative is needed to configure replication. Exactly one explicit disk must be the OS disk. At least 1 item. Each item permits only the listed members. Review the discovery or assessment suggestion before wave execution; this setting is editable. |
| <a id="parameter-disks[].diskid"></a>`disks[].diskId` | string | When `disks` is supplied | Discovered source disk identity for the disk selected for replication. At least 1 character. |
| <a id="parameter-disks[].isosdisk"></a>`disks[].isOSDisk` | boolean | When `disks` is supplied | Whether this is the operating-system disk. Exactly one explicit disk entry must be true. |
| <a id="parameter-disks[].logstorageaccountid"></a>`disks[].logStorageAccountId` | string | When `disks` is supplied | Existing cache storage account resource ID for this disk or the all-disks defaults. |
| <a id="parameter-disks[].disktype"></a>`disks[].diskType` | string (enum) | When `disks` is supplied | Target managed-disk storage type. Premium SSD v2 and Ultra Disk choices apply to data disks, not the OS disk. Disk type can't change after replication starts. Use only service-supported source/region/security combinations. Confirm migration availability before choosing `PremiumV2_LRS` or `UltraSSD_LRS`; the accepted values don't establish availability for every migration. Check the linked agent-based support guidance before selecting advanced disk types. Allowed values: `Standard_LRS`, `Premium_LRS`, `StandardSSD_LRS`, `PremiumV2_LRS`, `UltraSSD_LRS`, `StandardSSD_ZRS`, `Premium_ZRS`. |
| <a id="parameter-disks[].diskencryptionsetid"></a>`disks[].diskEncryptionSetId` | string | Optional member | Existing disk encryption set resource ID for this disk or the all-disks defaults. No virtual-machine-wide encryption default is applied. Can't change after replication starts. A complete `Microsoft.Compute/diskEncryptionSets` ARM ID, including nonempty subscription, resource group, and resource name; no child-resource suffix or trailing slash. |
| <a id="parameter-disks[].confidentialdiskencryptionsetid"></a>`disks[].confidentialDiskEncryptionSetId` | string | Optional member | Existing confidential disk encryption set resource ID. Only applicable when confidential OS-disk encryption is enabled. Use a compatible confidential virtual machine and OS disk. Can't change after replication starts. A complete `Microsoft.Compute/diskEncryptionSets` ARM ID, including nonempty subscription, resource group, and resource name; no child-resource suffix or trailing slash. |
| <a id="parameter-disks[].iops"></a>`disks[].iops` | integer | Optional member | Provisioned disk IOPS, applied when replication starts; fixed afterward. Use a disk type and virtual machine size that support the requested performance. Minimum: 0. |
| <a id="parameter-disks[].throughputinmbps"></a>`disks[].throughputInMbps` | integer | Optional member | Provisioned disk throughput in Mbps, applied when replication starts; fixed afterward. Minimum: 0. |
| <a id="parameter-disks[].disksizeingb"></a>`disks[].diskSizeInGB` | integer | Optional member | Target managed-disk size in GiB, applied when replication starts; later property updates do not resize it. Minimum: 1. |
| <a id="parameter-disks[].targetdiskname"></a>`disks[].targetDiskName` | string | Optional member | Name of the migrated managed disk. Configured before execution and applied by a later target-property update. |
| <a id="parameter-istargetvmconfidentialencryptionenabled"></a>`isTargetVmConfidentialEncryptionEnabled` | boolean | Optional | Encrypt the target OS disk using keys bound to the virtual machine's trusted platform module. Configure only for a compatible confidential virtual machine and OS disk.  Review the discovery or assessment suggestion before wave execution; this setting is editable. |
| <a id="parameter-istargetvmmonitoringenabled"></a>`isTargetVmMonitoringEnabled` | boolean | Optional | Enable or disable integrity monitoring on the target virtual machine.  Review the discovery or assessment suggestion before wave execution; this setting is editable. |
| <a id="parameter-istargetvmsecurebootenabled"></a>`isTargetVmSecureBootEnabled` | boolean | Optional | Enable or disable Secure Boot. New configurations default to enabled. If omitted during execution, the tool uses disabled for `Standard` or an absent security type and enabled for `TrustedLaunch` or `ConfidentialVM`. Confirm migration support before selecting a security configuration. Default: `true`. Review the discovery or assessment suggestion before wave execution; this setting is editable. |
| <a id="parameter-istargetvmtpmenabled"></a>`isTargetVmTpmEnabled` | boolean | Optional | Enable or disable the target virtual machine trusted platform module.  Review the discovery or assessment suggestion before wave execution; this setting is editable. |
| <a id="parameter-licensetype"></a>`licenseType` | string (enum) | Optional | Windows Server or Linux license selection for the migrated virtual machine. Use license benefits only when eligible. Allowed values: `NotSpecified`, `NoLicenseType`, `WindowsServer`, `LinuxServer`. Default: `"NoLicenseType"`. Review the discovery or assessment suggestion before wave execution; this setting is editable. |
| <a id="parameter-multivmgroupname"></a>`multiVmGroupName` | string | Optional | Multi-virtual-machine replication group name for this server. |
| <a id="parameter-osupgradeversion"></a>`osUpgradeVersion` | string | Optional | Optional Windows Server target version for an operating-system upgrade during test or final migration. Windows-only; public migration tutorials identify this upgrade capability as preview. Verify availability, supported upgrade paths, and application compatibility before execution. |
| <a id="parameter-recoverypointselection"></a>`recoveryPointSelection` | string (enum) | Optional | Select the latest usable recovery point (`Latest`) or the preconfigured `requestedRecoveryPointId` (`Custom`). The selection is made during initial synchronization readiness, not refreshed automatically by final migration. Allowed values: `Latest`, `Custom`. Default: `"Latest"`. Review the discovery or assessment suggestion before wave execution; this setting is editable. |
| <a id="parameter-requestedrecoverypointid"></a>`requestedRecoveryPointId` | string | `recoveryPointSelection=Custom` | Recovery point ID required when `recoveryPointSelection=Custom`. Configure it before execution. |
| <a id="parameter-seedmanageddisktags"></a>`seedManagedDiskTags` | object | Optional | Azure tags for replica managed disks created during replication. Configure before execution. These tags can't change after replication starts. Any property name is allowed; each value must be string. Each value is at most 256 characters. |
| <a id="parameter-sqlserverlicensetype"></a>`sqlServerLicenseType` | string (enum) | Optional | SQL Server license selection. `PAYG` selects pay-as-you-go licensing; `AHUB` selects eligible Azure Hybrid Benefit. This method doesn't register the virtual machine with the SQL IaaS Agent extension. Allowed values: `NotSpecified`, `NoLicenseType`, `PAYG`, `AHUB`. Review the discovery or assessment suggestion before wave execution; this setting is editable. |
| <a id="parameter-targetavailabilitysetid"></a>`targetAvailabilitySetId` | string | `availabilityOptions=AvailabilitySet` | Existing availability set for initial target placement. Required with `availabilityOptions=AvailabilitySet`; prohibited with `None` or `Zone`. A complete `Microsoft.Compute/availabilitySets` ARM ID, including nonempty subscription, resource group, and resource name; no child-resource suffix or trailing slash. |
| <a id="parameter-targetavailabilityzone"></a>`targetAvailabilityZone` | integer (enum) | `availabilityOptions=Zone` | Initial target availability zone. Required with `availabilityOptions=Zone`; prohibited with `None` or `AvailabilitySet`. Allowed values: `1`, `2`, `3`. |
| <a id="parameter-targetbootdiagnosticsstorageaccountid"></a>`targetBootDiagnosticsStorageAccountId` | string | Optional | Existing storage account resource ID for target virtual machine boot diagnostics. |
| <a id="parameter-targetcapacityreservationgroupid"></a>`targetCapacityReservationGroupId` | string | Optional | Existing capacity reservation group in the target subscription and region, compatible with the selected virtual machine size. |
| <a id="parameter-targetdisktags"></a>`targetDiskTags` | object | Optional | Azure tags for the migrated managed disks. Any property name is allowed; each value must be string. Each value is at most 256 characters. |
| <a id="parameter-targetnictags"></a>`targetNicTags` | object | Optional | Azure tags for the migrated network interfaces. Any property name is allowed; each value must be string. Each value is at most 256 characters. |
| <a id="parameter-targetproximityplacementgroupid"></a>`targetProximityPlacementGroupId` | string | Optional | Existing proximity placement group resource ID for the target virtual machine. |
| <a id="parameter-targetvmsecuritytype"></a>`targetVmSecurityType` | string (enum) | Optional | Target virtual machine security type; it can't be changed after replication starts. Verify source generation, OS, target virtual machine size, region, and migration-service eligibility for the selected security type. The available choices do not establish support for every source-to-target combination. Allowed values: `Standard`, `TrustedLaunch`, `ConfidentialVM`. Review the discovery or assessment suggestion before wave execution; this setting is editable. |
| <a id="parameter-targetvmtags"></a>`targetVmTags` | object | Optional | Azure tags for the migrated virtual machine. Any property name is allowed; each value must be string. Each value is at most 256 characters. |
| <a id="parameter-userselectedosname"></a>`userSelectedOSName` | string | Optional | Fallback operating-system name only when discovery cannot determine the OS. Azure Catalyst normally supplies discovered source OS information; this is not a request to re-enter discovered values.  Review the discovery or assessment suggestion before wave execution; this setting is editable. |
| <a id="parameter-vmnics"></a>`vmNics` | array of objects | Optional | Production network-interface settings and optional test-network overrides, associated with discovered NIC IDs. One included interface must be primary. Test migration preserves production settings and applies test subnet/IP overrides only; production operations ignore test-only settings.  Each item permits only the listed members. Review the discovery or assessment suggestion before wave execution; this setting is editable. |
| <a id="parameter-vmnics[].nicid"></a>`vmNics[].nicId` | string | When `vmNics` is supplied | Discovered source network-interface ID used to associate these target settings with that interface. |
| <a id="parameter-vmnics[].isprimarynic"></a>`vmNics[].isPrimaryNic` | boolean | When `vmNics` is supplied | Whether this is the primary target interface. One included interface must be primary. |
| <a id="parameter-vmnics[].isselectedforfailover"></a>`vmNics[].isSelectedForFailover` | boolean | Optional member | Whether this interface is created on the migrated virtual machine. |
| <a id="parameter-vmnics[].targetsubnetname"></a>`vmNics[].targetSubnetName` | string | Optional member | Production subnet in the target virtual network for this interface; overrides the top-level production subnet. |
| <a id="parameter-vmnics[].targetnicisdhcpassigned"></a>`vmNics[].targetNicIsDhcpAssigned` | boolean | Optional member | Whether to use dynamic private IP allocation on this production or test interface. If omitted, a supplied static IP still selects static allocation; do not assume the documented default overrides that choice. Default: `true`. |
| <a id="parameter-vmnics[].targetstaticipaddress"></a>`vmNics[].targetStaticIPAddress` | string | Optional member | Static private IP in the production subnet. Omit to preserve saved production settings; an empty string requests dynamic allocation. |
| <a id="parameter-vmnics[].testsubnetname"></a>`vmNics[].testSubnetName` | string | Optional member | Nonblank subnet in the test virtual network for this interface; overrides the mandatory top-level test subnet. Ignored by production operations. At least 1 character. Must contain a non-whitespace character. |
| <a id="parameter-vmnics[].testnicisdhcpassigned"></a>`vmNics[].testNicIsDhcpAssigned` | boolean | Optional member | Whether to use dynamic private IP allocation on this production or test interface. If omitted, a supplied static IP still selects static allocation; do not assume the documented default overrides that choice. Default: `true`. |
| <a id="parameter-vmnics[].teststaticipaddress"></a>`vmNics[].testStaticIPAddress` | string | Optional member | Static private IP in the test subnet. Omit to preserve the saved test IP; an empty string requests dynamic allocation. |
| <a id="parameter-vmnics[].targetnicname"></a>`vmNics[].targetNicName` | string | Optional member | Name of the target network interface. |

<a id="step-approval-enableMigration"></a>

### Acknowledge mobility agent installation on source server

**Step reference:** `common.approval`. **Status:** Required. **Scope:** Per workload. **Depends on:** [Validate source server replication readiness](#step-prepareEntity).

Confirm the Mobility agent is manually installed on source servers, or ensure prerequisites for automated push installation are met. See [Mobility Service Overview](../site-recovery/vmware-physical-mobility-service-overview.md).

This approval step is added when the wave execution plan is generated. It authorizes [Enable Replication](#step-enableMigration). It accepts no new customer configuration parameters.

<a id="step-enableMigration"></a>

### Enable replication

**Step reference:** `enableMigration`. **Status:** Required. **Scope:** Per workload. **Depends on:** [Acknowledge mobility agent installation on source server](#step-approval-enableMigration).

This step enables replication for the source server.

Reuses these settings configured before execution:

| Parameter | First-use reference | Requirement here |
| --- | --- | --- |
| [`vmNics`](#parameter-vmnics) | [Validate source server replication readiness](#step-prepareEntity) | Optional |
| [`credentialType`](#parameter-credentialtype) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`licenseType`](#parameter-licensetype) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`targetNetworkId`](#parameter-targetnetworkid) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`targetResourceGroupId`](#parameter-targetresourcegroupid) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`targetSubnetName`](#parameter-targetsubnetname) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`targetVmName`](#parameter-targetvmname) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`targetVmSize`](#parameter-targetvmsize) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`diskDefaults`](#parameter-diskdefaults) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`disks`](#parameter-disks) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`isTargetVmConfidentialEncryptionEnabled`](#parameter-istargetvmconfidentialencryptionenabled) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`isTargetVmMonitoringEnabled`](#parameter-istargetvmmonitoringenabled) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`isTargetVmSecureBootEnabled`](#parameter-istargetvmsecurebootenabled) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`isTargetVmTpmEnabled`](#parameter-istargetvmtpmenabled) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`multiVmGroupName`](#parameter-multivmgroupname) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`seedManagedDiskTags`](#parameter-seedmanageddisktags) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`sqlServerLicenseType`](#parameter-sqlserverlicensetype) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`targetAvailabilitySetId`](#parameter-targetavailabilitysetid) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`targetAvailabilityZone`](#parameter-targetavailabilityzone) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`targetBootDiagnosticsStorageAccountId`](#parameter-targetbootdiagnosticsstorageaccountid) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`targetCapacityReservationGroupId`](#parameter-targetcapacityreservationgroupid) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`targetDiskTags`](#parameter-targetdisktags) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`targetNicTags`](#parameter-targetnictags) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`targetProximityPlacementGroupId`](#parameter-targetproximityplacementgroupid) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`targetVmSecurityType`](#parameter-targetvmsecuritytype) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`targetVmTags`](#parameter-targetvmtags) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`userSelectedOSName`](#parameter-userselectedosname) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |

<a id="step-waitForInitialSyncCompletion"></a>

### Wait for initial replication to complete

**Step reference:** `waitForInitialSyncCompletion`. **Status:** Required. **Scope:** Per workload. **Depends on:** [Enable Replication](#step-enableMigration).

This step copies the source server's disks to replica disks in Azure. Completes when the first full copy of the source server is replicated to Azure.

Initial-copy progress alone is not sufficient: a usable recovery point must be available. Replication readiness continues to be monitored while later approvals are pending.

Reuses these settings configured before execution:

| Parameter | First-use reference | Requirement here |
| --- | --- | --- |
| [`recoveryPointSelection`](#parameter-recoverypointselection) | [Validate source server replication readiness](#step-prepareEntity) | Optional |
| [`requestedRecoveryPointId`](#parameter-requestedrecoverypointid) | [Validate source server replication readiness](#step-prepareEntity) | `recoveryPointSelection=Custom` |
| [`vmNics`](#parameter-vmnics) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |

<a id="step-approval-testMigration"></a>

### Approve test migration

**Step reference:** `common.approval`. **Status:** Required; when Perform test migration is included. **Scope:** Per workload. **Depends on:** [Wait for initial replication to complete](#step-waitForInitialSyncCompletion).

Once you approve, the step will proceed to begin test migration.

This approval step is added when the wave execution plan is generated. It authorizes [Perform test migration](#step-testMigration). It accepts no new customer configuration parameters.

<a id="step-testMigration"></a>

### Perform test migration

**Step reference:** `testMigration`. **Status:** Optional. **Scope:** Per workload. **Depends on:** [Approve test migration](#step-approval-testMigration).

This step creates a test virtual machine from the selected recovery point in the test network you select, so you can validate the applications on Azure. The source server keeps running and delta replication continues to synchronize the ongoing changes.

Include this optional step only with its test-network settings configured before execution. Validate the resulting test virtual machine yourself. Test subnet and IP overrides do not replace saved production networking.

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| <a id="parameter-testnetworkid"></a>`testNetworkId` | string or null | Required when test migration is included | Existing virtual network for the test virtual machine, in the target region. Required and nonblank when test migration is included; use a usable resource ID, not null. An isolated, non-production network is recommended. A complete `Microsoft.Network/virtualNetworks` ARM ID, including nonempty subscription, resource group, and resource name; no child-resource suffix or trailing slash. |
| <a id="parameter-testsubnetname"></a>`testSubnetName` | string or null | Required when test migration is included | Existing subnet in the test network. Required and nonblank when test migration is included, including when per-interface test subnet overrides are configured. Used for interfaces without an explicit test subnet override. At least 1 character. Must contain a non-whitespace character. |

Reuses these settings configured before execution:

| Parameter | First-use reference | Requirement here |
| --- | --- | --- |
| [`osUpgradeVersion`](#parameter-osupgradeversion) | [Validate source server replication readiness](#step-prepareEntity) | Optional |
| [`vmNics`](#parameter-vmnics) | [Validate source server replication readiness](#step-prepareEntity) | Optional |

<a id="step-approval-testMigrationCleanup"></a>

### Sign-off test migration

**Step reference:** `common.approval`. **Status:** Required; when Clean up test migrated VM is included. **Scope:** Per workload. **Depends on:** [Perform test migration](#step-testMigration).

Once you sign-off, the step will proceed to begin cleanup of test virtual machine and associated resources.

This approval step is added when the wave execution plan is generated. It authorizes [Clean up test migrated VM](#step-testMigrationCleanup). It accepts no new customer configuration parameters.

<a id="step-testMigrationCleanup"></a>

### Clean up test migrated VM

**Step reference:** `testMigrationCleanup`. **Status:** Optional; paired with test migration. **Scope:** Per workload. **Depends on:** [Sign-off test migration](#step-approval-testMigrationCleanup).

This step removes the test virtual machine and associated resources without stopping replication. The source server remains ready for migration.

This is the cleanup half of the optional test branch. If you skip test migration, this step and its approval are skipped automatically. When testing is performed, retain the results and complete its paired cleanup before final migration approval.

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| <a id="parameter-testmigrationcleanupcomments"></a>`testMigrationCleanupComments` | string | Optional | Comments recorded with test migration cleanup. Configure before execution if that optional step is included. At most 1024 characters. |

<a id="step-approval-migration"></a>

### Approve final migration

**Step reference:** `common.approval`. **Status:** Required. **Scope:** Per workload. **Depends on:** [Wait for initial replication to complete](#step-waitForInitialSyncCompletion).

Once you approve, the step will proceed to begin migration. If you performed a test migration, validate the test virtual machine and clean up the test migration. Plan the source server downtime before approving.

This approval step is added when the wave execution plan is generated. It authorizes [Perform final migration](#step-migration). It accepts no new customer configuration parameters.

<a id="step-migration"></a>

### Perform final migration

**Step reference:** `migration`. **Status:** Required. **Scope:** Per workload. **Depends on:** [Approve final migration](#step-approval-migration).

This step creates the Azure virtual machine from the selected recovery point.

This action uses the selected recovery point; source shutdown does not guarantee a final replication cycle. All target settings, including those applied by later target-property updates, were configured before execution and are not an invitation to edit an active run.

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| <a id="parameter-performshutdown"></a>`performShutdown` | boolean | Required for this step | Whether the method attempts to shut down the source server before creating the Azure virtual machine from the selected recovery point. Applies to VMware and physical sources. Shutdown does not select a newer recovery point or guarantee a final replication cycle; plan source write quiescence and recovery-point freshness separately. Default: `true`. |

Reuses these settings configured before execution:

| Parameter | First-use reference | Requirement here |
| --- | --- | --- |
| [`availabilityOptions`](#parameter-availabilityoptions) | [Validate source server replication readiness](#step-prepareEntity) | Optional |
| [`disks`](#parameter-disks) | [Validate source server replication readiness](#step-prepareEntity) | When `diskDefaults` is not used |
| [`licenseType`](#parameter-licensetype) | [Validate source server replication readiness](#step-prepareEntity) | Optional |
| [`osUpgradeVersion`](#parameter-osupgradeversion) | [Validate source server replication readiness](#step-prepareEntity) | Optional |
| [`sqlServerLicenseType`](#parameter-sqlserverlicensetype) | [Validate source server replication readiness](#step-prepareEntity) | Optional |
| [`targetAvailabilitySetId`](#parameter-targetavailabilitysetid) | [Validate source server replication readiness](#step-prepareEntity) | `availabilityOptions=AvailabilitySet` |
| [`targetAvailabilityZone`](#parameter-targetavailabilityzone) | [Validate source server replication readiness](#step-prepareEntity) | `availabilityOptions=Zone` |
| [`targetBootDiagnosticsStorageAccountId`](#parameter-targetbootdiagnosticsstorageaccountid) | [Validate source server replication readiness](#step-prepareEntity) | Optional |
| [`targetCapacityReservationGroupId`](#parameter-targetcapacityreservationgroupid) | [Validate source server replication readiness](#step-prepareEntity) | Optional |
| [`targetDiskTags`](#parameter-targetdisktags) | [Validate source server replication readiness](#step-prepareEntity) | Optional |
| [`targetNetworkId`](#parameter-targetnetworkid) | [Validate source server replication readiness](#step-prepareEntity) | Optional |
| [`targetNicTags`](#parameter-targetnictags) | [Validate source server replication readiness](#step-prepareEntity) | Optional |
| [`targetProximityPlacementGroupId`](#parameter-targetproximityplacementgroupid) | [Validate source server replication readiness](#step-prepareEntity) | Optional |
| [`targetVmSize`](#parameter-targetvmsize) | [Validate source server replication readiness](#step-prepareEntity) | Optional |
| [`targetVmTags`](#parameter-targetvmtags) | [Validate source server replication readiness](#step-prepareEntity) | Optional |
| [`userSelectedOSName`](#parameter-userselectedosname) | [Validate source server replication readiness](#step-prepareEntity) | Optional |
| [`vmNics`](#parameter-vmnics) | [Validate source server replication readiness](#step-prepareEntity) | Optional |
| [`targetResourceGroupId`](#parameter-targetresourcegroupid) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |
| [`targetVmName`](#parameter-targetvmname) | [Validate source server replication readiness](#step-prepareEntity) | Saved setting; first-use requirements apply |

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

A selected recovery point determines the migrated data. A successful shutdown attempt is not evidence that all final source writes reached that point. SQL Server license selection does not register the destination with the SQL IaaS Agent extension.

## Related content

- [Migrate VMware virtual machines with agent-based migration](tutorial-migrate-vmware-agent.md)
- [Migrate machines as physical servers](tutorial-migrate-physical-virtual-machines.md)
- [VMware migration support matrix](migrate-support-matrix-vmware-migration.md)
- [Mobility service installation options](../site-recovery/vmware-physical-mobility-service-overview.md)
