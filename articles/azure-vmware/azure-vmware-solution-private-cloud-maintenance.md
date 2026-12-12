---
title: Private Cloud Maintenance
description: Ensuring seamless, reliably maintaintenance of Azure VMware Solution private cloud
ms.topic: concept-article
author: jobingeorge
ms.author: jobingeorge
ms.service: azure-vmware
ms.date: 11/23/2026
# Customer intent: "As an IT administrator managing Azure VMware Solution, I want to ensure optimal performance and minimize downtime during updates."
---

# Azure VMware Solution private cloud maintenance

Azure VMware Solution undertakes periodic maintenance of the private cloud. This maintenance includes security patches, minor and major updates to VMware software stack. This page describes the host monitoring, remediation, and mandatory steps that keep the private cloud ready for maintenance.

## Host maintenance and lifecycle management

[!INCLUDE [vmware-software-update-frequency](includes/vmware-software-update-frequency.md)]

## Host monitoring and remediation

Azure VMware Solution continuously monitors the health of both the VMware components and underlay. When Azure VMware Solution detects a failure, it takes action to repair the failed components. When Azure VMware Solution detects a degradation or failure on an Azure VMware Solution node, it triggers the host remediation process.

Host remediation involves replacing the faulty node with a new healthy node in the cluster. Then, when possible, the faulty host is placed in VMware vSphere maintenance mode. VMware vSphere vMotion moves the VMs off the faulty host to other available servers in the cluster, potentially allowing zero downtime for live migration of workloads. If the faulty host can't be placed in maintenance mode, the host is removed from the cluster. Before the faulty host is removed, the customer workloads are migrated to a newly added host.

> [!TIP]
> **Customer communication:** An email is sent to the customer's email address before the replacement is initiated and again after the replacement is successful. 
> 
> To receive emails related to host replacement, you must be added to one of the following Azure Role-Based Access Control (RBAC) roles in the subscription: 'ServiceAdmin', 'CoAdmin', 'Owner', or 'Contributor'.

Azure VMware Solution monitors the following conditions on the host:

- Processor status
- Memory status
- Connection and power state
- Hardware fan status
- Network connectivity loss
- Hardware system board status
- Errors occurred on one or more disks of a vSAN host
- Hardware voltage
- Hardware temperature status
- Hardware power status
- Storage status
- Connection failure

## Actions to ensure private cloud is maintenance-ready

