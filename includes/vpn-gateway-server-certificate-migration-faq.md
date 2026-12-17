---
author: duongau
ms.author: duau
ms.date: 06/04/2026
ms.service: azure-vpn-gateway
ms.topic: include
---

### General information

#### Do I need to migrate the gateway root certificate, or does it happen automatically?

Microsoft migrates the gateway root certificate on the backend. However, you must generate an updated VPN client profile and distribute it to your users before the migration deadline to maintain connectivity after the migration.

#### Do I need to update my VPN client profile even if I'm not using certificate authentication for my P2S VPN?

Yes. The gateway certificate is used for authentication regardless of the authentication method configured for your P2S VPN.

#### Why do I need to update my VPN client profile?

The updated profile contains the root certificate information needed to establish trust with the gateway after the migration. Without it, your P2S VPN connection fails after the gateway migrates to the new certificate. The VPN client profile update process is the same one you use for any gateway configuration change that affects P2S VPN, such as adding an authentication method or changing tunnel types. In this case, the change is to the gateway's root certificate, which is a critical component of authentication for all P2S VPN connections.

#### Does the certificate migration change my VPN gateway configuration?

No. Your tunnel type, authentication method, address pool, and routing configuration remain unchanged. Only the client profile needs to be updated.

#### Will end users experience a connectivity disruption?

If end users don't have the new profile installed, they won't be able to connect after the gateway certificate is migrated.

#### Why does my VPN gateway have both the old and new root certificates?

During gateway certificate migration, Azure VPN Gateway temporarily supports both the old and new root certificates. This transition period gives administrators time to download and redistribute updated P2S VPN client profiles to users and devices. After the migration deadline at the end of January 2027, only the new certificate is valid.

### Prerequisites and permissions

#### How do I know if I need to take action?

You receive a notification from Microsoft that identifies your gateway as affected. If you receive this notification, follow the steps in [How to update point-to-site VPN clients](../articles/vpn-gateway/point-to-site-user-vpn-profile-update.md).

#### Who can download the updated VPN client profile?

Anyone with the Azure RBAC permissions to access the virtual network gateway or Virtual WAN resource and download VPN client configurations can generate and download the updated profile.

### Generate and install the updated profile

#### How do I generate a new VPN client profile?

For step-by-step guidance, see [How to update point-to-site VPN clients](../articles/vpn-gateway/point-to-site-user-vpn-profile-update.md).

#### What does the downloaded ZIP file contain?

The ZIP file contains updated client profile files for all supported VPN client types. Extract it to a local directory to access the configuration files.

#### Do I need to generate a separate profile for each VPN client type?

No. A single download produces profiles for all supported client types. However, you must generate a new profile for each affected gateway.

#### How do I install the updated profile?

For installation steps, see [How to update point-to-site VPN clients](../articles/vpn-gateway/point-to-site-user-vpn-profile-update.md).

#### What if a connection profile for this gateway already exists on my client device?

The new profile doesn't automatically overwrite the existing profile. Follow the installation steps in [Distribute and install the updated profile](../articles/vpn-gateway/point-to-site-user-vpn-profile-update.md#distribute-and-install-the-updated-profile) to add the new configuration to the client.

#### Do I need to manually install the G2 root certificate?

If the G2 root certificate isn’t already installed on your client device, install the G2 root certificate included in the updated VPN client package before using the updated P2S VPN profile.

### Distribution and rollout

#### Who is responsible for distributing the updated profile?

The VPN administrator or IT team responsible for the gateway distributes the updated profile to all end users who connect through P2S VPN.

#### Do all users need to update, or just some?

All end users who connect through the affected gateway by using P2S VPN must install the updated profile.

#### I have a large number of users. How should I handle the rollout?

For organizations with many P2S VPN users, we recommend that you:

- Generate the new profile as early as possible.
- Use your existing endpoint management tools to push the updated profile to managed devices.
- Communicate the change to users in advance with clear instructions.
- Test the new profile with a small group before broad rollout.
- Monitor your gateway for old-profile connection attempts after the migration.

#### My users manage their own VPN client configuration. What should I do?

For decentralized organizations where end users self-manage their VPN profiles:

- Send a direct communication to all P2S VPN users that explains the required action.
- Provide the new profile file or clear instructions for how to download it.
- Set a deadline well before the migration.

#### How can I verify that my downloaded VPN client profile includes the updated gateway root certificate information?

To check whether your VPN client package includes the updated certificate information for the DigiCert G1-to-G2 migration:

