---
title: NFS FAQs for Azure NetApp Files
description: Answers frequently asked questions (FAQs) about the NFS protocol of Azure NetApp Files.
ms.service: azure-netapp-files
ms.topic: concept-article
author: b-hchen
ms.author: anfdocs
ms.date: 10/03/2026
# Customer intent: As a cloud administrator, I want to configure NFS volume mounts for Azure Virtual Machines, so that I can ensure persistent access to data upon VM startup or reboot.
---
# NFS FAQs for Azure NetApp Files

This article answers frequently asked questions (FAQs) about the NFS protocol of Azure NetApp Files.

## I want to have a volume mounted automatically when an Azure VM is started or rebooted. How do I configure my host for persistent NFS volumes?

For an NFS volume to automatically mount at VM start or reboot, add an entry to the `/etc/fstab` file on the host. 

See [Mount a volume for Windows or Linux virtual machines](azure-netapp-files-mount-unmount-volumes-for-virtual-machines.md) for details.  

## What NFS version does Azure NetApp Files support?

Azure NetApp Files supports NFSv3 and NFSv4.1. You can [create a volume](azure-netapp-files-create-volumes.md) using either NFS version. 

## Does Azure NetApp Files officially support NFSv4.2?

Azure NetApp Files does not support NFSv4.2 nor its ancillary features (including sparse file ops, extended attributes, and security labels).
Although you can mount an NFS4.1 volume on Azure NetApp Files with NFSv4.2 protocol, the use of NFSv4.2 isn't supported.

Azure NetApp Files volumes can be mounted using the NFSv4.2 protocol in one of two ways:

- Explicitly specifying `vers=4.2`, `nfsvers=4.2`, or `nfsvers=4,minorversion=2` in the mount options.
- Not specifying an NFS version in the mount options and allowing the NFS client to negotiate to the highest supported NFS version allowed. Depending on Linux distribution this may result in NFSv4.2 being used as the highest available NFS protocol.

Many clients can experience problems if they don’t fully support NFSv4.2 or the NFSv4.2 extended attributes functionality. Since NFSv4.2 is unsupported with Azure NetApp Files, any issues with NFSv4.2 are out of support scope. To avoid any issues with clients mounting NFSv4.2 and to comply with supportability, ensure the NFSv4.1 version is specified in mount options or the client’s NFS client configuration is set to cap the NFS version at NFSv4.1.

