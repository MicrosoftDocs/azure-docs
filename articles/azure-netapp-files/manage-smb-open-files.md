---
title: Manage SMB open files in Azure NetApp Files
description: Learn how to use the Windows openfiles utility to identify and disconnect open SMB file handles on Azure NetApp Files volumes.
services: azure-netapp-files
author: b-ahibbard
ms.author: anfdocs
ms.service: azure-netapp-files
ms.topic: how-to
ms.date: 12/17/2026
# Customer intent: As a system administrator, I want to identify and disconnect open SMB file handles on Azure NetApp Files volumes so that I can complete file management and maintenance tasks without being blocked by open files.
---
# Manage SMB open files in Azure NetApp Files

Open files or open file handles in SMB volumes can prevent files or directories from being deleted, renamed, or moved. This behavior can affect administrative operations such as data migrations, share cleanup activities, application maintenance, and file management tasks.

Azure NetApp Files supports the Windows `openfiles` utility, which you can use to identify and disconnect open SMB file handles when necessary. You can run `openfiles` commands from either Windows Command Prompt or Windows PowerShell.

>[!NOTE]
> The Shared Folders snap-in in Windows Computer Management isn't supported for managing open SMB file handles on Azure NetApp Files because of restricted administrative access to the SMB server. Use the Windows `openfiles` utility described in this article instead.

>[!IMPORTANT]
> Disconnecting an open file handle can interrupt active applications and might result in the loss of unsaved data. Before you disconnect a file handle, identify the affected user or application and coordinate the operation whenever possible.

## Prerequisites

Before you manage open file handles, ensure that:

* The Azure NetApp Files volume uses the SMB protocol.

    >[!NOTE]
    > On dual-protocol volumes, the Windows `openfiles` utility manages SMB file handles. It doesn't enumerate NFS-only locks. NFS locks can still affect SMB file access. If a file remains inaccessible but no corresponding SMB handle is listed, investigate the NFS clients.

* The volume is configured with Active Directory Domain Services (AD DS) authentication.

    >[!IMPORTANT]
    > Managing open SMB file handles by using the Windows administrative commands described in this article isn't currently supported for Azure NetApp Files volumes configured with Microsoft Entra Kerberos authentication.

* The Windows system running the commands can resolve the Azure NetApp Files SMB server FQDN in DNS and connect to the SMB server on TCP port 445.
* You know the Active Directory-registered hostname (FQDN) of the Azure NetApp Files SMB server that hosts the volume.
* The account running the commands has the required administrative permissions.

## Administrative permissions

The account you use to identify or disconnect open SMB file handles must meet one of the following requirements:

* Be a member of the Active Directory Domain Admins group. Domain Admins have the required administrative access by default and don't need to be added separately to the Azure NetApp Files Active Directory connection.
* Be added to the **Administrators privilege users** setting of the Azure NetApp Files Active Directory connection. This setting grants the account administrative privileges on the SMB server.

