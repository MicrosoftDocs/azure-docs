---
title: Monitor Azure NetApp Files cache origin volumes and external cache connections
description: Learn how to monitor the setup and connection states of Azure NetApp Files cache origin volumes, external cache connections, and external FlexCache volumes.
services: azure-netapp-files
author: netapp-manishc
ms.service: azure-netapp-files
ms.topic: how-to
ms.date: 09/29/2026
ms.author: anfdocs
---
# Monitor Azure NetApp Files cache origin volumes and external cache connections (preview)

This article describes how to monitor the setup and connection states of Azure NetApp Files cache origin volumes, external cache connections, and external FlexCache volumes. Use the resource states to determine whether peering is waiting for an action, setup is complete, or an external cache is connected to its Azure NetApp Files origin volume.

## Before you begin

* Create or enable an eligible Azure NetApp Files cache origin volume.
* Create the `ExternalCluster` and `ExternalSvm` resources.
* Create an `ExternalCacheConnection` resource for the intended external FlexCache volume.
* Use REST API version `2026-07-15-preview` to get the external resources during public preview.

For setup steps, see [Configure a cache origin volume for Azure NetApp Files](configure-cache-origin-volume.md).

## Monitor external cache connection setup

Get the `ExternalCacheConnection` resource and review `setupInformation`. The `setupStatus` value identifies the current step, `statusInformation` provides additional information, and `command` provides the ONTAP CLI command when an action is required.

```http
GET /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.NetApp/externalCacheConnections/{externalCacheConnectionName}?api-version=2026-08-15-preview
```

| `setupStatus` | Description | Action |
| --- | --- | --- |
| `ClusterPeerPending` | The cluster-peering request is waiting for acceptance on the external ONTAP cluster. | Run `setupInformation.command` on the external cluster within 10 minutes and enter the passphrase stored in Azure Key Vault. |
| `VServerPeerRequired` | The SVM-peering request is waiting for acceptance on the external ONTAP cluster. | Run the returned `vserver peer accept` command on the external cluster within 10 minutes. |
| `NoActionRequired` | The connection setup is complete. | Verify that `provisioningState` is `Succeeded` and create or verify the external FlexCache volume. |

## Monitor provisioning state

The `provisioningState` property reports the Azure lifecycle state of the `ExternalCluster`, `ExternalSvm`, and `ExternalCacheConnection` resources.

| `provisioningState` | Description |
| --- | --- |
| `Accepted` | The resource request is accepted. |
| `Creating` | The resource is being created. |
| `Patching` | The resource is being patched. |
| `Updating` | The resource is being updated. |
| `Deleting` | The resource is being deleted. |
| `Moving` | The resource is being moved. |
| `Failed` | The resource operation failed. |
| `Succeeded` | The resource operation succeeded. |

## Monitor external cache state

Get or list the `ExternalCache` resources under the `ExternalSvm` resource. The `state` property reports the state of the remote FlexCache volume.

```http
GET /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.NetApp/externalClusters/{externalClusterName}/externalSvms/{externalSvmName}/externalCaches?api-version=2026-08-15-preview
```

| `state` | Description |
| --- | --- |
| `error` | The remote cache volume is in an error state. |
| `mixed` | The remote cache volume is in a mixed state. |
| `offline` | The remote cache volume is offline. |
| `online` | The remote cache volume is online. |
| `pending` | The remote cache volume is in a pending state. |
| `unsupported` | A cache is discovered on the external ONTAP cluster, but no corresponding ExternalCacheConnection resource exists. |

## Monitor external cache connection status

The `connectionStatus` property shows the relationship between the discovered external cache and its `ExternalCacheConnection` resource.

| `connectionStatus` | Description |
| --- | --- |
| `Pending` | The cache connection is pending. This value is reported when the external FlexCache volume isn't created or is deleted. |
| `Connected` | The external cache is connected. |
| `Disconnected` | The external cache is disconnected. |
| `Unknown` | The cache is in a transient state that resolves to `Connected` or `Disconnected`. |
| `Unsupported` | A cache is discovered on the external ONTAP cluster, but no corresponding `ExternalCacheConnection` resource exists. |

## Verify a healthy cache connection

A completed and connected configuration reports the following values:

| Resource or property | Expected value |
| --- | --- |
| `ExternalCluster` `provisioningState` | `Succeeded` |
| `ExternalSvm` `provisioningState` | `Succeeded` |
| `ExternalCacheConnection` `provisioningState` | `Succeeded` |
| `ExternalCacheConnection` `setupStatus` | `NoActionRequired` |
| Cluster peer status | `Active` |
| SVM peer status | `Active` |
| `ExternalCache` `state` | `online` |
| `ExternalCache` `connectionStatus` | `Connected` |

## Next steps

* [Troubleshoot Azure NetApp Files cache origin volumes](troubleshoot-cache-origin-volumes.md)
* [Configure a cache origin volume for Azure NetApp Files](configure-cache-origin-volume.md)
* [Requirements and considerations for Azure NetApp Files cache origin volumes](cache-origin-requirements.md)
