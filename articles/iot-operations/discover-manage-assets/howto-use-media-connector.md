---
title: Configure the media connector for Azure IoT Operations
description: Configure assets and devices in Azure IoT Operations to capture snapshots and video clips from media sources such as IP cameras.
author: yujinkim-msft
ms.author: yujinkim
ms.service: azure-iot-operations
ms.subservice: azure-akri
ms.topic: how-to
ms.date: 10/27/2026
ai-usage: ai-assisted

#CustomerIntent: As an industrial edge IT or operations user, I want to configure my Azure IoT Operations environment so that I can access snapshots and videos from a media source such as an IP video camera.
ms.custom:
 - sfi-ropc-nochange
---

# Configure the media connector

In Azure IoT Operations, the media connector enables access to media from media sources such as cameras.

[!INCLUDE [iot-operations-asset-definition](../includes/iot-operations-asset-definition.md)]

[!INCLUDE [iot-operations-device-definition](../includes/iot-operations-device-definition.md)]

The following table summarizes the features the media connector supports:

| Feature | Supported | Notes |
|---------|:---------:|-------|
| Username/password authentication | Yes | For RTSPS endpoints |
| X.509 user certificates | No | |
| Anonymous access | Yes | For testing purposes |
| Southbound certificate trust list | Yes | For media source TLS certificate validation |
| OpenTelemetry integration | Yes | |
| Northbound username/password authentication | Yes | For RTSPS endpoints |
| Northbound anonymous access | Yes | For RTSP and RTSPS endpoints |
| Northbound certificate trust list | Yes | For RTSPS endpoint TLS certificate validation |
| Snapshot to MQTT | Yes | Publish image snapshots to MQTT topics |
| Clip to file system | Yes | Save video clips to local storage |
| Snapshot to file system | Yes | Save image snapshots to local storage |
| Stream to RTSP/RTSPS | Yes | Proxy live video streams to an RTSP or RTSPS endpoint |

For each configured stream, the connector for media:

1. Opens a connection to the stream from the media source.
1. Generates clips, captures snapshots, or proxies the stream as specified in the stream configuration.
1. Sends the media to the specified destination.

This article explains how to use the media connector to perform tasks such as:

- Define the devices that connect media sources to your Azure IoT Operations instance.
- Add assets, and define their streams for capturing media from the media source.
- Send an image snapshot to the MQTT broker.
- Save a video clip to Azure storage.

For storage roots, persistent volumes, retention, and capacity planning, see [Configure storage and retention for the media connector](howto-configure-media-connector-storage.md).

To query recorded media, extract clips around an event, or copy finished files to cloud ingest, see [Use media connector mRPC management actions](howto-use-media-connector-actions.md).

## Prerequisites

[!INCLUDE [prereq-deployed-instance](../includes/prereq-deployed-instance.md)]

[!INCLUDE [prereq-azure-cli](../includes/prereq-azure-cli.md)]

[!INCLUDE [iot-operations-entra-id-setup](../includes/iot-operations-entra-id-setup.md)]

A camera connected to your network and accessible from your Azure IoT Operations cluster. The camera must support the Real Time Streaming Protocol for video streaming. You also need the camera's username and password to authenticate with it.

## Media source types

The media connector can connect to various sources, including:

| Media source | Example URLs | Notes |
|--------------| ---------------|-------|
| IP camera | `rtsp://192.168.178.45:554/stream1` | RTSP endpoint to stream video. An IP camera might also expose a standard ONVIF control interface. |
| Media server | `rtsp://192.168.178.45:554/stream1` | RTSP endpoint to stream video. A media server might also expose other endpoints. |

## Stream configuration

The `streamconfigurations` of an asset describe how to process the stream received from an inbound endpoint of type `Microsoft.Media`.

### Task types

The media connector supports the following `streamconfiguration` task types:

| Task type | Description |
|-----------|-------------|
| snapshot-to-mqtt | Captures a snapshot from a media source and publishes it to an MQTT topic. |
| snapshot-to-fs | Saves a snapshot from a media source to the container file system. |
| clip-to-fs | Saves a video or audio clip from a media source to the container file system. |
| stream-to-rtsp | Proxies a live video stream from a media source to RTSP endpoints. |
| stream-to-rtsps | Proxies a live video stream from a media source to RTSPS endpoints. |

Each task type supports different configuration properties in the `streamconfiguration`:

| Property                  | Type    | Allowed values                  | Default | snapshot-to-mqtt | snapshot-to-fs | clip-to-fs | stream-to-rtsp | stream-to-rtsps |
| ------------------------- | ------- | ------------------------------- | ------- | ---------------- | -------------- | ---------- | -------------- | --------------- |
| autostart                 | boolean | true, false                     | true    | yes              | yes            | yes        | yes            | yes             |
| format                    | string  | png, bmp, jpg, jpeg, tif, tiff  | jpeg    | yes              | no             | no         | no             | no              |
| format                    | string  | png, bmp, jpg, jpeg, tif, tiff  | png     | no               | yes            | no         | no             | no              |
| snapshotsPerSecond        | number  | 0-60.0                          | 1       | yes              | yes            | no         | no             | no              |
| format                    | string  | mp4, avi, mkv, m2ts, mjpeg, mpeg, flv, wav | mkv     | no               | no             | yes        | no             | no              |
| duration                  | integer | 1-3600                          | 60      | no               | no             | yes        | no             | no              |
| mediaServerUsernameRef    | string  | N/A                             | ""      | no               | no             | no         | yes            | yes             |
| mediaServerPasswordRef    | string  | N/A                             | ""      | no               | no             | no         | yes            | yes             |
| mediaServerCertificateRef | string  | N/A                             | ""      | no               | no             | no         | no             | yes             |

## Northbound destinations

The media connector's output destination depends on the `streamconfiguration` task type. Configure the destination in the asset's `streamconfiguration`:

- **`snapshot-to-mqtt`**: Use a destination of type `mqtt` to specify the MQTT topic.
- **`snapshot-to-fs` and `clip-to-fs`**: Use a destination of type `storage`. Set a nonempty `path` to a relative path for the local recording buffer, or to an absolute path under a configured storage root. See [Filesystem destination paths](#filesystem-destination-paths).
- **`stream-to-rtsp` and `stream-to-rtsps`**: Set the `path` field to the endpoint address of the northbound media server that you want to proxy the source stream into.

### Filesystem destination paths

For filesystem tasks, the configured path is a prefix, not the final stream directory. The connector appends device, inbound endpoint, asset, and stream identity components:

```text
Local or local shared:
{root}/{path}/{device}/{inboundEndpoint}/{asset}/{stream}

Cloud ingest:
{cloudIngestPath}/{cluster}/{extension}/{path}/{device}/{inboundEndpoint}/{asset}/{stream}
```

In this layout, `{path}` is the destination prefix relative to the selected storage root.

| Configured `path` | Result |
| --- | --- |
| Relative, such as `recordings` | Local buffer under `/tmp/local-storage/recordings`, followed by identity components |
| Absolute under `/tmp/local-storage` | Local buffer at the specified prefix, followed by identity components |
| Absolute under `localSharedPath`, such as `/local-shared/archive` | Local shared storage at the specified prefix, followed by identity components |
| Absolute under `cloudIngestPath`, such as `/data/ingestSubDir/clips` | Cloud-ingest root, cluster and extension identities, destination prefix, then device, endpoint, asset, and stream identities |
| Any other absolute path | Configuration error; the task doesn't start |

The IT administrator must configure `localSharedPath` or `cloudIngestPath` before you use that tier. Mounting a PVC alone doesn't enable it. Don't use `..` to escape a storage root, an arbitrary path under `/tmp`, or the private staging directory `/tmp/media-connector`.

A filesystem task must resolve to one effective Storage destination. A nonempty stream destination list overrides the asset's `defaultStreamsDestinations`; an empty list inherits the defaults. Always provide a nonempty path, either on the stream or through the asset default. Omitted and empty paths aren't supported.

> [!IMPORTANT]
> Local snapshots and clips are retained for only 10 minutes by default, even when `/tmp/local-storage` is backed by a PVC. Local shared snapshots and clips default to 30 days. Cloud-ingest lifetime is controlled by the storage provider after publication. Coordinate retention with your IT administrator before relying on stored history. See [Configure retention and cleanup](howto-configure-media-connector-storage.md#configure-retention-and-cleanup).

Final files use timestamp-based names such as `clip_20261009-143000-000000000Z_60s.mkv`. Readers must ignore `temp_` files and handle final files disappearing during retention or cloud ingest. Mount connector-managed media read-only in ordinary consumer pods.

### Northbound RTSPS endpoint validation and user authentication

The connector supports username and password authentication when it connects to the southbound media source. 

Follow the steps in [Manage secrets for your Azure IoT Operations deployment](../secure-iot-ops/howto-manage-secrets.md) to add secrets for username and password in Azure Key Vault, project them into Kubernetes cluster, and reference them from your `Device inbound endpoint` device configuration.

It also supports username and password authentication when it connects to a northbound media server for `streamconfiguration` task type `stream-to-rtsps`.

Follow the steps in [Manage secrets for your Azure IoT Operations deployment](../secure-iot-ops/howto-manage-secrets.md) to add secrets for username and password in Azure Key Vault and project them into Kubernetes cluster. Then follow the steps in [Reference runtime secrets](howto-manage-connector-templates.md#reference-runtime-secrets) to reference the secrets in the connector template instance. The value of `secretAlias` is the value set in the `streamconfiguration`, the value of `secretRef` is the name of the secret CR created, and the value of `secretKey` is the key inside the secret identifying the entry which holds the value.

> [!NOTE]
> Ensure you always use `stream-to-rtsps` when using authentication for the northbound media server to prevent sending credentials as clear text over the wire.

Media connector supports certificate validation of the southbound media source and the northbound media server certificate when TLS is used for the connection. Media connector does not support mutual TLS to connect.

The southbound media source endpoint is configured in the `address` field of the device inbound endpoint. The trust bundle to use for certificate validation must be configured by using the connector template instance. Follow the steps in [Reference trust settings](howto-manage-connector-templates.md#reference-trust-settings) to reference the secret containing the trust bundle in the connector template instance.

The northbound media server endpoint is configured by using the destination of the `streamconfiguration` with task type `stream-to-rtsp` or `stream-to-rtsps`. For `stream-to-rtsps` the trust bundle to use for certificate validation must be configured by using the `mediaServerCertificateRef` in the stream configuration. Follow the process as described previously for username and password to define the secret which contains the trust bundle.

[Manage certificates for external communications](../secure-iot-ops/howto-manage-certificates.md#manage-certificates-for-external-communications) shows how to add secrets for TLS certificates in Azure Key Vault, project them into Kubernetes cluster.

#### Username and password authentication

The media connector supports username and password authentication for both:

- **Southbound connections** to the media source.
- **Northbound connections** to a media server, when the `streamconfiguration` task type is `stream-to-rtsps`.

To configure authentication:

1. Add the username and password as secrets in Azure Key Vault and project them into the Kubernetes cluster. To learn more, see [Manage secrets for your Azure IoT Operations deployment](../secure-iot-ops/howto-manage-secrets.md).

1. Reference the secrets:

    - **Southbound**: From the `Device inbound endpoint` device configuration.
    - **Northbound**: From the `runtimeConfiguration.managedConfigurationSettings.secrets` section of the connector template instance. To learn more, see *Create a connector template instance* in [Build and deploy Akri connectors](../develop-edge-apps/howto-develop-akri-connectors.md). Use these values:

        | Field | Value |
        |-------|-------|
        | `secretAlias` | The alias set in the `streamconfiguration`. |
        | `secretRef` | The name of the secret CR you created. |
        | `secretKey` | The key inside the secret that holds the value. |

> [!IMPORTANT]
> Always use `stream-to-rtsps` (not `stream-to-rtsp`) to authenticate to a northbound media server. Otherwise, credentials are sent in clear text.

#### TLS certificate validation

When you use TLS, the media connector validates the certificates of both the southbound media source and the northbound media server. Mutual TLS isn't supported.

To configure the trust bundle:

- **Southbound media source**: The endpoint is set in the `address` field of the device inbound endpoint. Configure the trust bundle in the connector template instance, in the `runtimeConfiguration.managedConfigurationSettings.trustSettings.trustListSecretRef` field. To learn more, see [Reference trust settings](howto-manage-connector-templates.md#reference-trust-settings).

- **Northbound media server**: The endpoint is set in the destination of a `stream-to-rtsp` or `stream-to-rtsps` `streamconfiguration`. For `stream-to-rtsps`, configure the trust bundle in the `mediaServerCertificateRef` field of the stream configuration. Use the same secret-creation process as for username and password.

To add TLS certificates as secrets in Azure Key Vault and project them into the Kubernetes cluster, see [Manage certificates for external communications](../secure-iot-ops/howto-manage-certificates.md#manage-certificates-for-external-communications).


## Example uses

The media connector can help you with the following tasks:

- Capture snapshots from a video stream and publish them to an MQTT topic. A subscriber to the MQTT topic can use the captured images for further processing or analysis.

- Save snapshots or video clips to a local file system on your cluster. Use [Azure Container Storage enabled by Azure Arc](/azure/azure-arc/container-storage/overview) to provide a reliable and fault-tolerant solution for uploading the captured video to the cloud for storage or processing. To learn how to create a suitable persistent volume claim, see [Cloud Ingest Edge Volumes configuration](/azure/azure-arc/container-storage/howto-configure-cloud-ingest-subvolumes).

    > [!IMPORTANT]
    > You must install [Azure Container Storage enabled by Azure Arc](/azure/azure-arc/container-storage/howto-install-edge-volumes) before you use it with the media connector template.

    [!INCLUDE [azure-government-acsa-note](../includes/azure-government-container-storage-note.md)]

- Proxy a live video stream from a camera to an RTSP/RTSPS endpoint that an operator provides. The operator can configure a media server, which does expose such an endpoint and transcode or transform the stream based on the operator's requirements. This media server isn't part of the media connector.

### Media connector template instance

Before an OT user can create a device that uses the media connector, an IT administrator must add a media connector template instance to your Azure IoT Operations instance. If you save snapshots or video clips to storage, the IT administrator must also attach a persistent volume claim to the template. To learn more, see [Create and manage connector template instances](howto-manage-connector-templates.md) and [Configure a persistent volume claim for the media connector](howto-manage-connector-templates.md#configure-a-persistent-volume-claim-for-the-media-connector).

## Configure a certificate trust list for the connector

[!INCLUDE [connector-certificate-application](../includes/connector-certificate-application.md)]

## Create a device with a media endpoint

To configure the media connector, first create a device that defines the connection to the media source. The device includes the URL of the media source and any authentication credentials you need to access the media source:

# [Operations experience](#tab/portal)

1. In the operations experience web UI, select **Devices** in the left navigation pane. Then select **Create new**.

1. Enter a name for your device, such as `media-connector`. To add the endpoint for the media connector, select **New** on the **Microsoft.Media** tile.

1. Add the details of the endpoint for the media connector, including any authentication credentials:

    :::image type="content" source="media/howto-use-media-connector/add-media-connector-endpoint.png" alt-text="Screenshot of the form for adding a media connector endpoint." lightbox="media/howto-use-media-connector/add-media-connector-endpoint.png":::

    Select **Apply** to save the endpoint.

1. On the **Device details** page, select **Next** to continue.

1. On the **Add custom property** page, add any other properties you want to associate with the device. For example, add a property to indicate the manufacturer of the camera. Then select **Next** to continue.

1. On the **Summary** page, review the details of the device and select **Create** to create the asset.

1. After the device is created, view it in the **Devices** list:

    :::image type="content" source="media/howto-use-media-connector/media-connector-device-created.png" alt-text="Screenshot of the list of devices." lightbox="media/howto-use-media-connector/media-connector-device-created.png":::

# [Azure CLI](#tab/cli)

Run the following commands:

```azurecli
az iot ops ns device create -n media-connector-cli -g {your resource group name} --instance {your instance name} 

az iot ops ns device endpoint inbound add media --device media-connector-cli -g {your resource group name} -i {your instance name}  --name media-connector-cli-0 --endpoint-address rtsp://samplecamera:554/stream1
```

To learn more, see [az iot ops ns device](/cli/azure/iot/ops/ns/device).

# [Bicep](#tab/bicep)

Deploy the following Bicep template to create a device with an inbound endpoint for the media connector. Replace the placeholders `<AIO_NAMESPACE_NAME>` and `<CUSTOM_LOCATION_NAME>` with your Azure IoT Operations namespace name and custom location name:

```bicep
param adrNamespaceName string = '<AIO_NAMESPACE_NAME>'
param customLocationName string = '<CUSTOM_LOCATION_NAME>'

resource adrNamespace 'Microsoft.DeviceRegistry/namespaces@2026-04-01' existing = {
  name: adrNamespaceName
}

resource customLocation 'Microsoft.ExtendedLocation/customLocations@2021-08-31-preview' existing = {
  name: customLocationName
}

resource device 'Microsoft.DeviceRegistry/namespaces/devices@2026-04-01' = {
  name: 'media-connector-bicep'
  parent: adrNamespace
  location: resourceGroup().location
  extendedLocation: {
    type: 'CustomLocation'
    name: customLocation.id
  }
  properties: {
    endpoints: {
      outbound: {
        assigned: {}
      }
      inbound: {
        'media-connector-bicep-0': {
          endpointType: 'Microsoft.Media'
          address: 'rtsp://samplecamera:554/stream1'
        }
      }
    }
  }
}
```

---

### Configure a device to use a username and password

The previous example uses the `Anonymous` authentication mode. This mode doesn't require a username or password.

To use the `Username password` authentication mode, complete the following steps:

# [Operations experience](#tab/portal)

[!INCLUDE [connector-username-password-portal](../includes/connector-username-password-portal.md)]

# [Azure CLI](#tab/cli)

[!INCLUDE [connector-username-password-cli](../includes/connector-username-password-cli.md)]

# [Bicep](#tab/bicep)

[!INCLUDE [connector-username-password-bicep](../includes/connector-username-password-bicep.md)]

---

## Create an asset to publish an image snapshot

To define an asset that publishes an image snapshot from the media source to the MQTT broker:

# [Operations experience](#tab/portal)

1. In the operations experience web UI, select **Assets** in the left navigation pane. Then select **Create asset**.

1. Select the inbound endpoint for the media connector that you created in the previous section.

1. Enter a name for your asset, such as `my-media-source`.

1. Add any custom properties you want to associate with the asset. For example, add a property to indicate the manufacturer of the camera. Select **Next** to continue.

1. On the **Streams** page, select **Add stream** to add a stream for the asset.

1. Add a name for the stream, such as `mysnapshots`. Set MQTT as the destination and add a name for the MQTT topic to publish to such as `azure-iot-operations/data/snapshots`. Select `snapshot-to-mqtt` as the task type.

    :::image type="content" source="media/howto-use-media-connector/add-snapshot-stream.png" alt-text="Screenshot of the form for adding a snapshot stream that publishes to an MQTT topic." lightbox="media/howto-use-media-connector/add-snapshot-stream.png":::

    Select **Add** to save the stream.

1. On the **Streams** page, select **Next** to continue.

1. On the **Review** page, review the details of the asset and select **Create** to create the asset.

# [Azure CLI](#tab/cli)

Run the following commands:

```azurecli
# Create the asset
az iot ops ns asset media create --name my-media-source-cli --instance {your instance name}  -g {your resource group name} --device media-connector-cli --endpoint media-connector-cli-0

# Add a stream to the asset
az iot ops ns asset media stream add --asset my-media-source-cli --instance {your instance name}  -g {your resource group name} --name snapshotmqtt --task-type snapshot-to-mqtt --format jpeg --snapshots-per-sec 0.25 --destination topic="azure-iot-operations/data/snapshots" qos=Qos1 retain=Never ttl=60 --disable-autostart false
```

To learn more, see [az iot ops ns asset media](/cli/azure/iot/ops/ns/asset/media).


# [Bicep](#tab/bicep)

Deploy the following Bicep template to create an asset that publishes snapshots from the device shown previously to an MQTT topic. Replace the placeholders `<AIO_NAMESPACE_NAME>` and `<CUSTOM_LOCATION_NAME>` with your Azure IoT Operations namespace name and custom location name respectively:

```bicep
param adrNamespaceName string = '<AIO_NAMESPACE_NAME>'
param customLocationName string = '<CUSTOM_LOCATION_NAME>'

resource adrNamespace 'Microsoft.DeviceRegistry/namespaces@2026-04-01' existing = {
  name: adrNamespaceName
}

resource customLocation 'Microsoft.ExtendedLocation/customLocations@2021-08-31-preview' existing = {
  name: customLocationName
}

resource asset 'Microsoft.DeviceRegistry/namespaces/assets@2026-04-01' = {
  name: 'my-media-source-bicep'
  parent: adrNamespace
  location: resourceGroup().location
  extendedLocation: {
    type: 'CustomLocation'
    name: customLocation.id
  }
  properties: {
    displayName: 'my-media-source-bicep'
    description: 'An example media asset'
    enabled: true

    deviceRef: {
      deviceName: 'media-connector-bicep'
      endpointName: 'media-connector-bicep-0'
    }
    streams: [

      {
        name: 'mysnapshots-bicep'
        streamConfiguration: '{"taskType": "snapshot-to-mqtt","autostart":true, "format": "jpeg","snapshotsPerSecond": 0.25}'
        destinations: [
          {
            target: 'Mqtt'
            configuration: {
                topic: 'azure-iot-operations/data/snapshots'
                qos: 'Qos1'
                retain: 'Never'
                ttl: 60
              }
          }
        ]
      }
    ]

  }
}
```

---

### Verify the published messages

To verify that the connector is publishing messages, use an MQTT client to subscribe to the topic you configured the asset to publish to. If the device and asset are configured correctly, you receive messages containing JPEG image snapshots when you subscribe to this topic.

The following steps show you how to run the **mosquitto_sub** tool in the cluster. To learn more about this tool and alternative approaches, see [MQTT tools](../troubleshoot/tips-tools.md#mqtt-tools):

[!INCLUDE [deploy-mqttui](../includes/deploy-mqttui.md)]

To save the payload of a single message, use a command like the following example:

```bash
mosquitto_sub --host aio-broker --port 18883 --topic "azure-iot-operations/data/snapshots/#" -C 1 -F %p --cafile /var/run/certs/ca.crt -D CONNECT authentication-method 'K8S-SAT' -D CONNECT authentication-data $(cat /var/run/secrets/tokens/broker-sat) > image1.jpeg
```

The following screenshot shows an example topic name that receives the published snapshots:

:::image type="content" source="media/howto-use-media-connector/snapshot-topic.png" alt-text="Screenshot of the published data in a topic called azure-iot-operations/data/my-camera/mysnapshots.":::

## Add a stream to save a video clip

In this section, you add a stream to the asset that saves video clips from the media source to the file system. This section assumes that you configured Azure Container Storage enabled by Azure Arc with a subvolume whose path is `ingestSubDir`, mounted the persistent volume claim at `/data`, and set `cloudIngestPath` to `/data/ingestSubDir` in the connector template instance. Mounting the PVC alone isn't sufficient. To learn more, see [Configure storage roots and retention](howto-configure-media-connector-storage.md#configure-storage-roots-and-retention).

### Azure CLI

To use the Azure CLI, run the following command to add a new stream called `clipstream` to the asset:

```azurecli
az iot ops ns asset media stream add --asset my-media-source-cli --instance {your instance name}  -g {your resource group name} --name clipstream --task-type clip-to-fs --format mkv --duration 30 --dest path=/data/ingestSubDir/clips --disable-autostart false
```

### Bicep

To use a Bicep template:

Deploy the following Bicep template. The template redeploys the `my-media-source-bicep` asset with both the original snapshot stream and the new clip stream, because Bicep declares the full asset resource. Replace the placeholders `<AIO_NAMESPACE_NAME>` and `<CUSTOM_LOCATION_NAME>` with your Azure IoT Operations namespace name and custom location name respectively:

```bicep
param adrNamespaceName string = '<AIO_NAMESPACE_NAME>'
param customLocationName string = '<CUSTOM_LOCATION_NAME>'

resource adrNamespace 'Microsoft.DeviceRegistry/namespaces@2026-04-01' existing = {
  name: adrNamespaceName
}

resource customLocation 'Microsoft.ExtendedLocation/customLocations@2021-08-31-preview' existing = {
  name: customLocationName
}

resource asset 'Microsoft.DeviceRegistry/namespaces/assets@2026-04-01' = {
  name: 'my-media-source-bicep'
  parent: adrNamespace
  location: resourceGroup().location
  extendedLocation: {
    type: 'CustomLocation'
    name: customLocation.id
  }
  properties: {
    displayName: 'my-media-source-bicep'
    description: 'An example media asset'
    enabled: true

    deviceRef: {
      deviceName: 'media-connector-bicep'
      endpointName: 'media-connector-bicep-0'
    }
    streams: [
      {
        name: 'mysnapshots-bicep'
        streamConfiguration: '{"taskType": "snapshot-to-mqtt","autostart":true, "format": "jpeg","snapshotsPerSecond": 0.25}'
        destinations: [
          {
            target: 'Mqtt'
            configuration: {
                topic: 'azure-iot-operations/data/snapshots'
                qos: 'Qos1'
                retain: 'Never'
                ttl: 60
              }
          }
        ]
      }
      {
        name: 'clipstream'
        streamConfiguration: '{"taskType": "clip-to-fs","autostart":true, "format": "mkv","duration": 30}'
        destinations: [
          {
            target: 'Storage'
            configuration: {
                path: '/data/ingestSubDir/clips'
              }
          }
        ]
      }
    ]
  }
}
```

### Verify the saved messages

The following steps assume that you configured a persistent volume claim (PVC) to save the clips to your Azure Blob storage account with these settings:

| Setting | Value |
| ------- | ----- |
| Storage container | `pvc` |
| Edge sub volume path | `ingestSubDir` |
| Connector template mount path | `/data` |
| Connector `cloudIngestPath` | `/data/ingestSubDir` |
| Stream path in operations experience | `/data/ingestSubDir/clips` |

> [!IMPORTANT]
> The mount path must start with the `/` character.

After the connector finalizes the clips, ACSA uploads them to your storage container. Below the configured cloud-ingest root, the connector uses this layout:

```text
{cluster}/{extension}/clips/{device}/{inboundEndpoint}/{asset}/clipstream/
```

For the Azure CLI example, the device is `media-connector-cli`, the inbound endpoint is `media-connector-cli-0`, and the asset is `my-media-source-cli`. For the Bicep example, use the corresponding `-bicep` names. Check the task startup logs or data-operation status for the resolved path, and browse the corresponding hierarchy in your blob container.

## Related content

- [Configure storage and retention for the media connector](howto-configure-media-connector-storage.md)
- [Use media connector mRPC management actions](howto-use-media-connector-actions.md)
- [Create and manage connector template instances](howto-manage-connector-templates.md)
- [Capture media from ONVIF cameras and store in Azure Blob Storage](../end-to-end-tutorials/tutorial-onvif-media-blob-storage.md)