For information about configuring the **Administrators privilege users** setting, see [Create an Active Directory connection](create-active-directory-connections.md#create-an-active-directory-connection).

>[!NOTE]
>The Azure NetApp Files SMB server caches the results of administrator membership lookups for up to 24 hours. After you add an account to the **Administrators privilege users** setting of the Active Directory connection or to the Active Directory Domain Admins group, administrative commands might continue to fail until the cached information expires.

## Considerations

When you use the Windows `openfiles` utility to manage open SMB file handles on Azure NetApp Files, consider the following recommendations:

* Target individual file handles whenever possible.
* Verify the user, file path, and handle ID before you disconnect a handle.
* Avoid broad disconnection operations that could affect unrelated users or workloads.
* Coordinate planned maintenance activities with application owners and users.
* Confirm that the intended handle was successfully disconnected.
* Be aware that applications and users might reconnect immediately after a disconnection.
* For automated workflows, identify and disconnect file handles within the same execution. File handle IDs are short-lived and can be reused. Match the file path and user account before you disconnect a handle, and don't store handle IDs for later use.

## Determine the SMB server hostname

The procedures in this article require the Active Directory-registered hostname (FQDN) of the Azure NetApp Files SMB server.

You can find the SMB server FQDN on the volume's **Overview** page or in its **Mount instructions** in the Azure portal. The FQDN is the server portion of the SMB UNC path, before the share name. For more information, see [Mount SMB volumes for Windows VMs](mount-volumes-vms-smb.md).

For example, in the following UNC path:

```
\\anfsmb01.contoso.com\share01
```

The SMB server FQDN is `anfsmb01.contoso.com`.

You can also retrieve the SMB server FQDN from the volume's mount target properties by using the Azure CLI:

```azurecli
az netappfiles volume show \
  --resource-group <RESOURCE-GROUP> \
  --account-name <NETAPP-ACCOUNT> \
  --pool-name <CAPACITY-POOL> \
  --name <VOLUME-NAME> \
  --query "mountTargets[0].smbServerFqdn" \
  --output tsv
```

Use the Active Directory-registered SMB server FQDN rather than an IP address. Connecting by IP address prevents Kerberos authentication and can result in NTLM authentication, which might be blocked by your organization's security policies.

Use this hostname whenever a command example references `<SMB-SERVER-FQDN>`.

## Manage open file handles by using Windows openfiles

The Windows `openfiles` utility enables administrators to identify and disconnect open SMB file handles on Azure NetApp Files volumes. You can run `openfiles` commands from either Windows Command Prompt or Windows PowerShell 5.1.

By using `openfiles`, you can query active file handles, identify specific locked files, and selectively disconnect file handles when necessary. You can also incorporate the utility into PowerShell scripts to support administrative workflows and automation.

### Identify open file handles

1. Run the following command to list the open file handles on the SMB server:

    ```
    openfiles /query /s <SMB-SERVER-FQDN> /fo csv /v
    ```

    For example:

    ```
    openfiles /query /s anfsmb-e582.contoso.com /fo csv /v
    ```

1. Review the output. 

    The following example output is from an Azure NetApp Files SMB volume:

    ```
    "Hostname","ID","Accessed By","Type","#Locks","Open Mode","Open File (Path\executable)"
    "anfsmb-e582.contoso.com","704643074","azureuser","Windows","0","Read","C:\smb-handles\"
    "anfsmb-e582.contoso.com","1107296257","azureuser","Windows","0","No Access.","C:\smb-handles\"
    "anfsmb-e582.contoso.com","1375731713","azureuser","Windows","0","Write + Read","\PIPE\srvsvc"
    "anfsmb-e582.contoso.com","3422552065","azureuser","Windows","0","Read","C:\smb-handles\"
    "anfsmb-e582.contoso.com","3925868546","azureuser","Windows","0","Write + Read","C:\smb-handles\handle-validation-559010864238483792af9bff7bd80c10.txt"
    "anfsmb-e582.contoso.com","4060086278","azureuser","Windows","0","Read","C:\smb-handles\"
    ```

    It includes the following fields:

    * **ID**: The identifier of the open file handle.
    * **Accessed By**: The user associated with the open file.
    * **Open File (Path\executable)**: The server-side file path.
    * **Open Mode**: The access mode associated with the handle.

    In this example, handle ID `3925868546` identifies the open test file.

    >[!NOTE]
    >Azure NetApp Files displays server-side paths such as `C:\smb-handles\handle-validation-559010864238483792af9bff7bd80c10.txt`, rather than the SMB client UNC path `\\anfsmb-e582.contoso.com\smb-handles\handle-validation-559010864238483792af9bff7bd80c10.txt`.

### Disconnect a file handle

>[!CAUTION]
>Disconnecting open file handles that applications are actively using can result in data loss or application disruption. For example, disconnecting handles associated with FSLogix profile containers or SQL Server database files can affect application availability or data integrity. Coordinate with the application owner and, when appropriate, stop the affected application or sign out the user before you disconnect handles.

1. Run the following command to disconnect a specific file handle:

    ```
    openfiles /disconnect /s <SMB-SERVER-FQDN> /id <ID>
    ```

    For example:

    ```
    openfiles /disconnect /s anfsmb-e582.contoso.com /id 3925868546
    ```

    The following example output shows a successful disconnection:

    ```
    SUCCESS: The connection to the open file "C:\smb-handles\handle-validation-559010864238483792af9bff7bd80c10.txt" has been terminated.
    ```

### Verify the file handle is closed

1. Run the query again:

    ```
    openfiles /query /s <SMB-SERVER-FQDN> /fo csv /v
    ```

    For example:

    ```
    openfiles /query /s anfsmb-e582.contoso.com /fo csv /v
    ```

    The following example output is after the disconnection:

    ```
    "Hostname","ID","Accessed By","Type","#Locks","Open Mode","Open File (Path\executable)"
    "anfsmb-e582.contoso.com","704643074","azureuser","Windows","0","Read","C:\smb-handles\"
    "anfsmb-e582.contoso.com","1107296257","azureuser","Windows","0","No Access.","C:\smb-handles\"
    "anfsmb-e582.contoso.com","1476395010","azureuser","Windows","0","Write + Read","\PIPE\srvsvc"
    "anfsmb-e582.contoso.com","3422552065","azureuser","Windows","0","Read","C:\smb-handles\"
    "anfsmb-e582.contoso.com","4060086278","azureuser","Windows","0","Read","C:\smb-handles\"
    ```

1. Verify that handle ID `3925868546` and the corresponding test file are no longer listed. Other open handles might remain, as shown in the example. If the file reappears with a different handle ID, a client or application might have reopened it.

## Troubleshooting

| Issue | Possible cause | Recommended action |
| - | - | - |
| Access denied or insufficient permissions | The account doesn't have the required administrative permissions. | Verify membership in the Active Directory Domain Admins group, or that the account is configured in the **Administrators privilege users** setting of the Azure NetApp Files Active Directory connection. |
| Commands continue to fail after permissions are granted | Cached group membership information is still being used. | Allow cached membership information to refresh before you retry. |
| Unable to identify the client holding a lock | `openfiles` doesn't provide the client computer name in its output. | Use the file path, handle ID, and **Accessed By** account to identify the affected connection. Coordinate with the user or application owner to identify the client. |
| Unable to connect to the SMB server | The SMB server FQDN can't be resolved, TCP port 445 is unreachable, or an incorrect hostname or IP address is being used. | Verify the Active Directory-registered SMB server FQDN, confirm DNS resolution, and ensure TCP port 445 is reachable from the Windows client. |
| File path differs from the client UNC path | Administrative tools display server-side paths. | Identify the corresponding share and relative file path. |
| File becomes open again after disconnection | A client or application automatically reconnects. | Identify the responsible user, workstation, or application and coordinate remediation. |

## Related content

* [Windows openfiles command reference](/windows-server/administration/windows-commands/openfiles)
* [Create and manage Active Directory connections for Azure NetApp Files](create-active-directory-connections.md)
* [Manage SMB share ACLs in Azure NetApp Files](manage-smb-share-access-control-lists.md)
