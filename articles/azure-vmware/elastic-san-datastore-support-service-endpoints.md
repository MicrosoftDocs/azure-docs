---
title: Azure Elastic SAN datastore support on AVS using service endpoints
description: Azure Elastic SAN on AVS with using service endpoints
ms.topic: how-to
ms.service: azure-vmware
author: jobingeorge-microsoft
ms.author: jobingeorge
ms.date: 12/23/2026
# Customer intent: "As a cloud or storage administrator, I want to attach elastic SAN with an Azure VMware Solution private cloud using a service endpoint."
---

# Elastic SAN datastore support on Azure VMware Solution using service endpoints

>[!IMPORTANT]
> Service endpoint connectivity for Azure Elastic SAN datastores is supported across all Azure VMware Solution (AVS) Gen 2 regions for new datastores being attached to a private cloud.
> Service endpoints are the supported connectivity mechanism for creating new Elastic SAN datastores on AVS Gen 2. Private endpoint connectivity continues to be used for AVS Gen 1 private clouds.

Azure Elastic SAN is a cloud-native storage area network (SAN) solution that provides high-performance, cost-effective block storage for Azure workloads. When you integrate it with Azure VMware Solution (AVS), Elastic SAN can serve as an external datastore. By using this architecture, AVS customers can scale storage capacity independently from compute resources while maintaining enterprise-grade performance and reliability.

This document describes how Azure VMware Solution ESXi hosts connect to Elastic SAN datastores by using **Azure Virtual Network service endpoints**. This approach provides secure, optimized connectivity over the Azure backbone network without traversing the public internet.

## Private endpoint connectivity for AVS Gen 1

AVS Gen 1 private clouds use Azure Private Endpoints for Elastic SAN datastore connectivity. For AVS Gen 2 private clouds, new Elastic SAN datastores use service endpoint connectivity instead.

### Private Endpoint architecture

ESXi Host (vmk0) → Management VNet → Private Endpoint → Elastic SAN

A Private Endpoint creates a private IP address from your VNet's address space and maps it to the Elastic SAN resource, enabling private connectivity.

### Cost example

For a typical AVS environment with Elastic SAN:
- Storage throughput: 10 TB/month read + 10 TB/month write = 20 TB/month
- Private Endpoint cost: $7.30/month
- **Data processing cost: 20,000 GB × $0.01 = $200/month**
- **Total monthly cost: ~$207.30**

For high-performance workloads with 100 TB/month throughput:
- **Data processing cost: 100,000 GB × $0.01 = $1,000/month**

These costs increase linearly with storage I/O, making Private Endpoints expensive for high-throughput scenarios.

## Why use service endpoints for Elastic SAN on AVS?

**Azure Virtual Network service endpoints** extend your VNet private address space to Azure services over an optimized route through the Azure backbone network. For AVS and Elastic SAN integration, service endpoints provide:

## Key benefits

-  **Private connectivity**
    - Elastic SAN traffic remains on the Azure backbone.
    - No public internet exposure.
    - Private IP addressing throughout the path.
-  **Optimized routing**
    - Direct path from ESXi hosts to Elastic SAN.
    - Lower latency compared to internet routing.
    - Consistent network performance.
-  **Enhanced security**
    - Service-level firewall rules restrict access to specific VNets.
    - Network traffic never leaves Microsoft network.
    - Eliminates public endpoint exposure.
-  **Simplified network architecture**
    - No need for NAT Gateway or Azure Firewall for storage traffic.
    - Simplified routing configuration.
    - Reduced network complexity.
-  **No bandwidth charges**
    - Traffic between VNet and Elastic SAN incurs no egress costs.
    - Cost-effective for large storage workloads.
    - Predictable networking costs.

## Use Cases

Elastic SAN datastores on AVS are ideal for:

- **Capacity Expansion**: Add storage without adding ESXi hosts

- **Performance-Intensive Workloads**: High IOPS/throughput requirements

- **Test/Dev Environments**: Rapidly provision and deprovision storage

- **Disaster Recovery**: Cost-effective storage for DR replicas

- **Data Migration**: Temporary storage during cloud migrations

**Architecture Overview**

The integration architecture consists of:

-  **ESXi Hosts**: VMware hypervisors running on Azure Fleet hardware

-  **vmk1 Interface**: ESXi management kernel port attached to Management VNet

-  **Service endpoint**: `Microsoft.Storage` endpoint enabled on vmk1 subnet

-  **Elastic SAN**: Block storage service with iSCSI targets

-  **iSCSI Connection**: ESXi Software iSCSI initiator connects to Elastic SAN volumes

  > [!NOTE]
  > Service endpoint support for Elastic SAN is available for **Enterprise Train on Fleet (AVS Gen 2)** deployments only. Traditional AVS deployments continue to use Private Endpoints.

## Configure service endpoint connectivity for AVS Gen 2

AVS Gen 2 supports Elastic SAN datastore connectivity through Azure Virtual Network service endpoints. Connectivity is established through the ESXi vmk1 subnet in the customer's virtual network.

Customers must configure the required service endpoint on this subnet and allow access from the subnet to the Elastic SAN volume group before attaching the datastore.

### 2.1 Service endpoint Configuration

#### Configure the service endpoint on the customer virtual network

