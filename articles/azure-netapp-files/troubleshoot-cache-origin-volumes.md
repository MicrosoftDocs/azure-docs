---
title: Troubleshoot Azure NetApp Files cache origin volumes
description: Learn how to troubleshoot common setup, peering, eligibility, encryption, and connection issues for Azure NetApp Files cache origin volumes and external FlexCache volumes.
services: azure-netapp-files
author: netapp-manishc
ms.service: azure-netapp-files
ms.topic: troubleshooting
ms.date: 09/29/2026
ms.author: anfdocs
---
# Troubleshoot Azure NetApp Files cache origin volumes (preview)

This article describes how to troubleshoot common setup, peering, eligibility, encryption, and connection issues for Azure NetApp Files cache origin volumes and external FlexCache volumes.

## Before you begin

Collect the following information before you troubleshoot the configuration:

* The `ExternalCluster`, `ExternalSvm`, and `ExternalCacheConnection` resource names.
* The `provisioningState` and `setupInformation` values from the `ExternalCacheConnection` resource.
* The `state` and `connectionStatus` values from the `ExternalCache` resource.
* The output of `cluster peer show`, `vserver peer show`, and `volume flexcache show` from the external ONTAP cluster.
* The external-cluster intercluster LIF addresses and the cluster-peering subnet resource ID.

## Feature registration remains pending

After initial registration, the product team must approve the public-preview feature registration.

1. Verify that `ANFOriginVolumesExternal` and `ANFConnections` are registered for the subscription.
1. Inform your account team that feature registration is complete.
1. Wait for the product team to approve the public-preview access request before creating cache origin resources.

## External cache connection remains at ClusterPeerPending

`ClusterPeerPending` indicates that cluster peering is waiting for acceptance on the external ONTAP cluster.

1. Get the `ExternalCacheConnection` resource and retrieve `setupInformation.command`.
1. Replace the IPspace placeholder with the IPspace that contains the external-cluster intercluster LIFs.
1. Run the command on the external ONTAP cluster within 10 minutes.
1. Enter the passphrase stored in the configured Azure Key Vault secret.
1. Run `cluster peer show` on the external cluster to verify the peer relationship.

> [!NOTE]
> If you reuse an existing cluster peer, the process doesn't generate a cluster-peer command and `setupStatus` transitions to `VServerPeerRequired`.

For more information, see [Troubleshoot peering errors for Azure NetApp Files](troubleshoot-peering.md).

## External cache connection remains at VServerPeerRequired

`VServerPeerRequired` indicates that SVM peering is waiting for acceptance on the external ONTAP cluster.

1. Get the `ExternalCacheConnection` resource and retrieve `setupInformation.command`.
1. Run the returned `vserver peer accept` command on the external ONTAP cluster within 10 minutes.
1. Run `vserver peer show` and confirm that the relationship changes from `pending` to `peered`.
1. Get the `ExternalCacheConnection` resource and confirm that `setupStatus` is `NoActionRequired` and `provisioningState` is `Succeeded`.

For more information, see [Troubleshoot peering errors for Azure NetApp Files](troubleshoot-peering.md). 

## External cache connection status is Pending

A `Pending` connection status indicates that the external FlexCache volume isn't created or that a previously created cache volume is deleted.

1. Get or list the `ExternalCache` resources under the external SVM.
1. Review the `createCommand` property for the intended external cache.
1. Create the FlexCache volume on the external ONTAP cluster by using ONTAP CLI or ONTAP API.
1. Get the `ExternalCache` resource again and verify that `state` is `online` and `connectionStatus` is `Connected`.

## External cache is disconnected or in an error state

* If `connectionStatus` is `Unknown`, get the resource again because `Unknown` is a transient state that resolves to `Connected` or `Disconnected`.
* Run `cluster peer show` on the external ONTAP cluster. If the cluster peer status is `Error`, use the command output to review the ONTAP error details.
* Run `vserver peer show` on the external ONTAP cluster. If the SVM peer status is `Error`, use the command output to review the ONTAP error details.
* Verify ExpressRoute or VPN connectivity from the external ONTAP cluster to the Azure NetApp Files delegated subnet.
* Verify bidirectional ICMP, TCP 11104, TCP 11105, and HTTPS connectivity between all external intercluster LIFs and Azure NetApp Files intercluster endpoints.

## System Manager displays Cross-cluster access is restricted

ONTAP System Manager is restricted from creating the external FlexCache volume for this workflow. Create the external FlexCache volume by using ONTAP CLI or ONTAP API.

## External FlexCache volume creation fails because of encryption

Azure NetApp Files cache origin volumes are encrypted. The external cluster should have encryption enabled for FlexCache volume creation.

* Enable encryption on the external ONTAP cluster.
* If encryption isn't available, use `-override-encryption=true` when creating the external FlexCache volume.

## Cache origin volume must be relocated

`Volume must be relocated before it can be used as a cache origin volume.`

This error indicates that the Azure NetApp Files volume isn't eligible on its current underlying infrastructure. Relocate the volume by using the process provided by the public-preview program, and then enable the volume as a cache origin volume again. For more information, see [Troubleshoot volume relocation in Azure NetApp Files](troubleshoot-volume-relocation.md).

## External FlexCache volume creation fails for a replication target

If the cache origin volume is a replication target, quiesce replication before creating the external FlexCache volume.

## Files larger than 16 TB are required

Modify the external FlexCache volume by using the ONTAP `volume modify` command and set `-is-large-size-enabled` to `true`.

> [!NOTE]
> If the cache origin volume is a large volume, large-file support isn't currently supported on the external FlexCache volume during public preview.

## Next steps

* [Monitor Azure NetApp Files cache origin volumes and external cache connections](monitor-cache-origin-volumes.md)
* [Requirements and considerations for Azure NetApp Files cache origin volumes](cache-origin-requirements.md)
* [Configure a cache origin volume for Azure NetApp Files](configure-cache-origin-volume.md)


