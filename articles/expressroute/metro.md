---
title: About ExpressRoute Metro
description: This article provides an overview of ExpressRoute Metro and how it works.
services: expressroute
author: diberry
ms.service: azure-expressroute
ms.topic: concept-article
ms.date: 08/12/2026
ms.author: diberry
ms.custom:
  - references_regions
  - ai-usage
  - sfi-image-nochange
# Customer intent: As a network architect, I want to understand the features and benefits of ExpressRoute Metro, so that I can implement high-resiliency connectivity solutions between our on-premises networks and Azure resources.
---

# About ExpressRoute Metro

ExpressRoute facilitates the creation of private connections between your on-premises networks and Azure workloads in a designated peering locations. These locations are colocation facilities housing Microsoft Enterprise Edge (MSEE) devices, serving as the gateway to Microsoft's network.

Within the peering location, two types of connections can be established:

* **ExpressRoute circuit** - an ExpressRoute circuit consist of two logical connections between your on-premises network and Azure. These connections are made through a pair of physical links provided by an ExpressRoute partner, such as AT&T, Verizon, Megaport, Equinix, among others.

* **ExpressRoute Direct** - ExpressRoute Direct is a dedicated and private connection between your on-premises network and Azure, eliminating the need for partner provider involvement. It enables the direct connection of your routers to the Microsoft global network using dual 10G or 100G Ports.

The standard ExpressRoute configuration is set up with a pair of links to enhance the reliability of your ExpressRoute connection. This setup is designed to provide redundancy and improves the availability of your ExpressRoute connections during hardware failures, maintenance events, or other unforeseen incidents within the peering locations. However, you should note that these redundant connections don't provide resilience against certain events. These events could disrupt or isolate the edge location where the MSEE devices are located. Such disruptions could potentially lead to a complete loss of connectivity from your on-premises networks to your cloud services.

## ExpressRoute Metro

ExpressRoute Metro is a high-resiliency configuration designed to provide multi-site redundancy. This configuration allows you to benefit from a dual-homed setup that facilitates diverse connections to two distinct ExpressRoute peering locations within a city. The high resiliency configuration benefits from the redundancy across the two peering locations to offer higher availability and resilience for your connectivity from your on-premises to resources in Azure.

Key features of ExpressRoute Metro include:

* Dual-homed connections to two distinct ExpressRoute peering locations within the same city.
* Increased availability and resiliency for your ExpressRoute Circuits at the same cost as a standard Circuit.
* Seamless connectivity from your on-premises environment to Azure resources through an ExpressRoute Circuit with the assistance of a connectivity provider or with ExpressRoute Direct (Dual 10G or 100G ports)

The following diagram allows for a comparison between the standard ExpressRoute circuit and a ExpressRoute Metro circuit.

:::image type="content" source="./media/metro/standard-versus-metro.png" alt-text="Diagram of a standard ExpressRoute circuit and an ExpressRoute Metro circuit.":::

