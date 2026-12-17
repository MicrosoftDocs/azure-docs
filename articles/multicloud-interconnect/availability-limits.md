---
title: Azure Multicloud Interconnect availability and limits
description: Review supported cloud providers, regions, bandwidth, routing requirements, pricing, and known limitations for Azure Multicloud Interconnect Preview.
author: diberry
ms.author: diberry
ms.service: azure
ms.custom: references_regions
ms.topic: concept-article
ms.date: 12/13/2026
---

# Azure Multicloud Interconnect availability and limits

This article describes what Azure Multicloud Interconnect supports, along with the limitations for supported cloud service providers.

## Supported cloud providers

Azure Multicloud Interconnect is generally available with Amazon Web Services (AWS) and in public preview with Google Cloud. The following table lists supported providers, release stages, and bandwidth options.

| Provider | Release stage | Supported bandwidth  | 
|---------------|-----|-----|
| Amazon Web Services | Generally available | 1G, 2G, 5G, 10G, 20G, 50G, 100G |
| Google Cloud | Public preview | 1G |

> [!IMPORTANT]
> Azure Multicloud Interconnect with Amazon Web Services (AWS) is generally available, while connectivity with Google Cloud is in public preview.
> See the [Supplemental Terms of Use for Microsoft Azure Previews](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) for legal terms that apply to Azure features that are in beta, preview, or otherwise not yet released into general availability.

### 500-Mbps connectivity

Azure Multicloud Interconnect offers a 500-Mbps connection at no Azure service charge with cloud service providers for which the service is generally available (GA).

Charges from the participating cloud service provider might apply separately.

> [!IMPORTANT]
>
> The 500-Mbps connection isn't covered by the Azure Multicloud Interconnect service-level agreement (SLA) and isn't eligible for service credits.
>
> Connections provisioned at 500 Mbps might be deprovisioned after 90 days, resulting in connectivity interruption.
>
> Upgrading a 500-Mbps circuit to a paid bandwidth option isn't supported. To use a paid bandwidth option, you must create a new Azure Multicloud Interconnect circuit.

## Supported regions

You can create an interconnect in the following Azure regions during preview:

| Peering locations | Zone | Cloud providers |
|--|--|--|
| Australia East | 1 | Amazon Web Services |
| East US | 1 | Amazon Web Services, Google Cloud |
| Germany West Central | 1 | Amazon Web Services, Google Cloud |
| West US | 1 | Google Cloud |

> [!NOTE]
> Amazon Web Services (AWS) connectivity in West US isn't supported at general availability (GA). 

## Supported SKUs

Azure Multicloud Interconnect supports Local and Premium SKUs for generally available connectivity. 

### Local

The Local SKU provides connectivity to Azure regions associated with the selected Azure Multicloud Interconnect location.

### Premium

The Premium SKU provides connectivity to all Azure regions globally.

| SKU  | Connectivity scope |
|---------------|-----|
| Local | Local Azure regions | 
| Premium | All Azure regions | 

## Supported Azure network connections

You can connect Azure Multicloud Interconnect to Azure virtual networks by using an ExpressRoute virtual network gateway or Azure Virtual WAN.

### ExpressRoute virtual network gateway
Azure Multicloud Interconnect supports up to 10 virtual network gateway connections per interconnect.
You can connect the interconnect to an existing compatible ExpressRoute virtual network gateway or to a new ExpressRoute virtual network gateway. 

Each virtual network gateway connection supports a maximum of 250 prefixes.

> [!IMPORTANT]
>
> Before you add a virtual network gateway connection, review the routes that the connected virtual network and its peered virtual networks advertise.
>
> If a connection advertises more than 250 prefixes, the Azure Multicloud Interconnect connection goes down and connectivity is interrupted.
>
> Plan your address spaces so that routes can be summarized where possible. For large hub-and-spoke networks, use summarized prefixes to reduce the number of routes advertised from the virtual network gateway.
>
> Also review the route limits for the participating cloud service provider. End-to-end connectivity depends on staying within the routing limits on both sides of the interconnect.
>
> For information about route summarization and managing the number of routes advertised by an ExpressRoute virtual network gateway, see [Manage route scale for ExpressRoute virtual network gateways](/azure/expressroute/expressroute-connection-manage-advertised-routes).

