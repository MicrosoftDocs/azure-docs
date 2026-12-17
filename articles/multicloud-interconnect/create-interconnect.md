---
title: Create an Azure Multicloud Interconnect resource
description: Learn how to create an Azure Multicloud Interconnect resource in the Azure portal and generate an activation key for your cloud provider.
author: diberry
ms.author: diberry
ms.service: azure
ms.custom: references_regions
ms.topic: how-to
ms.date: 12/13/2026
---

# Create an Azure Multicloud Interconnect Preview resource

This article shows you how to create an Azure Multicloud Interconnect circuit in the Azure portal and generate an activation key. You redeem the key with your cloud service provider to complete the connection.

Azure Multicloud Interconnect supports two onboarding paths. Use this article when you start the connection request in Azure. If your cloud service provider generated the activation key, see [Redeem an Azure Multicloud Interconnect Preview activation key](redeem-activation-key.md).


## Prerequisites

Before you begin, make sure you have:

- An Azure account with an active subscription.
- An account with a supported cloud service provider.
- A supported cloud service provider, Azure region, SKU, and bandwidth combination.
- Nonoverlapping IP address spaces between your Azure virtual networks and cloud-provider networks.
- An existing compatible ExpressRoute virtual network gateway or a plan to create one, if you're connecting to an Azure virtual network.
- An Azure Virtual WAN hub with an ExpressRoute gateway, if you're connecting through Virtual WAN.

Review the routes advertised by your Azure and cloud-provider networks before creating a connection.

For supported configurations and limits, see [Availability and limits](availability-limits.md).

## Open Azure Multicloud Interconnect setup

1. Sign in to the [Azure portal](https://portal.azure.com).
1. Search for and select **Hybrid connectivity**.
1. In the left menu, expand **Azure Multicloud Interconnect**, and then select **Set up Azure Multicloud Interconnect**.

## Create the interconnect circuit

Azure Multicloud Interconnect uses Azure ExpressRoute as its underlying connectivity technology. You start by creating an ExpressRoute circuit that uses Azure Multicloud Interconnect as its port type.

1. On the setup page, select **Create Multicloud Interconnect Circuit**.
1. On the **Configuration** tab, under **Project details**, select your subscription and resource group. To create a new resource group, select **Create new**.
1. Under **Port details**, for **Port type**, select **Azure Multicloud Interconnect**.
1. Enter a name for the circuit.
1. Select the **Multicloud provider**, **Region**, and **Bandwidth** for the connection. These values determine the cloud provider, connection location, and available bandwidth for the circuit. To view the provider-to-region mappings, select **View region mapping**.
1. Under **Activation key**, select **Generate**.
1. Enter the **Account ID** associated with your cloud provider account. The cloud provider uses this value to verify ownership of both ends of the connection.
1. Select **Review + create**, review the configuration, and then select **Create**.

> [!IMPORTANT]
>
> Azure Multicloud Interconnect offers a 500-Mbps bandwidth option at no Azure service charge with cloud service providers for which the service is generally available (GA).
>
> The 500-Mbps option isn't covered by the Azure Multicloud Interconnect service-level agreement (SLA) and isn't eligible for service credits.
>
> Connections provisioned at 500 Mbps might be deprovisioned after 90 days, resulting in connectivity interruption.
>
> Upgrading a 500-Mbps circuit to a paid bandwidth option isn't supported. To use a paid bandwidth option, create a new Azure Multicloud Interconnect circuit.
>
> Charges from the participating cloud service provider might apply separately.

## Redeem the activation key with your cloud provider

After you create the circuit, Azure generates an activation key. The key authorizes the connection between Azure and your cloud service provider.

1. Open the circuit overview page and copy the activation key.
1. In your cloud service provider's portal, redeem the activation key for the account you want to connect.
1. Complete the provider's setup steps to finish provisioning.
1. Return to the Azure portal and verify the circuit provisioning state.

If activation validation fails, verify that the following details match the original request:

- Cloud service provider
- Azure region
- Bandwidth
- Provider account ID
- Activation key

Correct any mismatched information, and then restart activation.

## Connect the circuit to Azure networks

After provisioning completes, connect the interconnect circuit to your Azure networks by using one of the following methods:

- ExpressRoute virtual network gateway
- Azure Virtual WAN

### Connect by using an ExpressRoute virtual network gateway

You can connect Azure Multicloud Interconnect to an existing compatible ExpressRoute virtual network gateway or a new gateway.

Azure Multicloud Interconnect supports up to 10 virtual network gateway connections per interconnect.

Before you create a connection, verify that the gateway has sufficient connection capacity and that the advertised routes are within the supported limits.

For instructions, see [Link an ExpressRoute circuit to a virtual network](../expressroute/expressroute-howto-linkvnet-portal-resource-manager.md).

> [!IMPORTANT]
>
> Each virtual network gateway connection supports a maximum of 250 prefixes.
>
> Before you add a connection, review the routes advertised by the virtual network gateway, including routes from peered virtual networks.
>
> If the advertised route count exceeds 250 prefixes, the Azure Multicloud Interconnect connection goes down and connectivity is interrupted.
>
> Summarize routes where possible to reduce the number of advertised prefixes. Also review the routing limits for the participating cloud service provider to ensure that connectivity remains within the supported limits on both sides.

For more information, see [Manage route scale for ExpressRoute virtual network gateways](../expressroute/expressroute-connection-manage-advertised-routes.md).

### Connect to Azure Virtual WAN

You can connect Azure Multicloud Interconnect to an Azure Virtual WAN hub that has an ExpressRoute gateway.

To create the connection, use the authorization key workflow.

> [!NOTE]
>
> Direct circuit selection isn't currently supported for Azure Multicloud Interconnect connections to Virtual WAN. Use the authorization key and circuit resource URI to create the connection.

Before you create the connection, review the advertised routes and verify that they stay within the supported routing limits for Azure Multicloud Interconnect and the participating cloud service provider.

For instructions, see [Azure Virtual WAN ExpressRoute portal](../virtual-wan/virtual-wan-expressroute-portal.md).

## Verify connectivity

After connecting the interconnect circuit to your Azure networks, verify the connection and workload reachability.

1. Open the Azure Multicloud Interconnect circuit in the Azure portal.
1. Verify that provisioning and activation completed successfully.
1. Check the ExpressRoute virtual network gateway or Virtual WAN connection state.
1. Verify that the expected Azure and cloud-provider workload prefixes are reachable.
1. Verify that advertised route counts stay within the supported limits.
1. Check that network security policies and firewalls allow the required traffic.
1. Test connectivity between workloads in both directions.

## Related content

- [What is Azure Multicloud Interconnect?](overview.md)
- [Availability and limits](availability-limits.md)
- [Redeem an Azure Multicloud Interconnect activation key](redeem-activation-key.md)
- [Azure Multicloud Interconnect FAQ](faq.yml)
