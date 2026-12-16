---
title: Physical servers agent-based migration requirements
description: Learn about support for physical server migration in Azure Catalyst.
author: dhananjayanr98
ms.author: dhananjayanr
ms.manager: dhananjayanr
ms.topic: concept-article
ms.service: azure-migrate
ms.reviewer: v-gajeronika
ms.date: 12/15/2026
ms.custom: engagement-fy25
# Customer intent: As a cloud architect, I want to evaluate the migration capabilities for physical servers and other virtual machines to Azure, so that I can determine the best strategy for transitioning our on-premises infrastructure to the cloud.
---

# Support matrix for agent-based migration of physical servers

This article summarizes support settings and limitations for migrating physical servers to Azure VMs with Azure Catalyst.

## Migrate machines as physical servers

You can migrate on-premises machines as physical servers by using agent-based migration. By using this method, you can migrate a wide range of machines to Azure, such as:

- On-premises physical servers.
- VMs virtualized by platforms, such as Xen and KVM.
- Hyper-V VMs or VMware VMs, if for some reason you don't want to use the standard [Hyper-V agentless using replication provider](tutorial-migrate-hyper-v.md) or [VMware agentless using catalyst appliance](tutorial-migrate-vmware.md) flows.
- VMs running in private clouds.
- VMs running in public clouds, including AWS or GCP.


## Prerequisites and support matrix for agent-based migration in Azure Catalyst

The following prerequisites must be met for orchestrating agent-based migrations.

