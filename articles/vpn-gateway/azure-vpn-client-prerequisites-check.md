---
title: 'Azure VPN Client prerequisites check'
titleSuffix: Azure VPN Gateway
description: Learn how run the Azure VPN Client prerequisites check to identify missing prerequisites and mitigate them.
author: diberry
ms.service: azure-vpn-gateway
ms.topic: how-to
ms.date: 03/14/2025
ms.author: diberry

# Customer intent: As a network administrator, I want to run a prerequisites check on the Azure VPN Client, so that I can identify and resolve any issues that may hinder users from successfully connecting to the P2S VPN.
---
# Azure VPN Client prerequisites check for P2S VPN connections

If you're using the Azure VPN Client for Windows to connect to your point-to-site (P2S) VPN, you can run a prerequisites check to identify missing prerequisites and mitigate them. The **Run Prerequisites Test** feature checks the state of Windows services, background permissions for the client, local setting permissions, internet access, and user device time sync status. You can use this feature to do the following:

* Manually run a prerequisites check to identify missing prerequisites and mitigate them.
* Periodically run a prerequisites check automatically.

The **Run Prerequisites Test** feature is available in the Azure VPN Client for Windows, version 4.0.0.0 and later. The feature first shipped in version 3.4.0.0, was temporarily rolled back in the following release, and was reinstated in version 4.0.0.0. For Azure VPN Client version information, see [Azure VPN Client versions](azure-vpn-client-versions.md).

> [!NOTE]
> The prerequisites check is only available in the Azure VPN Client for Windows.

[!INCLUDE [Azure VPN Client preqrequsites check steps](../../includes/vpn-gateway-vwan-vpn-client-prerequisites-check.md)]

## Next steps

For more information about P2S VPN, see the following articles:

* [About point-to-site VPN](point-to-site-about.md)
* [About point-to-site VPN routing](vpn-gateway-about-point-to-site-routing.md)