For more information, see [Understand NAS protocols in Azure NetApp Files](network-attached-storage-protocols.md#network-file-system-nfs).

## Why do NFS mounts hang or fail when TCP timestamps are enabled?

TCP timestamps (PAWS, RFC 7323) protect against stale packets. If a network device (for example, NAT, NVA, firewall, or load balancer) modifies or strips TCP timestamp values, valid packets can be dropped preventing the NFS mount from completing.

The common symptoms are:

* NFSv3 or NFSv4.1 mount commands hang or time out.
* TCP connection establishes (SYN/SYN-ACK completes) connection, but the mount does not complete.
* Mount succeeds when TCP timestamps are disabled on the client.

## What happens if LDAP signing is required but I don't enable LDAP signing for the Azure NetApp Files Active Directory connection?

If you don't enable LDAP signing for the Azure NetApp Files Active Directory connection and the initial LDAP connection fails because LDAP signing is required, Azure NetApp Files retries the connection with LDAP signing enabled. This fallback behavior requires PTR records for the applicable Active Directory domain controllers.

For environments that use Windows Server 2025 domain controllers, enable LDAP signing on the Azure NetApp Files Active Directory connection.

> [!IMPORTANT] 
> If you use Windows Server 2016, Windows Server 2019, Windows Server 2022, or Windows Server 2025 domain controllers with Azure NetApp Files, don't install Windows updates KB5126655 or KB5126651 at this time. Installing either update prevents Azure NetApp Files from using the LDAP signing fallback mechanism and can cause new SMB volume creation to fail when LDAP signing isn't enabled on the Active Directory connection. If either update is already installed, signing becomes immediately required and must be checked in the Active Directory connector. For more details, contact Microsoft Support for assistance.

> [!NOTE]
> The October 2026 Windows security update guidance in this FAQ also applies to Microsoft Entra Domain Services deployments. Microsoft Entra Domain Services is affected by these updates in the same manner as self-managed Active Directory Domain Services environments. The recommended mitigation is to enable LDAP signing on the Azure NetApp Files Active Directory connection.

## How do I enable root squashing?

You can specify whether the root account can access the volume or not by using the volume’s export policy. See [Configure export policy for an NFS volume](azure-netapp-files-configure-export-policy.md) for details.

## What are the mount-rootonly and nfs-rootonly settings in Azure NetApp Files?

| Setting | Azure NetApp Files behavior | Customer action |
| - | - | - |
| `mount-rootonly` | Enabled by default. Mount requests from non-privileged client ports are rejected. | None required. |
| `nfs-rootonly` | Disabled, consistent with the ONTAP default. Enabling it could disrupt workloads that use high-numbered ephemeral ports for NFS traffic, such as Oracle dNFS and some Kubernetes or container scenarios. | You can't enable `nfs-rootonly` through an Azure NetApp Files control-plane setting. Making it configurable requires a feature request. |

## Can I use the same file path for multiple volumes?

The same file path can be used for:
* volumes deployed in different regions
* volumes deployed to different availability zones within the same region

If you are using regional volumes (without availability zones) _or_ volumes within the same availability zone, the same file path can be used, however the file path must be unique within each delegated subnet or assigned to different delegated subnets. 

For more information, see [Create an NFS volume for Azure NetApp Files](azure-netapp-files-create-volumes.md) or [Create a dual-protocol volume for Azure NetApp Files](create-volumes-dual-protocol.md). 

## When I try to access NFS volumes through a Windows client, why does the client take a long time to search folders and subfolders?

Make sure that `CaseSensitiveLookup` is enabled on the Windows client to speed up the look-up of folders and subfolders:

1. Use the following PowerShell command to enable CaseSensitiveLookup:   
	`Set-NfsClientConfiguration -CaseSensitiveLookup 1`    
2. Mount the volume on the Windows server.   
	Example:   
	`Mount -o rsize=1024 -o wsize=1024 -o mtype=hard \\10.x.x.x\testvol X:*`

## How does Azure NetApp Files support NFSv4.1 file-locking? 

For NFSv4.1 clients, Azure NetApp Files supports the NFSv4.1 file-locking mechanism that maintains the state of all file locks under a lease-based model. 

Per RFC 3530, Azure NetApp Files defines a single lease period for all state held by an NFS client. If the client doesn't renew its lease within the defined period, all states associated with the client's lease will be released by the server.  

For example, if a client mounting a volume becomes unresponsive or crashes beyond the timeouts, the locks will be released. The client can renew its lease explicitly or implicitly by performing operations such as reading a file.   

A grace period defines a period of special processing in which clients can try to reclaim their locking state during a server recovery. The default timeout for the leases is 30 seconds with a grace period of 45 seconds. After that time, the client's lease will be released. 

Azure NetApp Files also supports [breaking file locks](troubleshoot-file-locks.md).

To learn more about file locking in Azure NetApp Files, see [file locking](understand-file-locks.md).

## Why is the `.snapshot` directory not visible in an NFSv4.1 volume, but it's visible in an NFSv3 volume?

By design, the `.snapshot` directory is never visible to NFSv4.1 clients. By default, the `.snapshot `directory is visible to NFSv3 clients. To hide the `.snapshot` directory from NFSv3 clients, edit the properties of the volume to [hide the snapshot path](snapshots-manage-policy.md#edit-the-hide-snapshot-path-option).

## Will the access time automatically update when reading files?

No, access time will not be updated when reading files. This behavior ensures low-latency and high-performance access to your data.

## Why can I not create files larger than 16 TiB on my Azure NetApp Files volumes? 

Since May 2026, Azure NetApp Files supports files up 64 TiB on new and existing regular volumes (smaller than 100 TiB). Because NFS clients only refresh the maximum file size when mounting the volume, it is necessary to remount the volume on the NFS clients to correctly recognize the new maximum file size.

## Oracle dNFS

### Are there any Oracle patches required with dNFS?

>[!IMPORTANT]
> Customers using Oracle 19c and higher must ensure they **are patched for Oracle bug 32931941**. Most of the patch bundles currently in use by Oracle customers do **\*not\*** include this patch. The patch has only been included in a subset of recent patch bundles.

If a database is exposed to this bug, network interruptions are highly likely to result in fractured block corruption. Network interruptions include events such as storage endpoint relocation, volume relocation, and storage service maintenance events. The corruption may not necessarily be detected immediately.

This corruption is neither a bug on ONTAP nor the Azure NetApp Files service itself, but the result of an Oracle dNFS bug. The response to an NFS IO during a certain networking interruption or reconfiguration events is mishandled. The database will erroneously write a block that was being updated as it was written. In some cases, a later overwrite of that same block will silently corrupt the corrupted block. If not, Oracle database processes will eventually detect it. An error should be logged in the Alert logs, and the Oracle instance is likely to terminate. In addition, dbv and RMAN operations can detect the corruption.

Oracle publishes [document 1495104.1](https://support.oracle.com/knowledge/Oracle%20Cloud/1495104_1.html), which is continually updated with recommended dNFS patches. If your database uses dNFS, ensure the DBA team is checking for updates in this document.

>[!IMPORTANT]
> Customers using Oracle dNFS with NFSv4.1 on Azure NetApp Files volumes must ensure to take actions mentioned under [Are there any patches required for use of Oracle dNFS with NFSv4.1?](#are-there-any-patches-required-for-use-of-oracle-dnfs-with-nfsv41)

### Are there any patches required for use of Oracle dNFS with NFSv4.1?
>[!IMPORTANT]
> If your databases are using Oracle dNFS with NFSv4.1, they **need to be patched for Oracle bugs 33132050 and 33676296**. You may have to request a backport for other versions of Oracle. For example, at the time of writing, these patches are available for 19.11, but not yet 19.3. If you cite these bug numbers in the support case, Oracle's support engineers know what to do.

This requirement applies to ONTAP-based systems and services in general, which includes both on-premises ONTAP and Azure NetApp Files.

Examples of the potential problems if these patches aren't applied:

1. Database hangs on backend storage endpoint moves.
1. Database hangs on Azure NetApp Files service maintenance events.
1. Brief Oracle hangs during normal operation that may or may not be noticeable.
1. Slow Oracle shutdowns: if you monitor the shutdown process, you see pauses that could add up to minutes of delays as dNFS I/O times out.
1. Incorrect dNFS reply caching behavior on reads that will hang a database.

The patches include a change in dNFS session management and NFS reply caching that resolves these problems.

**If you cannot patch for these two bugs**, you _must not_ use dNFS with NFSv4.1. You can either disable dNFS or switch to NFSv3. 

### Can I use multipathing with Oracle dNFS and NFSv4.1?

When using NFSv4.1, dNFS won't work with multiple paths. If you need multiple paths, you have to use NFSv3. dNFS requires cluster-wide `clientID` and `sessionID` trunking for NFSv4.1 to work with multiple paths, which Azure NetApp Files does not support. As a result, you'll experience a hang during dNFS startup

## Next steps  

- [Microsoft Azure ExpressRoute FAQs](../expressroute/expressroute-faqs.md)
- [Microsoft Azure Virtual Network FAQ](../virtual-network/virtual-networks-faq.md)
- [How to create an Azure support request](/azure/azure-portal/supportability/how-to-create-azure-support-request)
- [Azure Data Box](../databox/index.yml)
- [FAQs about SMB performance for Azure NetApp Files](azure-netapp-files-smb-performance.md)
- [Networking FAQs](faq-networking.md)
- [Security FAQs](faq-security.md)
- [Performance FAQs](faq-performance.md)
- [SMB FAQs](faq-smb.md)
- [Capacity management FAQs](faq-capacity-management.md)
- [Data migration and protection FAQs](faq-data-migration-protection.md)
- [Azure NetApp Files backup FAQs](faq-backup.md)
- [Application resilience FAQs](faq-application-resilience.md)
- [Integration FAQs](faq-integration.md)
