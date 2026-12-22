---
title: Support for VMware vSphere migration in Azure Catalyst
description: Learn about support for VMware vSphere VM migration in Azure Catalyst.
author: piyushdhore-microsoft
ms.author: piyushdhore
ms.manager: vijain
ms.topic: concept-article
ms.service: azure-migrate
ms.reviewer: v-gajeronika
ms.update-cycle: 1095-days
ms.date: 12/15/2026
ms.custom: vmware-scenario-422, engagement-fy25
# Customer intent: As a cloud migration specialist, I want to assess and migrate VMware vSphere VMs to Azure, so that I can leverage cloud capabilities and optimize resource management for our workloads.
---

# Support matrix for VMware vSphere migration

This article summarizes support settings and limitations for migrating VMware vSphere VMs with [Migration and modernization](migrate-services-overview.md) . If you're looking for information about assessing VMware vSphere VMs for migration to Azure, review the [assessment support matrix](migrate-support-matrix-vmware.md).


> [!CAUTION]
> This article references CentOS, a Linux distribution that is End Of Life (EOL) status. Please consider your use and planning accordingly. For more information, see the [CentOS End Of Life guidance](/azure/virtual-machines/workloads/centos/centos-end-of-life).


[!INCLUDE [end-of-life-notes-windows-server-2008.md](./includes/end-of-life-notes-windows-server-2008.md)]

As a result, Azure Catalyst doesn’t guarantee consistent or reliable outcomes for these OS versions. Customers may face problems and are strongly advised to upgrade to a supported Windows Server version before starting migration.

## Migration options

You can migrate VMware vSphere VMs in a couple of ways:

- **Using agentless migration**: Migrate VMs without needing to install anything on them. You deploy the [Azure Catalyst appliance](migrate-appliance.md) for agentless migration.
- **Using agent-based migration**: Install an agent on the VM for replication. For agent-based migration, you deploy a [replication appliance](migrate-replication-appliance.md).

> [!NOTE]
> This also supports migrating VMs from AVS.

Review [this article](server-migrate-overview.md) to figure out which method you want to use.

## Agentless migration

This section summarizes requirements for agentless VMware vSphere VM migration to Azure.

Starting with appliance version **6.1.294.2318**, you can use the **HotAdd** approach for agentless migration. **HotAdd** temporarily attaches source VM snapshot disks to the Azure Catalyst appliance and securely replicates their data to Azure.

### VMware vSphere requirements (agentless)

- The VMware vSphere hypervisor requirements are:
[!INCLUDE [vmware-supported-versions-note](includes/vmware-supported-versions-note.md)]
- **VMware vCenter Server** - [!INCLUDE [vmware-agentless-migration-supported-versions](includes/vmware-agentless-migration-supported-versions.md)]
- **VMware vSphere ESXi host** - [!INCLUDE [vmware-agentless-migration-supported-versions](includes/vmware-agentless-migration-supported-versions.md)]

#### Enable the appliance to execute migrations

In the appliance configuration manager, turn on the toggle to use this appliance to execute migrations.

The appliance VM and source VMs must be managed by the same vCenter Server. Only one vCenter Server is supported per appliance for HotAdd migration. For discovery and assessment, a single appliance can connect to up to 10 vCenter Servers when the toggle is turned off.

> [!IMPORTANT]
> When you turn on the toggle, validation succeeds only for the vCenter Server that manages the appliance VM. Validation fails for other configured vCenter Servers. Previously discovered inventory from these invalidated vCenter Servers remains in the project but is no longer continuously updated and becomes stale.

#### Appliance VM settings

- Disable volume automount to prevent Windows from automatically mounting attached source-disk volumes or assigning drive letters.
- Set the Windows SAN policy to **Offline All** to prevent Windows from automatically bringing HotAdded source disks online.
- Keep the appliance VM powered on during replication.

#### vCenter settings and permissions

Enable `disk.enableUUID` on the appliance VM so that the appliance can read unique disk identifiers.

