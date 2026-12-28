---
title: Resource topology in Azure Enclave
description: View your Azure Enclave networking topology in the Azure portal, explore connections between resources, and download the diagram.
author: jadean-msft
ms.author: jadean
ms.topic: how-to
ms.service: azure-enclave
ai-usage: ai-assisted
ms.date: 12/28/2026
---

# Resource topology in Azure Enclave

Resource topology shows your Azure Enclave environment as an interactive diagram in the Azure portal. Use it to see how communities, enclaves, workloads, endpoints, connections, and transit hubs relate to each other, to troubleshoot connectivity, and to download a diagram of your network.

Resource topology is a preview feature. It's available in Azure commercial and Azure Government when you turn it on with a feature flag.

## Turn on resource topology

Open the Azure portal by using the link for your cloud. Each link includes the `feature.topology=true` feature flag.

| Cloud | Portal link with feature flag |
|-------|-------------------------------|
| Azure commercial | [Open the Azure portal with resource topology](https://portal.azure.com/?feature.topology=true#home) |
| Azure Government | [Open the Azure Government portal with resource topology](https://portal.azure.us/?feature.topology=true#home) |

The feature flag applies to the portal session that you open with the link. If you don't see **Topology**, open the link again.

## Prerequisites

- An Azure Enclave community.
- Read access to the resources that you want to see.

## View the topology

1. Open the Azure portal by using the [link for your cloud](#turn-on-resource-topology).
1. Go to an Azure Enclave resource, such as a community, enclave, or workload.
1. In the resource menu, under **Monitoring**, select **Topology**.

Topology is also available for community endpoints, enclave endpoints, enclave connections, transit hubs, and dedicated hubs. Some **Overview** pages, such as the community and enclave pages, include a **View Topology** link.

The community view shows the enclaves, community endpoints, and transit hubs in a community, and the connections between them.

[ ![Screenshot showing the topology of a community with its transit hub, enclaves, community endpoints, connection lines, and details pane.](./media/topology-community-view.png) ](./media/topology-community-view.png#lightbox)

## Explore the diagram

- Select a resource to see its details, such as its resource ID, provisioning state, location, networking settings, related resources, and connections.
- Select a connection line to see details about the connection, such as its source, destination, and rules.
- Select the arrow icon on a resource to open the view for that resource. Use the breadcrumb at the top of the diagram to go back.
- Select **Add filter** to limit the connections that the diagram highlights.
- Select a collapsed group, such as **Not in use**, to expand it.
- Select **Hide details** to make more room for the diagram.

You can drill into a workload to see its resource groups, subnets, and resources, and how they connect to endpoints.

[ ![Screenshot showing the topology of a workload inside an enclave with its subnets, resources, enclave endpoints, and connections to community endpoints.](./media/topology-enclave-view.png) ](./media/topology-enclave-view.png#lightbox)

## Download the topology

To save the current view, select **Download Topology**. The portal downloads an SVG file named `<resource-name>-topology.svg`. The file includes the time it was generated and a note that it shows only the resources that you can read.

The downloaded file contains resource names and network layout information. Store and share it according to your organization's security requirements.

## Considerations

- The topology shows only the resources that you can read. A diagram might not include every resource in your environment.
- If some resources can't be loaded, the portal shows a warning. Select **Retry** to load them.

## Related content

- [Observability in Azure Enclave](./observability.md)
- [Change analysis in Azure Enclave](./change-analysis.md)
- [What is a community?](./what-community.md)
- [What is an enclave connection?](./what-enclave-connection.md)
