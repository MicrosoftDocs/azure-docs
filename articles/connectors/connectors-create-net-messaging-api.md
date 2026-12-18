---
title: Connect to AMQP 1.0 and ActiveMQ Classic brokers from Standard workflows
description: Use the NMS built-in connector in Azure Logic Apps Standard to connect to AMQP 1.0 brokers and ActiveMQ Classic over OpenWire.
services: azure-logic-apps
ms.suite: integration
ms.topic: how-to
ai-usage: ai-assisted
ms.update-cycle: 365-days
ms.date: 12/14/2026
# Customer intent: As an integration developer, I want to send and receive messages from a messaging broker by using a Standard workflow in Azure Logic Apps.
---

# Connect to AMQP 1.0 and ActiveMQ Classic brokers from Standard workflows in Azure Logic Apps

[!INCLUDE [logic-apps-sku-standard](../../includes/logic-apps-sku-standard.md)]

Use one **NMS** built-in connector to connect Standard workflows to messaging brokers that expose one of two supported wire protocols: AMQP 1.0 or OpenWire for ActiveMQ Classic. Choose the `Amqp` provider for an AMQP 1.0 endpoint or the `ActiveMQ` provider for an OpenWire endpoint. An ActiveMQ broker can also use the `Amqp` provider if it exposes an AMQP 1.0 endpoint.