1. In the Azure portal, navigate to the customer virtual network associated with the AVS Gen 2 private cloud.
2. Navigate to **Subnets**.
3. Select the ESXi management vmk1 subnet (`esx-mgmt-vmk1-*`).
4. Under Service endpoints, add `Microsoft.Storage or Microsoft.Storage.Global`, as applicable.
   
    Add `Microsoft.Storage.Global` for new setups. If `Microsoft.Storage` is already configured, the two can't coexist on the same subnet. Elastic SAN [blocks iSCSI from subnets with a Storage service endpoint policy](/azure/storage/elastic-san/elastic-san-networking#storage-service-endpoint-limitations-with-elastic-san), even when the endpoint and Allow rule are correct.

5. Save the subnet configuration.

> [!IMPORTANT]
> For AVS Gen 2 Elastic SAN datastore connectivity, configure the service endpoint on the vmk1 subnet in the customer's virtual network, rather than the vmk0 subnet in the Microsoft-managed virtual network.

#### Enable public network access on Elastic SAN

Public network access must be set to Enabled on the Elastic SAN resource to use service endpoint connectivity.

For an existing Elastic SAN resource, update the public network access setting using Azure CLI or Azure PowerShell, as applicable.

Enabling public network access does not remove the need to configure the appropriate network access rules on the Elastic SAN volume group. Access through the service endpoint must be permitted for the relevant customer virtual network subnet.

### 2.2 Elastic SAN Firewall Configuration

#### Configure network access on the Elastic SAN volume group

1. In the Azure portal, navigate to the Elastic SAN resource.
2. Select the volume group containing the volume that will be attached as an AVS datastore.
3. Navigate to the network access settings for the volume group.
4. Add an Allow rule for the `esx-mgmt-vmk1-*` subnet in the customer virtual network.
5. Save the configuration before attaching the Elastic SAN volume as a datastore.

### 2.3 ESXi iSCSI Configuration

In AVS Gen 2, Elastic SAN datastore iSCSI connectivity uses the ESXi vmk1 subnet in the customer's virtual network. Traffic is routed to Elastic SAN through the configured service endpoint over the Azure backbone network.

### 2.4 Datastore API Changes

#### Attach an Elastic SAN volume as a datastore

Before attaching an Elastic SAN volume as a datastore to an AVS Gen 2 private cloud, complete the following steps:

1. Ensure public network access is enabled on the Elastic SAN resource.
2. Configure the `Microsoft.Storage` or `Microsoft.Storage.Global` service endpoint on the `esx-mgmt-vmk1-*` subnet in the customer virtual network.
3. Add the subnet as an Allow rule on the Elastic SAN volume group.
4. Attach the Elastic SAN volume as a datastore to the AVS cluster using the supported datastore attachment workflow.

### 2.5 Connectivity Path

**Key Differences**:

- **No Private Endpoint resource** needed
- **Hostname-based addressing** instead of private IP
- **DNS-based discovery** using Azure-provided hostnames
- **Zero data processing charges**

### 2.6 Fleet native

Service endpoint connectivity for new Elastic SAN datastores is available across all AVS Gen 2 regions.

Private endpoints are not supported for creating new Elastic SAN datastores on AVS Gen 2 private clouds.

### 2.7 Security Considerations

**No security degradation**:
- Traffic remains on Azure backbone (both approaches)
- No public internet exposure (both approaches)
- VNet-level access control (service endpoint firewall rules)
- Optional CHAP authentication for iSCSI
- TLS encryption for management API calls

**Service endpoint provides**:
- Simpler network topology (no Private Endpoint resources)
- Reduced operational overhead
- Same security posture as Private Endpoints

### 2.8 Limitations & Considerations

- **AVS Gen 2 Exclusive**: Service endpoint approach for Elastic SAN is:
    - **Default and only option** for AVS Gen 2 deployments
    - Service endpoints always available on vmk1 subnet in the customer's virtual network
    - No Private Endpoint creation required

- **Not Supported**:
    - Traditional AVS (stretched cluster model) - continues using existing approaches
    - Private Endpoint connectivity for Elastic SAN in AVS Gen 2
    - Private endpoints are not supported for creating new Elastic SAN datastores on AVS Gen 2 private clouds.

- **Technical Requirements**:
    - Elastic SAN firewall must allow Management VNet subnet (100.73.240.0/24)
    - Elastic SAN and AVS must be in same Azure region
    
- **Hostname Resolution**:
    - Elastic SAN hostname format: `<elasticsan-name>.z<zone>.blob.storage.azure.net`
    - Resolved via Azure Managed DNS in Management VNet
    - Returns Azure backbone IPs for optimal routing

- **Regional Requirements**:
    - Elastic SAN and AVS must be in same Azure region
    - Cross-region connectivity not supported via service endpoints
    - Service endpoint connectivity for new Elastic SAN datastores is available across all AVS Gen 2 regions.

## Add an Elastic SAN volume as a datastore

[Learn more](/azure/azure-vmware/configure-azure-elastic-san#attach-an-elastic-san-volume-as-a-datastore).

## Configure an Azure Storage service endpoint

To configure an Azure Storage service endpoint from the virtual network where access is required, you must have permission to the `Microsoft.Network/virtualNetworks/subnets/joinViaServiceEndpoint/action` [Azure resource provider operation](/azure/role-based-access-control/permissions/networking#microsoftnetwork) via a custom Azure role to configure a service endpoint. [Learn more](/azure/storage/elastic-san/elastic-san-configure-service-endpoints?tabs=azure-portal#configure-an-azure-storage-service-endpoint).