1. Download the VPN client ZIP file for the affected gateway by following [How to update your VPN client profile](https://learn.microsoft.com/azure/vpn-gateway/point-to-site-user-vpn-profile-update?tabs=vpn-gateway).
1. On Windows, right-click the downloaded ZIP file and select **Extract All**.
1. In the extracted folder, open `Generic\VpnSettings.xml` in a text editor, such as Notepad.
1. Locate the root certificate information and check for **DigiCert Global Root G2**. During the migration transition, the updated profile includes the G2 certificate information in addition to the existing G1 certificate information.

If the G2 certificate information is missing, download a new package for the affected gateway and repeat these checks. If it's still missing, contact Azure Support.

> [!NOTE]
> This check verifies the certificate information in the downloaded package. It doesn't confirm that the updated profile is installed on every user's device. Distribute and install the updated profile on all affected devices, and then verify connectivity by following the [profile-update instructions](https://learn.microsoft.com/azure/vpn-gateway/point-to-site-user-vpn-profile-update?tabs=vpn-gateway#distribute-and-install-the-updated-profile).

### Connectivity and troubleshooting

#### How do I verify that the updated profile works?

After you install the updated profile, establish a P2S VPN connection and verify end-to-end connectivity with your Azure resources.

#### My connection is failing after I install the updated profile. What should I do?

Try the following steps:

1. Confirm that you downloaded the profile after receiving notice that the updated profile is available.
1. Verify that you used the correct profile file and imported all root certificates required for your client type.
1. Troubleshoot by using the [Azure VPN Gateway troubleshooting documentation](/troubleshoot/azure/vpn-gateway/welcome-vpn-gateway).
1. If issues persist, create an [Azure support request](https://azure.microsoft.com/support/).

#### My VPN connection broke before I received the update notification. What happened?

In some cases, your VPN client software or operating system might distrust the previous root certificate before the updated profile is available for your gateway type.

To restore connectivity, install the previous root certificate on your client device. Then, refer to the [troubleshooting documentation](/troubleshoot/azure/vpn-gateway/welcome-vpn-gateway) and watch for a notification from Microsoft with updated profile instructions. If you need assistance, contact [Microsoft Support](https://azure.microsoft.com/support/).

#### The portal shows the G2 migration as complete, but I never started it. What should I do?

If your gateway used the CSES (Cloud Services Extended Support) deployment model and was recently migrated to VMSS (Virtual Machine Scale Sets), the Azure portal might show every phase of the point-to-site profile migration as complete, even though you didn't start it. This behavior is a known portal display issue. Your gateway isn't migrated to the G2 root certificate.

To start the migration, run the Prepare step by using Azure PowerShell. Then finish the rest of the migration in the portal:

1. Sign in to your Azure account.

   ```powershell
   Connect-AzAccount
   ```

1. Set the subscription that contains your VPN gateway.

   ```powershell
   Set-AzContext -Subscription "<SubscriptionId>"
   ```

1. Run the following commands to trigger the Prepare step.

   ```powershell
   $apiVersion = "2024-05-01"
   $baseUri = "/subscriptions/<SubscriptionId>/resourceGroups/<ResourceGroupName>/providers/Microsoft.Network/virtualNetworkGateways/<GatewayName>"

   Invoke-AzRestMethod -Method POST `
     -Path "$baseUri/prepareMigration?api-version=$apiVersion" `
     -Payload '{"migrationType":"MigrateGatewayForPointToSiteProfile"}'
   ```

1. After the Prepare step finishes, refresh the portal. Go to your VPN gateway, select **Configuration** > **Point-to-site Profile Migration**, and finish the remaining steps (**Migrate** and **Commit**) as described in [How to migrate a gateway root certificate for P2S gateway](../articles/vpn-gateway/how-to-migrate-gateway-root-certificate.md).

If the portal still shows the wrong status after the Prepare step finishes, create an Azure support request.

#### Do I need to migrate the gateway root certificate, or does it happen automatically?

Starting February 2027, Microsoft migrates the gateway root certificate on the backend for gateways that customers don't migrate. However, you must generate an updated VPN client profile and distribute it to your users before the migration deadline to maintain connectivity after the migration.

If you receive a notification from Microsoft to migrate your gateway, you can also run the migration yourself in the Azure portal before the backend migration. We recommend that you migrate as soon as you're able to, rather than waiting for the backend migration. When you run the migration yourself, you can validate that your users can connect with the updated profile before you commit the migration. For steps, see [How to migrate a gateway root certificate for P2S gateway](../articles/vpn-gateway/how-to-migrate-gateway-root-certificate.md).

> [!IMPORTANT]
> Downloading the updated profile isn't enough. Before you start the migration, distribute the updated profile to all P2S VPN users, and ensure the G2 root certificate is installed on each client device. After you start the migration, complete it promptly. Don't leave your gateway in a partially migrated state.

### Billing

#### Is there any cost associated with this change?

No. There are no pricing changes associated with generating or installing a new VPN client profile.