### Azure Virtual WAN
Azure Multicloud Interconnect supports connections to an Azure Virtual WAN hub that has an ExpressRoute gateway.

Currently, you must use the authorization key workflow to associate an Azure Multicloud Interconnect with an ExpressRoute gateway in a Virtual WAN hub.
To create the association, generate an authorization key for the Azure Multicloud Interconnect circuit and use the authorization key and circuit resource URI when you connect the circuit to the Virtual WAN hub.

> [!NOTE]
> Direct circuit selection isn't currently supported for Azure Multicloud Interconnect connections to Virtual WAN. Use the authorization key workflow to create the connection.

Before you create the connection, review the routes advertised by the Virtual WAN hub and the routing limits for the participating cloud service provider.

## Routing requirements

Microsoft reserves the following resources for internal use:

- ASN range: 65515–65520
- IPv4 prefix: 169.254.255.0/24
- IPv6 prefix: fc00:ffff:ffff:ffff/120
 
When you configure connectivity between Microsoft and other cloud providers, use ASNs and IP addresses outside of these reserved ranges.

## Pricing

Azure Multicloud Interconnect pricing depends on the location, SKU, and bandwidth.

Azure Multicloud Interconnect also offers a 500-Mbps bandwidth option at no Azure connection charge, subject to applicable eligibility and usage limits. Charges from the participating cloud service provider might apply separately.

Pricing for connections in public preview might differ from generally available connections.

For current pricing and applicable terms, see [Azure pricing](https://azure.microsoft.com/pricing).

## Service-level agreement

Azure Multicloud Interconnect provides a 99.99% monthly uptime service-level agreement (SLA) for eligible generally available connections provisioned at a bandwidth of 1 Gbps or greater.

Connections provisioned at 500 Mbps aren't eligible for the SLA or service credits. The Azure Multicloud Interconnect SLA also doesn't apply to connections in public preview.
For more information about eligibility, service credits, exclusions, and applicable terms, use the official [Azure Multicloud Interconnect SLA](https://www.microsoft.com/licensing/docs/view/Service-Level-Agreements-SLA-for-Online-Services?azure-portal=true) page for the current uptime commitment, terms, and exclusions. 

## Prerequisites

To use Azure Multicloud Interconnect, you need:

- An Azure subscription.
- An account with the supported cloud service provider.
- An ExpressRoute virtual network gateway.
- Non-overlapping address spaces between your Azure virtual networks and your cloud provider virtual networks.

## Known limitations

The following limitations apply during preview:

- Bandwidth is limited to 1 Gbps.
- Azure Multicloud Interconnect supports private connectivity only. Microsoft peering doesn't apply to Azure Multicloud Interconnect.
- Region availability is limited to the regions listed in [Supported regions](#supported-regions).
- To enable a Premium circuit, submit a support ticket.

## Related content

- [What is Azure Multicloud Interconnect?](overview.md)
- [Create an Azure Multicloud Interconnect resource](create-interconnect.md)
- [Redeem an Azure Multicloud Interconnect activation key](redeem-activation-key.md)
- [Azure Multicloud Interconnect Preview FAQ](faq.yml)
- [About ExpressRoute virtual network gateways](/azure/expressroute/expressroute-about-virtual-network-gateways)
- [Advertised gateway prefixes in Azure virtual networks](/azure/virtual-network/advertised-gateway-prefixes-overview)
- [Configure advertised gateway prefixes for a virtual network](/azure/virtual-network/how-to-advertised-gateway-prefixes)
- [About Route-maps for Azure Virtual WAN](/azure/virtual-wan/route-maps-about)
- [Configure Route-maps for Azure Virtual WAN](/azure/virtual-wan/route-maps-how-to)
- [Summarize routes leaving your Virtual WAN](/azure/virtual-wan/route-maps-how-to-summarize-routes-leaving-your-virtual-wan)
- [About route maps for Azure Route Server](/azure/route-server/route-maps-about)
- [Configure route maps for Azure Route Server](/azure/route-server/route-maps-how-to)