Assign the following permissions to the VMware account used to access the vCenter server from the Azure Catalyst appliance at all required levels - datacenter, cluster, host, VM, and datastore. Ensure you apply permissions at each level to avoid replication errors.

**Privilege Name in the vSphere Client** | **The purpose for the privilege** | **Required On** | **Privilege Name in the API**
--- | --- | --- | ---
**Browse datastore** | Allow browsing of VM log files to troubleshoot snapshot creation and deletion. | Data stores | Datastore.Browse
**Low level file operations** | Allow read, write, delete, and rename operations in the datastore browser to troubleshoot snapshot creation and deletion. | Data stores | Datastore.FileManagement
**Change Configuration** - Toggle disk change tracking | Allow enable or disable change tracking of VM disks to pull changed blocks of data between snapshots. | Virtual machines | VirtualMachine.Config.ChangeTracking
**Change Configuration** - Acquire disk lease | Allow disk lease operations for a VM to read the disk. | Virtual machines | VirtualMachine.Config.DiskLease
**Change Configuration** - Add existing disk | Allow temporary attachment of source VM snapshot disks to the appliance VM for HotAdd migration. | Appliance VM | VirtualMachine.Config.AddExistingDisk
**Change Configuration** - Remove disk | Allow detachment of source VM snapshot disks from the appliance VM after replication. | Appliance VM | VirtualMachine.Config.RemoveDisk
**Change Configuration** - Add or remove device | Allow device configuration changes on the appliance VM for HotAdd migration. | Appliance VM | VirtualMachine.Config.AddRemoveDevice
**Provisioning** - Allow read-only disk access | Allow opening a disk on a VM for read-only access. | Virtual machines | VirtualMachine.Provisioning.DiskRandomRead
**Provisioning** - Allow disk access | Allow opening a disk on a VM to read the disk. | Virtual machines | VirtualMachine.Provisioning.DiskRandomAccess
**Provisioning** - Allow virtual machine download | Allow virtual machine download: Allows read operations on files associated with a VM to download the logs and troubleshoot if failure occurs. | Root host or vCenter Server | VirtualMachine.Provisioning.GetVmFiles
**Snapshot management** | Allow creation and management of VM snapshots for replication. | Virtual machines | VirtualMachine.State.*
**Guest operations** | Allow Discovery, Software Inventory, and Dependency Mapping on VMs. | Virtual machines | VirtualMachine.GuestOperations.*
**Interaction Power Off** | Allow the VM to be powered off during migration to Azure. | Virtual machines | VirtualMachine.Interact.PowerOff

> [!NOTE]
> HotAdd migration requires the additional vCenter privileges **Add existing disk**, **Remove disk**, and **Add or remove device** on the appliance VM.