The connector uses [Apache's .NET Messaging API (NMS)](https://activemq.apache.org/components/nms/). It isn't a generic client for arbitrary JMS endpoints; the broker must support AMQP 1.0 or OpenWire. You can send and receive queue and topic messages, start workflows from queue or topic messages, manage durable subscriptions, and acknowledge peek-locked messages. The `ActiveMQ` provider also supports advisory triggers. The connector is available in public preview.

## Connector technical reference

The NMS built-in connector runs in the Azure Logic Apps runtime and appears under the **Built-in** filter in the connector gallery. It provides these two provider choices:

| Provider | Supported endpoint | Example endpoint |
| --- | --- | --- |
| `ActiveMQ` | ActiveMQ Classic over OpenWire | `activemq:tcp://broker.example.com:61616` |
| `Amqp` | Any broker endpoint that supports AMQP 1.0, including an ActiveMQ broker configured with an AMQP 1.0 listener | `amqp://broker.example.com:5672` |

Choose the provider based on the protocol enabled on the broker's listener, not only the broker's product name. OpenWire and AMQP 1.0 are distinct wire protocols; use the corresponding provider and listener port. The ports in this table are examples; use your broker's actual listener configuration.

### Triggers and actions

The connector provides triggers that receive batches of queue messages or topic subscription messages. Choose an acknowledgment mode that matches your processing requirements:

- **Automatic acknowledgment**: Messages are acknowledged when the trigger dispatches them to the workflow.
- **Peek-lock**: The trigger retains the message session for an explicit acknowledgment action. Use the trigger's context in the acknowledgment action to complete or abort the session. Peek-lock requires stateful mode and affinity for the Standard logic app.

Only the `ActiveMQ` provider supports triggers for ActiveMQ advisory topic events, with either acknowledgment mode. Advisory triggers have a different input and output contract from ordinary message triggers.

Actions support sending and receiving messages, acknowledging a peek-locked session, managing durable subscriptions, and checking access to a queue or topic destination.

### Destination and message settings

The following table summarizes the main settings to provide after you select an operation:

| Operation | Required settings | Optional settings and considerations |
| --- | --- | --- |
| Queue trigger | Queue name (`destinationName`). Queue trigger names must be 1–48 characters. | Message ID, correlation ID, and type selectors; maximum messages per batch (default 20); maximum batch size in MB (no byte limit when omitted). |
| Topic trigger | Topic name (`destinationName`). For a durable subscription, also provide the durable setting and subscription name. A durable subscription requires a subscription name. | The same selectors and batch limits as queue triggers. |
| Receive action | Destination name. For topic actions, also provide the durable setting and subscription name when using a durable subscription. | The same selectors and batch limits as triggers. Receive actions default to a maximum of 20 messages per batch. |
| Send action | Destination name, whether the destination is a topic, message content, and content type (`Text` or `Bytes`). Bytes content must use the connector's enveloped binary format. | Delivery mode, priority, time to live, correlation ID, reply-to destination, and custom message properties. The connector defaults to persistent delivery and normal priority. Although the designer exposes a type header option, it currently doesn't set the outgoing message's NMS type header. |
| Acknowledge session action | The `sessionId` from a peek-lock operation and an acknowledgment choice: `Commit` or `Abort`. | Use the trigger's context in the same workflow run so the acknowledgment is routed to the worker that owns the peek-locked session. |
| Check destination access action | Destination type (`Queue` or `Topic`), destination name, and confirmation that the broker doesn't automatically create destinations. | Checks read access by browsing a queue or by creating and removing a non-durable topic subscription. For a queue, you can instead check write access, which creates and removes a producer without sending a message and can emit advisory messages. The action doesn't send, receive, or delete messages, and it doesn't verify settlement or durable subscription permissions. |
| ActiveMQ advisory trigger | ActiveMQ provider, an allowed advisory category, and any destination filters required for that category. | Advisory triggers process one event per batch and don't use the ordinary message selectors. |

For queue receive operations, the destination name must be 1–48 characters. Topic trigger manifests don't declare the same length constraint; topic receive actions do. Message ID, correlation ID, and type selectors are combined with AND, so using multiple selectors can exclude messages that would match only some of them.

ActiveMQ advisory triggers consume advisory events; they aren't point-in-time destination health checks. Advisory events must be enabled and authorized on the broker. NoConsumer advisory messages must have a text or bytes body; other advisory types are read from their structured payload. Validate the specific advisory event types you plan to use.

## Prerequisites

- An Azure account and subscription. If you don't have an Azure subscription, [sign up for a free Azure account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- A [Standard logic app resource and workflow](../logic-apps/create-single-tenant-workflows-azure-portal.md). To use an NMS trigger, start with a blank workflow. To add an NMS action, start with a workflow that already has a trigger.
- A broker with an OpenWire or AMQP 1.0 endpoint, a queue or topic appropriate for your scenario, and credentials with the required permissions.
- Network connectivity from the logic app to the broker hostname and port. For a private endpoint, configure the required virtual network integration, DNS, routing, and firewall rules. For more information, see [Secure traffic between Standard workflows and virtual networks](../logic-apps/secure-single-tenant-workflow-virtual-network-private-endpoint.md).
- For TLS, a broker certificate and any client certificate required by your broker. See [Authentication and TLS](#authentication-and-tls).

## Authentication and TLS

The connection uses a username and password and supports plaintext transport, server-authenticated TLS, and mutual TLS. Use TLS to protect credentials and messages in transit.

With one-way TLS, the logic app validates the broker's server certificate. With mutual TLS, the logic app also presents a client certificate that the broker must trust. For a client certificate, add a certificate with its private key to the Standard logic app, make it available to the app, and specify its thumbprint in the NMS connection. For more information about managing certificates, see [Add and manage TLS/SSL certificates in Azure App Service](../app-service/configure-ssl-certificate.md).

The connector normally accepts a server certificate when standard TLS validation succeeds. It also supports a thumbprint-based trust override for private or self-signed certificates. The override matches the certificate presented by the broker, not its issuing CA certificate, and can accept that certificate when standard validation reports errors. Use the override only when you understand and accept this behavior. To configure it, add the certificate thumbprints, separated by commas, to the `Microsoft.Azure.Workflows.TrustedRootCertificateThumbprints` application setting, or to `local.settings.json` for local development. This setting applies to the whole logic app, not only to NMS connections.

[!INCLUDE [secrets-guidance](../logic-apps/includes/secrets-guidance.md)]

## Create an NMS connection

1. In the [Azure portal](https://portal.azure.com), open your Standard logic app workflow in the designer.

1. Follow the general steps to [add a trigger](../logic-apps/add-trigger-action-workflow.md#add-trigger) or [add an action](../logic-apps/add-trigger-action-workflow.md#add-action). Search for **NMS**, and select the built-in operation that you want.

  
   :::image type="content" source="media/connectors-create-net-messaging-api/net-built-in-search.png" alt-text="Screenshot that shows a search of NMS connector in designer." lightbox="media/connectors-create-net-messaging-api/net-built-in-search.png":::



1. Create a connection with the following information:

   | Connection setting | Description |
   | --- | --- |
   | Provider type | Select `ActiveMQ` for OpenWire or `Amqp` for AMQP 1.0. |
   | Security mode | Select the mode that matches the broker's transport and authentication configuration. |
   | Primary host and port | Enter the broker hostname and its listener port for the selected protocol. |
   | Username and password | Enter credentials authorized to access the broker and destination. |
   | Client certificate thumbprint | For mutual TLS, specify the thumbprint of the client certificate available to the logic app. |
   | Failover settings | If you enable failover, provide the additional broker endpoints and configure reconnect settings as needed. |


      :::image type="content" source="media/connectors-create-net-messaging-api/net-create-connection.png" alt-text="Screenshot that shows the creation of an NMS connection in designer." lightbox="media/connectors-create-net-messaging-api/net-create-connection.png":::

1. Create the connection, and provide the operation's required settings, such as the queue or topic and any subscription details.

1. Save your workflow.

## Add an NMS trigger

> [!IMPORTANT]
> Peek-lock triggers require stateful mode and affinity. Before using peek-lock, [enable stateful mode for the NMS built-in connector](enable-stateful-affinity-built-in-connectors.md) and configure the required virtual network integration and private ports.

1. In a blank Standard workflow, [add an NMS built-in trigger](../logic-apps/add-trigger-action-workflow.md#add-trigger) for a queue, topic subscription, or ActiveMQ advisory event.

1. Create or select an NMS connection. Specify the destination and other settings required by the trigger, such as the subscription and message batch settings.

      :::image type="content" source="media/connectors-create-net-messaging-api/net-activemq-advisory-trigger.png" alt-text="Screenshot that shows the creation of an advisory trigger." lightbox="media/connectors-create-net-messaging-api/net-activemq-advisory-trigger.png":::

1. Add the actions that process the trigger output.

1. For a peek-lock trigger, add the NMS acknowledge session action. Pass the session context from the trigger and choose whether to complete or abort the session. Configure your workflow so that the appropriate acknowledgment runs for both successful and unsuccessful processing paths. Acknowledgment completes or aborts every message received in the same peek-lock session batch, not only the current message. To settle each message individually, set the trigger's **Max message count** to 1.



1. Save your workflow.

In stateful workflows, automatic acknowledgment occurs after the trigger dispatches the run, before the workflow finishes. In stateless workflows, it occurs after the run completes. If dispatch fails, the messages are rolled back for redelivery. Use peek-lock when your workflow needs to explicitly commit or abort a message after processing, and acknowledge before the lock expires. A worker restart or scale-in can also cause the session context to be lost. If acknowledgment returns `410 Gone`, retrying won't restore that context; check workflow run history and broker state to determine whether messages were committed or can be redelivered. Design message processing to handle redelivery and avoid unintended duplicate effects.

A durable topic subscription permits only one active consumer at a time. While a peek-locked batch is waiting for acknowledgment, another consumer can't process messages from that subscription.

## Add an NMS action

1. Open a Standard workflow that already has a trigger.

1. [Add the NMS built-in action](../logic-apps/add-trigger-action-workflow.md#add-action) that you want, such as an action to send a queue message.

1. Create or select an NMS connection. Provide the destination and other required action settings. For a send action, provide the message content.

1. Save your workflow.

## Test your workflow

1. Run the workflow or send a test message to the destination monitored by your trigger.
1. In the workflow's **Run history**, open the run and review the inputs and outputs for each operation.
1. For a send action, verify that the message reached the intended destination. For a peek-lock trigger, verify the acknowledgment outcome and check the broker for the expected message disposition.

## Troubleshoot problems

### Connection or authentication failures

- Confirm that the provider matches the broker listener protocol and port. An OpenWire provider can't connect to an AMQP listener, or vice versa.
- Check DNS, routing, firewall rules, credentials, and broker permissions from the logic app's network environment.
- For TLS, check the broker certificate and hostname, and verify that the broker uses the expected TLS listener. For mutual TLS, check that the client certificate is available to the app, has a private key, and is trusted by the broker.
- If failover is enabled, verify the additional broker endpoints and their network accessibility.

### Messages aren't received

- Verify the queue or topic, subscription, and broker permissions.
- Check message filters. Message ID, correlation ID, and type filters are combined with AND, so a restrictive filter can exclude available messages.
- For peek-lock workflows, inspect the acknowledgment action and its session context. An expired or lost session context can't be recovered by retrying the acknowledgment.

## Related content

- [Built-in connectors in Azure Logic Apps](built-in.md)
- [Create Standard workflows in Azure Logic Apps](../logic-apps/create-single-tenant-workflows-azure-portal.md)
