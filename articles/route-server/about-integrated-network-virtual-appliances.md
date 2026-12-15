---
title: 'About Integrated Network Virtual Appliances'
titleSuffix: azure-route-server
description: Learn about Integrated Network Virtual Appliances in a Virtual Network.
author: cfields
ms.service: azure-route-server
ms.topic: concept-article
ms.date: 10/26/2026
ms.author: cfields
ms.custom: references_regions
# Customer intent: As someone with a networking background, I want to learn about Integratd Network Virtual Appliances in a Virtual Network.
---
# About Integrated NVAs in a Virtual Network

You can deploy select Network Virtual Appliances (NVAs) directly into your own Virtual Networks (VNets) through an integrated solution provided by Microsoft Azure and third-party Network Virtual Appliance vendors.

## Key benefits

Deploying integrated NVAs into a virtual network allows the NVAs to serve as third-party gateways, providing SD-WAN connectivity, firewall services, and traffic inspection capabilities, while delivering the following benefits:

* **Predefined and pretested selection of infrastructure choices ([NVA Infrastructure Units](#units))**: Microsoft and the partner work together to validate throughput and bandwidth limits before making the solution available to customers.
* **Built-in availability and resiliency**: Integrated NVA deployments are Availability Zone (AZ) aware and are automatically configured to be highly available.
* **No-hassle provisioning and boot-strapping**: The managed application is prequalified for provisioning and bootstrapping in Azure virtual networks. This managed application is available through the Azure Marketplace link.
* **Simplified routing**: Use Azure Route Server to simplify route exchange between integrated NVAs and Azure networking resources.
* **Integrated support**: Partners have a special support agreement with Microsoft to quickly diagnose and resolve any customer problems.
* **Optional platform-provided lifecycle management**: Upgrades and patches are managed either directly by you or as part of the Integrated NVA service. For best practices related to software lifecycle management for NVAs in the Integrated NVA program, reach out to your NVA provider or reference provider documentation.

> [!IMPORTANT]
> To ensure you get the best support for this integrated solution, make sure you have similar levels of support entitlement with both Microsoft and your Network Virtual Appliance provider.

## Deployment styles
You can deploy integrated NVAs by using different models depending on your networking and operational requirements.

### Azure Route Server

You can deploy integrated NVAs alongside Azure Route Server to enable dynamic route exchange through Border Gateway Protocol (BGP). This deployment reduces the need for manually maintained user-defined routes (UDRs). 

### User-defined Routes (UDR)

Integrated NVAs support deployments that use user-defined routes (UDRs) to direct traffic. This deployment model provides flexibility for organizations that prefer using UDRs while continuing to benefit from the integrated NVA deployment experience. 

## <a name="partners"></a> Partners

The following tables describe the Integrated Network Virtual Appliances available for deployment and their supported use cases, such as connectivity and firewall services. The Vendor Identifier column corresponds to the NVA vendor displayed in the Azure portal when deploying a new integrated NVA or viewing existing deployments.

The following Integrated security Network Virtual Appliances (NVAs) support deployment through the integrated NVA solution. Use these solutions to inspect north-south, east-west, and internet-bound traffic.
 
|Partner | Integrated NVA Vendor | Configuration/How-to/Deployment guide|
|---|---|---|
|Fortinet Next-Generation Firewall (NGFW)| Contact Fortinet for preview access | |


## Basic use cases

### Any-to-any connectivity

You can deploy Integrated NVAs in Azure regions where your workloads reside. Integrated NVAs can provide SD-WAN connectivity between branch sites, on-premises environments, and Azure workloads, enabling communication across virtual networks and hybrid network environments.

:::image type="content" source="./media/about-network-virtual-appliance-in-virtualnetwork/connectivity.png" alt-text="Diagram of the Global transit architecture." lightbox="./media/about-network-virtual-appliance-in-virtualnetwork/connectivity.png":::

### Security provided by NVA firewalls

You can deploy integrated NVAs that provide both SD-WAN connectivity and Next-Generation Firewall capabilities. These solutions can connect branch sites, on-premises environments, and Azure workloads while also providing traffic inspection for north-south, east-west, and internet-bound traffic.

Partners that support both SD-WAN connectivity and security scenarios are identified as dual-role SD-WAN connectivity and security (Next-Generation Firewall) Network Virtual Appliances in the Partners section.

:::image type="content" source="./media/about-network-virtual-appliance-in-virtualnetwork/firewall-connectivity.png" alt-text="Diagram of the security architecture with third-party NVA." lightbox="./media/about-network-virtual-appliance-in-virtualnetwork/firewall-connectivity.png":::

## <a name="how"></a>How does it work?

Supported integrated NVA solutions are available through Azure Marketplace as managed applications. Customers can deploy supported solutions directly from Azure Marketplace.

:::image type="content" source="./media/about-network-virtual-appliance-in-virtualnetwork/high-level-process.png" alt-text="Diagram showing the summary of the process overview.":::

Each partner's NVA offering has a slightly different experience and functionality based on their deployment requirements.

### <a name="managed"></a>Managed application

All integrated NVA offerings that you can deploy into a virtual network have a **managed application** available in Azure Marketplace. By using managed applications, partners can:

* Build a custom deployment experience for their NVA.
* Provide a specialized Resource Manager template that allows them to create the NVA directly in a virtual network.
* Bill software licensing costs directly, or through Azure Marketplace.
* Expose custom properties and resource meters.

NVA partners might create different resources depending on their appliance deployment, configuration licensing, and management needs. When a customer creates an integrated NVA, like all managed applications, the deployment creates two resource groups in their subscription.

* **Customer resource group** - This group contains an application placeholder for the managed application. Partners can use this group to expose whatever customer properties they choose.
* **Managed resource group** - Customers can't configure or change resources in this resource group directly, as this is controlled by the publisher of the managed application. This resource group contains the **NetworkVirtualAppliances** resource.

:::image type="content" source="./media/about-network-virtual-appliance-in-virtualnetwork/managed-app.png" alt-text="Diagram of Managed Application resource groups.":::

### Managed resource group permissions

By default, all managed resource groups have a deny-all Microsoft Entra assignment. Deny-all assignments prevent you from calling write operations on any resources in the managed resource group, including Network Virtual Appliance resources.

However, partners might create exceptions for specific actions that you can perform on resources deployed in managed resource groups.

Permissions on resources in existing managed resource groups don't dynamically update as partners add new permitted actions. You need to manually refresh them.

To refresh permissions on the managed resource groups, use the [Refresh Permissions REST API](/rest/api/managedapplications/applications/refresh-permissions).

> [!NOTE]
> To properly apply new permissions, refresh permissions API must be called with an additional query parameter **targetVersion**. The value for targetVersion is provider-specific. Refer to your provider's documentation for the latest version number.

```http-interactive
POST https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Solutions/applications/{applicationName}/refreshPermissions?api-version=2019-07-01&targetVersion={targetVersion}
```

### <a name="units"></a>NVA Infrastructure Units

When you create an Integrated NVA, you must choose the number of NVA Infrastructure Units you want to deploy it with. An **NVA Infrastructure Unit** is a unit of aggregate bandwidth capacity for an Integrated NVA. An **NVA Infrastructure Unit** is similar to a VPN [Scale Unit](../virtual-wan/pricing-concepts.md#scale-unit) in terms of the way you think about capacity and sizing.

* NVA Infrastructure Units are a guideline for how much aggregate networking throughput the **virtual machine infrastructure** on which NVAs are deployed can support. One NVA Infrastructure Unit corresponds to 500 Mbps of aggregate throughput. This 500 Mbps number doesn't take into consideration differences between the software that runs on Network Virtual Appliances. Depending on the features turned on in the NVA or partner-specific software implementation, networking functions such as encryption/decryption, encapsulation/decapsulation, or deep packet inspection might be more intensive. This means you might see less throughput than the NVA infrastructure unit. For a mapping of Integrated NVA infrastructure units to expected throughputs, contact the vendor.
* Azure supports deployments ranging from 2-80 NVA Infrastructure Units for a given Integrated NVA deployment, but partners might choose which scale units they support. As such, you might not be able to deploy all possible scale unit configurations.

Integrated NVA are deployed to ensure you always are able to achieve at minimum the vendor-specific throughput numbers for a particular chosen scale unit. To achieve this, Integrated NVAs are overprovisioned with additional capacity in the form of multiple instances in a 'n+1' manner. This means that at any given time you might see aggregate throughput across the instances to be greater than the vendor-specific throughput numbers. This ensures if an instance is unhealthy, the remaining 'n' instance(s) can service customer traffic and provide the vendor-specific throughput for that scale unit.

If the total amount of traffic that passes through an NVA at a given time goes above the vendor-specific throughput numbers for the chosen scale unit, events that might cause an NVA instance to be unavailable including but not limited to routine Azure platform maintenance activities or software upgrades can result in service or connectivity disruption. To minimize service disruptions, choose the scale unit based on your peak traffic profile and vendor-specific throughput numbers for a particular scale unit as opposed to relying on best-case throughput numbers observed during testing.

### <a name="subnetspace"></a> Subnet sizing considerations

The following table shows the minimum subnet sizes supported for integrated NVA deployments. When selecting a subnet size, consider both current and future capacity requirements to ensure sufficient address space for growth. 

|Scale Unit|Minimum subnet size|Number of available IP addresses required in the subnet|Instances|
|---|---|---|---|
|2| /28|4|2|
|4| /28|4|2|
|10| /28|4|2|
|20| /28|4|2|
|30| /28|5|3|
|40| /28|5|3|
|40| /27|5|3|
|60| /27|6|4|
|80| /27|7|5|

#### <a name="ipconsumed" ></a> Consumed IP addresses

The number of IP addresses consumed by a single NVA deployment is calculated separately for the internal and external interfaces. Deploy only one NVA deployment per subnet.
The following table shows the number of NVA instances deployed for different scale units.

|Scale Unit| Instances|
|--|--|
|2-20|2|
|30-40|3|
|60|4|
|80|5|

**Internal Interface**

* For NVA deployments that are **not** compatible for [Internet Inbound](../virtual-wan/how-to-network-virtual-appliance-inbound.md), **1 IP address** is assigned to the Internal Load Balancer. **2 IP addresses** are consumed if the NVA deployments is compatible  for [Internet-Inbound](../virtual-wan/how-to-network-virtual-appliance-inbound.md). Reference [Internet-Inbound](../virtual-wan/how-to-network-virtual-appliance-inbound.md) for documentation on how to verify your NVA's compatability status.
* One IP address is consumed per NVA instance. This IP address is assigned to each NVAs internal NIC. You may add [additional IP configurations](../virtual-wan/how-to-network-virtual-appliance-add-ip-configurations.md) to the internal NIC. One additional IP configuration results in one additional private IP address consumed per NVA instance. 

**Example**: 

* 60 scale unit NVA (4 instances)
* Internet-inbound compatible
* 3 IP configurations on the internal interface.

In this example, 14 IP addresses are consumed in the internal subnet. 12 IP addresses are assigned to the internal interface. 2 additional IP addresses are consumed by the load balancer. 

**External Interface**

One IP address is consumed per NVA instance. This IP address is assigned to the external NIC as part of a private and public IP tuple. You can assign [additional IP configurations](../virtual-wan/how-to-network-virtual-appliance-add-ip-configurations.md)  to the external NIC to add additional private and public IP tuples. One additional IP configuration results in one additional IP address consumed per NVA instance. 

**Example**: 

* 60 scale unit NVA (4 instances)
* 2 IP configurations on the internal interface.

In this example, 8 IP addresses are consumed in the external subnet. 8 IP addresses are assigned to the internal interface. 

## <a name="configuration"></a>NVA configuration process

Partners provide an experience that configures the NVA automatically as part of the deployment process. After the deployment, use the NVA partner portal or management application for any additional configuration. You can't access the NVA directly for configuration.

## <a name="regions"></a>Supported regions

Integrated NVA is available in the following regions:

|Geopolitical region | Azure regions|
|---|---|
| North America| Canada Central, Canada East, Central US, East US, East US 2, South Central US, North Central US, West Central US, West US, West US 2, West US 3, Mexico Central  |
| South America | Brazil South, Brazil Southeast |
| Europe | France Central, France South, Germany North, Germany West Central, North Europe, Norway East, Norway West, Switzerland North, Switzerland West, UK South, UK West, West Europe, Sweden Central, Italy North, Spain Central, Poland Central, Sweden South, Belgium Central, Austria East |
| Middle East | UAE North, Qatar Central, Israel Central |
| Asia | East Asia, Japan East, Japan West, Korea Central, Korea South, Southeast Asia, Malaysia West |
| Australia | Australia South East, Australia East, Australia Central, Australia Central 2, New Zealand North|
| Africa | South Africa North, South Africa West |
| India | South India, West India, Central India |

## Next steps

To learn more about Azure Route Server, see the [What is Azure Route Server?](../route-server/overview.md) article.
