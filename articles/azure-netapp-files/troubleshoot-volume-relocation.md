---
title: Troubleshoot volume relocation in Azure NetApp Files
description: Describes the steps for troubleshooting volume relocation.
services: azure-netapp-files
author: netapp-manishc
ms.service: azure-netapp-files
ms.topic: troubleshooting
ms.date: 10/20/2026
ms.author: anfdocs
ms.custom: sfi-image-nochange

---

# Troubleshoot volume relocation in Azure NetApp Files

This article provides guidance for relocating Azure NetApp Files volumes when an error message indicates volume relocation is required. For volume relocation to another region, see [Relocate an Azure NetApp Files volume to another region](../azure-resource-manager/management/relocation/relocation-netapp.md?toc=/azure/azure-netapp-files/toc.json).

While performing volume operations, you might encounter an error that indicates a volume must be relocated. If this situation occurs, you need to create a support request to facilitate the relocation of the volume.

## Considerations

* Volume relocation causes downtime during relocation.
* As part of the relocation workflow, you need to define a new volume path (creationToken) for the relocated volume.

## Workflow

The volume relocate workflow is as follows:

1. You initiate a volume relocation support request.
1. Azure NetApp Files assesses the volume for a suitable relocation target.
1. You see a banner in the portal indicating that the volume is marked as relocatable and a **Relocate volume** action appears.
1. Select **Relocate volume**, and then provide the new volume path.
1. When the relocation finishes, two actions appear:
    * **Finalize volume relocation**
        * This action completes the process by removing the original volume.
        * Before finalizing, all clients should unmount the original volume and remount by using the new volume path.
    * **Revert volume relocation**
        * Select this option if you decide to cancel the relocation. The original volume remains unchanged and the relocated volume is deleted.

