---
title: Requirements and considerations for Azure NetApp Files application volume group for SAP HANA
description: Describes the requirements and considerations you need to be aware of before using Azure NetApp Files application volume group for SAP HANA.
services: azure-netapp-files
author: b-hchen
ms.service: azure-netapp-files
ms.topic: concept-article
ms.date: 11/05/2025
ms.author: anfdocs
# Customer intent: As a cloud architect, I want to understand the requirements and best practices for deploying an application volume group for SAP HANA, so that I can ensure optimal performance and reliability of my SAP HANA setup on Azure.
---
# Requirements and considerations for application volume group for SAP HANA 

This article describes the requirements and considerations you need to be aware of before using Azure NetApp Files application volume group (AVG) for SAP HANA.

## Requirements and considerations

* You need to use the [manual QoS capacity pool](manage-manual-qos-capacity-pool.md) functionality.  
* Volume names created through application volume group must be unique across your Azure subscription.
* Application volume group for SAP HANA uses [availability zone volume placement](replication.md#availability-zones) as the default and recommended placement method. Select the same availability zone for the Azure NetApp Files volumes as the SAP HANA database servers.

    Availability zone volume placement provides the placement required for SAP HANA workloads to meet the applicable performance KPIs while simplifying deployment. It eliminates the need to create and manage proximity placement groups (PPGs), availability set pinning, and the associated VM-pinning workflow.

    For specific customer requirements where proximity placement is required, you can still use a PPG. PPG-based deployment is a specialized deployment option that requires manual intervention, rather than the standard, fully automated SAP HANA deployment method. For more information, see [Volume placement for SAP HANA](#volume-placement-for-sap-hana).
* You must complete your sizing and SAP HANA system architecture, including the following areas: 
    * SAP ID (SID)
    * Memory
    * Single-host or multiple-host SAP HANA
    * Determine whether you want to use HANA System Replication (HSR).
        HSR enables SAP HANA databases to synchronously or asynchronously replicate from a primary SAP HANA system to a secondary SAP HANA system. 
    * The expected change rate for the data volume (in case you're using snapshots for backup purposes)
* You must create a virtual network (VNet) and delegated subnet to map the Azure NetApp Files IP addresses.

    It's recommended that you lay out the VNet and delegated subnet at design time. 

    Application volume group for SAP HANA creates multiple IP addresses, up to six IP addresses for larger-sized estates. Ensure that the delegated subnet has sufficient free IP addresses. Consider using a delegated subnet with a minimum of 251 IP addresses with a subnet size of /24. See [Considerations about delegating a subnet to Azure NetApp Files](azure-netapp-files-delegate-subnet.md#considerations).

>[!IMPORTANT]
>The use of application volume group for SAP HANA for applications other than SAP HANA is not supported. Reach out to your Azure NetApp Files specialist for guidance on using Azure NetApp Files multi-volume layouts with other database applications.

## Volume placement for SAP HANA

For SAP HANA application volume groups, use availability zone volume placement by default. Deploy the Azure NetApp Files volumes in the same availability zone as the SAP HANA database servers. This approach provides the required proximity and SAP HANA performance characteristics without the additional complexity of PPG creation and VM or availability set pinning.

Use a PPG when specific customer deployment requirements call for it. PPG-based placement introduces extra deployment and lifecycle considerations. Use it only when the customer scenario specifically requires it.

## Next steps

* To use a zonal placement for your database volumes, see [Configuring Azure NetApp Files (ANF) Application Volume Group (AVG) for zonal SAP HANA deployment](https://techcommunity.microsoft.com/t5/running-sap-applications-on-the/configuring-azure-netapp-files-anf-application-volume-group-avg/ba-p/3943801)
* [Understand Azure NetApp Files application volume group for SAP HANA](application-volume-group-introduction.md)
* [Deploy the first SAP HANA host using application volume group for SAP HANA](application-volume-group-deploy-first-host.md)
* [Add hosts to a multiple-host SAP HANA system using application volume group for SAP HANA](application-volume-group-add-hosts.md)
* [Add volumes for an SAP HANA system as a secondary database in HSR](application-volume-group-add-volume-secondary.md)
* [Add volumes for an SAP HANA system as a DR system using cross-region replication](application-volume-group-disaster-recovery.md)
* [Manage volumes in an application volume group](application-volume-group-manage-volumes.md)
* [Delete an application volume group](application-volume-group-delete.md)
* [Application volume group FAQs](faq-application-volume-group.md)
* [Troubleshoot application volume group errors](troubleshoot-application-volume-groups.md)
