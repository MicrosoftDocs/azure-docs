---
description: This article answers common questions and explains how to troubleshoot Cloud Shell issues.
ms.date: 12/07/2026
ms.topic: troubleshooting
tags: azure-resource-manager
ms.custom: has-azure-ad-ps-ref
title: Azure Cloud Shell Frequently Asked Questions (FAQ)
---
# Azure Cloud Shell frequently asked questions (FAQ)

This article answers common questions and explains how to troubleshoot Cloud Shell issues.

## Browser support

Cloud Shell supports the latest versions of following browsers:

- Microsoft Edge
- Google Chrome
- Mozilla Firefox
- Apple Safari
  - Safari in private mode isn't supported.

### Copy and paste

The keys used for copy and paste vary by operating system and browser. The following list contains
the most common key combinations:

- Windows: <kbd>Ctrl</kbd>+<kbd>c</kbd> to copy and <kbd>CTRL</kbd>+<kbd>v</kbd> or
  <kbd>Shift</kbd>+<kbd>Insert</kbd> to paste.
  - Firefox might not support clipboard permissions properly.
- macOS: <kbd>Cmd</kbd>+<kbd>c</kbd> to copy and <kbd>Cmd</kbd>+<kbd>v</kbd> to paste.
- Linux: <kbd>CTRL</kbd>+<kbd>c</kbd> to copy and <kbd>CTRL</kbd>+<kbd>v</kbd> to paste.

> [!NOTE]
> If no text is selected when you type <kbd>Ctrl</kbd>+<kbd>C</kbd>, Cloud Shell sends the `Ctrl-c`
> character to the shell. The shell can interpret `Ctrl-c` as a **Break** signal and terminate the
> currently running command.

When using the Bash shell, pasted text is automatically highlighted due to bracketed paste mode. To
disable highlighting, run the following command:

```bash
bind 'set enable-bracketed-paste off'
```

This setting only persists if you have a mounted storage account.

## Frequently asked questions

### Is there a time limit for Cloud Shell sessions?

Cloud Shell is intended for interactive use cases. Cloud Shell sessions time out after 20 minutes
without interactive activity. As a result, any long-running non-interactive sessions are ended
without warning.

Cloud Shell is a free service for managing your Azure environment. It's not a general purpose
computing platform. Excessive usage might be considered a breach of the Azure Terms of Service,
which result in having your access to Cloud Shell blocked.

### How many concurrent sessions can I have open?

Azure Cloud Shell has a limit of 20 concurrent users per tenant. Opening more than 20 simultaneous
sessions produces a "Tenant User Over Quota" error. If you have a legitimate need to have more than
20 sessions open, such as for training sessions, contact Support to request a quota increase before
your anticipated usage date.

### I created some files in Cloud Shell, but they're gone. What happened?

The machine that provides your Cloud Shell session is temporary and is recycled after your session
is inactive for 20 minutes.

When you started Cloud Shell the first time, you were prompted to choose a storage option.

- If you chose the **Mount storage account** option, Cloud Shell mounts an Azure fileshare to the
  `clouddrive` folder in your session. Files stored in the `clouddrive` folder are visible in the
  Azure portal using Storage browser. Files stored in the `clouddrive` folder persist across
  sessions.

- If you chose the **No storage account required** option, you can only write files to your `$HOME`
  folder.

In both scenarios, you can write files to the `$HOME` folder. However, the `$HOME` folder only
exists in the Cloud Shell container image that you're currently using. Files in the `$HOME` folder
aren't visible in the Storage browser and are deleted when your session ends.

### I create a file in the Azure: drive, but I don't see it. What happened?

Cloud Shell loads a PowerShell provider for Azure that presents Azure resource data as a file system
drive. PowerShell users can use the `Azure:` drive to access Azure resources. The `Azure:` drive is
a virtual drive that doesn't allow you to create files.

Files that you create a new file using other tools, such as `vim` or `nano` while your current
location is the `Azure:` drive, are saved to your `$HOME` folder.