If you are migrating VMs from Azure VMware Solution, you can use the [CloudAdmin account](/azure/azure-vmware/architecture-identity#vcenter-server-access-and-identity) which has the requisite permissions required for querying VMware vCenter.

> [!NOTE]
> All [agentless migration prerequisites](#vmware-vsphere-requirements-agentless) also apply to the scale-out appliance when using the HotAdd approach to execute migrations.

#### Datastore access

The ESXi host running the appliance VM must have access to every datastore containing the source VMs' disks.

#### Appliance VM controllers

The HotAdd migration approach requires supported SCSI/PVSCSI controllers on the appliance VM. Ensure that enough free SCSI slots are available for temporary attachment of source VM snapshot disks.

### VM requirements (agentless)

The table summarizes agentless migration requirements for VMware vSphere VMs.

> [!Note]
> If a major version of an operating system is supported in agentless migration, all minor versions and kernels are automatically supported.

**Support** | **Details**
--- | ---
**Supported operating systems** | Windows Server 2003 and later versions. [Learn more](/troubleshoot/azure/virtual-machines/server-software-support). <br/><br/> You can migrate all the Linux operating systems supported by Azure listed [here](/troubleshoot/azure/cloud-services/support-linux-open-source-technology).
**Windows VMs in Azure** | You might need to [make some changes](prepare-for-migration.md#verify-required-changes-before-migrating) on VMs before migration.
**Linux VMs in Azure** | Some VMs might require changes so that they can run in Azure.<br/><br/> For Linux, Azure Catalyst makes the changes automatically for these operating systems:<br/> - Red Hat Enterprise Linux 10.x, 9.5, 9.x, 8.x, 7.9, 7.8, 7.7, 7.6, 7.5, 7.4, 7.3, 7.2, 7.1, 7.0, 6.x<br> - CentOS  Stream</br> - SUSE Linux Enterprise Server 15 SP6, 15 SP5, 15 SP4, 15 SP3, 15 SP2, 15 SP1, 15 SP0, 12, 11 SP4, 11 SP3 <br>- Ubuntu 24.04, 22.04, 21.04, 20.04, 19.04, 19.10, 18.04LTS, 16.04LTS, 14.04LTS<br> - Debian 13, 12, 11, 10, 9, 8, 7 <br> - Oracle Linux 10, 9, 8, 7.7-CI, 7.7, 6<br> - Kali Linux (2016, 2017, 2018, 2019, 2020, 2021, 2022) <br> - Alma Linux 10.X, 8.x, 9.x <br> - Rocky Linux 10.x, 8.x, 9.x <br> For other operating systems, you make the [required changes](prepare-for-migration.md#verify-required-changes-before-migrating) manually.<br/> The `SELinux Enforced` setting is currently not fully supported. It causes Dynamic IP setup and Microsoft Azure Linux Guest agent (waagent/WALinuxAgent) installation to fail. You can still migrate and use the VM. The `SELinux Permissive` setting is supported.
**Boot requirements** | **Windows VMs:**<br/>OS Drive (C:\\) and System Reserved Partition (EFI System Partition for UEFI VMs) should reside on the same disk.<br/>If `/boot` is on a dedicated partition, it should reside on the OS disk and not be spread across multiple disks. <br/> If `/boot` is part of the root (/) partition, then the '/' partition should be on the OS disk and not span other disks. <br/><br/> **Linux VMs:**<br/> If `/boot` is on a dedicated partition, it should reside on the OS disk and not be spread across multiple disks.<br/> If `/boot` is part of the root (/) partition, then the '/' partition should be on the OS disk and not span other disks.
**UEFI boot** | UEFI-based virtual machines are migrated to Azure's Generation 2 VMs. However, it's important to note that Azure Generation 2 VMs lack the Secure Boot feature. For VMs that utilized Secure Boot in their original configuration, a conversion to Trusted Launch VMs is recommended after migration. This step ensures that Secure Boot, along with other enhanced security functionalities, is re-enabled.
**Migration from Generation 1 to Generation 2 VMs** | Supported for migration to Confidential Virtual Machines (CVMs) for [CVM eligible OS](migrate-to-trusted-launch-virtual-machines-with-azure-migrate.md#supported-operating-systems-for-migrating-to-confidential-virtual-machines). Also supported for VMs running NVMe-eligible operating systems when migrating to VM SKU families that require NVMe storage and Generation 2 VMs. For the list of NVMe eligible operating systems, see [Supported OS images](/azure/virtual-machines/enable-nvme-interface).
**Disk size** | Up to 2TB OS disk for Gen1 VM and up to 4TB OS disk for Gen2 VM; 32 TB for data disks. Changing the size of the source disk after initiating replication is supported and won't impact ongoing replication cycle.ng
**Dynamic disk** | - An OS disk as a dynamic disk isn't supported. <br/> - If a VM with OS disk as dynamic disk is replicating, convert the disk type from dynamic to basic and allow the new cycle to complete, before triggering test migration or migration. You'll need help from OS support for conversion of dynamic to basic disk type.
**Ultra Disk** | Ultra Disk migration isn't supported from the Azure Catalyst portal. You have to do an out-of-band migration for the disks that are recommended as Ultra Disks. That is, you can migrate selecting it as premium disk type and change it to Ultra Disk after migration.
**Encrypted disks/volumes** | VMs with encrypted disks/volumes aren't supported for migration.
**Shared disk cluster** | Not supported.
**Independent disks** | Not supported.
**RDM/passthrough disks** | If VMs have RDM or passthrough disks, these disks won't be replicated to Azure.
**NFS** | NFS volumes mounted as volumes on the VMs won't be replicated.
**ReiserFS** | Not supported.
**iSCSI targets** | VMs with iSCSI targets aren't supported for agentless migration.
**Multipath IO** | Not supported.
**Storage vMotion** | Supported. 
**VMware Cloud Director's Fast Provisioning** | Not supported.
**Teamed NICs** | Not supported.
**IPv6** | Not supported.
**NVMe disk controllers** | - Supported for agentless VMware migration to Azure VM sizes that use an NVMe disk controller, provided the source operating system supports NVMe disk controller. Refer [NVMe eligible operating systems](/azure/virtual-machines/enable-nvme-interface). If the source OS version isn't supported for NVMe migration, upgrade it to a supported version, confirm that the required NVMe drivers are present, and retry the migration. <br/> - Both SCSI-to-NVMe and NVMe-to-NVMe migrations are supported. <br/> - NVMe-only Azure VM sizes require Generation 2 and UEFI boot. For a Generation 1 or BIOS-based source VM, Azure Catalyst attempts to convert the VM during migration. Automatic conversion can fail due to an unsupported disk layout, insufficient disk space, or boot configuration issues. If the conversion fails, convert the source VM to UEFI in the on-premises environment, verify that the VM boots successfully, and retry the migration. <br/> - Migration to an NVMe-only target is not supported if the following are missing in source VMs. For Windows, the native stornvme.sys driver must be present in the source Windows installation. For Linux, the active kernel must include the required NVMe drivers:  nvme  and  nvme_core.
**Target disk** | VMs can be migrated only to managed disks (Standard HDD, Standard SSD, Premium SSD v2 (preview) for data disks) in Azure.
**Simultaneous replication** | Up to 300 simultaneously replicating VMs per vCenter Server with one appliance. Up to 500 simultaneously replicating VMs per vCenter Server when an additional [scale-out appliance](how-to-scale-out-for-migration.md) is deployed.
**Automatic installation of Azure VM agent (Windows and Linux Agent)** | Windows: <br/>Supported for Windows Server 2008 R2 onwards. <br/><br/>Linux: <br/>- Red Hat Enterprise Linux 10.X, 9.x, 8.x, 7.9, 7.8, 7.7, 7.6, 7.5, 7.4, 7.3, 7.2, 7.1, 7.0, 6.x<br/>- CentOS Stream<br/>- SUSE Linux Enterprise Server 15 SP6, 15 SP5, 15 SP4, 15 SP3, 15 SP2, 15 SP1, 15 SP0, 12, 11 SP4, 11 SP3<br/>- Ubuntu 22.04, 21.04, 20.04, 19.04, 19.10, 18.04LTS, 16.04LTS, 14.04LTS<br/>- Debian 13, 12, 11, 10, 9, 8, 7<br/>- Oracle Linux 10, 9, 8, 7.7-CI, 7.7, 6<br/>- Kali Linux (2016, 2017, 2018, 2019, 2020, 2021, 2022)<br/>

> [!NOTE]
> Ensure that the following special characters are not passed in any credentials as they are not supported for SSO passwords:
>  - Non-ASCII characters. [Learn more](https://en.wikipedia.org/wiki/ASCII).
>  - Ampersand (&)
>  - Semicolon (;)
>  - Double quotation mark (")
>  - Single quotation mark (')
>  - Circumflex (^)
>  - Backslash (\\)
>  - Percentage (%)
>  - Angle brackets (<,>)
>  - Pound (£)

> [!Note]
> In addition to the Internet connectivity, for Linux VMs, ensure that the following packages are installed for successful installation of Microsoft Azure Linux agent (waagent):
>  - Python 2.6+
>  - OpenSSL 1.0+
>  - OpenSSH 5.3+
>  - Filesystem utilities: sfdisk, fdisk, mkfs, parted
>  - Password tools: chpasswd, sudo
>  - Text processing tools: sed, grep
>  - Network tools: ip-route

> [!TIP]
>  Using the Azure portal you'll  be able to select up to 10 VMs at a time to configure replication. To replicate more VMs you can use the portal and add the VMs to be replicated in multiple batches of 10 VMs, or use the Azure Catalyst PowerShell interface to configure replication. Ensure that you don't configure simultaneous replication on more than the maximum supported number of VMs for simultaneous replications.

### Appliance requirements (agentless)

Agentless migration uses the [Azure Catalyst appliance](migrate-appliance.md). You can deploy the appliance as a VMware vSphere VM using an OVA template, imported into vCenter Server, or using a [PowerShell script](deploy-appliance-script.md).

- Learn about [appliance requirements](migrate-appliance.md#appliance---vmware) for VMware vSphere.
- Learn about URLs that the appliance needs to access in [public](migrate-appliance.md#public-cloud-urls) and [government](migrate-appliance.md#government-cloud-urls) clouds.
- In Azure Government, you must deploy the appliance [using the script](deploy-appliance-script-government.md).s

### Port requirements (agentless)

**Device** | **Connection**
--- | ---
Appliance | Outbound connections on port 443 to upload replicated data to Azure, and to communicate with Azure Catalyst services orchestrating replication and migration.
vCenter Server | Inbound connections on port 443 to allow the appliance to orchestrate replication - create snapshots, copy data, release snapshots.
vSphere ESXi host | Inbound on TCP port 902 for the appliance to replicate data from snapshots. Outbound on port 902 from ESXi host is required for sending heartbeat traffic to vCenter 

## Agent-based migration


This section summarizes requirements for agent-based migration.


### VMware vSphere requirements (agent-based)

This table summarizes assessment support and limitations for VMware vSphere virtualization servers.

[!INCLUDE [vmware-supported-versions-note](includes/vmware-supported-versions-note.md)]

**VMware vSphere requirements** | **Details**
--- | ---
**VMware vCenter Server** | [!INCLUDE [vmware-agentless-migration-supported-versions](includes/vmware-agentless-migration-supported-versions.md)]
**VMware vSphere ESXi host** | [!INCLUDE [vmware-agentless-migration-supported-versions](includes/vmware-agentless-migration-supported-versions.md)]
**vCenter Server permissions** | **VM discovery**: At least a read-only user<br/><br/> Data Center object –> Propagate to Child Object, role=Read-only.<br/><br/> **Replication**: Create a role (Azure Site Recovery) with the required permissions, and then assign the role to a VMware vSphere user or group<br/><br/> Data Center object –> Propagate to Child Object, role=Azure Site Recovery<br/><br/> Datastore -> Allocate space, browse datastore, low-level file operations, remove file, update virtual machine files<br/><br/> Network -> Network assign<br/><br/> Resource -> Assign VM to resource pool, migrate powered off VM, migrate powered on VM<br/><br/> Tasks -> Create task, update task<br/><br/> Virtual machine -> Configuration<br/><br/> Virtual machine -> Interact -> answer question, device connection, configure CD media, configure floppy media, power off, power on, VMware tools install<br/><br/> Virtual machine -> Inventory -> Create, register, unregister<br/><br/> Virtual machine -> Provisioning -> Allow virtual machine download, allow virtual machine files upload<br/><br/> Virtual machine -> Snapshots -> Remove snapshots.<br/><br/><br/>**Note**:<br/>User assigned at datacenter level, and has access to all the objects in the datacenter.<br/><br/> To restrict access, assign the **No access** role with the **Propagate to child** object, to the child objects (vSphere hosts, datastores, VMs, and networks).

### VM requirements (agent-based)

The following table summarizes support requirements for agent-based migrations of VMware VMs and physical servers. These migrations use a replication appliance and a Mobility service agent installed on each server you want to migrate. 

Learn more:
  - [VMWare: Agent-based migrations](tutorial-migrate-vmware-agent.md).
  - [Physical servers: Agent-based migrations](tutorial-migrate-physical-virtual-machines.md).

**Support** | **Details**
--- | ---
**Machine workload** | Azure Catalyst supports migration of any workload (say Active Directory, SQL server, etc.) running on a supported machine.
**Operating systems** | For the latest information, review the [operating system support](../site-recovery/vmware-physical-azure-support-matrix.md#replicated-machines) for Site Recovery. Azure Catalyst provides identical VM operating system support.
**Linux file system/guest storage** | For the latest information, review the [Linux file system support](../site-recovery/vmware-physical-azure-support-matrix.md#linux-file-systemsguest-storage) for Site Recovery. Azure Catalyst has identical Linux file system support.
**Network/Storage** | For the latest information, review the [network](../site-recovery/vmware-physical-azure-support-matrix.md#network) and [storage](../site-recovery/vmware-physical-azure-support-matrix.md#storage) prerequisites for Site Recovery. Azure Catalyst provides identical network/storage requirements.
**Azure requirements** | For the latest information, review the [Azure network](../site-recovery/vmware-physical-azure-support-matrix.md#azure-vm-network-after-failover), [storage](../site-recovery/vmware-physical-azure-support-matrix.md#azure-storage), and [compute](../site-recovery/vmware-physical-azure-support-matrix.md#azure-compute) requirements for Site Recovery. Azure Catalyst has identical requirements for VMware migration.
**Mobility service** | The Mobility service agent must be installed on each VM you want to migrate.
**UEFI boot** | Supported. UEFI-based VMs will be migrated to Azure generation 2 VMs.
**UEFI - Secure boot**         | Not supported for migration.
**Migration from Generation 1 to Generation 2 VMs** | Supported for migration to Confidential Virtual Machines (CVMs) for [CVM eligible OS](migrate-to-trusted-launch-virtual-machines-with-azure-migrate.md#supported-operating-systems-for-migrating-to-confidential-virtual-machines). Also supported for VMs running NVMe-eligible operating systems when migrating to VM SKU families that require NVMe storage and Generation 2 VMs. For the list of NVMe eligible operating systems, see [Supported OS images](/azure/virtual-machines/enable-nvme-interface).
**Target disk** | VMs can only be migrated to managed disks (Standard HDD, Standard SSD, Premium SSD) in Azure.
**Disk size** | up to 2-TB OS disk for gen 1 VM; up to 4-TB OS disk for gen 2 VM; 32 TB for data disks.
**Disk limits** |  Up to 63 disks per VM.
**Encrypted disks/volumes** | VMs with encrypted disks/volumes aren't supported for migration.
**Shared disk cluster** | Not supported.
**Independent disks** | Supported.
**Passthrough disks** | Supported.
**NFS** | NFS volumes mounted as volumes on the VMs won't be replicated.
**ReiserFS** | Not supported.
**iSCSI targets** | Supported.
**Multipath IO** | Not supported.
**Storage vMotion** | Supported
**Teamed NICs** | Not supported.
**NVMe disk controllers** | - Supported for agent-based migration of VMware VMs and physical servers to Azure VM sizes that use an NVMe disk controller, provided the source operating system supports NVMe disk controller. Refer [NVMe eligible operating systems](/azure/virtual-machines/enable-nvme-interface). <br/> - For agent-based migration, the source OS kernel must also be supported by the ASR Mobility agent used for replication. If the source OS version isn't supported for NVMe migration, upgrade it to a supported version, confirm that the required NVMe drivers are present, and retry the migration. <br/> - Both SCSI-to-NVMe and NVMe-to-NVMe migrations are supported. <br/> - NVMe-only Azure VM sizes require Generation 2 and UEFI boot. For a Generation 1 or BIOS-based source VM, Azure Catalyst attempts to convert the VM during migration. Automatic conversion can fail due to an unsupported disk layout, insufficient disk space, or boot configuration issues. If the conversion fails, convert the source VM to UEFI in the on-premises environment, verify that the VM boots successfully, and retry the migration.  <br/> - Migration to an NVMe-only target isn't supported if the following conditions are missing in source VMs. For Windows, the native stornvme.sys driver must be present in the source Windows installation. For Linux, the active kernel must include the required NVMe drivers:  nvme  and  nvme_core.
**IPv6** | Not supported.
**Guest/server disk with 4K logical and 4k physical sector size** |	Not supported.
**Guest/server disk with 4K logical and 512-bytes physical sector size** |	Not supported.


### Appliance requirements (agent-based)
The Azure Site Recovery Replication appliance is used to replicate machines to Azure in agent-based migration. [Learn more](../site-recovery/physical-server-azure-architecture-modernized.md).

Set up the replication appliance using the OVA template for VMware agent-based migration. We recommend using this approach as it ensures all prerequisite configurations are handled by the template. The OVA template creates a machine with the required specifications. 

If your organization has restrictions, you can manually set up the replication appliance using PowerShell. Ensure you meet all the [hardware](../site-recovery/replication-appliance-support-matrix.md#hardware-requirements) and [software](../site-recovery/replication-appliance-support-matrix.md#software-requirements) requirements, and any other prerequisites. [Learn more](tutorial-migrate-physical-virtual-machines.md#set-up-the-replication-appliance) on how to set up the appliance.

> [!NOTE]
> The replication appliance shouldn't be installed on a source machine that you want to replicate or on the Azure Catalyst: Discovery and assessment appliance you might have installed before.

### Port requirements (agent-based)

**Device** | **Connection**
--- | ---
VMs | The Mobility service running on VMs communicates with the on-premises or Azure VMware Solution replication appliance (configuration server) on port HTTPS 443 inbound, for replication management.<br/><br/> VMs send replication data to the process server (running on the configuration server machine) on port HTTPS 9443 inbound. This port can be modified.
Replication appliance | The replication appliance orchestrates replication with Azure over port HTTPS 443 outbound.
Process server | The process server receives replication data, optimizes, and encrypts it, and sends it to Azure storage over port 443 outbound.<br/> By default the process server runs on the replication appliance.

## Azure VM requirements

All on-premises or Azure VMware Solution (AVS) VMs replicated to Azure (with agentless or agent-based migration) must meet the Azure VM requirements summarized in this table.

**Component** | **Requirements**
--- | --- | ---
Guest operating system | Verifies supported VMware VM operating systems for migration.<br/> You can migrate any workload running on a supported operating system.
Guest operating system architecture | 64-bit.
Operating system disk size | Up to 2,048 GB.
Operating system disk count | 1
Data disk count | 64 or less.
Data disk size | Up to 32 TB
Network adapters | Multiple adapters are supported.
Shared VHD | Not supported.
FC disk | Not supported.
BitLocker | Not supported.<br/><br/> BitLocker must be disabled before you migrate the machine.
VM name | From 1 to 63 characters.<br/><br/> Restricted to letters, numbers, and hyphens.<br/><br/> The machine name must start and end with a letter or number.
Connect after migration-Windows | To connect to Azure VMs running Windows after migration:<br/><br/> - Before migration, enable RDP on the source (on-premises or Azure VMware Solution) VM.<br/><br/> Make sure that TCP and UDP rules are added for the **Public** profile, and that RDP is allowed in **Windows Firewall** > **Allowed Apps** for all profiles.<br/><br/> For site-to-site VPN access, enable RDP and allow RDP in **Windows Firewall** > **Allowed apps and features** for **Domain and Private** networks.<br/><br/> In addition, check that the operating system's SAN policy is set to **OnlineAll**. [Learn more](prepare-for-migration.md).
Connect after migration-Linux | To connect to Azure VMs after migration using SSH:<br/><br/> Before migration, on the source (on-premises or Azure VMware Solution) machine, check that the Secure Shell service is set to Start, and that firewall rules allow an SSH connection.<br/><br/> After failover, on the Azure VM, allow incoming connections to the SSH port for the network security group rules on the failed over VM, and for the Azure subnet to which it's connected.<br/><br/> In addition, add a public IP address for the VM.  


## Next steps

- [Select](server-migrate-overview.md) a VMware vSphere migration option.
