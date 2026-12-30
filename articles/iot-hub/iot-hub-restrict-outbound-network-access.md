---
title: Restrict IoT Hub outbound network access and data loss prevention
description: This article describes how to configure IoT Hub to egress to trusted locations only.
author: dimatx

ms.author: dimatokar
ms.service: azure-iot-hub
ms.topic: how-to
ms.date: 08/13/2025
ms.custom: ['Role: Cloud Development']
---

# Restrict outbound network access for Azure IoT Hub

IoT Hub supports data egress to other services through [routing to custom endpoints](iot-hub-devguide-messages-d2c.md), [file upload](iot-hub-devguide-file-upload.md), and [device identity export](iot-hub-bulk-identity-mgmt.md). For extra security in an enterprise environment, use the `restrictOutboundNetworkAccess` API to restrict an IoT hub egress to only explicitly approved destinations. Currently, this feature isn't available in Azure portal.

## Enabling the restriction

To enable the feature, use any method to update the IoT Hub resource properties (a `PUT`) to set the `restrictOutboundNetworkAccess` to `true` while including an `allowedFqdnList` containing Fully Qualified Domain Names (FQDNs) as an array. 

Use the exact FQDN for each destination. For a custom Event Hubs route, use the [host name assigned to the Event Hubs namespace](../event-hubs/partitioned-dns.md#namespace-endpoint). For the IoT hub's built-in endpoint, use the host name shown for that endpoint in the Azure portal. The following example uses a legacy host for the custom route.

The following example shows the JSON to use with the [IoT Hub Resource - Create Or Update](/rest/api/iothub/iothubresource/createorupdate) method:

```json
{
...
            "properties": {
              ...
                "restrictOutboundNetworkAccess": true,
                "allowedFqdnList": [
                    "my-eventhub.servicebus.windows.net",
                    "iothub-ns-built-in-endpoint-2917414-51ea2487eb.servicebus.windows.net"
                ]
              ...
            },
            "sku": {
                "name": "S1",
                "capacity": 1
            }
        }
    }
}
```
To make the same update using Azure CLI, replace the example FQDNs with the actual destination hosts and run:

```azurecli-interactive
az resource update -n <iothubName> -g <resourceGroupName> --resource-type Microsoft.Devices/IotHubs --set properties.restrictOutboundNetworkAccess=true properties.allowedFqdnList="['my-eventhub.servicebus.windows.net','iothub-ns-built-in-endpoint-2917414-51ea2487eb.servicebus.windows.net']"
```

## Restricting outbound network access with existing routes

Once `restrictOutboundNetworkAccess` is set to `true`, attempts to emit data to destinations outside of the allowed FQDNs fail. Even existing configured routes stop working if the custom endpoint isn't included in the allowed FQDN list.

## Built-in endpoint

If `restrictOutboundNetworkAccess` is set to `true`, the built-in event hub compatible endpoint isn't exempt for the restriction. In other words, you must include the built-in endpoint FQDN in the allowed FQDN list for it to continue to work.

## Next steps

- To use managed identity for data egress, see [IoT Hub support for managed identities](iot-hub-managed-identity.md).
- To restrict inbound network access, see [Managing public network access for your IoT hub](iot-hub-public-network-access.md) and [IoT Hub support for virtual networks with Azure Private Link](virtual-network-support.md).
