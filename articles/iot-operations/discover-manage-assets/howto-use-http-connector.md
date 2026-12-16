---
title: How to use the connector for HTTP/REST
description: Use the operations experience, Azure CLI, or Bicep to configure HTTP/REST devices, datasets, and management actions.
author: yujinkim-msft
ms.author: yujinkim
ms.service: azure-iot-operations
ms.subservice: azure-akri
ms.topic: how-to
ms.date: 11/06/2026
ai-usage: ai-assisted

#CustomerIntent: As an industrial edge IT or operations user, I want to configure my Azure IoT Operations environment so that I can collect data from HTTP/REST endpoints and invoke operations on them.
---

# Configure the connector for HTTP/REST

In Azure IoT Operations, the connector for HTTP/REST enables access to data from REST endpoints exposed by HTTP services.

[!INCLUDE [iot-operations-asset-definition](../includes/iot-operations-asset-definition.md)]

[!INCLUDE [iot-operations-device-definition](../includes/iot-operations-device-definition.md)]

The following table summarizes the features the connector for HTTP/REST currently supports:

| Feature | Supported | Notes |
|---------|:---------:|-------|
| Username/password authentication | Yes | Basic HTTP authentication |
| X.509 user certificates (mTLS) | Yes | Certificates for client authentication and authorization |
| Anonymous access | Yes | For testing purposes |
| Southbound certificate trust list | Yes | For secure TLS connections to the HTTP endpoint |
| OpenTelemetry integration | Yes | |
| Management actions | Yes | On-demand HTTP requests using `Call` actions with GET, POST, PUT, PATCH, or DELETE |
| Automatic retries | Yes | Dataset sampling supports retries. For management actions, automatic retries apply only to GET, PUT, and DELETE. |
| WASM data transformation | Yes | Optionally transform incoming dataset data |
| Schema generation | Yes | Registers inferred dataset schemas with the schema registry |

For each configured dataset, the connector for HTTP/REST:

1. Performs a GET request to the address specified in the device endpoint and appends the dataset's data source from the asset.
1. Generates a message schema for each dataset based on the data it receives, and registers it with the schema registry in Azure Device Registry.
1. Forwards the data to the specified destination.

This article explains how to use the connector for HTTP/REST to perform tasks such as:

- Define the devices that connect HTTP sources to your Azure IoT Operations instance.
- Add assets, and define the data points to enable the data flow from the HTTP source to the MQTT broker or [broker state store](../develop-edge-apps/overview-state-store.md).
- Configure and run management actions to invoke HTTP operations on demand.

## Prerequisites

[!INCLUDE [prereq-deployed-instance](../includes/prereq-deployed-instance.md)]

[!INCLUDE [prereq-azure-cli](../includes/prereq-azure-cli.md)]

[!INCLUDE [iot-operations-entra-id-setup](../includes/iot-operations-entra-id-setup.md)]

Your IT administrator must configure the connector for HTTP/REST template for your Azure IoT Operations instance in the Azure portal.

You need any credentials required to access the HTTP source. If the HTTP source requires authentication, you need to create a Kubernetes secret that contains the username and password for the HTTP source.

### HTTP/REST connector template instance

Before an OT user can create a device that uses the connector for HTTP/REST, an IT administrator must add an HTTP/REST connector template instance to your Azure IoT Operations instance. To learn more, see [Create and manage connector template instances](howto-manage-connector-templates.md).

## Configure a certificate trust list for the connector

[!INCLUDE [connector-certificate-application](../includes/connector-certificate-application.md)]

## Create a device

To configure the connector for HTTP/REST, first create a device that defines the connection to the HTTP source. The device includes the URL of the HTTP source and any credentials you need to access the HTTP source:

# [Operations experience](#tab/portal)

1. In the operations experience web UI, select **Devices** in the left navigation pane. Then select **Create new**.