## ExpressRoute Metro locations
| Metro location | Location address | Zone | Local Azure Region | ER Direct | Service Provider |
|--|--|--|--|--|--|
| Amsterdam Metro | Equinix AM5<br>Digital Realty AMS8 | 1 | West Europe | &check; | Colt<br>DE-CIX<br>Digital Realty<br>Equinix<br>euNetworks<br>Eurofiber<br>GTT<br>Megaport<br>NL-IX<br>SURF<br/>Tata Communications |
| Atlanta Metro | Equinix AT1<br>Digital Realty ATL14 | 1 | &cross; | &check; |  Lumen (CenturyLink Cloud Connect)<sup>1</sup><br>Equinix<br>Megaport |
| Auckland Metro | Vocus VDCAKL01<br>Spark MDR | 2 | New Zealand North | &check; | | 
| Brussels Metro | Digital Realty BR4<br>LCL Brussels North | 1 | Belgium Central | &check; | Belnet<br>Colt<br>Eurofiber<br>Megaport |
| Canberra Metro | CDC<br>CDC | 1 | Australia Central | &check; | Megaport | 
| Chicago Metro | Equinix CH1<br>CoreSite CH1 | 1 | North Central US | &check; | Lumen (CenturyLink Cloud Connect)<br>Cox Communication<sup>1</sup><br>Crown Castle<br>Digital Realty<br>Equinix<br>Megaport<br>Zayo DynamicLink |
| Copenhagen Metro | Digital Realty CPH1<br>Global Connect Copenhagen | 1 | Denmark East | &check; | GlobalConnect<sup>1</sup><br>Megaport |
| Dallas Metro | Equinix DA6 <br>Digital Realty DFW10 | 1 | &cross; | &check; | Lumen (CenturyLink Cloud Connect)<sup>1</sup><br>Equinix<br>Megaport<br>Zayo DynamicLink |
| Dammam Metro | Center3 DDC352 <br> MIS AL ANWAR | 3 | &cross; | &check; | NourNet | 
| Doha Metro | Meeza MV2 <br> Ooredoo QDC5 | 3 | Qatar Central | &check; | Ooredoo Cloudconnect | 
| Dublin Metro | Equinix DB3 <br>Digital Realty DUB02 | 1 | North Europe | &check; | Colt<br>Equinix<br>Megaport |
| Frankfurt Metro | Digital Realty FRA11<br>Equinix FR7 | 1 | Germany West Central | &check; | Colt<sup>1</sup><br>DE-CIX<br>Equinix<br>Exatel<br>Megaport<br>Omonia<br>Proximus NXT Luxembourg |
| Hong Kong Metro | Equinix HK1<br>iAdvantage MEGA-i | 2 | East Asia | &check; | iAdvantage<br>Megaport<sup>1</sup> |
| Hyderabad Metro | STTGlobal HYD1<br>Sify | 3 | India South Central | &check; | Megaport<br>Tata Communications<sup>1</sup> |
| Jakarta Metro | NeutraDC HDC<br>NTT GDC | 2 | Indonesia Central | &check; | DCI Indonesia<br>Telin<sup>1</sup><br>XL Axiata<sup>1</sup> |
| Johannesburg Metro |  Teraco JT1<br>Africa Data Centres JHB1ADC | 3 | South Africa North | &check; | Liquid Telecom<br>OpenAccessDC<sup>1</sup> |
| Kuala Lumpur Metro | TT Dotcom menara <br> Telekom TM One KVDC | 2 | Malaysia West | &check; | |
| London Metro | Equinix LD5<br>Telehouse South | 1 | UK South | &check; | British Telecom<sup>1</sup><br/>Equinix<sup>1</sup><br/>Megaport<sup>1</sup> |
| Los Angeles Metro | CoreSite LA1<br>Equinix LA1 | 1 | &cross; | &check; | Lumen<sup>1</sup> |
| Madrid Metro | Equinix MD2<br>Digital Realty MAD1 | 1 | Spain Central | &check; | 1-IX.EU<sup>1</sup><br>Colt<br>DE-CIX<br>Equinix<br>Megaport<br>Telefonica<sup>1</sup> |
| Melbourne Metro | NextDC MEL01<br>Equinix ME1/2 | 2 | Australia Southeast | &check; | Internet Association of Australia (IX Australia)<br>Megaport<br>NextDC |
| Milan Metro | Irideos Milan<br>Data4Italy Milan | 1 | Italy North | &check; | Colt<br>Equinix<br>GTT<br/>Megaport<br>Retelit<br>Telecom Italia Sparkle<br>Telia Carrier (Arelion)|
| Mumbai Metro | STT LVSB<br>Nxtra Data | 2 | West India | &check; |  |
| New York Metro | Equinix NY5<br>165 Halsey Street | 1 | &cross; | &check; | Lumen (CenturyLink Cloud Connect)<sup>1</sup><br>DE-CIX<br>Equinix<br>Megaport |
| Oslo Metro |  DigiPlex Ulven <br>Bulk Data IX | 2 |  Norway East | &check; | Colt<br>GlobalConnect<br>Telenor Secure Cloud Connect<sup>1</sup> |
| Paris Metro | Digital Realty PAR5<br>Equinix PA4 | 1 | France Central | &check; | Colt<br>Digital Realty<br>Equinix<sup>1</sup><br>Megaport<br/>Orange |
| Phoenix Metro | EdgeConnex PHX01 <br>PhoenixNAP | 1 | West US 3 | &check; | Lumen (CenturyLink Cloud Connect)<sup>1</sup><br>Megaport |
| Sao Paulo Metro | Equinix SP2<br>Tivit TSM | 3 | Brazil South | &check; | | 
| Seoul Metro | KINX Gasan<br>KT SEL33 | 2 | Korea Central | &check; | KT<br>SamsungSDS |
| Silicon Valley Metro | Equinix SV10<br>CoreSite SV7 | 1 | West US | &check; | Lumen (CenturyLink Cloud Connect)<br>Equinix<sup>1</sup><br>Megaport<br>Zayo DynamicLink |
| Singapore Metro | Global Switch Tai Seng<br>Equinix SG1 | 2 | Southeast Asia | &check; | Colt<br>DE-CIX<br>Equinix<br>IX Reach<br>MegaPOP (Singtel)<br>Megaport<br>Singtel International |
| Stockholm Metro | Equinix SK1<br>Digital Realty STO6 | 1 | Sweden Central | &check; | De-cix<br>GlobalConnect<sup>1</sup><br>Megaport<sup>1</sup><br>Telia Carrier (Arelion) |
| Sydney Metro | Equinix SY2 <br>NextDC S1 | 2 | Australia East | &check; | Equinix<sup>1</sup><br>Internet Association of Australia (IX Australia)<br/>Megaport<br>NextDC |
| Taipei Metro | Chief Telecom<br>Chunghwa Telecom Co. Ltd | 2 | Taiwan North | &check; | Chunghwa Telecom<sup>1</sup> |
| Tokyo Metro | Equinix TY4 <br> AtTokyo CC1 | 2 | Japan East | &check; | Equinix<sup>1</sup><br>IIJ Smart Hub<sup>1</sup><br>IIJ<sup>1</sup><br>Megaport<sup>1</sup><br>NTT Communication Flexible  Interconnect<sup>1</sup><br>NTT Communication Flexible Interconnect premium<sup>1</sup><br>TATA Communications<sup>1</sup> |
| Toronto Metro | Cologix TOR1<br>Allied King West | 1 | Canada Central | &check; | Megaport<br>Sprint<br>Zayo DynamicLink |
| Vienna Metro |  Digital Realty VIE1<br>NTT GDC | 1 | Austria East | &check; | A1 Telekom Austria<br>Colt<br>Next Layer GMBH<br>Telia Carrier (Arelion) |
| Washington DC Metro | Equinix DC6<br>CoreSite VA3 | 1 | East US<br/>East US 2 | &check; | Lumen (CenturyLink Cloud Connect)<br>Equinix<br>Megaport<br>Sprint<br>Zayo DynamicLink |
| Zurich Metro |  Digital Realty ZUR2<br>Equinix ZH5 | 1 | Switzerland North | &check; | BICS<br>Colt<br>Digital Realty<br>Megaport<br>Orange<sup>1</sup><br>Sunrise<sup>1</sup><br>Swisscom |