- **Replication appliance**: Azure Catalyst uses the Site Recovery replication appliance for orchestrating agent-based migrations. The replication appliance is an on-premises machine that runs Site Recovery components, including various Site Recovery services that help with discovery of on-premises environment, orchestration of replication and migration of VMs, and act as a bridge between on-premises and Azure.
   - For VMware VMs, you can create the replication appliance by downloading an OVF template to create a VMware VM.
   - For physical servers, you can set up the replication appliance manually by running a PowerShell script.
   - For more information, see [How to set up replication appliance for Azure catalyst agent-based migrations](tutorial-migrate-physical-virtual-machines.md#set-up-the-replication-appliance).
   -  Refer to the following table for on-premises machine requirements for hosting the replication appliance:
  
**Component** | **Requirements**
--- |---
CPU cores | 8
RAM | 16 GB
Number of disks | Two disks<br/><br/> Disks include the OS disk and data disk.
Operating system  | Windows Server 2022 with Desktop experience 
Operating system locale | English (en-us)
Windows Server roles | Don't enable Active Directory Domain Services; Internet Information Services (IIS) or Hyper-V.
Group policies| Don't enable these group policies: <br/> - Prevent access to the command prompt. <br/> - Prevent access to registry editing tools. <br/> - Trust logic for file attachments. <br/> - Turn on Script Execution. <br/> - [Learn more](/previous-versions/windows/it-pro/windows-7/gg176671(v=ws.10))|
IIS | Make sure you:<br/><br/> - Don't have a preexisting default website <br/> - Enable  [anonymous authentication](/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/cc731244(v=ws.10)) <br/> - Enable [FastCGI](/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/cc753077(v=ws.10)) setting  <br/> - Don't have preexisting website/app listening on port 443<br/>
NIC type | VMXNET3 (when deployed as a VMware VM)
Fully qualified domain name (FQDN) | Static
Ports | 443 used for control channel orchestration<br/>9443 for data transport
NAT | Supported

> [!NOTE]
> You must install the operating system with the English locale. Converting the locale after installation can result in potential issues.
>
> FQDN or NAT IP selection is a one time selection and can't change this selection later for the appliance.

- **Mobility agent**: When you set up agent-based migration by using the replication appliance, you need to install the Site Recovery Mobility service on each on-premises machine you want to migrate to Azure VM. The Mobility service captures data, writes on the machine, and forwards it to the Site Recovery process server (part of the replication appliance). You install the Mobility service by using the following methods:
   - **Push installation**: When you initiate replication (via wave or direct migrations in Azure Catalyst), the service automatically installs the Mobility service on the server. This method requires you to provide the machine credentials on the replication appliance. [Learn more](../site-recovery/vmware-azure-install-mobility-service.md).
   - **Manual installation**: If push installation isn't feasible due to organization restrictions or policies, you can install the Mobility service manually on each machine through the user interface (UI)(#install-the-mobility-service-using-ui) or command prompt. [Learn more](../site-recovery/vmware-physical-mobility-service-overview.md#install-the-mobility-service-using-ui).
   - **Automated deployment**: You can also automate the Mobility service installation by using software deployment tools such as Configuration Manager. [Learn more](../site-recovery/vmware-azure-mobility-install-configuration-mgr.md).
   - For the list of Windows OS supported by the Mobility service, see [Windows OS supported](../site-recovery/vmware-physical-azure-support-matrix.md#for-windows). Replication fails if the OS is unsupported by the Mobility service.
   - For the list of Linux OS and kernel versions supported by the Mobility service, see [Linux OS supported](../site-recovery/vmware-physical-azure-support-matrix.md#for-linux). Replication fails if the OS and kernel version is unsupported by the Mobility service.
     
- Machines that are migrating to Azure VMs by using agent-based migration must meet the following requirements.
   
**Support** | **Details**
--- | ---
**Machine workload** | Azure Catalyst supports migration of any workload (such as Active Directory, SQL server, etc.) running on a supported machine.
**Operating systems** | For the latest information, review the [operating system support](../site-recovery/vmware-physical-azure-support-matrix.md#replicated-machines) for Site Recovery. Azure Catalyst provides identical VM operating system support.
**Linux file system/guest storage** | For the latest information, review the [Linux file system support](../site-recovery/vmware-physical-azure-support-matrix.md#linux-file-systemsguest-storage) for Site Recovery. Azure Catalyst has identical Linux file system support.
**Network/Storage** | For the latest information, review the [network](../site-recovery/vmware-physical-azure-support-matrix.md#network) and [storage](../site-recovery/vmware-physical-azure-support-matrix.md#storage) prerequisites for Site Recovery. Azure Catalyst provides identical network/storage requirements.
**Azure requirements** | For the latest information, review the [Azure network](../site-recovery/vmware-physical-azure-support-matrix.md#azure-vm-network-after-failover), [storage](../site-recovery/vmware-physical-azure-support-matrix.md#azure-storage), and [compute](../site-recovery/vmware-physical-azure-support-matrix.md#azure-compute) requirements for Site Recovery. Azure Catalyst has identical requirements for VMware migration.
**Mobility service** | The Mobility service agent must be installed on each VM you want to migrate.
**UEFI boot** | Supported. UEFI-based VMs migrate to Azure generation 2 VMs.
**UEFI - Secure boot**         | Not supported for migration.
**Migration from Generation 1 to Generation 2 VMs** | Supported for migration to Confidential Virtual Machines (CVMs) for [CVM eligible OS](migrate-to-trusted-launch-virtual-machines-with-azure-migrate.md#supported-operating-systems-for-migrating-to-confidential-virtual-machines). Also supported for VMs running NVMe-eligible operating systems when migrating to VM SKU families that require NVMe storage and Generation 2 VMs. For the list of NVMe eligible operating systems, see [Supported OS images](/azure/virtual-machines/enable-nvme-interface).
**Target disk** | VMs can only be migrated to managed disks (Standard HDD, Standard SSD, Premium SSD) in Azure.
**Disk size** | Up to 2-TB OS disk for gen 1 VM; up to 4-TB OS disk for gen 2 VM; 32 TB for data disks.
**Disk limits** |  Up to 63 disks per VM.
**Encrypted disks/volumes** | VMs with encrypted disks or volumes aren't supported for migration.
**Shared disk cluster** | Not supported.
**Independent disks** | Supported.
**Passthrough disks** | Supported.
**NFS** | NFS volumes mounted as volumes on the VMs aren't replicated.
**ReiserFS** | Not supported.
**iSCSI targets** | Supported.
**Multipath IO** | Not supported.
**Storage vMotion** | Supported.
**Teamed NICs** | Not supported.
**NVMe disk controllers** | - Supported for agent-based migration of VMware VMs and physical servers to Azure VM sizes that use an NVMe disk controller, provided the source operating system supports NVMe disk controller. Refer [NVMe eligible operating systems](/azure/virtual-machines/enable-nvme-interface). <br/> - For agent-based migration, the source OS kernel must also be supported by the ASR Mobility agent used for replication. If the source OS version isn't supported for NVMe migration, upgrade it to a supported version, confirm that the required NVMe drivers are present, and retry the migration. <br/> - Both SCSI-to-NVMe and NVMe-to-NVMe migrations are supported. <br/> - NVMe-only Azure VM sizes require Generation 2 and UEFI boot. For a Generation 1 or BIOS-based source VM, Azure Catalyst attempts to convert the VM during migration. Automatic conversion can fail due to an unsupported disk layout, insufficient disk space, or boot configuration issues. If the conversion fails, convert the source VM to UEFI in the on-premises environment, verify that the VM boots successfully, and retry the migration.  <br/> - Migration to an NVMe-only target isn't supported if the following conditions are missing in source VMs. For Windows, the native stornvme.sys driver must be present in the source Windows installation. For Linux, the active kernel must include the required NVMe drivers:  nvme  and  nvme_core.
**IPv6** | Not supported.
**Guest/server disk with 4K logical and 4k physical sector size** |	Not supported.
**Guest/server disk with 4K logical and 512-bytes physical sector size** |	Not supported.


>[!NOTE]
> Different machines with same BIOS ID aren't supported. 

For more information about supported configurations for agent-based migrations (Linux file systems, guest storage, VM and disk management, networking, and more), see the [Support matrix](../site-recovery/vmware-physical-azure-support-matrix.md).
  
> [!NOTE]
> - **The end-of-support OS (EOS) restrictions outlined in the Azure Site Recovery documentation don't apply to agent-based migration scenarios using Azure Catalyst**. Both new and existing replications for the listed Windows operating systems continue to be supported beyond March 1, 2027, for migration purposes. However, troubleshooting support for OS-related issues during replication and migration is limited.
> - Upgrade to a supported operating system before migrating to Azure to ensure continued security, reliability, and support. For eligible Windows Server operating systems, you can also perform an OS upgrade as part of the migration by using Azure Catalyst. For more information, see [Upgrade Windows operating system during migration](how-to-upgrade-windows.md).
> - If OS upgrade isn't feasible, you can redeploy servers to Azure VMs with data copy supported via Azure Catalyst. [Learn more](server-redeploy.md).


## Related documentation

 - [Migrate physical servers using agent-based migration](tutorial-migrate-physical-virtual-machines.md).
 - [Overview of different server migration methods](server-migrate-overview.md).
 - [Overview of wave migrations in Azure Catalyst](wave-migrations-overview.md).