1. Enter a name for your device, such as `http-connector`. To add the endpoint for the connector for HTTP/REST, select **New** on the **Microsoft.Http** tile.

1. Add the details of the endpoint for the connector for HTTP/REST including any authentication credentials:

    :::image type="content" source="media/howto-use-http-connector/add-http-connector-endpoint.png" alt-text="Screenshot that shows how to add a connector for HTTP/REST endpoint." lightbox="media/howto-use-http-connector/add-http-connector-endpoint.png":::

    Select **Apply** to save the endpoint.

1. On the **Device details** page, select **Next** to continue.

1. On the **Add custom property** page, add any other properties you want to associate with the device. For example, you might add a property to indicate the manufacturer of the camera. Then select **Next** to continue.

1. On the **Summary** page, review the details of the device and select **Create** to create the asset.

1. After the device is created, you can view it in the **Devices** list:

    :::image type="content" source="media/howto-use-http-connector/http-connector-device-created.png" alt-text="Screenshot that shows the list of devices." lightbox="media/howto-use-http-connector/http-connector-device-created.png":::

# [Azure CLI](#tab/cli)

Run the following commands:

```azurecli
az iot ops ns device create -n http-connector -g {your resource group name} --instance {your instance name} 

az iot ops ns device endpoint inbound add rest --device http-connector -g {your resource group name} -i {your instance name}  --name http-connector-0 --endpoint-address "https://rest-http-connector-0"
```

To learn more, see [az iot ops ns device](/cli/azure/iot/ops/ns/device).

# [Bicep](#tab/bicep)

Deploy the following Bicep template to create a device with an inbound endpoint for the HTTP/REST connector. Replace the placeholders `<AIO_NAMESPACE_NAME>` and `<CUSTOM_LOCATION_NAME>` with your Azure IoT Operations namespace name and custom location name respectively:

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
  name: 'http-connector'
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
        'http-connector-0': {
          endpointType: 'Microsoft.Http'
          address: 'https://rest-http-connector-0'
        }
      }
    }
  }
}
```

This configuration deploys a new `device` resource called `http-connector` to the cluster with an inbound endpoint called `http-connector-0`.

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

To define an asset that publishes data points from the HTTP endpoint, follow these steps:

# [Operations experience](#tab/portal)

1. In the operations experience web UI, select **Assets** in the left navigation pane. Then select **Create asset**.

1. Select the inbound endpoint for the connector for HTTP/REST that you created in the previous section.

1. Enter a name for your asset, such as `myrestasset`.

1. Add any custom properties you want to associate with the asset. For example, you might add a property to indicate the manufacturer of the camera. Select **Next** to continue.

A dataset defines where the connector sends the data it collects from a collection of data points. An HTTP/REST asset can have multiple datasets. To create a dataset:

1. Select **Create dataset**.

1. Enter the details for the dataset such as its name, data source, sampling interval, and destination. For HTTP/REST assets, the data source is the path on the REST endpoint. For HTTP/REST assets, the destination is either an MQTT topic or a [broker state store](../develop-edge-apps/overview-state-store.md) key. For example:

    :::image type="content" source="media/howto-use-http-connector/create-dataset.png" alt-text="Screenshot that shows how to create a dataset in the operations experience." lightbox="media/howto-use-http-connector/create-dataset.png":::

    To transform the incoming data, add the URL of a WebAssembly (WASM) module in the **Transform** field. To learn more, see [Transform incoming data](#transform-incoming-data).

1. Select **Create and next** to create the dataset.

    > [!TIP]
    > Use the **Manage default settings** option to configure default dataset settings such as the sampling interval.

1. On the **Review** page, review the details of the asset and select **Create** to create the asset. After a few minutes, the asset is listed on the **Assets** page:

    :::image type="content" source="media/howto-use-http-connector/http-asset-created.png" alt-text="Screenshot that shows the list of assets." lightbox="media/howto-use-http-connector/http-asset-created.png":::

# [Azure CLI](#tab/cli)

Run the following commands:

```azurecli
az iot ops ns asset rest create --name myrestasset --instance {your instance name} -g {your resource group name} --device http-connector --endpoint http-connector-0

