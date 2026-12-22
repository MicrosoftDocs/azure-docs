---
title: Configure a cache origin volume for Azure NetApp Files
description: Learn how to configure an Azure NetApp Files volume as the authoritative origin for a FlexCache volume on an external NetApp ONTAP cluster.
services: azure-netapp-files
author: netapp-manishc
ms.service: azure-netapp-files
ms.topic: how-to
ms.date: 09/29/2026
ms.author: anfdocs
---
# Configure a cache origin volume for Azure NetApp Files (preview)

This article describes how to configure an Azure NetApp Files volume as the authoritative origin for a FlexCache volume on an external NetApp ONTAP cluster. The workflow enables the origin volume, creates the Azure resources that represent the external cluster and SVM, establishes cluster and SVM peering, and provides the information required to create the external FlexCache volume.

## Before you begin

* Obtain public-preview approval and register `ANFOriginVolumesExternal` and `ANFConnections` for the subscription.
* Create ExpressRoute or VPN connectivity from the external ONTAP cluster to the Azure NetApp Files delegated subnet.
* Allow bidirectional ICMP, TCP 11104, TCP 11105, and HTTPS between all external-cluster intercluster LIFs and all Azure NetApp Files intercluster endpoints.
* Store the cluster-peering passphrase as a secret in Azure Key Vault.
* Configure a user-assigned managed identity with GET permission scoped to the specific Key Vault secret.
* Confirm that the Azure NetApp Files volume is eligible to be enabled as a cache origin volume. See [Requirements and considerations for Azure NetApp Files cache origin volumes](cache-origin-requirements.md).

> [!NOTE]
> During public preview, you manage external resources through the REST API or beta SDK. Command-line tool support isn't available.

## Register the feature

Support for Azure NetApp Files cache origin volumes is currently in preview. Before using this feature, register the following features:

1.  Register the features:

    ```azurepowershell-interactive
    Register-AzProviderFeature -ProviderNamespace Microsoft.NetApp -FeatureName ANFOriginVolumesExternal
    Register-AzProviderFeature -ProviderNamespace Microsoft.NetApp -FeatureName ANFConnections
    ```

1. Check the status of the feature registration: 

    > [!NOTE]
    > The **RegistrationState** can stay in the `Registering` state for up to 60 minutes before changing to `Registered`. Wait until the status is `Registered` before continuing.

    ```azurepowershell-interactive
    Get-AzProviderFeature -ProviderNamespace Microsoft.NetApp -FeatureName ANFOriginVolumesExternal
    Get-AzProviderFeature -ProviderNamespace Microsoft.NetApp -FeatureName ANFConnections
    ```

Use [Azure CLI commands](/cli/azure/feature) `az feature register` and `az feature show` to register the feature and display the registration status.


## Enable a cache origin volume

Create an Azure NetApp Files volume or update an eligible existing volume by setting the origin volume property to `Enabled`. see [API documentation](/rest/api/netapp/).

```json
"geoNamespaceProperties": {
  "originVolume": "Enabled"
}
```

## Create an external cluster

Create an `ExternalCluster` resource to represent the external ONTAP cluster. Specify the external-cluster intercluster LIF IP addresses, the Key Vault secret configuration, and the managed identity used to retrieve the passphrase.

```http
PUT /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.NetApp/externalClusters/{externalClusterName}?api-version=2026-08-15-preview
```

Wait until `provisioningState` is `Succeeded` before continuing.

## Create an external SVM

Create an `ExternalSvm` resource under the `ExternalCluster` resource. Specify the ONTAP SVM name that hosts the external FlexCache volume.

```http
PUT /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.NetApp/externalClusters/{externalClusterName}/externalSvms/{externalSvmName}?api-version=2026-08-15-preview
```

## Create an external cache connection

Create one `ExternalCacheConnection` resource for each intended external FlexCache volume. Specify the cache origin volume resource ID, external cache name, external SVM resource ID, and the cluster-peering subnet resource ID.

```http
PUT /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.NetApp/externalCacheConnections/{externalCacheConnectionName}?api-version=2026-08-15-preview
```

## Complete cluster and SVM peering

### Accept cluster peering

Get the `ExternalCacheConnection` resource. When `setupStatus` is `ClusterPeerPending`, run the command returned in `setupInformation.command` on the external ONTAP cluster. Replace the IPspace placeholder with the IPspace that contains the external-cluster intercluster LIFs. Enter the passphrase stored in the configured Key Vault secret when prompted.

> [!IMPORTANT]
> Run the cluster-peer command within 10 minutes. If you reuse an existing cluster peer, the workflow doesn't return a cluster-peer acceptance command and `setupStatus` transitions to `VServerPeerRequired`.

### Accept SVM peering

Continue to get the `ExternalCacheConnection` resource. When `setupStatus` is `VServerPeerRequired`, run the command returned in `setupInformation.command` on the external ONTAP cluster. After the SVM peer is accepted, `setupStatus` transitions to `NoActionRequired` and `provisioningState` transitions to `Succeeded`.

> [!IMPORTANT]
> Run the SVM-peer acceptance command within 10 minutes.

## Create the external FlexCache volume

Get or list the `ExternalCache` resources under the external SVM. The `createCommand` property provides a minimal ONTAP CLI command containing the origin SVM and origin volume. Run the command on the external ONTAP cluster.

```
volume flexcache create -vserver <external-svm> -volume <cache-name> -origin-vserver <origin-svm> -origin-volume <origin-volume>
```

> [!NOTE]
> Specify `-aggr-list` and `-size` to control the aggregates and cache size. If you don't specify a size, the cache size is 10% of the origin volume size.

## Verify the cache connection

| Property | Expected value |
| --- | --- |
| `ExternalCache` `state` | `online` |
| `ExternalCache` `connectionStatus` | `Connected` |

For more information, see [Monitor Azure NetApp Files cache origin volumes](monitor-cache-origin-volumes.md).

## Delete the cache connection

1. Delete the external FlexCache volume on the external ONTAP cluster.
1. Wait until the corresponding `ExternalCache` resource reports `connectionStatus` as `Pending`. The transition should occur within five minutes.
1. Delete the `ExternalCacheConnection` resource.
1. Delete the `ExternalSvm` resource if you no longer need it.
1. Delete the `ExternalCluster` resource if you no longer need it.

## Next steps

* [Requirements and considerations for Azure NetApp Files cache origin volumes](cache-origin-requirements.md)
* [Understand Azure NetApp Files cache origin volumes](cache-origin-volumes.md)
* [Monitor Azure NetApp Files cache origin volumes](monitor-cache-origin-volumes.md)
* [Troubleshoot Azure NetApp Files cache origin volumes](troubleshoot-cache-origin-volumes.md)
