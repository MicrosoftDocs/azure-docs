---
title: Requirements and considerations for Azure NetApp Files cache origin volumes
description: Understand the requirements and considerations for Azure NetApp Files cache origin volumes.
services: azure-netapp-files
author: netapp-manishc
ms.service: azure-netapp-files
ms.topic: concept-article
ms.date: 09/29/2026
ms.author: anfdocs
---
# Requirements and considerations for Azure NetApp Files cache origin volumes (preview)

Before you [configure cache origin volumes](configure-cache-origin-volume.md), make sure that you understand the requirements and considerations for the feature.

>[!NOTE]
> **Preview API compatibility:** API names and properties for cache origin volumes are currently in preview and might change before general availability (GA). Such modifications might introduce breaking changes that require updates to scripts, templates, or other integrations.  

## Requirements and considerations

* Cache origin volumes are available through public preview. 
* Register `ANFOriginVolumesExternal` and `ANFConnections` for the subscription.
* Cache origin volume external resources are supported through REST API and beta SDK version `2026-08-15-preview` during public preview. Command-line tool isn't available during public preview.
* Enable application volume group volumes as cache origin volumes by updating the volumes after creation.
* You can't enable short-term clones as cache origin volumes.
* You can't enable volumes that are Azure VMware Solution datastores as cache origin volumes.
* A cache origin volume supports up to 10 external FlexCache volumes.
* Only one subscription can use an `ExternalCluster` resource.
* If a cache origin volume is a replication target, quiesce replication before creating an external FlexCache volume.
* Cluster peer relationships that span subscriptions aren't supported for public preview.
* Cache origin volume pool change isn't supported for public preview when there is an ExternalCacheConnection resource using that volume's resource ID. If a pool change is required, delete all ExternalCacheConnection resources using that volume, execute the pool change, then recreate the ExternalCacheConnections.

### Networking considerations

* Create ExpressRoute or VPN resources to provide connectivity from the external ONTAP cluster to the Azure NetApp Files delegated subnet.
* Allow bidirectional ICMP, TCP 11104, TCP 11105, and HTTPS.
* Provide network connectivity from all intercluster LIFs on the external cache cluster to all intercluster LIFs on the Azure NetApp Files endpoint.
* The subnet used for cluster peering can be the same subnet used for the cache origin volume.
* If you use a separate subnet, it must be in a different virtual network from the cache origin volume virtual network and delegated to `Microsoft.NetApp`.
* If you reuse an existing cluster peer, use the same cluster-peering subnet.

### Security considerations

* Store the cluster peering passphrase in Azure Key Vault.
* Use a managed identity to retrieve the passphrase from Key Vault.
* Grant the managed identity `GET` permission to the specific secret, rather than to the entire vault, to follow the principle of least privilege.
* Create external FlexCache volumes by using ONTAP CLI or ONTAP API. ONTAP System Manager is restricted for this workflow and displays "Cross-cluster access is restricted."

### Encryption considerations

* Azure NetApp Files cache origin volumes are encrypted.
* The external cluster should have encryption enabled for FlexCache volume creation.
* If encryption isn't available, use `-override-encryption=true` when you create the external FlexCache volume.

### Large-file considerations

* If the external FlexCache volume requires file sizes larger than 16 TB, use the ONTAP `volume modify` command to set `-is-large-size-enabled` to `true`.
* If the cache origin volume is a large volume, large-file support isn't currently supported on the external FlexCache volume.

### Billing considerations

Using the cache origin volume feature doesn't inherently incur additional Azure NetApp Files charges.

### Known issue

`Volume must be relocated before it can be used as a cache origin volume.`

This error indicates that the volume must be relocated before it can be enabled as a cache origin volume. For more information, see [Troubleshoot volume relocation in Azure NetApp Files](troubleshoot-volume-relocation.md)

## Next steps

* [Configure a cache origin volume for Azure NetApp Files](configure-cache-origin-volume.md)
* [Understand Azure NetApp Files cache origin volumes](cache-origin-volumes.md)
