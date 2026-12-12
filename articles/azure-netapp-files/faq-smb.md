---
title: SMB FAQs for Azure NetApp Files 
description: Answers frequently asked questions (FAQs) about the SMB protocol of Azure NetApp Files.
ms.service: azure-netapp-files
ms.topic: concept-article
author: b-hchen
ms.author: anfdocs
ms.date: 10/02/2026
ms.custom: sfi-image-nochange
# Customer intent: As an IT administrator using Azure NetApp Files, I want to understand the SMB protocol and its configurations, so that I can ensure optimal connectivity and performance for my organization's file sharing and storage needs.
---
# SMB FAQs for Azure NetApp Files

This article answers frequently asked questions (FAQs) about the SMB protocol of Azure NetApp Files.

## Which SMB versions are supported by Azure NetApp Files?

Azure NetApp Files supports SMB 2.1 and SMB 3.1 (which includes support for SMB 3.0). 

## Which SMB versions does Azure NetApp Files negotiate with domain controllers?

Azure NetApp Files uses SMB to communicate with domain controllers for domain join, machine account password rotation, and SID and name lookups. For these operations, it negotiates SMB 2.1 or SMB 3.0. It doesn't negotiate SMB 3.1 with domain controllers.

## Can I use Windows Server 2025? 

Yes, Windows Server 2025 domain controllers are supported as of September 9, 2025. Windows Server 2025 domain controllers must have all cumulative security updates installed, including [KB5065426](https://support.microsoft.com/en-us/topic/september-9-2025-kb5065426-update-for-windows-server-2025-os-build-26100-6584-6a59dc6a-1ff2-48f4-b375-81e93deee5dd), released on September 9, 2025. You must also enable AES encryption (AES-256) on the Active Directory connection if you plan to introduce any Windows Server 2025 domain controllers into your Active Directory environment. For more information, see [Create and Manage Active Directory connections for Azure NetApp Files](create-active-directory-connections.md).

> [!IMPORTANT]
> Azure NetApp Files relies on forward and reverse DNS resolution for Kerberos-authenticated LDAP communication. When you use Windows Server 2025 domain controllers with LDAP signing enabled, you need valid forward and reverse DNS records for every domain controller or LDAP server that Azure NetApp Files can discover or use.
>
> Ensure that each applicable server has:
>
> * An A record that resolves the hostname to the correct IP address.
> * A matching PTR record that resolves the IP address back to the expected fully qualified domain name.
>
> Include all domain controllers in the Active Directory site specified by the Azure NetApp Files Active Directory connection and any preferred LDAP servers configured for the connection.
>
> Missing or inconsistent PTR records can prevent signed LDAP communication even when the domain controller is reachable and the required Windows updates and AES configuration are present. For more information, see [Troubleshoot volume errors](troubleshoot-volumes.md#errors-for-missing-or-inconsistent-dns-records).

## What happens if LDAP signing is required but I don't enable LDAP signing for the Azure NetApp Files Active Directory connection?

If you don't enable LDAP signing for the Azure NetApp Files Active Directory connection and the initial LDAP connection fails because LDAP signing is required, Azure NetApp Files retries the connection with LDAP signing enabled. This fallback behavior requires PTR records for the applicable Active Directory domain controllers.

For environments that use Windows Server 2025 domain controllers, enable LDAP signing on the Azure NetApp Files Active Directory connection.

> [!IMPORTANT] 
> Microsoft is investigating customer reports of an issue affecting Azure NetApp Files on Windows Server 2016, Windows Server 2019, Windows Server 2022, and Windows Server 2025 domain controllers. Some customers reported this issue after installing the October 2026 Windows security updates for these versions of Windows Server (KB5126868, KB5126651, KB5126655, and KB5126646).
>  Installing one of these updates might prevent Azure NetApp Files from using the LDAP signing fallback mechanism. This condition might disrupt applications that depend on access to existing Azure NetApp Files shares. In addition, this condition might cause new SMB volume creation to fail when LDAP signing isn't enabled on the Active Directory connection.
> If either update is already installed, signing might become immediately required and should be checked in the Active Directory connector. We'll update this documentation when more information is available. For more details, contact Microsoft Support.
>
> After installing the October 2026 (and later) Windows security updates on Active Directory domain controllers, some environments might lose access to Azure NetApp Files SMB shares and related operations might fail (for example, “Invalid credentials” errors).
>For the latest workaround and detailed guidance, see [KB5134907: Access to NetApp SMB shares might fail after installing the October 2026 Windows security update](https://support.microsoft.com/servicing/os/windows/docs/2026/10/access-to-netapp-smb-shares-might).

> [!NOTE]
> The October 2026 Windows security update guidance in this FAQ also applies to Microsoft Entra Domain Services deployments. Microsoft Entra Domain Services is affected by these updates in the same manner as self-managed Active Directory Domain Services environments. The recommended mitigation is to enable LDAP signing on the Azure NetApp Files Active Directory connection.

## What SMB minimum version should be configured on Windows Server 2025 domain controllers for Azure NetApp Files?

For Azure NetApp Files communication with Windows Server 2025 domain controllers, set the SMB minimum dialect to SMB 3.0. If required by your environment, SMB 2.1 can be used. Although Windows Server 2025 supports SMB 3.1.1, enforcing SMB 3.1.1 for this communication can break domain controller communication and prevent authentication to Azure NetApp Files SMB shares.

> [!IMPORTANT]
> When domain controllers enforce SMB 3.0 as the minimum supported dialect, SMB encryption must be enabled for connections between Azure NetApp Files and those domain controllers. Without this configuration, Active Directory connection creation and machine account operations can fail, even when clients can successfully access Azure NetApp Files shares using SMB 3.x. For more information, see [Can Azure NetApp Files connect to domain controllers that require SMB 3.0?](#can-azure-netapp-files-connect-to-domain-controllers-that-require-smb-30)

Run one of the following commands on each Windows Server 2025 domain controller, based on your requirements:

```
Set-SmbServerConfiguration -Smb2DialectMin SMB211
```

```
Set-SmbServerConfiguration -Smb2DialectMin SMB300
```

>[!NOTE] 
>This configuration must be applied individually on all Windows Server 2025 domain controllers. It doesn't replicate across the domain.

As an alternative, update the Active Directory site used by Azure NetApp Files so it includes only domain controllers that aren't running Windows Server 2025.

## Can Azure NetApp Files connect to domain controllers that require SMB 3.0?

Yes. However, SMB encryption must be enabled for connections between Azure NetApp Files and Active Directory domain controllers when the domain controllers enforce SMB 3.0 as the minimum supported dialect.

By default, the underlying ONTAP implementation negotiates SMB 2.0.2 or SMB 2.1 for domain controller communications. When SMB encryption is enabled for these connections, ONTAP uses SMB 3.x for domain controller communications.

If a domain controller rejects SMB 2.1 and requires SMB 3.0 or later, Active Directory connection creation, machine account creation, and other Active Directory operations can fail unless SMB encryption is enabled for domain controller connections.

> [!IMPORTANT]
> SMB requirements for communication between Azure NetApp Files and domain controllers are separate from those used by clients accessing Azure NetApp Files SMB shares.

| Connection type | Purpose |
| --- | --- |
| Client to Azure NetApp Files SMB share | User and application file access |
| Azure NetApp Files to domain controller | Authentication and Active Directory operations, including machine account creation |

Clients can successfully access Azure NetApp Files shares using SMB 3.x while Azure NetApp Files encounters failures communicating with domain controllers that enforce SMB 3.0.

The underlying ONTAP implementation requires SMB encryption to negotiate SMB 3.0 for domain controller communications. This is an implementation-specific requirement. The SMB 3.0 protocol itself doesn't require encryption to negotiate the SMB 3.0 dialect.

If your domain controllers enforce SMB 3.0 as the minimum supported dialect, contact Microsoft Support to verify that SMB encryption is enabled for domain controller connections before you create or modify an Azure NetApp Files Active Directory connection. For troubleshooting guidance, see [Troubleshoot SMB 3.0 domain controller connections](troubleshoot-smb-domain-controller-connections.md).

## Does Azure NetApp Files support access to ‘offline files’ on SMB volumes?

Azure NetApp Files supports 'manual' offline files, allowing users on Windows clients to manually select files to be cached locally.

## Does Azure NetApp Files have an SMB Credits limit?

By default, Windows and Azure NetApp Files have an SMB credit limit of 512. If the limit is reached, limit batch processing or submit a [feature request]( https://forms.office.com/pages/responsepage.aspx?id=v4j5cvGGr0GRqy180BHbR2Qj2eZL0mZPv1iKUrDGvc9UQzBVVFNCUUhEQVVSMDBFTjZFQlpFRjNUUSQlQCN0PWcu&route=shorturl).

## Is an Active Directory connection required for SMB access? 

Yes, you must create an Active Directory connection before deploying an SMB volume. The specified Domain Controllers must be accessible by the delegated subnet of Azure NetApp Files for a successful connection. See [Create an SMB volume](./azure-netapp-files-create-volumes-smb.md) for details. 

## How many Active Directory connections are supported?

Azure NetApp Files supports one AD connection per NetApp account. To integrate with multiple Active Directory forests and domains, you may use multiple NetApp accounts. For more information about AD connections, check the [Active Directory type](create-active-directory-connections.md#netapp-accounts-and-active-directory-type) field of your NetApp account.

## Why does SMB authentication fail after Active Directory changes?

SMB authentication can fail after Active Directory changes if the Azure NetApp Files computer account has an invalid configuration or is missing required attributes. Symptoms can include SMB access failures, CIFS password reset failures, and errors similar to: Password update failed. Reason: SecD Error: LDAP attribute missing.

Verify that the Azure NetApp Files computer account is present and properly configured in Active Directory. Also review any recent Active Directory security hardening activities, updates, or manual modifications that might affect the computer account or its attributes, such as msDS-SupportedEncryptionTypes. If the problem persists, contact Microsoft Support.

For detailed troubleshooting steps, including how to validate the Azure NetApp Files computer account and required Active Directory attributes, see [Troubleshoot Azure NetApp Files SMB authentication and CIFS password reset failures](troubleshoot-authentication-password-reset-failure.md).

## Does Azure NetApp Files support SMB symbolic links or widelinks?

No. Azure NetApp Files SMB volumes don't support UNIX symbolic links (symlinks) or widelinks. SMB clients can't create or follow symbolic links. 

Symbolic links created by NFS clients or other systems aren't honored when accessed over SMB. Absolute symbolic links and widelinks that reference paths outside the SMB share aren't available.

## <a name='does-azure-netapp-files-support-azure-active-directory'></a> Does Azure NetApp Files support Microsoft Entra ID? 

Both [Microsoft Entra Domain Services](../active-directory-domain-services/overview.md) and [Active Directory Domain Services (AD DS)](/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) are supported. You can use existing Active Directory domain controllers with Azure NetApp Files. Domain controllers can reside in Azure as virtual machines, or on premises via ExpressRoute or S2S VPN. Azure NetApp Files doesn't support AD join for [Microsoft Entra ID](../active-directory/fundamentals/index.yml) at this time. 

If you're using Azure NetApp Files with Microsoft Entra Domain Services, the organizational unit path is `OU=AADDC Computers` when you configure Active Directory for your NetApp account.

## How do the Netlogon protocol changes in the April 2023 Windows Update affect Azure NetApp Files? 

The Windows April 2023 updated included a patch for Netlogon protocol changes, which weren't enforced at release. 

The upgrades to the Azure NetApp File storage resource have been completed. The enforcement of setting `RequireSeal` value to 2 will occur by default with the June 2023 Azure update. No action is required regarding the June 13 enforcement phase.  

For more information about this update, see [KB5021130: How to manage the Netlogon protocol changes related to CVE-2022-38023](https://support.microsoft.com/topic/kb5021130-how-to-manage-the-netlogon-protocol-changes-related-to-cve-2022-38023-46ea3067-3989-4d40-963c-680fd9e8ee25#timing5021130).

## What versions of Windows Server Active Directory are supported?

Azure NetApp Files supports Windows Server 2012-2022 versions of Active Directory Domain Services.

## I’m having issues connecting to my SMB share. What should I do?

As a best practice, set the maximum tolerance for computer clock synchronization to five minutes. For more information, see [Maximum tolerance for computer clock synchronization](/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/jj852172(v=ws.11)). 

## Can I manage `SMB Shares`, `Sessions`, and `Open Files` through Microsoft Management Console (MMC)?

Azure NetApp Files supports modifying `SMB Shares` by using MMC. However, modifying share properties has significant risk. If the users or groups assigned to the share properties are removed from the Active Directory, or if the permissions for the share become unusable, then the entire share will become inaccessible.

Azure NetApp Files doesn't support using MMC to manage `Sessions` and `Open Files`.

## How can I obtain the IP address of an SMB volume via the portal?

Use the **JSON View** link on the volume overview pane, and look for the **startIp** identifier under **properties** > **mountTargets**.

## Can Azure NetApp Files SMB volumes be accessed via a web browser such as Microsoft Edge?

No. Azure NetApp Files volumes don't support data access via web browsers. 

## Can an Azure NetApp Files SMB share act as a DFS Namespace (DFS-N) root?

No. However, Azure NetApp Files SMB shares can serve as a DFS Namespace (DFS-N) folder target. 
  
To use an Azure NetApp Files SMB share as a DFS-N folder target, provide the Universal Naming Convention (UNC) mount path of the Azure NetApp Files SMB share by using the [DFS Add Folder Target](/windows-server/storage/dfs-namespaces/add-folder-targets#to-add-a-folder-target) procedure.

Also refer to [Use DFS-N and DFS Root Consolidation with Azure NetApp Files](use-dfs-n-and-dfs-root-consolidation-with-azure-netapp-files.md).

## Can the SMB share permissions be changed?   

Azure NetApp Files supports modifying `SMB Shares` by using Microsoft Management Console (MMC). However, modifying share properties has significant risk. If the users or groups assigned to the share properties are removed from the Active Directory, or if the permissions for the share become unusable, then the entire share will become inaccessible.

See [Modify SMB share permissions](azure-netapp-files-create-volumes-smb.md#modify-smb-share-permissions) for more information on this procedure.

Azure NetApp Files also supports [access-based enumeration](azure-netapp-files-create-volumes-smb.md#access-based-enumeration) and [non-browsable shares](azure-netapp-files-create-volumes-smb.md#non-browsable-share) on SMB and dual-protocol volumes. You can enable these features during or after the creation of an SMB or dual-protocol volume.

## Can I use the same share name for multiple volumes? 

The same share name can be used for:
* volumes deployed in different regions
* volumes deployed to different availability zones within the same region 

If you're using:
* regional volumes (without availability zones) or
* volumes within the same availability zone, 

The same share name can be used, however the share name must be unique within each delegated subnet or assigned to different delegated subnets. 

For more information, see [Create an SMB volume for Azure NetApp Files](azure-netapp-files-create-volumes-smb.md) or [Create a dual-protocol volume for Azure NetApp Files](create-volumes-dual-protocol.md). 

## Can I change the SMB share name after the SMB volume has been created?

No. However, you can create a new SMB volume with the new share name from a snapshot of the SMB volume with the old share name.   

Alternatively, you can use [Windows Server DFS Namespace](/windows-server/storage/dfs-namespaces/dfs-overview) where a DFS Namespace with the new share name can point to the Azure NetApp Files SMB volume with the old share name.

## Does Azure NetApp Files support SMB change notification and file locking?   

Yes.    

Azure NetApp Files supports [`CHANGE_NOTIFY` response](/openspecs/windows_protocols/ms-smb2/14f9d050-27b2-49df-b009-54e08e8bf7b5). This response is for the client’s request that comes in the form of a [`CHANGE_NOTIFY` request](/openspecs/windows_protocols/ms-smb2/598f395a-e7a2-4cc8-afb3-ccb30dd2df7c).  

Azure NetApp Files also supports [`LOCK` response](/openspecs/windows_protocols/ms-smb2/e215700a-102c-450a-a598-7ec2a99cd82c). This response is for the client’s request that comes in the form of a [`LOCK` request](/openspecs/windows_protocols/ms-smb2/6178b960-48b6-4999-b589-669f88e9017d).  

Azure NetApp Files also supports [breaking file locks](troubleshoot-file-locks.md).

To learn more about file locking in Azure NetApp Files, see [file locking](understand-file-locks.md).

## What network authentication methods are supported for SMB volumes in Azure NetApp Files?

NTLMv2 and Kerberos network authentication methods are supported with SMB volumes in Azure NetApp Files. NTLMv1 and LanManager are disabled and aren't supported.

To disable NTLM, see:

- [Active Directory Hardening Series - Part 1 – Disabling NTLMv1](https://techcommunity.microsoft.com/blog/coreinfrastructureandsecurityblog/active-directory-hardening-series---part-1-%E2%80%93-disabling-ntlmv1/3934787)
- [Network security - Restrict NTLM Incoming NTLM traffic](/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/network-security-restrict-ntlm-incoming-ntlm-traffic)
- [Network security - Restrict NTLM in this domain](/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/network-security-restrict-ntlm-ntlm-authentication-in-this-domain)

## What is the password rotation policy for the Active Directory computer account for SMB volumes?

The Azure NetApp Files service has a policy that automatically updates the password on the Active Directory computer account that is created for SMB volumes. This policy has the following properties:   

* Schedule interval: 4 weeks
* Schedule randomization period: 120 minutes
* Schedule: Sunday `@0100`

To see  when the password was last updated on the Azure NetApp Files SMB computer account, check the `pwdLastSet` property on the computer account using the [Attribute Editor](create-volumes-dual-protocol.md#access-active-directory-attribute-editor) in the **Active Directory Users and Computers** utility:

![Screenshot that shows the Active Directory Users and Computers utility](./media/faq-smb/active-directory-users-computers-utility.png)


## How do Azure NetApp Files Continuous Availability Shares behave when there's an underlying storage hardware maintenance event?

The SMB client detects a TCP reset. There's no disruption if the SMB client reconnects within 60 seconds.

## Does Azure NetApp Files support Alternate Data Streams?

Yes, Azure NetApp Files supports [Alternate Data Streams (ADS)](/openspecs/windows_protocols/ms-fscc/e2b19412-a925-4360-b009-86e3b8a020c8) by default on [SMB volumes](azure-netapp-files-create-volumes-smb.md) and [dual-protocol volumes configured with NTFS security style](create-volumes-dual-protocol.md#considerations) when accessed via SMB.

## What are SMB/CIFS `oplocks` and are they enabled on Azure NetApp Files volumes?

SMB/CIFS oplocks (opportunistic locks) enable the redirector on a SMB/CIFS client in certain file-sharing scenarios to perform client-side caching of read-ahead, write-behind, and lock information. A client can then work with a file (read or write it) without regularly reminding the server that it needs access to the file. This improves performance by reducing network traffic. SMB/CIFS oplocks are enabled on Azure NetApp Files SMB and dual-protocol volumes.

## Will the access time automatically update when reading files?

No, access time isn't updated when reading files. This behavior ensures low-latency and high-performance access to your data.

## Which Windows features aren't supported in Azure NetApp Files? 

Azure NetApp Files doesn't support the following Windows features:

- Encrypted File System (EFS)
- LMHOSTS file
- Logging of NT File System (NTFS) events in the change journal
- Microsoft File Replication Service (FRS)
- Microsoft Windows Indexing Service
- NTFS native compression
- Quota management from Windows clients
- Remote storage through Hierarchical Storage Management (HSM)
- Windows quota semantics


## Next steps  

- [FAQs about SMB performance for Azure NetApp Files](azure-netapp-files-smb-performance.md)
- [How to create an Azure support request](/azure/azure-portal/supportability/how-to-create-azure-support-request)
- [Networking FAQs](faq-networking.md)
- [Security FAQs](faq-security.md)
- [Performance FAQs](faq-performance.md)
- [NFS FAQs](faq-nfs.md)
- [Capacity management FAQs](faq-capacity-management.md)
- [Data migration and protection FAQs](faq-data-migration-protection.md)
- [Azure NetApp Files backup FAQs](faq-backup.md)
- [Application resilience FAQs](faq-application-resilience.md)
- [Integration FAQs](faq-integration.md)
