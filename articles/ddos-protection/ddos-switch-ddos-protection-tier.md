---
title: How to switch Azure DDoS Protection tiers using Azure portal
description: In this guide, we walk through the steps to switch Azure DDoS Protection tiers using Azure portal.
author: diberry
ms.author: diberry
ms.service: azure-ddos-protection
ms.topic: how-to 
ms.date: 03/05/2026
# Customer intent: "As a cloud administrator, I want to switch between DDoS Protection tiers in the Azure portal, so that I can adapt my DDoS protections based on my network architecture and requirements."
---

# How to switch Azure DDoS Protection tiers using Azure portal

In this guide, we walk through the steps to switch between Network Protection and IP Protection tiers using Azure portal. This guide follows the *Application running on load-balanced virtual machines* architecture. To learn more about the different architectures, see [Azure DDoS Protection reference architectures](./ddos-protection-reference-architectures.md#application-running-on-load-balanced-virtual-machines).

## Prerequisites

- An Azure account with an active subscription. [Create an account for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- [DDoS Network Protection](manage-ddos-protection.md) must be enabled on a virtual network or [DDoS IP Protection](manage-ddos-protection-powershell-ip.md) must be enabled on a public IP address. 

## Switch Azure DDoS Protection tiers

#### [Network Protection](#tab/network-protection)

### Switch to Network Protection

Services must be added to the DDoS protection plan to be protected by Network Protection. Once the service is added to the DDoS protection plan, the tier will automatically transition to Network Protection from IP Protection. You don't need disable IP protection during this transition.

1. Sign in to the [Azure portal](https://portal.azure.com/).
1. In the search box at the top of the portal, enter **DDoS protection plans**. Select your DDoS protection plan.
1. In the **Settings** pane, select the **Protected Resources** tab, then select **Add**. 

1. In the **Add virtual network to DDoS plan** pane, select the **Subscription** and **Resource group** that contains the virtual network, then select the **Virtual network** that contains the protected resources. Select **Add**.

#### [IP Protection](#tab/ip-protection)

### Switch to IP Protection 

You can switch from Network Protection to IP Protection using the Azure portal. To prevent DDoS protection downtime, you must enable IP Protection before disabling Network Protection.

1. Sign in to the [Azure portal](https://portal.azure.com/).
1. In the search box at the top of the portal, enter **public IP Addresses**. Select **public IP Address**.
1. Select your Public IP address.
1. In the **Overview** pane, select the **Properties** tab, then select **DDoS protection**. 

    :::image type="content" source="./media/ddos-switch-ddos-protection/ddos-protection-view-status.png" alt-text="Screenshot showing view of Public IP Properties." lightbox="./media/ddos-switch-ddos-protection/ddos-protection-view-status.png":::

1. In the **Configure DDoS protection** pane, under **Protection type**, select  **IP**, then select **Save**.


### Disable Network Protection

The DDoS protection plan must be disassociated from the protected resources before you can delete the plan. 

>[!WARNING]
>To maintain DDoS Protection during migration, ensure IP protection is enabled on all public IPs protected by Network Protection.

1. In the search box at the top of the portal, enter **DDoS protection plans**. Select your DDoS protection plan.
1. In the **Settings** page, select the **Protected Resources** tab, then select the **Dissociate** icon next to the virtual network that contains the resources you're protecting. When prompted, select **Yes** to confirm.

--- 

### Validate DDoS Protection status

To validate the status of your protected resource follow the steps below.

1. Select **All resources** on the top, left of the portal.
1. Enter *public IP address* in the **Filter** box. When **public IP address** appear in the results, select it.
1. Select your public IP Address from the list.
1. In the **Overview** page, select the **Properties** tab in the middle of the page, then select **DDoS protection**. 
1. View **Protection status** and verify your public IP is protected.

## Next steps

- Learn how to [configure diagnostic logging](diagnostic-logging.md).