The following actions are necessary for ensuring host maintenance operations are carried out successfully:
- **vSAN storage utilization:** To maintain Service Level Agreement (SLA), ensure that your vSphere cluster's storage space utilization remains below 75%. If the utilization exceeds 75%, upgrades can take longer than expected or fail entirely. If your storage utilization exceeds 75%, consider adding a node to expand the cluster and prevent potential downtime during upgrades.
- **Remove or update any stale or inaccessible network adapters or switch connected to virtual machine** so they don't block VMware vMotion or Azure maintenance. If you don't complete this task before the upgrade starts, Microsoft moves these VM adapters to a Microsoft-created isolated port group or segment in a disconnected state so the upgrade can proceed. Microsoft also sends periodic Azure VMware Solution resource health notifications for such virtual machines, so you can take proactive action and keep the environment ready for planned upgrades.
- **Distributed Resource Scheduler (DRS) rules:** DRS VM-VM anti-affinity rules must be configured in a way to have at least (N+1) hosts in the cluster, where N is the number of VMs part of DRS rule.
- **Failures To Tolerate (FTT) violation:** Prevent data loss by changing VMs configured with a vSAN storage policy for Failures to Tolerate (FTT) of 0 to a vSAN storage policy compliant with [Microsoft SLA](https://www.microsoft.com/licensing/docs/view/Service-Level-Agreements-SLA-for-Online-Services?lang=1) (FTT=1 for up to five hosts in a cluster and FTT=2 for six or more hosts in a cluster). Ensure host maintenance operations can be carried out seamlessly.
- **Remove VM CD-ROM mounts:** VMs mounted with "Emulate mode" CD-ROMs block VMs from being live migrated off of hosts that need to be put into maintenance mode. Ensure CD-ROMs are mounted in "Passthrough mode".
- **Serial/parallel port or external device:** If you're using an image file (ISO, FLP, etc.), ensure that it's accessible from all ESXi hosts in the cluster. Store the files on a datastore that are shared between all ESXi Servers that participate in the vMotion of the virtual machine (VM). For more information, see [Broadcom KB article](https://knowledge.broadcom.com/external/article/324829/vmotion-fails-with-the-compatibility-err.html).
- **Orphaned VMs:** For orphaned VMs, they need to be re-registered if not already deleted or removed from inventory. For more information, see [Broadcom KB article](https://knowledge.broadcom.com/external/article/312831/virtual-machines-appear-as-invalid-or-or.html).
- **SCSI shared controller:** When using SCSI bus sharing, use bus type as "Physical" for VMs. VMs connected to SCSI bus controllers in "Virtual" mode might be powered off during maintenance mode because these VMs can't be live migrated off hosts that need to be put into maintenance mode. For more information, see [Broadcom KB article](https://knowledge.broadcom.com/external/article?legacyId=2147661).
- **Third-party VMs & applications:** For third-party VMs & applications:
    - Ensure that third-party solutions deployed on Azure VMware Solution are compliant and don't interfere with maintenance operations.
    - Ensure backup operations are paused during the maintenance window.
    - Ensure that the VM isn’t installed with a VM-Host "Must run" DRS rule. Additionally, verify that these applications are compatible with upcoming versions of the VMware stack.
    - Consult with your solution vendor and update in advance if necessary to maintain compatibility post-upgrade.

>[!IMPORTANT]
> If any maintenance blocking configurations exist on an Azure VMware Solution host, you receive alerts on your Resource Health dashboard. To ensure unhealthy hosts are replaced and upgrades succeed, such blocking configurations are mitigated by taking appropriate remediation steps to maintain the availability of your private cloud. In some cases, these remediation steps would include powering off a VM and migrating it to another host and then powering it on, which might briefly disrupt the application running on the VM.

## Alert Codes and Remediation Table
| Error code and details | Recommended action | System remediated action to mitigate during maintenance |
|---|---|---|
| **EPC_CDROM_EMULATEMODE:** Occurs when the CD-ROM on the VM uses emulate mode, and the ISO image isn't accessible.  | Use **Passthrough mode** to mount a CD-ROM. If you must mount, ensure CD-ROMs are mounted in **Passthrough mode**. To remove a CD-ROM that's mounted on a VM in emulate mode or to detach an ISO, see [this KB article](https://knowledge.broadcom.com/external/article?legacyId=79306). | During a maintenance operation, vCenter permitted, CD-ROMs are unmounted to live migrate the VM. Else the VM is powered-off and migrated to another healthy/upgraded host. |
| **EPC_DRSOVERRIDERULE:** Occurs when a VM has DRS Override set to **Manual**. | A VM shouldn't block VMware vMotion while putting the host into maintenance. Set **Partially Automated DRS** rules for the VM. To learn more about VM placement policies, see [this document](/azure/azure-vmware/create-placement-policy#enable-restrict-vm-movement-for-specific-vms). | DRS override rules will be set to **Partially Automated**. |
| **EPC_SCSIDEVICE_SHARINGMODE:** Occurs when a VM is configured to use a SCSI controller with bus-sharing in **virtual** mode.  | To remove a SCSI controller that's engaged in bus-sharing in virtual mode and attached to VMs, see [this KB article](https://knowledge.broadcom.com/external/article?legacyId=79910).   | During a maintenance operation, the VM is powered-off and migrated to another healthy/upgraded host. |
| **EPC_DATASTORE_INACCESSIBLE:** Occurs when an external datastore attached to Azure VMware Solution Private Cloud becomes inaccessible.  | To remove a stale datastore attached to a cluster, see [this article](/azure/azure-vmware/attach-azure-netapp-files-to-azure-vmware-solution-hosts?tabs=azure-portal#performance-best-practices).  |
| **EPC_NWADAPTER_STALE:** Occurs when a connected network interface on the VM uses a network adapter that becomes inaccessible. | To remove a stale network adapter that's attached to VMs, see [this KB article](https://knowledge.broadcom.com/external/article/318738/troubleshooting-the-migration-compatibil.html).   | During maintenance, these VM adapters are moved to a Microsoft-created isolated port group or segment in a disconnected state so the upgrade can proceed. |
| **EPC_DVSWITCH_INACCESSIBLE:** Occurs when the connected VM network adapter references a DVSwitch or port group that isn't accessible. This condition can prevent VM evacuation and block the ESXi host from entering Maintenance Mode. | Remove any adapters that are connected to a non-existent NSX segment and attach an accessible network adapter.   | During maintenance, VMs with such inaccessible switch are moved to a Microsoft-created isolated port group or segment in a disconnected state. |
| **EPC_SERIAL_PORT:** Occurs when a VM serial port is connected to a device that can't be accessed on the destination host. | If you're using an image file (ISO, FLP, and so on), ensure that it's accessible from all ESXi servers on the cluster. Store the files on a datastore that's shared between all ESXi servers that participate in vMotion of the VM. For more information, see [this KB article](https://knowledge.broadcom.com/external/article/324829/vmotion-fails-with-the-compatibility-err.html) from Broadcom. | During a maintenance operation, the VM is powered-off and migrated to another healthy/upgraded host. |
| **EPC_HARDWARE_DEVICE:** Occurs when a VM parallel port or USB device is connected to a device that can't be accessed on the destination host. | If you're using an image file (ISO, FLP, and so on), ensure that it's accessible from all ESXi servers on the cluster. Store the files on a datastore that's shared between all ESXi servers that participate in vMotion of the VM. To learn more about Broadcom and vMotion compatibility errors, see [this KB article](https://knowledge.broadcom.com/external/article/324829/vmotion-fails-with-the-compatibility-err.html). | During a maintenance operation, the VM is powered-off and migrated to another healthy/upgraded host. |
| **EPC_INVALIDVM / EPC_ORPHANVM / EPC_INACCESSIBLEVM:** Occurs when an orphaned or invalid VM is present in the inventory. | Ensure all your VMs are accessible to the vCenter. To learn more about Broadcom and VMs that appear as invalid, orphaned, or inaccessible, see [this article](https://knowledge.broadcom.com/external/article/312831/virtual-machines-appear-as-invalid-or-or.html). |
| **EPC_VMHOSTDRSRULE:** Occurs when a VM has a host affinity or anti-affinity DRS rule. | A VM shouldn't block VMware vMotion while putting a host into maintenance mode. Set **should rules** for VM-Host affinity. To learn more, see [create placement policy](/azure/azure-vmware/create-placement-policy#what-is-the-difference-between-the-vm-host-affinity-policy-and-restrict-vm-movement). | During a maintenance operation, **must rules** will be reconfigured to **should rules** to allow migration to upgraded/healthy hosts |
| **EPC_FTT_ZERO:** Occurs when a VM has "Failures to Tolerate" set to 0 or "No data redundancy". | To learn more about Broadcom and how to configure FTT as 1 or 2 for the VM, see [this article](https://knowledge.broadcom.com/external/article/391522/the-esxi-host-takes-very-long-time-enter.html). |
| **EPC_FTTVIOLATION:** Occurs when a cluster doesn't have the minimum number of hosts that the storage policy needs. | Add hosts as needed by the storage policy or change the VM FTT policy to support putting the host into maintenance mode. To learn more about Broadcom and FTT policy, see [this article](https://knowledge.broadcom.com/external/article/326857/vsan-host-fails-to-enter-maintenance-mod.html). |
| **EPC_VMTOOLS_INSTALL_INPROGRESS:** Occurs when VMware Tools .iso image is not unmounted from the guest operating system after VMware Tools is installed or upgraded. | Log into the guest OS and unmount the VMware tools .iso image. For more information, see [this KB article](https://broadcomcms-software.wolkenservicedesk.com/wolken-support/kbsearch/article?articleId=310528). |
| **ERECOMMENDATION_CLUSTER_SIZE:** This recommendation indicates a cluster in the private cloud has 14 or more hosts. Azure VMware Solution supports a maximum of 16 hosts in a cluster. | Create a new cluster for any new hosts that you need. |
| **ERECOMMENDATION_PRIVATECLOUD_SIZE:** This recommendation indicates a private cloud has 90 or more hosts. Azure VMware Solution supports a maximum of 96 hosts in a private cloud. | Consider creating a new private cloud for any new hosts and distribute hosts across the private clouds as necessary. |
| **ERECOMMENDATION_VCENTER_SCALE:** This recommendation identifies that the vCenter VM is provisioned with fewer CPU cores or less memory than recommended for the current VM count within the private cloud. | Open a support request to increase the vCenter memory and CPU. |
| **EPC_VSANSTORAGEUTILIZATION:** Occurs when vSAN utilization on the cluster is above 75%. This can lead to performance degradation and makes the cluster unmaintainable, because host maintenance mode requires enough free vSAN capacity to evacuate and resynchronize data from the host being upgraded. Without this headroom, upgrades, patches, and host remediation can't proceed. | Keep vSAN utilization at or below 75% at all times, in line with the Azure VMware Solution SLA and VMware's vSAN slack-space guidance. If utilization is above 75%, add hosts to the cluster to increase available capacity, see [Tutorial - Scale clusters in a private cloud](/azure/azure-vmware/tutorial-scale-private-cloud), reduce the data on the cluster by removing unneeded snapshots, templates, and VMs to back up and remove VMs that aren't essential, see [Backup solutions for Azure VMware Solution virtual machines](/azure/azure-vmware/ecosystem-back-up-vms), or move data to a supported external datastore such as Azure NetApp Files or Azure Elastic SAN. | If vSAN utilization is above 80% when a maintenance activity is due — including critical security upgrades — Microsoft adds one or more hosts to the cluster to create the capacity required to complete the maintenance. Added hosts are billed to your subscription at standard rates. |

> [!IMPORTANT] 
> You're responsible for keeping vSAN utilization at or below 75% so your private cloud remains maintenance-ready. Microsoft notifies you about high utilization and pending maintenance through Azure Service Health and email where possible. These notifications are informational and don't constitute a notice period. Microsoft may add billable hosts without advance notice when required to complete critical security maintenance.
>
> **Licensing for a host added for maintenance**: If Microsoft adds a host to complete time-sensitive maintenance, Microsoft covers the VMware Cloud Foundation (VCF) license for that host.
>
>**Charges and exception review**: Capacity added because a cluster is above the 75% vSAN threshold is customer-driven and isn't eligible for a refund or credit. If you'd still like an exception reviewed, file an Azure support request (billing) asking for a refund, and include:
> - The maintenance activity and the dates for which the host was added
> - Your vSAN utilization levels and the cleanup actions taken toward the 75% threshold
> - Any other relevant context, such as a planned migration and its target date
>
> The Azure Billing & Finance team reviews the request and makes the final decision. A review isn't a commitment to approval.
>
> The best way to avoid the charge altogether is to bring vSAN utilization to 75% or below before maintenance begins.

> [!NOTE]
> Azure VMware Solution tenant admins must not edit or delete the previously defined VMware vCenter Server alarms because the Azure VMware Solution control plane on vCenter Server manages them. These alarms are used by Azure VMware Solution monitoring to trigger the Azure VMware Solution host remediation process.

## Removal of hosts with maintenance-blocking configurations
Removal of a host with VMs having a configuration that prevent VMware vMotion from live migrating the VM on to another host fails. Either reconfigure such VMs to unblock VMware vMotion and live migrate the VM or manually migrate these VMs on to another host. You might need to wait for 15 minutes after reconfiguring or evacuating such VMs before attempting to remove the host from a cluster.

## Next steps

You learned how to ensure seamless Azure VMware Solution private cloud maintenance. Your next step could be to learn more about:

- [How to configure Resource Health alerts for Azure VMware Solution](configure-azure-monitor-for-resource-health-for-azure-vmware-solution.md)
- [Azure VMware Solution networking and interconnectivity concepts](architecture-networking.md)
- [Azure VMware Solution storage concepts](architecture-storage.md)
- [How to configure Azure Alerts in Azure VMware Solution](configure-alerts-for-azure-vmware-solution.md)

<!-- LINKS - internal -->
[concepts-networking]: ./concepts-networking.md

<!-- LINKS - external-->
[vCSA versions]: https://kb.vmware.com/s/article/2143838

[ESXi versions]: https://kb.vmware.com/s/article/2143832

[vSAN versions]: https://kb.vmware.com/s/article/2150753
