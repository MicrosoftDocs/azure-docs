---
title: 'Configure an Always-On VPN user tunnel'
titleSuffix: Azure VPN Gateway
description: Learn how to configure an Always On VPN user tunnel for your VPN gateway.
author: diberry
ms.service: azure-vpn-gateway
ms.topic: how-to
ms.date: 03/31/2025
ms.author: diberry

# Customer intent: As a network administrator, I want to configure an Always On VPN user tunnel, so that I can maintain persistent, secure connections for remote users without manual intervention.
---
# Configure an Always On VPN user tunnel

[!INCLUDE [intro](../../includes/vpn-gateway-vwan-always-on-intro.md)]

This article helps you configure an Always On VPN user tunnel. For information about configuring a device tunnel, see [Configure an Always On VPN device tunnel](vpn-gateway-howto-always-on-device-tunnel.md).

> [!NOTE]
>Microsoft recommends using Windows 11 with Point-to-Site VPN connections. Windows 10 reached end of support in October 2025. For more information, see [Supported Windows versions for Azure VPN Client](azure-vpn-client-versions.md#supported-windows-versions).

## Configure the gateway

 Use the instructions in the [Configure a Point-to-Site VPN connection](point-to-site-certificate-gateway.md) article to configure the VPN gateway to use IKEv2 and certificate-based authentication.

## Configure a user tunnel

[!INCLUDE [user configuration](../../includes/vpn-gateway-vwan-always-on-user.md)]

## To remove a profile

To remove a profile, use the following steps:

1. Run the following command:

   ```powershell
   C:\> Remove-VpnConnection UserTest  
   ```

1. Disconnect the connection, and clear the **Connect automatically** check box.

## Next steps

To troubleshoot any connection issues that might occur, see [Azure point-to-site connection problems](vpn-gateway-troubleshoot-vpn-point-to-site-connection-problems.md).
