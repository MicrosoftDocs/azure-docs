---
title: Understand Azure IoT Hub endpoints
description: This article provides information about IoT Hub device-facing and service-facing endpoints.
author: Vindhya-Banda
ms.author: vindhyabanda
ms.service: azure-iot-hub
ms.topic: concept-article
ms.date: 12/15/2026
ai-usage: ai-assisted
ms.custom: [amqp, mqtt, 'Role: Cloud Development', 'Role: System Architecture']
---

# IoT Hub endpoints

Azure IoT Hub exposes various endpoints to support the devices and services that interact with it.

[!INCLUDE [iot-hub-basic](../../includes/iot-hub-basic-partial.md)]

## IoT Hub names

You can find the hostname of an IoT hub in the Azure portal, on your IoT hub's **Overview** pane. By default, the DNS name of an IoT hub looks like the following example:

`{your iot hub name}.azure-devices.net`

<a id="tls-13-enabled-endpoints-preview"></a>

## TLS 1.3-enabled endpoints

Azure IoT Hub provides additional endpoints to support TLS 1.3 with enhanced security requirements. For hubs with the classic connection profile, these endpoints are available alongside the existing endpoint to allow gradual and non-disruptive adoption.

There's no planned change to the existing IoT Hub endpoint (`<hub>.azure-devices.net`), commonly referred to as the *classic endpoint*. This endpoint remains fully supported, including for Private Link scenarios, and continues to be the default for existing workloads.

The new endpoints are additive, not a replacement, and enable customers to adopt stronger security configurations at their own pace.

### Endpoint types

| Endpoint type | Hostname | Protocol support |
| --- | --- | --- |
| Classic | `<hub>.azure-devices.net` | TLS 1.2 (existing behavior) |
| Device endpoint | `<hub>.device.azure-devices.net` | TLS 1.2 (restricted) + TLS 1.3 |
| Service endpoint | `<hub>.service.azure-devices.net` | TLS 1.2 (restricted) + TLS 1.3 |

### Connection profiles and endpoint selection

A **connection profile** describes the hub's connectivity configuration. An
**endpoint** is the hostname that a device or service application connects to.
Changing the hostname doesn't change the connection profile or enable MQTT v5.

- **Classic connection profile:** The classic endpoint and the TLS 1.3-capable
  device and service endpoints are generally available. A classic connection
  profile isn't limited to the classic endpoint.
- **MQTT v5 connection profile:** The TLS 1.3-capable device and service
  endpoints are in preview. Device messaging uses MQTT v5, not MQTT v3.1.1,
  AMQP, or HTTPS. TLS 1.3 availability for classic-profile hubs doesn't change
  the MQTT v5 preview status.

Use the assigned device endpoint for device connections and the service endpoint
for backend applications. For a provisioned device, use the endpoint returned
by Device Provisioning Service (DPS), rather than constructing a hostname.
When obtaining a service connection string with the preview CLI, select
`--hostname-type service`; a service connection string isn't a device onboarding
credential.