<sup>1<sup> These service providers will be available in the future. While they are listed under the peering location, circuit creation is expected to fail until the providers become active.

> [!NOTE]
> The naming convention for Metro sites will utilize `City` and `City2` to denote the two unique peering locations within the same metropolitan region. As an illustration, Amsterdam and Amsterdam2 are indicative of the two separate peering locations within the metropolitan area of Amsterdam. In the Azure portal, these locations will be referred to as `Amsterdam Metro`.

## Configure ExpressRoute Metro

### Create an ExpressRoute Metro circuit

You can create an ExpressRoute Metro circuit in the Azure portal in any of the metropolitan areas. Within the portal, specify one of the Metro peering locations and the corresponding service provider supported in that location. For more information, see [Create an ExpressRoute circuit](expressroute-howto-circuit-portal-resource-manager.md?pivots=expressroute-preview).

:::image type="content" source="./media/metro/create-metro-circuit.png" alt-text="Screenshot of creating an ExpressRoute Metro circuit.":::

### Create a Metro ExpressRoute Direct

1. A Metro ExpressRoute Direct port can be created in the Azure portal. Within the portal, specify one of the Metro peering locations. For more information, see [Create an ExpressRoute Direct](how-to-expressroute-direct-portal.md).

    :::image type="content" source="./media/metro/create-metro-direct.png" alt-text="Screenshot of creating Metro ExpressRoute Direct ports.":::

1. One you provisioned the Metro ExpressRoute Direct ports, you can download the LOA (Letter of Authorization), obtain the Meet-Me-Room details, and extend your physical cross-connects.

## Migrate from an existing ExpressRoute circuit to a Metro circuit

If you want to migrate from an existing ExpressRoute circuit, create a new ExpressRoute Metro circuit. Then, follow the steps for [circuit migration](circuit-migration.md) to transition from the existing standard ExpressRoute circuit to the ExpressRoute Metro circuit.

## Next steps

* Review [ExpressRoute partners and peering locations](expressroute-locations.md) to understand the available ExpressRoute partners and peering locations.
* Review [ExpressRoute pricing](https://azure.microsoft.com/pricing/details/expressroute/) to understand the costs associated with ExpressRoute.
* Review [Design architecture for ExpressRoute resiliency](design-architecture-for-resiliency.md) to understand the design considerations for ExpressRoute.