### I want to install a tool in Cloud Shell that requires `sudo`. Is that possible?

No. Your user account in Cloud Shell is an unprivileged account. You can't use `sudo` or run any
command that requires elevated permissions.

### How can I access an Azure resource that restricts public network access via Cloud Shell?

To access resources privately without enabling public access on them,
[deploy Cloud Shell in a virtual network][02].

Alternatively, if the resource supports source public IP network rules, allow the Cloud Shell egress IP
addresses on its public endpoint. The following table lists Cloud Shell container egress IPs by Azure geography. Use the geography of your Cloud Shell session, not the region of the resource you want to access. To find the region of your current Cloud Shell machine, run `echo "$ACC_LOCATION"` in Bash or
`$env:ACC_LOCATION` in PowerShell. Since the Cloud Shell region that serves your session might change based on your geography, your storage account's region, or available capacity, it's recommended to allowlist all the IPs in your nearest Azure geography. Use `/32` for each address if the service requires CIDR notation.

| Geography | Regions that serve Cloud Shell containers | Outbound IPv4 addresses |
| --- | --- | --- |
| Asia Pacific | East Asia<br>Southeast Asia | `57.158.63.170`, `57.158.63.171`, `57.158.63.176`, `57.158.63.177`<br>`135.171.36.88`, `135.171.36.89`, `135.171.36.90`, `135.171.36.91` |
| Australia | Australia East<br>Australia Southeast | `4.198.204.254`, `4.198.205.186`, `4.198.205.187`, `4.198.205.189`<br>`4.199.114.154`, `4.199.115.154`, `4.199.115.155`, `4.199.115.157` |
| Europe | North Europe<br>West Europe | `134.149.91.186`<br>`134.149.155.206`, `134.149.156.73`, `134.149.156.74`, `134.149.156.75` |
| France | France Central | `48.220.18.170`, `48.220.18.171`, `48.220.18.172` |
| Germany | Germany West Central | `135.220.92.106`, `135.220.92.108`, `135.220.92.109` |
| India | Central India<br>South India | `135.13.134.69`, `135.13.134.72`, `135.13.134.73`, `135.13.134.74`<br>`135.13.5.170`, `135.13.5.171`, `135.13.7.192`, `135.13.7.193` |
| Sweden | Sweden Central | `135.116.40.62`, `135.116.40.63`, `135.116.41.120`, `135.225.147.226` |
| United States | East US 2<br>South Central US<br>West Central US<br>West US 2 | `9.234.210.115`, `9.234.210.168`, `9.234.210.169`, `9.234.210.170`<br>`48.221.128.48`, `48.221.128.53`, `48.221.128.56`, `48.221.128.57`<br>`128.24.198.36`, `128.24.198.42`, `128.24.198.43`, `128.24.198.46`<br>`48.221.10.88`, `48.221.10.92`, `48.221.10.93`, `48.221.10.96`, `48.221.10.97` |
| EUAP (United States) | Central US EUAP<br>East US 2 EUAP | `20.46.12.224`, `20.46.12.226`, `172.215.41.0`, `172.215.41.1`<br>`74.151.26.8`, `74.151.26.9`, `74.151.26.10` |

These IPs can change. To view the egress IP of your Cloud Shell session, run `curl -4 -s https://api.ipify.org; echo` in Bash or `Invoke-RestMethod -Uri 'https://api.ipify.org'` in PowerShell.

## Troubleshoot errors

### Storage Dialog - Error: 403 RequestDisallowedByPolicy

- **Details**: When creating the Cloud Shell storage account for first-time users, it's
  unsuccessful due to an Azure Policy assignment placed by your admin. The error message includes:

  ```
  The resource action 'Microsoft.Storage/storageAccounts/write' is disallowed by
  one or more policies.
  ```

- **Resolution**: Contact your Azure administrator to remove or update the Azure Policy assignment
  denying storage creation.

### Storage Dialog - Error: 400 DisallowedOperation

