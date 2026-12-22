---
title: How to use the connector for SSE
description: Use the operations experience web UI or the Azure CLI to configure assets and devices for connections to server-sent event (SSE) endpoints.
author: yujinkim-msft
ms.author: yujinkim
ms.service: azure-iot-operations
ms.subservice: azure-akri
ms.topic: how-to
ms.date: 10/14/2026
ai-usage: ai-assisted

#CustomerIntent: As an industrial edge IT or operations user, I want configure my Azure IoT Operations environment so that I can access data from SSE endpoints.
---

# Configure the connector for SSE

In Azure IoT Operations, the connector for server-sent events (SSE) enables access to data from SSE endpoints exposed by HTTP services.

[!INCLUDE [iot-operations-asset-definition](../includes/iot-operations-asset-definition.md)]

[!INCLUDE [iot-operations-device-definition](../includes/iot-operations-device-definition.md)]

The following table summarizes the features the connector for SSE supports:

| Feature | Supported | Notes |
|---------|:---------:|-------|
| Username/password authentication | Yes | Basic HTTP authentication |
| X.509 user certificates (mTLS) | Yes | Certificates for client authentication and authorization |
| Anonymous access | Yes | For testing purposes |
| Southbound certificate trust list | Yes | For secure TLS connections to the SSE endpoint |
| OpenTelemetry integration | Yes | |
| Automatic retries | Yes | Reports failed status for nonretryable errors |
| WASM data transformation | No | |
| Schema generation | Yes | Registers inferred schema with the schema registry |

For each configured dataset and event, the connector for SSE:

1. Samples SSE events from the specified SSE endpoint.
1. Generates a message schema for each dataset and event based on the data it receives, and registers it with the schema registry in Azure Device Registry.
1. Forwards the event data to the specified destination.

This article explains how to use the connector for SSE to perform tasks such as:

- Define the devices that connect SSE sources to your Azure IoT Operations instance.
- Add assets, and define the events to enable the data flow from the SSE source to the MQTT broker for datasets and event groups or, for datasets only, the [broker state store](../develop-edge-apps/overview-state-store.md).

## Prerequisites

[!INCLUDE [prereq-deployed-instance](../includes/prereq-deployed-instance.md)]

[!INCLUDE [prereq-azure-cli](../includes/prereq-azure-cli.md)]

[!INCLUDE [iot-operations-entra-id-setup](../includes/iot-operations-entra-id-setup.md)]

Your IT administrator must configure the connector for SSE template for your Azure IoT Operations instance in the Azure portal.

You need any credentials required to access the SSE source. If the SSE source requires authentication, you need to create a Kubernetes secret that contains the username and password for the SSE source.

Have the event type ready for each SSE source event you want to receive.

### SSE connector template instance

Before an OT user can create a device that uses the connector for SSE, an IT administrator must add an SSE connector template instance to your Azure IoT Operations instance. To learn more, see [Create and manage connector template instances](howto-manage-connector-templates.md).

## Configure a certificate trust list for the connector

[!INCLUDE [connector-certificate-application](../includes/connector-certificate-application.md)]

## Create a device

To configure the connector for SSE, first create a device that defines the connection to the SSE source. The device includes the URL of the SSE source and any credentials you need to access the SSE source:

# [Operations experience](#tab/portal)

1. In the operations experience web UI, select **Devices** in the left navigation pane. Then select **Create new**.

1. Enter a name for your device, such as `sse-connector`. To add the endpoint for the connector for SSE, select **New** on the **Microsoft.SSEHttp** tile.

1. Add the details of the event source endpoint for the connector for SSE including any authentication credentials:

    :::image type="content" source="media/howto-use-sse-connector/add-sse-connector-endpoint.png" alt-text="Screenshot that shows how to add a connector for SSE endpoint." lightbox="media/howto-use-sse-connector/add-sse-connector-endpoint.png":::

    Select **Apply** to save the endpoint.

1. On the **Device details** page, select **Next** to continue.

1. On the **Add custom property** page, add any other properties you want to associate with the device. For example, you might add a property to indicate the manufacturer of the device. Then select **Next** to continue.

1. On the **Summary** page, review the details of the device and select **Create** to create the asset.

1. After the device is created, you can view it in the **Devices** list:

    :::image type="content" source="media/howto-use-sse-connector/sse-connector-device-created.png" alt-text="Screenshot that shows the list of devices." lightbox="media/howto-use-sse-connector/sse-connector-device-created.png":::

# [Azure CLI](#tab/cli)

Run the following commands:

```azurecli
az iot ops ns device create -n sse-connector -g {your resource group name} --instance {your instance name} 

az iot ops ns device endpoint inbound add sse --device sse-connector -g {your resource group name} -i {your instance name}  --name sse-connector-0 --endpoint-address "http://weather-monitor.test-devices.svc.cluster.local:8080/events"
```

To learn more, see [az iot ops ns device](/cli/azure/iot/ops/ns/device).

# [Bicep](#tab/bicep)