az iot ops ns asset rest dataset add --asset myrestasset --instance {your instance name} -g {your resource group name} --name weatherdata --data-source "/api/weather" --dest topic="azure-iot-operations/data/env" retain=Never qos=Qos1 ttl=3600 --sampling-int 30000
```

For more information, see [az iot ops ns asset rest](/cli/azure/iot/ops/ns/asset/rest).

# [Bicep](#tab/bicep)

Deploy the following Bicep template to create an asset that publishes messages from the device shown previously to an MQTT topic. The data source of the dataset defines the path on the REST endpoint to query. Replace the placeholders `<AIO_NAMESPACE_NAME>` and `<CUSTOM_LOCATION_NAME>` with your Azure IoT Operations namespace name and custom location name respectively:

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
  name: 'myrestasset'
  parent: adrNamespace
  location: resourceGroup().location
  extendedLocation: {
    type: 'CustomLocation'
    name: customLocation.id
  }
  properties: {
    displayName: 'myrestasset'
    description: 'An example HTTP asset'
    enabled: true

    deviceRef: {
      deviceName: 'http-connector'
      endpointName: 'http-connector-0'
    }

    defaultDatasetsConfiguration: '{}'
    defaultEventsConfiguration: '{}'

    datasets: [
      {
        name: 'weatherdata'
        dataSource: '/api/weather'
        datasetConfiguration: '{"samplingIntervalInMilliseconds":20000}'
        destinations: [
          {
            target: 'Mqtt'
            configuration: {
              topic: 'azure-iot-operations/data/env'
              qos: 'Qos1'
              retain: 'Never'
              ttl: 3600
            }
          }
        ]
      }
    ]
  }
}

```

---

## Configure and run management actions

Management actions let you make on-demand HTTP requests independently of periodic dataset sampling. An asset can have both datasets and management groups. Each management group contains the actions that you want to expose.

The connector for HTTP/REST supports the `Call` action type only. Use `Call` for every supported HTTP method, including GET and DELETE. Select the HTTP method by setting `httpMethod` in the action configuration; don't select the `Read` or `Write` action type for an HTTP operation. The only supported property in the action configuration is `httpMethod`.

### Management action prerequisites

