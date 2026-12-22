---
title: "VMware agentless migration to Azure Virtual Machines reference (2.1)"
description: "Plan VMware agentless rehosting to Azure Virtual Machines with method version (2.1), including prerequisites, approvals, step dependencies, and configuration parameters."
author: snehithm
ms.author: snmuvva
ms.date: 12/10/2026
ms.service: azure-migrate
ms.topic: reference
---

# VMware agentless migration to Azure Virtual Machines reference (version 2.1)

Use this method to rehost discovered VMware vSphere virtual machines on Azure Virtual Machines without installing a replication agent on each source virtual machine. The Azure Catalyst VMware appliance replicates disks using VMware changed-block tracking. You can test a replica in an isolated Azure network before final migration and replication cleanup.

## Method at a glance

| Attribute | Value |
| --- | --- |
| Method | VMware agentless rehost — `azuremigrate-vmrehost-agentless` |
| Based on method version | 2.1 |
| Source workload type | Server |
| Source environments | VMware vSphere |
| Source versions supported | [Agentless VMware and guest OS support matrix](migrate-support-matrix-vmware-migration.md#agentless-migration) |
| Target Azure service | Azure Virtual Machines |
| Approvals | [Enable Replication](#enable-replication): [Enable Migration Approval Gate](#enable-migration-approval-gate) (recommended)<br>[Perform test migration](#perform-test-migration): [Approve test migration](#approve-test-migration) (required; when test migration is included)<br>[Clean up test migrated VM](#clean-up-test-migrated-vm): [Sign-off test migration](#sign-off-test-migration) (required; when test migration cleanup is included)<br>[Perform final migration](#perform-final-migration): [Approve final migration](#approve-final-migration) (required)<br>[Clean up replication](#clean-up-replication): [Approve replication clean up](#approve-replication-clean-up) (required) |
| Outside the wave workflow | Yes. See [Work outside Azure Catalyst wave migrations](#work-outside-azure-catalyst-wave-migrations). |

## Prerequisites

You must configure all required inputs before wave execution. Azure Catalyst prefills some inputs based on discovery and assessments. Any optional inputs provided must also be valid. 

### Source

- Discover the VMware virtual machine through the migration-enabled appliance. Ensure its vCenter account exists and has permissions for snapshots, changed-block tracking, disk access, and source power-off when shutdown is selected.
- Check the [agentless migration support matrix](migrate-support-matrix-vmware-migration.md#agentless-migration) for supported vCenter, ESXi, guest OS, disk, and network configurations. Prepare the guest OS to run in Azure. Do not assume that mounted NFS volumes, passthrough disks, or other unsupported storage is copied.
- Allow the appliance to reach vCenter on TCP 443 and ESXi on TCP 902. Plan source downtime and application consistency for final migration.

### Target

- Prepare an existing cache storage account in the project subscription and target Azure region. This method validates the account; it does not create one. Reuse an existing replication mapping's account and region.
- Prepare the destination resource group, production virtual network and subnet, virtual machine size capacity, and Azure Virtual Machines quota. Prepare an isolated test virtual network and subnet if test migration is included.
- Prepare any selected boot-diagnostics storage account, availability set, capacity reservation group, and disk encryption sets. Ensure their placement is compatible with the target virtual machine and region.
- Ensure migration permissions can create the virtual machine, managed disks, and network interfaces and read the selected target resources. For Trusted Launch or confidential virtual machines, check [OS, generation, virtual machine size, and encryption eligibility](migrate-to-trusted-launch-virtual-machines-with-azure-migrate.md).

### Azure Catalyst and migration tools

- Use the VMware appliance configured for agentless migration, with a compatible VMware Virtual Disk Development Kit (VDDK). Allow outbound HTTPS 443 to Azure migration and storage endpoints.
- Ensure the migration identity can enable the Recovery Services vault's system-assigned identity, configure replication policy and protection-container mapping, and create storage-account role assignments. Setup assigns storage permissions for the vault identity and appliance service principal, including Storage Account Contributor and Storage Blob Data Contributor.

## Work outside Azure Catalyst wave migrations

- **Before wave execution:** validate service support and guest OS readiness; prepare networking, capacity, licenses, and the cache account. Configure every target choice, disk entry, NIC setting, shutdown choice, and any test, OS-upgrade inputs.
- **During execution, before test cleanup:** test the Azure virtual machine and applications, and retain any results you need before its test virtual machine and associated resources are deleted.
- **During execution, before final migration approval:** review test results if testing was performed, clean up its test virtual machine, and coordinate source downtime and source-write handling. Do not use the test virtual machine as the production destination.
- **After the Azure virtual machine is created, before replication-cleanup approval:** validate the virtual machine and applications, complete post-migration tasks, and move traffic to Azure. Replication cleanup is a point of no return.
- **After completion:** manage source retirement and any resources not removed by the documented cleanup steps under your organization's retention policy; do not assume source deletion.

## Steps

The reference lists each step's scope, requirement, direct prerequisites, and configuration. Approval steps are added when the wave execution plan is generated. Every approval is per workload, including approvals for optional actions. Recommended approvals remain recommendations; required approvals for optional actions apply only when those actions are included.

:::image type="complex" source="media/azure-catalyst-virtual-machine-rehost-agentless-2-1/azure-catalyst-virtual-machine-rehost-agentless-2-1.svg" alt-text="Flow chart of VMware agentless migration version 2.1, including test and production branches and named approval steps." lightbox="media/azure-catalyst-virtual-machine-rehost-agentless-2-1/azure-catalyst-virtual-machine-rehost-agentless-2-1.svg":::
1. Validate VMware agentless replication appliance setup (`setup`): Per appliance; Required. Direct dependencies: none.
2. Validate source server replication readiness (`prepareEntity`): Per workload; Required. Direct dependencies: Validate VMware agentless replication appliance setup (`setup`).
3. Enable Migration Approval Gate (`common.approval`): Per workload; Recommended approval. Direct dependencies: Validate source server replication readiness (`prepareEntity`).
4. Enable Replication (`enableMigration`): Per workload; Required. Direct dependencies: Enable Migration Approval Gate (`common.approval`).
5. Wait for initial replication to complete (`waitForInitialSyncCompletion`): Per workload; Required. Direct dependencies: Enable Replication (`enableMigration`).
6. Approve test migration (`common.approval`): Per workload; Required approval; when test migration is included. Direct dependencies: Wait for initial replication to complete (`waitForInitialSyncCompletion`).
7. Perform test migration (`testMigration`): Per workload; Optional; when test migration is included. Direct dependencies: Approve test migration (`common.approval`).
8. Sign-off test migration (`common.approval`): Per workload; Required approval; when test migration cleanup is included. Direct dependencies: Perform test migration (`testMigration`).
9. Clean up test migrated VM (`testMigrationCleanup`): Per workload; Optional; when test migration was performed. Direct dependencies: Sign-off test migration (`common.approval`).
10. Approve final migration (`common.approval`): Per workload; Required approval. Direct dependencies: Wait for initial replication to complete (`waitForInitialSyncCompletion`).
11. Perform final migration (`migration`): Per workload; Required. Direct dependencies: Approve final migration (`common.approval`).
12. Approve replication clean up (`common.approval`): Per workload; Required approval. Direct dependencies: Perform final migration (`migration`).
13. Clean up replication (`cutover`): Per workload; Required. Direct dependencies: Approve replication clean up (`common.approval`).

The test and production branches both start after `waitForInitialSyncCompletion`. Final migration does not have a direct dependency on test migration or test cleanup; perform the runtime testing and cleanup checks described by its approval before proceeding. Skipping test migration also skips its paired cleanup.
:::image-end:::

| Step name | Step reference | Required? | Scope | Depends on | Description |
| --- | --- | --- | --- | --- | --- |
| 1. [Validate VMware agentless replication appliance setup](#validate-vmware-agentless-replication-appliance-setup) | `setup` | Required | Per appliance | None | This step validates the shared VMware agentless appliance setup required to orchestrate virtual machine migrations. |
| 2. [Validate source server replication readiness](#validate-source-server-replication-readiness) | `prepareEntity` | Required | Per workload | [Validate VMware agentless replication appliance setup](#validate-vmware-agentless-replication-appliance-setup) (`setup`) | This step validates virtual-machine-level inputs and prerequisites required to start replication. |
| 3. [Enable Migration Approval Gate](#enable-migration-approval-gate) | `common.approval` | Recommended approval | Per workload | [Validate source server replication readiness](#validate-source-server-replication-readiness) (`prepareEntity`) | Recommended: review source readiness and target configuration before starting replication and initial synchronization. |
| 4. [Enable Replication](#enable-replication) | `enableMigration` | Required | Per workload | [Enable Migration Approval Gate](#enable-migration-approval-gate) (`common.approval`) | This step enables replication for the source virtual machine. |
| 5. [Wait for initial replication to complete](#wait-for-initial-replication-to-complete) | `waitForInitialSyncCompletion` | Required | Per workload | [Enable Replication](#enable-replication) (`enableMigration`) | This step copies the virtual machine's disks to replica disks in Azure. Completes when the first full copy of the source virtual machine is replicated to Azure. |
| 6. [Approve test migration](#approve-test-migration) | `common.approval` | Required approval; when test migration is included | Per workload | [Wait for initial replication to complete](#wait-for-initial-replication-to-complete) (`waitForInitialSyncCompletion`) | Once you approve, the step will proceed to begin test migration. |
| 7. [Perform test migration](#perform-test-migration) | `testMigration` | Optional; when test migration is included | Per workload | [Approve test migration](#approve-test-migration) (`common.approval`) | This step creates a test virtual machine from the latest recovery point in the test network you select, so you can validate the applications on Azure. The source virtual machine keeps running and delta replication continues to synchronize the ongoing changes. |
| 8. [Sign-off test migration](#sign-off-test-migration) | `common.approval` | Required approval; when test migration cleanup is included | Per workload | [Perform test migration](#perform-test-migration) (`testMigration`) | Once you sign-off, the step will proceed to begin cleanup of test virtual machine and associated resources. |
| 9. [Clean up test migrated VM](#clean-up-test-migrated-vm) | `testMigrationCleanup` | Optional; when test migration was performed | Per workload | [Sign-off test migration](#sign-off-test-migration) (`common.approval`) | This step removes the test virtual machine and associated resources without stopping replication. The source virtual machine remains ready for migration. |
| 10. [Approve final migration](#approve-final-migration) | `common.approval` | Required approval | Per workload | [Wait for initial replication to complete](#wait-for-initial-replication-to-complete) (`waitForInitialSyncCompletion`) | Once you approve, the step will proceed to begin migration. If you performed a test migration, validate the test virtual machine and clean up the test migration. Plan the source virtual machine downtime before approving. |
| 11. [Perform final migration](#perform-final-migration) | `migration` | Required | Per workload | [Approve final migration](#approve-final-migration) (`common.approval`) | This step syncs the latest changes on the source virtual machine and creates the Azure virtual machine from the latest recovery point. |
| 12. [Approve replication clean up](#approve-replication-clean-up) | `common.approval` | Required approval | Per workload | [Perform final migration](#perform-final-migration) (`migration`) | Once you approve, cutover begins. Before approving, validate the Azure virtual machine and applications, finish post-migration tasks, and move traffic to Azure. This is a point of no return. |
| 13. [Clean up replication](#clean-up-replication) | `cutover` | Required | Per workload | [Approve replication clean up](#approve-replication-clean-up) (`common.approval`) | This step completes the migration process by stopping replication and cleaning up the replication state. |

### Validate VMware agentless replication appliance setup

**Step reference:** `setup`. **Scope:** Per appliance. **Requirement:** Required. **Depends on:** None.

This step validates the shared VMware agentless appliance setup required to orchestrate virtual machine migrations.

Setup reuses or creates the replication policy and configures the replication mapping and storage permissions. It validates the existing cache account instead of creating one. Appliance and discovery identifiers are supplied automatically.

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| <a id="parameter-storageaccountid"></a>`storageAccountId` | string | Required | Existing cache storage account in the project subscription and target region. Use the complete `/subscriptions/{subscription}/resourceGroups/{group}/providers/Microsoft.Storage/storageAccounts/{account}` ID. The method validates the account; it does not create or modify the account itself. Use the account and region already associated with replication if a mapping exists. Required resource-ID structure: `/subscriptions/{subscription}/resourceGroups/{group}/providers/Microsoft.Storage/storageAccounts/{account}`. Every placeholder must be nonempty and contain no slash; no trailing slash is allowed. |
| <a id="parameter-targetregionname"></a>`targetRegionName` | string | Required | Azure region to which the virtual machine is migrated, shared by virtual machines using this appliance setup. The cache account must be in this region. The region and cache account cannot be changed after replication starts. |

### Validate source server replication readiness

**Step reference:** `prepareEntity`. **Scope:** Per workload. **Requirement:** Required. **Depends on:** [Validate VMware agentless replication appliance setup](#validate-vmware-agentless-replication-appliance-setup) (`setup`).

This step validates virtual-machine-level inputs and prerequisites required to start replication.

Azure Catalyst supplies the discovered virtual machine context. This step validates the vCenter run-as account associated with that virtual machine; you do not enter a separate run-as account identifier.

No new customer configuration parameters. This step uses the earlier migration setup and results.

### Enable migration approval gate

**Step reference:** `common.approval`. **Scope:** Per workload. **Requirement:** Recommended approval. **Depends on:** [Validate source server replication readiness](#validate-source-server-replication-readiness) (`prepareEntity`).

Recommended: review source readiness and target configuration before starting replication and initial synchronization.

This approval step is generated with the wave execution plan and has no new customer configuration parameters.

### Enable replication

**Step reference:** `enableMigration`. **Scope:** Per workload. **Requirement:** Required. **Depends on:** [Enable Migration Approval Gate](#enable-migration-approval-gate) (`common.approval`).

This step enables replication for the source virtual machine.

The method validates the target resource group, virtual networks and subnets, and supplied optional storage, placement, capacity, and disk encryption resources before enabling replication. Assessment-derived target recommendations should be reviewed as target choices before wave execution.

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| <a id="parameter-disks"></a>`disks` | array of objects | Required | Explicit list of source disks to replicate and target managed-disk settings; at least one item. Each item requires `diskId`, `isOSDisk`, and `diskType`. No all-disks default is provided. Disk identity, type, size, encryption, and performance settings are fixed when replication starts. Additional item members are allowed. Minimum items: `1`. |
| <a id="parameter-targetnetworkid"></a>`targetNetworkId` | string | Required | Existing production virtual network in the target region. Use a complete `/subscriptions/{subscription}/resourceGroups/{group}/providers/Microsoft.Network/virtualNetworks/{network}` resource ID. Required resource-ID structure: `/subscriptions/{subscription}/resourceGroups/{group}/providers/Microsoft.Network/virtualNetworks/{network}`. Every placeholder must be nonempty and contain no slash; no trailing slash is allowed. |
| <a id="parameter-targetresourcegroupid"></a>`targetResourceGroupId` | string | Required | Existing resource group for the migrated virtual machine, managed disks, and network interfaces. Use `/subscriptions/{subscription}/resourceGroups/{group}`. The subscription in this ID is the target subscription; prepare access to its resources. Required resource-ID structure: `/subscriptions/{subscription}/resourceGroups/{group}`. Every placeholder must be nonempty and contain no slash; no trailing slash is allowed. |
| <a id="parameter-targetsubnetname"></a>`targetSubnetName` | string | Required | Subnet in `targetNetworkId` for the target virtual machine primary network interface. Supply this virtual-machine-level setting even when `nics` is present; per-interface production subnet settings take precedence. |
| <a id="parameter-targetvmname"></a>`targetVmName` | string | Required | Name of the target Azure virtual machine resource. This does not change the hostname inside the guest OS. Initially populated from discovery; review this target choice before wave execution. |
| <a id="parameter-targetvmsize"></a>`targetVmSize` | string | Required | Target Azure virtual machine size (SKU), which determines CPU and memory. Review assessment recommendations and ensure the size is available in the target region with sufficient Azure Virtual Machines quota. Initially populated from assessment; review this target choice before wave execution. |
| <a id="parameter-availabilityoptions"></a>`availabilityOptions` | string (enum) | Optional | Placement choice: `None`, `Zone`, or `AvailabilitySet`. With `None`, omit both `availabilityZone` and `targetAvailabilitySetId`. With `Zone`, supply `availabilityZone` and omit `targetAvailabilitySetId`. With `AvailabilitySet`, supply `targetAvailabilitySetId` and omit `availabilityZone`. |
| <a id="parameter-availabilityzone"></a>`availabilityZone` | integer (enum) | `availabilityOptions` is `Zone` | Zone `1`, `2`, or `3` for target virtual machine placement; use a region and virtual machine size that support the selected zone. Required with `availabilityOptions: Zone`; prohibited with `None` or `AvailabilitySet`. |
| <a id="parameter-isrunningsqlserver"></a>`isRunningSqlServer` | boolean | Optional | Whether the source runs SQL Server. Prepopulated from discovery; you can override it before wave execution. SQL-specific settings apply when this is `true`. |
| <a id="parameter-istargetvmconfidentialencryptionenabled"></a>`isTargetVmConfidentialEncryptionEnabled` | boolean | Optional | Enable confidential OS disk encryption for an eligible confidential virtual machine. Data disks do not support confidential encryption. OS disks larger than 127 GB require customer-managed keys; check [confidential OS disk encryption requirements](migrate-to-trusted-launch-virtual-machines-with-azure-migrate.md#confidential-encryption-for-os-disks-optional). |
| <a id="parameter-istargetvmsecurebootenabled"></a>`isTargetVmSecureBootEnabled` | boolean | Optional | Enable Secure Boot so only signed boot components can run. Check OS and security-type compatibility; an unsigned boot component can prevent boot. Default: `true`. Explicitly configure the intended value before wave execution; do not rely on omission behavior. |
| <a id="parameter-licensetype"></a>`licenseType` | string (enum) | Optional | Unified OS licensing choice: `NotSpecified`, `NoLicenseType`, `WindowsServer`, or `LinuxServer`. Default: `NoLicenseType` (no Azure Hybrid Benefit). Choose Windows Server or Linux Server only with eligible licenses. |
| <a id="parameter-nics"></a>`nics` | array of objects | Optional | Source network interfaces, selection, primary interface, and production/test network settings. Each supplied item requires `nicId`. Only the listed item members are allowed. One included interface must be primary. Production settings are used by enable/final migration; test settings are used by test migration. |
| <a id="parameter-performautoresync"></a>`performAutoResync` | boolean | Optional | Whether to enable automatic replication resynchronization for this virtual machine. |
| <a id="parameter-registerwithsqliaasextension"></a>`registerWithSqlIaasExtension` | boolean | Optional | Whether to register the migrated virtual machine with the SQL IaaS Agent extension. Applies to SQL Server workloads. Default: `true`. Does not enable subscription-wide SQL registration. When `true`, pay-as-you-go licensing takes precedence over SQL Azure Hybrid Benefit. |
| <a id="parameter-seedmanageddisktags"></a>`seedManagedDiskTags` | object (string-to-string map) | Optional | Tags for replica (seed) managed disks created during replication. Configure before replication; distinct from `targetDiskTags`. Arbitrary tag names map to string values. Each supplied tag value must be a string; arbitrary tag names are allowed. |
| <a id="parameter-sqlserverhassoftwareassurance"></a>`sqlServerHasSoftwareAssurance` | boolean | To apply SQL Azure Hybrid Benefit | Whether SQL Server licenses have active Software Assurance. Meaningful when `sqlServerHybridBenefit` is `true`; it must be `true` to apply SQL Azure Hybrid Benefit. |
| <a id="parameter-sqlserverhybridbenefit"></a>`sqlServerHybridBenefit` | boolean | Optional | Use eligible SQL Server licenses with Azure Hybrid Benefit. Applies when `isRunningSqlServer` is `true`; active Software Assurance is required to apply this benefit. Set `registerWithSqlIaasExtension` to `false` to apply SQL Azure Hybrid Benefit; extension registration takes precedence and uses pay-as-you-go licensing. This is separate from OS licensing. |
| <a id="parameter-tags"></a>`tags` | object (string-to-string map) | Optional | Deprecated alias for `targetVmTags`; prefer `targetVmTags`. Arbitrary tag names map to string values. Each supplied tag value must be a string; arbitrary tag names are allowed. |
| <a id="parameter-targetavailabilitysetid"></a>`targetAvailabilitySetId` | string | `availabilityOptions` is `AvailabilitySet` | Existing availability set for the target virtual machine. Use a complete `Microsoft.Compute/availabilitySets` resource ID and a compatible target resource group and region. Required with `availabilityOptions: AvailabilitySet`; prohibited with `None` or `Zone`. Required resource-ID structure: `/subscriptions/{subscription}/resourceGroups/{group}/providers/Microsoft.Compute/availabilitySets/{set}`. Every placeholder must be nonempty and contain no slash; no trailing slash is allowed. |
| <a id="parameter-targetbootdiagnosticsstorageaccountid"></a>`targetBootDiagnosticsStorageAccountId` | string | Optional | Existing target virtual machine boot-diagnostics storage account. Use a complete `Microsoft.Storage/storageAccounts` resource ID. If omitted, this method does not configure boot diagnostics. Required resource-ID structure: `/subscriptions/{subscription}/resourceGroups/{group}/providers/Microsoft.Storage/storageAccounts/{account}`. Every placeholder must be nonempty and contain no slash; no trailing slash is allowed. |
| <a id="parameter-targetcapacityreservationgroupid"></a>`targetCapacityReservationGroupId` | string | Optional | Existing capacity reservation group with capacity for the target virtual machine size in the target subscription and region. Use a complete `Microsoft.Compute/capacityReservationGroups` resource ID. Required resource-ID structure: `/subscriptions/{subscription}/resourceGroups/{group}/providers/Microsoft.Compute/capacityReservationGroups/{group}`. Every placeholder must be nonempty and contain no slash; no trailing slash is allowed. |
| <a id="parameter-targetdisktags"></a>`targetDiskTags` | object (string-to-string map) | Optional | Tags for migrated managed disks, not the replica disks. Arbitrary tag names map to string values. Each supplied tag value must be a string; arbitrary tag names are allowed. |
| <a id="parameter-targetnictags"></a>`targetNicTags` | object (string-to-string map) | Optional | Tags for migrated network interfaces. Arbitrary tag names map to string values. Each supplied tag value must be a string; arbitrary tag names are allowed. |
| <a id="parameter-targetvmsecuritytype"></a>`targetVmSecurityType` | string (enum) | Optional | Target virtual machine security type: `Standard`, `TrustedLaunch`, or `ConfidentialVM`. Choose a compatible source OS, generation, target virtual machine size, and region; see [Trusted Launch and confidential virtual machine migration support](migrate-to-trusted-launch-virtual-machines-with-azure-migrate.md). Trusted Launch requires Generation 2. This setting is fixed when replication starts. |
| <a id="parameter-targetvmtags"></a>`targetVmTags` | object (string-to-string map) | Optional | Tags for the migrated virtual machine. Arbitrary tag names map to string values. Each supplied tag value must be a string; arbitrary tag names are allowed. |

#### disks members

`[]` identifies each array item. Required members apply whenever an item is supplied.

| Member | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| <a id="parameter-disks-item-diskid"></a>`disks[].diskId` | string | Required in each supplied item | Discovered source disk identity; fixed when replication starts. Populated from discovery; retain this noneditable value in the configuration. |
| <a id="parameter-disks-item-isosdisk"></a>`disks[].isOSDisk` | boolean | Required in each supplied item | Whether this is the source operating-system disk. Exactly one disk must be the OS disk. Review the populated value before wave execution. |
| <a id="parameter-disks-item-disktype"></a>`disks[].diskType` | string (enum) | Required in each supplied item | Target SKU: `Standard_LRS`, `StandardSSD_LRS`, `Premium_LRS`, `PremiumV2_LRS`, or `UltraSSD_LRS`. Fixed when replication starts. Verify current [migration disk support](migrate-support-matrix-vmware-migration.md#vm-requirements-agentless) and regional availability before choosing a SKU; an accepted value does not guarantee service support. Premium SSD v2 and Ultra Disk are data-disk choices only. Premium SSD v2 migration is a preview capability for data disks. Do not use Premium SSD v2 or Ultra Disk for OS disks. Ultra Disk migration is not supported through the portal; select it for this method only after confirming support for your migration path. See the migration disk support guidance for conversion after migration. Review the populated value before wave execution. |
| <a id="parameter-disks-item-diskencryptionsetid"></a>`disks[].diskEncryptionSetId` | string | Optional in each supplied item | Existing disk encryption set for this disk. Fixed when replication starts. No virtual-machine-wide disk encryption set default is applied. |
| <a id="parameter-disks-item-confidentialdiskencryptionsetid"></a>`disks[].confidentialDiskEncryptionSetId` | string | Optional in each supplied item | Customer-managed-key disk encryption set for confidential OS disk encryption. Use a complete `/subscriptions/{subscription}/resourceGroups/{group}/providers/Microsoft.Compute/diskEncryptionSets/{set}` resource ID. Valid only on the OS disk when `targetVmSecurityType` is `ConfidentialVM` and `isTargetVmConfidentialEncryptionEnabled` is `true`. Omit for platform-managed keys and for all data disks. Required resource-ID structure: `/subscriptions/{subscription}/resourceGroups/{group}/providers/Microsoft.Compute/diskEncryptionSets/{set}`. Every placeholder must be nonempty and contain no slash; no trailing slash is allowed. |
| <a id="parameter-disks-item-targetdiskname"></a>`disks[].targetDiskName` | string | Optional in each supplied item | Name of the target Azure managed disk. Configure before wave execution. Review the populated value before wave execution. |
| <a id="parameter-disks-item-disksizeingb"></a>`disks[].diskSizeInGB` | integer | Optional in each supplied item | Target managed-disk size, in GiB. Fixed when replication starts; Azure managed-disk size limits apply. Review the populated value before wave execution. |
| <a id="parameter-disks-item-iops"></a>`disks[].iops` | integer | Optional in each supplied item | Provisioned IOPS for Premium SSD v2 or Ultra Disk. Fixed when replication starts; use values supported by the selected disk SKU and size. Review the populated value before wave execution. |
| <a id="parameter-disks-item-throughputinmbps"></a>`disks[].throughputInMbps` | integer | Optional in each supplied item | Provisioned throughput in MBps for Premium SSD v2 or Ultra Disk. Fixed when replication starts; use values supported by the selected disk SKU and size. Review the populated value before wave execution. |
| <a id="parameter-disks-item-sectorsizeinbytes"></a>`disks[].sectorSizeInBytes` | integer | Optional in each supplied item | Logical sector size in bytes, for example `4096` for 4K native. Fixed when replication starts; use a sector size supported by the selected disk. Populated from discovery and assessment; retain this noneditable value in the configuration. |

#### nics members

`[]` identifies each array item. Required members apply whenever an item is supplied.

| Member | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| <a id="parameter-nics-item-nicid"></a>`nics[].nicId` | string | Required in each supplied item | Discovered source NIC identity. Fixed when replication starts. Populated from discovery; retain this noneditable value in the configuration. |
| <a id="parameter-nics-item-isprimarynic"></a>`nics[].isPrimaryNic` | boolean | Optional in each supplied item | Whether this is the primary NIC of the target virtual machine. One included interface must be primary. Review the populated value before wave execution. |
| <a id="parameter-nics-item-isselectedformigration"></a>`nics[].isSelectedForMigration` | boolean | Optional in each supplied item | Whether this NIC is created on the migrated virtual machine. Default: `true`. Review the populated value before wave execution. |
| <a id="parameter-nics-item-targetsubnetname"></a>`nics[].targetSubnetName` | string | Optional in each supplied item | Production subnet for this interface within `targetNetworkId`; overrides the virtual-machine-level production subnet. |
| <a id="parameter-nics-item-targetstaticipaddress"></a>`nics[].targetStaticIPAddress` | string | Optional in each supplied item | Static private IP address within this interface’s production subnet. Omit for dynamic allocation. Required when `targetNicIsDhcpAssigned` is explicitly `false`. |
| <a id="parameter-nics-item-targetnicisdhcpassigned"></a>`nics[].targetNicIsDhcpAssigned` | boolean | Optional in each supplied item | Dynamic production IP allocation. Default: `true`. An explicitly supplied `false` requires `targetStaticIPAddress`. If the flag is omitted, a supplied static IP still selects static allocation. Use this exact case-sensitive name. |
| <a id="parameter-nics-item-testsubnetname"></a>`nics[].testSubnetName` | string | Optional in each supplied item | Subnet in `testNetworkId` for this interface. Supply a nonblank value to override `testSubnetName`; omit to use the virtual-machine-level test subnet. Used only by test migration. A supplied override must contain a nonwhitespace character. |
| <a id="parameter-nics-item-teststaticipaddress"></a>`nics[].testStaticIPAddress` | string | Optional in each supplied item | Static private IP address within this interface’s test subnet. If supplied, it must be nonblank. Omit for dynamic allocation; omission does not reuse saved test IP settings. Required when `testNicIsDhcpAssigned` is explicitly `false`. |
| <a id="parameter-nics-item-testnicisdhcpassigned"></a>`nics[].testNicIsDhcpAssigned` | boolean | Optional in each supplied item | Dynamic test IP allocation. Default: `true`. An explicitly supplied `false` requires `testStaticIPAddress`. If the flag is omitted, a supplied static IP still selects static allocation. Use this exact case-sensitive name. |

### Wait for initial replication to complete

**Step reference:** `waitForInitialSyncCompletion`. **Scope:** Per workload. **Requirement:** Required. **Depends on:** [Enable Replication](#enable-replication) (`enableMigration`).

This step copies the virtual machine's disks to replica disks in Azure. Completes when the first full copy of the source virtual machine is replicated to Azure.

A full-copy progress value of 100% is not sufficient by itself: a usable recovery point must also be available. The step uses the replication established earlier. It also applies previously configured production NIC and disk settings after initial synchronization; this does not request new inputs.

No new customer configuration parameters. This step uses the earlier migration setup and results.

**Previously configured production settings:** [`disks`](#parameter-disks), [`nics`](#parameter-nics), [`targetNetworkId`](#parameter-targetnetworkid).

### Approve test migration

**Step reference:** `common.approval`. **Scope:** Per workload. **Requirement:** Required approval; when test migration is included. **Depends on:** [Wait for initial replication to complete](#wait-for-initial-replication-to-complete) (`waitForInitialSyncCompletion`).

Once you approve, the step will proceed to begin test migration.

This approval step is generated with the wave execution plan and has no new customer configuration parameters.

### Perform test migration

**Step reference:** `testMigration`. **Scope:** Per workload. **Requirement:** Optional; when test migration is included. **Depends on:** [Approve test migration](#approve-test-migration) (`common.approval`).

This step creates a test virtual machine from the latest recovery point in the test network you select, so you can validate the applications on Azure. The source virtual machine keeps running and delta replication continues to synchronize the ongoing changes.

The test uses the latest available recovery point. Validate the test virtual machine and applications yourself. The test network and fallback subnet are required only when this optional step is included, but they must still be configured before wave execution. Per-NIC test overrides do not change production networking.

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| <a id="parameter-testnetworkid"></a>`testNetworkId` | string | When test migration is included | Existing virtual network for the test virtual machine, in the target region. Use a complete `Microsoft.Network/virtualNetworks` resource ID. An isolated, non-production network is recommended. Configure before wave execution if test migration is included. Required resource-ID structure: `/subscriptions/{subscription}/resourceGroups/{group}/providers/Microsoft.Network/virtualNetworks/{network}`. Every placeholder must be nonempty and contain no slash; no trailing slash is allowed. |
| <a id="parameter-testsubnetname"></a>`testSubnetName` | string | When test migration is included | Subnet in the test virtual network. Required when test migration is included; it must contain a nonwhitespace character. It is the fallback for every NIC without an explicit test-subnet override. Must contain at least one nonwhitespace character. |
| <a id="parameter-osupgradeversion"></a>`osUpgradeVersion` | string | Optional | Windows Server version for the optional operating-system upgrade during test or final migration. Configure before wave execution. Use a supported source-to-target upgrade path; the migration tutorial links to OS-upgrade guidance. Windows OS upgrade is a preview capability; verify the supported upgrade path before including it. |


**Reused parameters:** [`nics`](#parameter-nics). Configure these before wave execution; their definitions are under the first consuming step.

### Sign off test migration

**Step reference:** `common.approval`. **Scope:** Per workload. **Requirement:** Required approval; when test migration cleanup is included. **Depends on:** [Perform test migration](#perform-test-migration) (`testMigration`).

Once you sign-off, the step will proceed to begin cleanup of test virtual machine and associated resources.

This approval step is generated with the wave execution plan and has no new customer configuration parameters.

### Clean up test migrated VM

**Step reference:** `testMigrationCleanup`. **Scope:** Per workload. **Requirement:** Optional; when test migration was performed. **Depends on:** [Sign-off test migration](#sign-off-test-migration) (`common.approval`).

This step removes the test virtual machine and associated resources without stopping replication. The source virtual machine remains ready for migration.

Include cleanup when a test migration was performed. Retain the test results before authorizing deletion of the test resources. Replication continues.

No new customer configuration parameters. This step uses the earlier migration setup and results.

### Approve final migration

**Step reference:** `common.approval`. **Scope:** Per workload. **Requirement:** Required approval. **Depends on:** [Wait for initial replication to complete](#wait-for-initial-replication-to-complete) (`waitForInitialSyncCompletion`).

Once you approve, the step will proceed to begin migration. If you performed a test migration, validate the test virtual machine and clean up the test migration. Plan the source virtual machine downtime before approving.

This approval step is generated with the wave execution plan and has no new customer configuration parameters.

Before approving, complete any test validation and test cleanup and coordinate source downtime using the preconfigured shutdown choice.

### Perform final migration

**Step reference:** `migration`. **Scope:** Per workload. **Requirement:** Required. **Depends on:** [Approve final migration](#approve-final-migration) (`common.approval`).

This step syncs the latest changes on the source virtual machine and creates the Azure virtual machine from the latest recovery point.

This step creates the production Azure virtual machine, using the target configuration established by [Enable Replication](#enable-replication). 

> [!WARNING]
> Creates the target Azure virtual machine from the latest recovery point and shuts down the source virtual machine (when performShutdown is set). Proceed only after a successful test migration.
>
> Acknowledgement is required before proceeding.

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| <a id="parameter-performshutdown"></a>`performShutdown` | boolean | Required | Whether to shut down the source virtual machine before final migration. Default: `true`; provide the value for final migration. When enabled, a final replication cycle runs before the Azure virtual machine is created. Keep enabled to prevent data loss. |

**Reused parameters:** [`osUpgradeVersion`](#parameter-osupgradeversion), 

### Approve replication clean up

**Step reference:** `common.approval`. **Scope:** Per workload. **Requirement:** Required approval. **Depends on:** [Perform final migration](#perform-final-migration) (`migration`).

Once you approve, cutover begins. Before approving, validate the Azure virtual machine and applications, finish post-migration tasks, and move traffic to Azure. This is a point of no return.

This approval step is generated with the wave execution plan and has no new customer configuration parameters.

Validate the migrated virtual machine and applications and move traffic before approving replication cleanup.

### Clean up replication

**Step reference:** `cutover`. **Scope:** Per workload. **Requirement:** Required. **Depends on:** [Approve replication clean up](#approve-replication-clean-up) (`common.approval`).

This step completes the migration process by stopping replication and cleaning up the replication state.

This removes replication state after the production virtual machine is validated. It does not substitute for application testing, traffic movement, or source retirement.

> [!WARNING]
> Completes migration and disables replication for the virtual machine. Re-protecting afterwards requires enabling replication from scratch.
>
> Acknowledgement is required before proceeding.

No new customer configuration parameters. This step uses the earlier migration setup and results.

## Results and completion

Successful final migration creates the target Azure virtual machine, managed disks, and selected network interfaces. Confirm that the migration job succeeds and that the expected Azure virtual machine exists. If testing was included, confirm successful test execution and cleanup separately.

Application readiness is your responsibility: verify boot, connectivity, applications, and data, then move traffic before approving replication cleanup. Completion requires successful replication cleanup after final migration, not merely a completed initial copy or an existing test virtual machine. Replication is stopped and its state is cleaned up; this does not establish that the source virtual machine was deleted.

## Related content

- [Migrate VMware virtual machines with agentless migration](tutorial-migrate-vmware.md)
- [VMware migration support and requirements](migrate-support-matrix-vmware-migration.md)
- [Migrate to Trusted Launch or confidential virtual machines](migrate-to-trusted-launch-virtual-machines-with-azure-migrate.md)