MQTT v5 device connections require X.509 authentication. For onboarding credentials,
certificate issuance and renewal through DPS, and device troubleshooting, see
[Configure a device](mqtt-v5-device-setup.md#x509-device-authentication).

### Key considerations

- Existing applications and devices that use the classic endpoint keep working without any changes.
- New endpoints support TLS 1.3 and enhanced security requirements.
- Both endpoint models coexist to support gradual migrations with no service disruption.
- **TLS 1.3-capable** doesn't mean TLS 1.3 is required for every connection.
  The client and endpoint negotiate a TLS version and cipher suite they both support.
  TLS versions and device messaging protocol versions are independent.
- Device and service endpoints require Server Name Indication (SNI). For cipher
  suites and protocol details, see [IoT Hub TLS support](iot-hub-tls-support.md#tls-13-support).

## IoT Hub endpoints for development and management

Azure IoT Hub is a multitenant service that exposes its functionality to various actors. The following diagram shows the various endpoints that IoT Hub exposes.

:::image type="content" source="./media/iot-hub-devguide-endpoints/endpoints.png" alt-text="Diagram showing the list of built-in IoT Hub endpoints." border="false":::

The following list describes the endpoints:

> [!NOTE]
> The device protocols and messaging operations listed in this section describe
> the classic connection profile. For MQTT v5 support and limitations, see
> [MQTT v5 capabilities](mqtt-v5-capabilities.md).

* **Resource provider**: an [Azure Resource Manager](../azure-resource-manager/management/overview.md) interface. This interface enables Azure subscription owners to create and delete IoT hubs, and to update IoT hub properties. IoT Hub properties govern [hub-level shared access policies](./authenticate-authorize-sas.md#access-control-and-permissions), as opposed to device-level access control, and functional options for cloud-to-device and device-to-cloud messaging. The IoT Hub resource provider also enables you to [export device identities](./iot-hub-devguide-identity-registry.md#import-and-export-device-identities).

* **Device identity management**: a set of HTTPS REST endpoints to manage device identities (create, retrieve, update, and delete). [Device identities](iot-hub-devguide-identity-registry.md) are used for device authentication and access control.

* **Device twin management**: a set of service-facing HTTPS REST endpoint to query and update [device twins](iot-hub-devguide-device-twins.md) (update tags and properties). 

* **Jobs management**: a set of service-facing HTTPS REST endpoint to query and manage [jobs](iot-hub-devguide-jobs.md).

* **Device endpoints**: a set of endpoints for each device in the identity registry. Except where noted, these endpoints are exposed using [MQTT v3.1.1](https://mqtt.org/), HTTPS 1.1, and [AMQP 1.0](https://www.amqp.org/) protocols. AMQP and MQTT are also available over [WebSockets](https://tools.ietf.org/html/rfc6455) on port 443. These device endpoints include:

  * Send device-to-cloud messages

  * Receive cloud-to-device messages

  * Initiate file uploads

  * Retrieve and update device twin properties (HTTPS isn't supported)

  * Receive direct method requests (HTTPS isn't supported)

* **Service endpoints**: a set of endpoints for your solution back end to communicate with your devices. With one exception, these endpoints are only exposed using the [AMQP](https://www.amqp.org/) and AMQP over WebSockets protocols. The direct method invocation endpoint is exposed over the HTTPS protocol.
  
  * Receive device-to-cloud messages: This endpoint is the built-in endpoint discussed in message routing concepts. A back-end service can use it to read the device-to-cloud messages sent by your devices. You can create custom endpoints on your IoT hub in addition to this built-in endpoint.
  
  * Send cloud-to-device messages and receive delivery acknowledgments

  * Receive file upload notifications
  
  * Invoke direct method

The [Azure IoT Hub SDKs](iot-hub-devguide-sdks.md) article describes the various ways to access these endpoints.

All IoT Hub endpoints use the [TLS](https://tools.ietf.org/html/rfc5246) protocol, and no endpoint is ever exposed on unencrypted or unsecured channels.


## Custom endpoints for message routing

You can link existing Azure services in your Azure subscriptions to your IoT hub to act as endpoints for message routing. These endpoints act as service endpoints and are used as sinks for message routes. Devices can't write directly to these endpoints. For more information about message routing, see [Use IoT Hub message routing to send device-to-cloud messages to different endpoints](../iot-hub/iot-hub-devguide-messages-d2c.md).

IoT Hub supports the following Azure services as custom endpoints:

* Storage containers
* Event Hubs
* Service Bus queues
* Service Bus topics
* Cosmos DB
* Microsoft Fabric Eventstreams
   
For the limits on endpoints per hub, see [Quotas and throttling](iot-hub-devguide-quotas-throttling.md).

### Built-in endpoint

The built-in endpoint and fallback routing aren't available for the MQTT v5
connection profile. Configure an explicit route to a supported destination;
see [Routing connection profile differences](iot-hub-devguide-messages-d2c.md#connection-profile-differences).

You can use standard [Event Hubs integration and SDKs](iot-hub-devguide-messages-read-builtin.md) to receive device-to-cloud messages from the built-in endpoint (**messages/events**). Once you create any route, data stops flowing to the built-in endpoint unless a route is created to that endpoint. Even if you don't create any routes, you must enable a fallback route to route messages to the built-in endpoint. The fallback is enabled by default if you create your hub by using the portal or the CLI.

The message payload isn't base64 encoded at the built-in endpoint.

### Azure Storage as a routing endpoint

IoT Hub can route messages to two storage services: [Azure Blob Storage](../storage/blobs/storage-blobs-introduction.md) and [Azure Data Lake Storage Gen2](../storage/blobs/data-lake-storage-introduction.md) (ADLS Gen2) accounts. Both of these services use blobs for their storage. To use Azure Data Lake Gen2, your storage account must have hierarchical namespaces enabled. For more information, see [Create a storage account to use with Azure Data Lake Storage](../storage/blobs/create-data-lake-storage-account.md).

IoT Hub supports writing data to Azure Storage in the [Apache Avro](https://avro.apache.org/) format and the JSON format. The default format is Avro. To use JSON encoding, set the `contentType` property to **application/json** and the `contentEncoding` property to **UTF-8** in the message [system properties](iot-hub-devguide-routing-query-syntax.md#system-properties). Both of these values are case-insensitive. 

If you don't set the necessary system properties, IoT Hub applies base64 encoding. To avoid base64 encoding, set both the `contentType` property to **application/json** and the `contentEncoding` property to **UTF-8** in the message system properties. If these properties aren't set, IoT Hub writes the messages in base64 encoded format.

You can set the encoding format only when you configure the blob storage endpoint. You can't edit the encoding format for an existing endpoint.

IoT Hub batches messages and writes data to storage whenever the batch reaches a certain size or a certain amount of time elapses. IoT Hub defaults to the following file naming convention: `{iothub}/{partition}/{YYYY}/{MM}/{DD}/{HH}/{mm}`.

You can use any file naming convention, but you must use all listed tokens. IoT Hub writes to an empty blob if there's no data to write.

To ensure that all blobs or files are read without making any assumptions about partition, list the blobs or files and then iterate over them. The partition range could potentially change during a Microsoft-initiated failover or IoT Hub manual failover. You can use the [List Blobs API](/rest/api/storageservices/list-blobs) to enumerate the list of blobs or [List ADLS Gen2 API](/rest/api/storageservices/datalakestoragegen2/path) for the list of files. For example:

```csharp
public void ListBlobsInContainer(string containerName, string iothub)
{
    var storageAccount = CloudStorageAccount(Microsoft.Azure.Storage.Auth.StorageCredentials storageCredentials, bool useHttps);
    var cloudBlobContainer = storageAccount.CreateCloudBlobClient().GetContainerReference(containerName);
    if (cloudBlobContainer.Exists())
    {
        var results = cloudBlobContainer.ListBlobs(prefix: $"{iothub}/");
        foreach (IListBlobItem item in results)
        {
            Console.WriteLine(item.Uri);
        }
    }
}
```

### Service Bus queues and Service Bus topics as a routing endpoint

Service Bus queues and topics that you use as IoT Hub endpoints must not have **Sessions** or **Duplicate Detection** enabled. If you enable either of those options, the endpoint appears as **Unreachable** in the Azure portal.

Base64 encoding never happens when routing to Service Bus queues or topics. Messages are written as-is to the endpoint.

### Event Hubs as a routing endpoint

Apart from the built-in Event Hubs compatible endpoint, you can also route data to custom endpoints of type Event Hubs.

Base64 encoding never happens when routing to custom Event Hubs endpoints. Messages are written as-is to the endpoint.

### Azure Cosmos DB as a routing endpoint

You can send data directly to Azure Cosmos DB from IoT Hub. IoT Hub supports writing to Cosmos DB in JSON (if specified in the message content-type) or as base64 encoded binary.

Base64 encoding is applied if the necessary system properties aren't set. To write as JSON, set the `contentType` property to **application/json** and the `contentEncoding` property to **UTF-8** in the message system properties. If these properties aren't set, data is base64 encoded when written to Cosmos DB.

To support high-scale scenarios, you can enable [synthetic partition keys](/azure/cosmos-db/synthetic-partition-keys) for the Cosmos DB endpoint. As Cosmos DB is a hyperscale data store, all data/documents written to it must contain a field that represents a logical partition. Each logical partition has a maximum size of 20 GB. You can specify the partition key property name in **Partition key name**. The partition key property name is defined at the container level and can't be updated.  

You can configure the synthetic partition key value by specifying a template in **Partition key template** based on your estimated data volume. For example, in manufacturing scenarios, your logical partition might be expected to approach its maximum limit of 20 GB within a month. In that case, you can define a synthetic partition key as a combination of the device ID and the month. The generated partition key value is automatically added to the partition key property for each new Cosmos DB record, ensuring logical partitions are created each month for each device.

> [!CAUTION]
> If you're using the system assigned managed identity for authenticating to Cosmos DB, you must use Azure CLI or Azure PowerShell to assign the Cosmos DB Built-in Data Contributor built-in role definition to the identity. Role assignment for Cosmos DB isn't currently supported from the Azure portal. For more information about the various roles, see [Configure role-based access for Azure Cosmos DB](/azure/cosmos-db/how-to-setup-rbac). To understand assigning roles via CLI, see [Manage Azure Cosmos DB SQL role resources.](/cli/azure/cosmosdb/sql/role)

<a id="microsoft-fabric-eventstreams-as-a-routing-endpoint-preview"></a>

### Microsoft Fabric Eventstreams as a routing endpoint

You can route device-to-cloud messages to a [Microsoft Fabric eventstream](/fabric/real-time-intelligence/event-streams/overview) by adding a Fabric Eventstream routing endpoint to your IoT hub. This integration brings IoT Hub telemetry directly into Fabric Real-Time Intelligence for downstream processing and analytics.

> [!NOTE]
> The Microsoft Fabric Eventstream routing endpoint is generally available. It supports the classic and MQTT v5 connection profiles. The MQTT v5 profile itself remains in preview; endpoint availability doesn't change that status.

To route messages from IoT Hub to a Fabric eventstream, create a Fabric Eventstream endpoint in IoT Hub. Provide a name for the endpoint, select your Fabric workspace, and choose the Eventstream to which you want to route messages to. 

When you create the endpoint, a new [custom endpoint source tile](/fabric/real-time-intelligence/event-streams/add-source-custom-app?pivots=basic-features) is automatically added to the selected eventstream. Messages routed to the IoT Hub endpoint are delivered to this source tile in Fabric. 

> [!NOTE]
> A Fabric Eventstream supports a combined maximum of 11 custom endpoint sources, custom endpoint destinations, and Eventhouse destinations with direct ingestion. Ensure that the selected Eventstream can accommodate an additional custom endpoint source before creating the Fabric Eventstream endpoint in IoT Hub. Else, endpoint creation will fail.

#### Authentication

The Fabric Eventstream endpoint supports Microsoft Entra ID authentication only. Shared access signature (SAS) key authentication isn't supported. You can use either a system-assigned or a user-assigned managed identity for the IoT hub. For more information, see [Egress connectivity from IoT Hub to other Azure resources](./iot-hub-managed-identity.md#egress-connectivity-from-iot-hub-to-other-azure-resources).

To ensure Entra ID authentication is set up correctly for your Fabric workspace, see [Connect to Eventstream using Microsoft Entra ID authentication](/fabric/real-time-intelligence/event-streams/custom-endpoint-entra-id-auth).

For data to flow, add your managed identity with Contributor access to your Fabric workspace.
##### User-assigned managed identity
Navigate to your Fabric Workspace. Select **Manage access** and select **+ Add people or groups**. Enter the name of the managed identity you associated with your new Fabric event stream routing endpoint. Ensure **Contributor** is selected in the role dropdown, and select **Add**.
##### System-assigned managed identity
In Azure portal, navigate to the Identity tab under Security settings in the Service menu. In the System-assigned tab, ensure the Status is selected as **On**. Copy the value in the Object ID field.
Navigate to your Fabric Workspace. Select **Manage access** and select **+ Add people or groups**. Paste the value you copied from the Object ID field. Ensure **Contributor** is selected in the role dropdown, and select **Add**.

#### Message schema

Messages routed to a Fabric Eventstream endpoint are delivered using [CloudEvents](https://cloudevents.io/) 1.0 binary content mode over AMQP, which differs from the schema used by other routing endpoints such as Event Hubs. Device identity and event metadata are preserved in the CloudEvents envelope. For IoT hubs that use Azure Device Registry (ADR), the event payload includes ADR identifiers. For a comparison with the default routed-message schema, see [message schema at routing endpoints](iot-hub-devguide-messages-construct.md#message-schema-at-routing-endpoints).

Following this change, user metadata fields are still present in the message, but will not surface unless an [SQL transform](/fabric/real-time-intelligence/event-streams/process-events-using-sql-code-editor#add-a-sql-operator-to-an-eventstream) is added before data is delivered to the destination in the Fabric Eventstream.
```sql
SELECT ,
GETMETADATAPROPERTYVALUE(
[<Add name of stream input>],
'[User]'
) AS UserProperties
INTO [<Add name of stream output>]
FROM [<Add name of stream input>];
```

The endpoint's generally available status is separate from preview schema-reference
and message-payload-format settings. For their distinct roles and consumer
verification, see [Prepare telemetry for agents and analytics](iot-hub-agent-ready-data.md).

#### Enrichment property restrictions

[Message enrichment](iot-hub-message-enrichments-overview.md) property names for Fabric Eventstream endpoints have the following restrictions:

- Names must start with a lowercase letter.
- Names can contain only lowercase letters and digits.
- Hyphens, underscores, periods, and camelCase aren't allowed.
- Names can be at most 20 characters long.

#### Tooling

You can create and configure a Fabric Eventstream endpoint by using the Azure CLI and Bicep.

> [!NOTE]
> **Getting started with Fabric?** Leverage the [Azure IoT Solution Accelerator Workload for Microsoft Fabric Real-Time Intelligence](https://github.com/Azure-Samples/azure-iot-accelerator-workload-for-fabric-rti) for a quickstart on how Azure IoT device data can be turned into real-time analytics, operational monitoring, automated actions, and AI-powered insights by using Fabric Real-Time Intelligence.

<!-- TODO (WI 599257): Add Azure CLI and Bicep examples, and portal screenshots (requires test-environment access). -->

## Endpoint Health

[!INCLUDE [iot-hub-endpoint-health](../../includes/iot-hub-include-endpoint-health.md)]

## Next steps

Learn more about these topics:

* [IoT Hub query language for device and module twins, jobs, and message routing](iot-hub-devguide-query-language.md)
* [IoT Hub quotas and throttling](iot-hub-devguide-quotas-throttling.md)
* [Communicate with your IoT hub using the MQTT protocol](iot-mqtt-connect-to-iot-hub.md)
* [IoT Hub IP addresses](iot-hub-understand-ip-address.md)
