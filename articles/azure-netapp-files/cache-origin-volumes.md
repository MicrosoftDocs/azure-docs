---
title: Understand Azure NetApp Files cache origin volumes
description: Learn how Azure NetApp Files cache origin volumes provide the authoritative dataset for FlexCache volumes on an external NetApp ONTAP cluster.
services: azure-netapp-files
author: netapp-manishc
ms.service: azure-netapp-files
ms.topic: concept-article
ms.date: 09/29/2026
ms.author: anfdocs
ms.custom: references_regions
---
# Understand Azure NetApp Files cache origin volumes (preview)

Azure NetApp Files cache origin volumes enable you to use an Azure NetApp Files volume as the authoritative source for FlexCache volumes on an external NetApp ONTAP cluster. Caching active ("hot") data closer to users and applications can improve data access over WAN connections while the authoritative dataset remains in Azure NetApp Files.

## What are cache origin volumes

A cache origin volume is an Azure NetApp Files volume that provides the authoritative dataset for one or more external FlexCache volumes. The external cache volumes can reside on an ONTAP cluster outside Azure NetApp Files, including an on-premises ONTAP environment. The cache volumes store actively accessed data while maintaining a relationship with the Azure NetApp Files origin volume.

This deployment model reverses the [Azure NetApp Files cache volume](cache-volumes.md) model. With cache volumes, the cache resides in Azure NetApp Files and the origin resides on an external ONTAP system. With cache origin volumes, the origin resides in Azure NetApp Files and the FlexCache volumes reside on the external ONTAP system.

## Why cache origin volumes matter

Organizations can keep a single authoritative dataset in Azure NetApp Files while providing cached access from external ONTAP environments. Frequently accessed data can be served from a cache near the users or applications that need it, reducing repeated access across the hybrid network path.

## Key benefits and use cases

* **Hybrid access to cloud-resident data:** External ONTAP environments can cache frequently accessed data from an Azure NetApp Files origin volume, supporting workloads that span Azure and on-premises locations.
* **Single authoritative dataset:** The authoritative copy remains on the Azure NetApp Files origin volume while external FlexCache volumes provide cached access to active data.
* **Reduced WAN data access:** After requested data is available in the external cache, subsequent access can be served by the cache rather than repeatedly retrieving the same data from Azure.
* **Distributed workload access:** A cache origin volume can support up to 10 external FlexCache volumes during the public preview, enabling multiple external cache relationships for the same Azure NetApp Files dataset.

## Seamless integration

The cache origin workflow uses Azure resources to represent the external ONTAP cluster, external SVM, external cache connection, cluster peer, SVM peer, and discovered external cache. The actual external FlexCache volume is created on the external ONTAP cluster by using ONTAP CLI or ONTAP API.

| Resource | Description |
| --- | --- |
| Cache origin volume | The Azure NetApp Files volume that contains the authoritative dataset. |
| External cluster | The Azure resource that represents the external ONTAP cluster. |
| External SVM | The Azure resource that represents the external ONTAP SVM that hosts the cache volume. |
| External cache connection | The Azure resource that connects the Azure NetApp Files origin volume with an intended external cache. |
| External cache | A read-only Azure proxy resource representing the discovered external FlexCache volume. |

## Supported regions

Cache origin volumes are supported in the following regions:

* Australia Central
* Australia Central 2
* Australia East
* Australia Southeast
* Brazil South
* Brazil Southeast
* Canada Central
* Canada East
* Central India
* Central US
* East Asia
* East US
* East US 2
* France Central
* Germany West Central
* Israel Central
* Italy North
* Japan East
* Japan West
* Korea Central
* Korea South
* Malaysia West
* New Zealand North
* North Central US
* North Europe
* Norway East
* Qatar Central
* South Africa North
* South Central US
* Southeast Asia
* Spain Central
* Sweden Central
* Switzerland North
* Switzerland West
* UAE North
* UK South
* UK West
* US Gov Arizona
* US Gov Texas
* US Gov Virginia
* West Europe
* West US
* West US 2
* West US 3

## Next steps

* [Requirements and considerations for Azure NetApp Files cache origin volumes](cache-origin-requirements.md)
* [Configure a cache origin volume for Azure NetApp Files](configure-cache-origin-volume.md)