Deploy the following Bicep template to create a device with an inbound endpoint for the SSE connector. Replace the placeholders `<AIO_NAMESPACE_NAME>` and `<CUSTOM_LOCATION_NAME>` with your Azure IoT Operations namespace name and custom location name respectively:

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
  name: 'sse-connector'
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
        'sse-connector-0': {
          endpointType: 'Microsoft.SSEHttp'
          address: 'http://weather-monitor.test-devices.svc.cluster.local:8080/events'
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

### Configure a device to use an X.509 certificate

# [Operations experience](#tab/portal)

[!INCLUDE [connector-certificate-user-portal](../includes/connector-certificate-user-portal.md)]

# [Azure CLI](#tab/cli)

[!INCLUDE [connector-certificate-user-cli](../includes/connector-certificate-user-cli.md)]

# [Bicep](#tab/bicep)

[!INCLUDE [connector-certificate-user-bicep](../includes/connector-certificate-user-bicep.md)]

---

## Create an asset

To define an asset that publishes events from the SSE endpoint, follow these steps:

# [Operations experience](#tab/portal)

1. In the operations experience web UI, select **Assets** in the left navigation pane. Then select **Create asset**.

1. Select the inbound endpoint for the connector for SSE that you created in the previous section.

1. Enter a name for your asset, such as `my-sse-asset`. Optionally, provide a description for the asset.

1. Add any custom properties you want to associate with the asset. For example, you might add a property to indicate the manufacturer of the camera. Select **Next** to continue.

For an SSE asset, a dataset defines where the connector sends the data it receives for a specific event. An SSE asset can have multiple datasets. To create a dataset:

1. Select **Create dataset**.

1. Enter the details for the dataset such as its name, data source, and destination. For SSE assets, the data source is the SSE event type. The destination is either an MQTT topic or a [broker state store](../develop-edge-apps/overview-state-store.md) key.

1. Select **Create and next** to create the dataset.

    > [!TIP]
    > Use the **Manage default settings** option to configure default dataset settings.

An event group defines where the connector sends the data it receives from a collection of events. An SSE asset can have multiple event groups. To create an event group:

1. Select **Create event group**.

1. Enter a name for the event group.

1. Select **Create and next** to create the event group and go to the events page.

1. Select **Add event** to add an event to the group. For example:

    :::image type="content" source="media/howto-use-sse-connector/add-event.png" alt-text="Screenshot that shows how to add an event for SSE source." lightbox="media/howto-use-sse-connector/add-event.png":::

    Add details for each event including the SSE event type as the data source and the MQTT topic to publish to as the destination. Select **Add** to add the event. You can select **Add event** to add more events. When you're done adding events, select **Save** to save the event group, and then select **Next** to continue.

1. On the **Review** page, review the details of the asset and select **Create** to create the asset. After a few minutes, the asset is listed on the **Assets** page:

    :::image type="content" source="media/howto-use-sse-connector/sse-asset-created.png" alt-text="Screenshot that shows the list of assets." lightbox="media/howto-use-sse-connector/sse-asset-created.png":::

# [Azure CLI](#tab/cli)

Run the following command:

```azurecli
az iot ops ns asset sse create --name my-sse-asset --instance {your instance name} -g {your resource group name} --device sse-connector --endpoint sse-connector-0

az iot ops ns asset sse dataset add --asset my-sse-asset --instance {your instance name} -g {your resource group name} --name weatherdata --data-source "weather" --dest topic="azure-iot-operations/data/weather" retain=Never qos=Qos1 ttl=3600

az iot ops ns asset sse event-group add --asset my-sse-asset --instance {your instance name} -g {your resource group name} --name alerts

az iot ops ns asset sse event add --asset my-sse-asset --instance {your instance name} -g {your resource group name} --event-group alerts --name temperaturethresholdalert --data-source "temperaturethreshold" --dest topic="azure-iot-operations/events/my-sse-asset" retain=Never qos=Qos1 ttl=3600
```

To learn more, see [az iot ops ns asset sse](/cli/azure/iot/ops/ns/asset/sse).

# [Bicep](#tab/bicep)

Deploy the following Bicep template to create an asset that publishes events from the device shown previously to MQTT topics. Replace the placeholders `<AIO_NAMESPACE_NAME>` and `<CUSTOM_LOCATION_NAME>` with your Azure IoT Operations namespace name and custom location name respectively:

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
  name: 'my-sse-asset'
  parent: adrNamespace
  location: resourceGroup().location
  extendedLocation: {
    type: 'CustomLocation'
    name: customLocation.id
  }
  properties: {
    displayName: 'my-sse-asset'
    description: 'An example SSE asset'
    enabled: true

    deviceRef: {
      deviceName: 'sse-connector'
      endpointName: 'sse-connector-0'
    }

    defaultDatasetsConfiguration: '{}'
    defaultEventsConfiguration: '{}'

    datasets: [
      {
        name: 'weatherdata'
        dataSource: 'weather'
        destinations: [
          {
            target: 'Mqtt'
            configuration: {
              topic: 'azure-iot-operations/data/weather'
              qos: 'Qos1'
              retain: 'Never'
              ttl: 3600
            }
          }
        ]
      }
    ]

    eventGroups: [
      {
        name: 'alerts'
        eventGroupConfiguration: '{}'
        events: [
          {
            name: 'temperaturethresholdalert'
            dataSource: 'temperaturethreshold'
            eventConfiguration: '{}'
            destinations: [
              {
                target: 'Mqtt'
                configuration: {
                  topic: 'azure-iot-operations/events/my-sse-asset'
                  qos: 'Qos1'
                  retain: 'Never'
                  ttl: 3600
                }
              }
            ]
          }
        ]
      }
    ]
  }
}
```

---