- **Details**: You can't create the Cloud Shell storage account when using a Microsoft Entra
  subscription.
- **Resolution**: Microsoft Entra ID subscriptions aren't able to create Azure resources. Use an
  Azure subscription capable of creating storage resources.

### Terminal output - Error: Failed to connect terminal

- **Details**: Cloud Shell requires the ability to establish a websocket connection to Cloud Shell
  infrastructure.
- **Resolution**: Confirm that your network allows sending HTTPS and websocket requests to the
  following domains:
  - `*.console.azure.com`
  - `*.servicebus.windows.net`
  - `*.servicebus.usgovcloudapi.net` for Azure Government Cloud

### Failed to mount storage - Corrupted Cloud Shell disk image

- **Details**: If Cloud Shell reports a failure to mount storage, the disk image that persists your
  `$HOME` directory might be corrupted. Use this recovery procedure only if other troubleshooting
  steps don't resolve the issue, including checking storage permissions, network access, and file
  share capacity.
- **Resolution**: Delete only your Cloud Shell disk image from the file share, reset your user
  settings, then reconnect to Cloud Shell to create a new image.

  > [!WARNING]
  > Deleting the disk image removes all data persisted in your `$HOME` directory, including SSH
  > keys, installed tools, and shell configuration. Files stored directly in the file share,
  > accessible through `clouddrive`, aren't deleted.

  1. End any active Cloud Shell sessions that use the file share.
  1. In the [Azure portal][08], open the storage account that Cloud Shell uses.
  1. Under **Data storage**, select **File shares**, then select the file share used by Cloud Shell.
  1. Select **Browse**, then open the `.cloudconsole` directory.
  1. Locate your Cloud Shell disk image, named `acc_<user>.img`. If the
     directory contains multiple images, confirm which image belongs to you before proceeding.
  1. Optional: Recover files from the image before deleting it.

     <details>
     <summary>Recover files from the Cloud Shell disk image</summary>

     Any files in the `$HOME` directory but outside of `clouddrive` will be lost when deleting
     the `.img` file. To preserve them, follow these steps:

     1. Download the `.img` file from the Azure portal to a Linux environment, such as a VM or WSL,
        with `sudo` access.
     1. Install `e2fsprogs`: use `sudo apt-get install e2fsprogs` on Ubuntu/Debian,
        `sudo tdnf install e2fsprogs` on Azure Linux 3.0, or `sudo dnf install e2fsprogs`
        on Azure Linux 4.0. Then set the image path and create a recovery directory:

        ```bash
        # Set the absolute path to your downloaded image.
        # WSL example: /mnt/c/Users/<windows-user>/Downloads/acc_user.img
        image='/absolute/path/to/acc_user.img'
        recovery=$(mktemp -d "$HOME/cloudshell-recovery.XXXXXX")
        ```

     1. Repair the downloaded image. Review each prompt.
        Alternatively, use `-y` to accept all repairs automatically.

        ```bash
        /usr/sbin/e2fsck -f "$image"
        ```

     1. Extract all recoverable files and assign them to your local user:

        ```bash
        mkdir "$recovery/files"
        (
            cd "$recovery/files" &&
            sudo /usr/sbin/debugfs -R 'rdump / .' "$image"
        )
        sudo chown -R "$(id -u):$(id -g)" "$recovery/files"

        printf 'Recovered files: %s/files\n' "$recovery"
        ```

     1. Use [Azure Storage Explorer](https://azure.microsoft.com/products/storage/storage-explorer/)
        to create a folder in your Cloud Shell file share, for example `recovered-home`, and upload
        the recovered files into it. In Cloud Shell, the files will be available under
        `~/clouddrive/recovered-home` if you use that folder name.

     </details>

  1. Select only your `.img` file, select **Delete**, and confirm the deletion.
  1. Open Cloud Shell. From the toolbar, select **Settings** > **Reset user settings**,
     then select **Reset** to confirm.
  1. Reconnect to Cloud Shell. When prompted to attach storage, select the same storage account
     and file share. Cloud Shell creates a new disk image with a fresh `$HOME` directory.

  For more information about how Cloud Shell mounts the file share, see [Persist files in Azure Cloud
  Shell][09].

### Failed to request a terminal - Accessing Cloud Shell from a network that uses a private DNS resolver

- **Details**: Cloud Shell uses Azure Relay for terminal connections. Cloud Shell can fail to
  request a terminal due to DNS resolution problems. This failure can be caused when you launch a
  Cloud Shell session from a host in a network that has a private DNS Zone for the `servicebus`
  domain. This error can also occur if you're using a private on-premises DNS server.

- **Resolution**: You can add a DNS record for the Azure Relay instance that Cloud Shell uses.

  The following steps show you how to identify the DNS name of the Cloud Shell instance and how to
  create a DNS record for that name.

  1. Try to start Cloud Shell using your web browser. Use the browser's Developer Tools to find the
     Azure Relay instance name. In Microsoft Edge or Google Chrome, hit the <kbd>F12</kbd> key to
     open the Developer Tools. Select the **Network** tab. Find the **Search** box in the top right
     corner. Search for `terminals?` to find the request for a Cloud Shell terminal. Select the one
     of the request entries found by the search. In the **Headers** tab, find the hostname in the
     **Request URL**. The name is similar to
     `ccon-prod-<region-name>-aci-XX.servicebus.windows.net`. In the Azure Government Cloud, the
     hostnames are `ccon-fairfax-usgovvirginia-dedicated-aci-02.servicebus.usgovcloudapi.net` and
     `ccon-fairfax-arizona-aci-dedicated-01.servicebus.usgovcloudapi.net`.

     The following screenshot shows the Developer Tools in Microsoft Edge for a successful request
     for a terminal. The hostname is `ccon-prod-southcentalus-aci-02.servicebus.windows.net`. In
     your case, the request should be unsuccessful, but you can find the hostname you need to
     resolve.

     [![Screenshot of the browser developer tools.][06]][07]

     For information about accessing the Developer Tools in other browsers, see
     [Capture a browser trace for troubleshooting][01].

  1. From a host outside of your private network, run the `nslookup` command to find the IP address
     of the hostname as found in the previous step.

     ```bash
     nslookup ccon-prod-southcentalus-aci-02.servicebus.windows.net
     ```

     The results should look similar to the following example:

     ```Output
     Server:         168.63.129.16
     Address:        168.63.129.16

     Non-authoritative answer:
     ccon-prod-southcentralus-aci-02.servicebus.windows.net  canonical name = ns-sb2-prod-sn3-012.cloudapp.net.
     Name:   ns-sb2-prod-sn3-012.cloudapp.net
     Address: 40.84.152.91
     ```

  1. Add an A record for the public IP in the Private DNS Zone of your private network. For this
     example, the DNS record would have the following properties:

     - Name: ccon-prod-southcentralus-aci-02
     - Type: A
     - TTL: 1 hour
     - IP Address: 40.84.152.91

     For more information about creating DNS records in a private DNS zone, see
     [Manage DNS record sets and records with Azure DNS][03].

     > [!NOTE]
     > This IP address is subject to change periodically. You might need to repeat this process to
     > discover the new IP address.

  Alternately, you can deploy your own private Cloud Shell instance. For more information, see
  [Deploy Cloud Shell in a virtual network][02].

### Terminal output - Sorry, your Cloud Shell failed to provision: {"code":"TenantDisabled" ...}

- **Details**: In rare cases, Azure might flag out-of-the-ordinary resource consumption based in
  from Cloud Shell as fraudulent activity. When this occurs, Azure disables Cloud Shell at the
  tenant level and you see the following error message:

  > Sorry, your Cloud Shell failed to provision: {"code":"TenantDisabled","message":"Cloud Shell has
  > been disabled in directory<>."} Please refresh the page.

  There can be legitimate use cases where CPU usage in your Azure Cloud Shell instance exceeds the
  thresholds that trigger fraud prevention and block your tenant. Large AZCopy jobs could be the
  cause this event. The Microsoft Azure engineering team can help to figure out why the tenant was
  disabled and re-enable it.

- **Resolution**: To investigate the cause and re-enable Cloud Shell for your tenant, open a new
  Azure support request. Include the following details:

  1. Tenant ID
  2. The business justification and a description of how you use Cloud Shell.

### Terminal Output - Audience `<service-audience-url>` is not a supported MSI token audience

- **Details**: Cloud Shell was unable to fetch the necessary token for the Azure service that the
  command required. This error happens when Cloud Shell doesn't support the token audience requested
  by the command.
- **Resolution**: Run the following command in Cloud Shell to sign in interactively and acquire the
  necessary credentials before retrying your original command: `az login --use-device-code`.

  > [!NOTE]
  > The `https://appservice.azure.com/` audience was added as a supported token audience in the
  > February 2026 update.

## Managing Cloud Shell

### Manage personal data

Microsoft Azure takes your personal data seriously. The Azure Cloud Shell service stores information
about your Cloud Shell storage and your terminal preferences. You can view this information using
one of the following examples.

- Run the following commands from the bash command prompt:

  ```bash
  URL="https://management.azure.com/providers/Microsoft.Portal/usersettings/cloudconsole?api-version=2017-12-01-preview"
  az rest --method get --url $URL
  ```

- Run the following commands from the PowerShell command prompt:

  ```powershell
  $invokeAzRestMethodSplat = @{
      Uri    = 'https://management.azure.com/providers/Microsoft.Portal/usersettings/cloudconsole?api-version=2017-12-01-preview'
      Method = 'GET'
  }
  $userdata = (Invoke-AzRestMethod @invokeAzRestMethodSplat).Content
  ($userdata | ConvertFrom-Json).properties | Format-List
  ```

You can delete this personal data by resetting your user settings. Resetting user settings
terminates your current session and unmounts your linked storage account. The Azure fileshare used
by Cloud Shell isn't deleted.

When reconnecting to Cloud Shell, you're prompted to attach a storage account. You can create a new
storage account or reattach the existing storage account that you used previously.

Use the following steps to delete your user settings.

1. Launch Cloud Shell.
1. Select the **Settings** menu (gear icon) from the Cloud Shell toolbar.
1. Select **Reset user settings** from the menu.
1. Select the **Reset** button to confirm the action.

### Block Cloud Shell in a locked down network environment

- **Details**: Administrators might wish to disable access to Cloud Shell for their users. Cloud
  Shell depends on access to the `console.azure.com` domain, which can be denied, stopping any
  access to Cloud Shell's entry points including from `portal.azure.com` and `learn.microsoft.com`.
  In the US Government cloud, Cloud Shell depends on access to the `console.azure.us` domain.
- **Resolution**: Restrict access to `*.console.azure.com` or `*.console.azure.us` from your
  network. The icon for Cloud Shell still exists in the Azure portal, but you can't connect to the
  service.

  > [!NOTE]
  > Restricting those domains doesn't cover all potential Cloud Shell entry points, notably from
  > [VS Code for the Web - Azure][05] and [Windows Terminal][04]. To block all Cloud Shell entry
  > points in a tenant, open a support ticket.

<!-- link references -->
[01]: /azure/azure-portal/capture-browser-trace
[02]: /azure/cloud-shell/vnet/overview
[03]: /azure/dns/dns-operations-recordsets-portal
[04]: /shows/it-ops-talk/azure-cloud-shell-in-the-windows-terminal
[05]: https://code.visualstudio.com/docs/azure/vscodeforweb
[06]: media/faq-troubleshooting/devtools-small.png
[07]: media/faq-troubleshooting/devtools-large.png#lightbox
[08]: https://portal.azure.com/
[09]: persisting-shell-storage.md#how-cloud-shell-storage-works
