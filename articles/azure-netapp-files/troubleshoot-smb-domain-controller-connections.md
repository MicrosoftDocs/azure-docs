---
title: Troubleshoot SMB 3.0 domain controller connections for Azure NetApp Files
description: Learn how to troubleshoot Azure NetApp Files Active Directory connection and machine account failures when domain controllers enforce SMB 3.0 as the minimum supported dialect.
services: azure-netapp-files
author: b-ahibbard
ms.service: azure-netapp-files
ms.topic: troubleshooting
ms.date: 12/07/2026
ms.author: anfdocs
# Customer intent: As an IT administrator using Azure NetApp Files, I want to troubleshoot SMB 3.0 connection failures with my domain controllers, so that I can create Active Directory connections and machine accounts successfully.
---
# Troubleshoot SMB 3.0 domain controller connections for Azure NetApp Files

If domain controllers enforce SMB 3.0 as the minimum supported dialect and SMB encryption isn't enabled for domain controller connections, you might experience:

* Active Directory connection creation failures
* Machine account creation failures
* SMB negotiation failures with domain controllers
* Errors such as `NT_STATUS_NOT_SUPPORTED`
* Errors such as `No servers available for MS_LSA`

For background, see [Can Azure NetApp Files connect to domain controllers that require SMB 3.0?](faq-smb.md#can-azure-netapp-files-connect-to-domain-controllers-that-require-smb-30)

## Troubleshoot the issue

1. **Verify the minimum SMB dialect.** Confirm whether the domain controllers require SMB 3.0 or SMB 3.1.1. For Windows Server 2025, configure SMB 3.0 as the minimum supported dialect. See [What SMB minimum version should be configured on Windows Server 2025 domain controllers for Azure NetApp Files?](faq-smb.md#what-smb-minimum-version-should-be-configured-on-windows-server-2025-domain-controllers-for-azure-netapp-files)
1. **Verify SMB encryption.** Contact Microsoft Support to confirm that SMB encryption is enabled for connections between Azure NetApp Files and the domain controllers.
1. **Check SMB dialect negotiation.** If negotiation failures persist, work with Microsoft Support to determine which SMB dialects are being offered and negotiated between Azure NetApp Files and the domain controllers.
1. **Review diagnostic information.** Provide Microsoft Support with Active Directory connection details, domain controller configuration information, and any relevant packet captures or RPC traces that are available.

## Related content

* [SMB FAQs for Azure NetApp Files](faq-smb.md)
* [Create and manage Active Directory connections for Azure NetApp Files](create-active-directory-connections.md)