- Create a device and asset as described earlier in this article. Actions reuse the device endpoint's URL, authentication, and connector certificate trust list.
- Before you run actions from the operations experience or Azure CLI, [enable management actions on your Azure IoT Operations instance](howto-use-management-actions.md#enable-management-actions). Defining an action doesn't provision the cloud request and response routing. Use `az iot ops mgmt-actions show` as described in that article to verify the setup.

The following examples use the asset `myrestasset` and a management group named `http-actions`. If you use different names, update the commands and MQTT topics to match.

Use your HTTP API's documentation to choose the operation's path, HTTP method, and request payload. The following example defines a `Call` action named `invoke-operation` using POST and an illustrative path, `api/operation`. Replace the path, method, and payload with values supported by your API.

An action's **Target URI** identifies the HTTP path, resolved against the device endpoint URL. The target must use the same scheme, host, and port as the device endpoint. HTTP redirects aren't followed.

Its **Topic** is the MQTT request topic on the Azure IoT Operations broker, not an HTTP path or a telemetry destination. The example uses `azure-iot-operations/asset-operations/myrestasset/http-actions/invoke-operation`.

### Configure a management group and action

Choose one of the following configuration methods.

# [Operations experience](#tab/portal)

1. In the operations experience, select **Assets** and open `myrestasset`.

1. Select the **Management groups** tab, and then select **Add management group**. Name the group `http-actions` and set its default timeout to 30 seconds.

1. Within the group, select **Add action**. Configure the action:

    - **Name**: `invoke-operation`
    - **Action type**: `Call`
    - **Target URI**: `api/operation`
    - **Topic**: `azure-iot-operations/asset-operations/myrestasset/http-actions/invoke-operation`
    - In the action configuration, set `httpMethod` to `POST`.

1. Save your changes.

# [Azure CLI](#tab/cli)

Create the management group:

```azurecli
az iot ops ns asset mgmt-group add \
    --instance "<instance-name>" \
    --resource-group "<resource-group>" \
    --asset myrestasset \
    --name http-actions \
    --default-timeout 30
```

Add the action:

```azurecli
az iot ops ns asset mgmt-action add \
    --instance "<instance-name>" \
    --resource-group "<resource-group>" \
    --asset myrestasset \
    --group http-actions \
    --name invoke-operation \
    --action-type Call \
    --target-uri api/operation \
    --topic azure-iot-operations/asset-operations/myrestasset/http-actions/invoke-operation \
    --action-config '{"actionConfiguration":{"httpMethod":"POST"}}'
```

The `--action-config` input wraps the connector configuration in an `actionConfiguration` object. The CLI validates the configuration against the connector template and serializes it for the asset.

For more information, see [az iot ops ns asset mgmt-group](/cli/azure/iot/ops/ns/asset/mgmt-group) and [az iot ops ns asset mgmt-action](/cli/azure/iot/ops/ns/asset/mgmt-action).

# [Bicep](#tab/bicep)

Add the following `managementGroups` property inside the asset resource's `properties` block in the template from [Create an asset](#create-an-asset):

```bicep
managementGroups: [
  {
    name: 'http-actions'
    defaultTimeoutInSeconds: 30
    actions: [
      {
        name: 'invoke-operation'
        actionType: 'Call'
        targetUri: 'api/operation'
        topic: 'azure-iot-operations/asset-operations/myrestasset/http-actions/invoke-operation'
        actionConfiguration: '{"httpMethod":"POST"}'
      }
    ]
  }
]
```

Unlike the CLI input wrapper, the Bicep `actionConfiguration` property contains a JSON-encoded string.

Keep the asset's existing device reference, datasets, and other configuration in the template, then redeploy it. For deployment steps, see [Deploy resources with Bicep and Azure CLI](/azure/azure-resource-manager/bicep/deploy-cli).

---

### Execute a management action

Follow [Execute a management action](howto-use-management-actions.md#execute-a-management-action) to invoke an action from the operations experience or Azure CLI. For the example in this article, use asset `myrestasset`, group `http-actions`, and action `invoke-operation`. Deploying a Bicep definition doesn't execute the action.

Supply the request payload required by your HTTP API. For GET and DELETE, leave the payload empty and omit the CLI's `--payload` option. Don't submit `{}`: it's a nonempty payload and the connector rejects it.

### Management action behavior and limitations

| HTTP method | Request payload | Automatic retries |
|-------------|-----------------|-------------------|
| GET, DELETE | Must be empty. The connector doesn't send a request body or Content-Type header. | Yes |
| PUT | Forwards the invocation payload and content type. | Yes |
| POST, PATCH | Forwards the invocation payload and content type. | No |

The HTTP timeout uses the action's `timeoutInSeconds`, otherwise the group's `defaultTimeoutInSeconds`, otherwise 30 seconds.

The connector returns the API's response body and content type, defaulting to `application/json` if the content type is missing. HTTP 4xx and 5xx responses report an application error and preserve the response body when available. Transport failures and timeouts report an error without a response body.

Dataset WASM transformations and inferred schemas don't apply to management actions.

## Transform incoming data

[!INCLUDE [connector-transform-incoming-data](../includes/connector-transform-incoming-data.md)]

## Related content

- [Enable and run management actions](howto-use-management-actions.md)
- [Understand assets and devices](concept-assets-devices.md)
