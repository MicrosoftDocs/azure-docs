---
author: JackStromberg
ms.author: jstrom
ms.service: azure-application-gateway-containers
ms.topic: include
ms.date: 11/24/2026
---

Private ingress works differently from a private IP address on a load balancer or Application Gateway. A private frontend has no public IP address and no private IP address in your virtual network. Clients reach it only through Azure Private Link private endpoints that you create in their virtual networks and approve. This setup also works across virtual networks, subscriptions, tenants, and regions.

One Application Gateway for Containers resource can have a public and a private frontend at the same time, each with its own Gateway, routes, and WAF policy.

Requirements:

- ALB Controller 1.13.0 or later, installed with Helm.
- An association created on or after April 23, 2026.

> [!NOTE]
> The ALB Controller add-on is in preview and doesn't support private frontends.

How you create it depends on your deployment strategy. In both cases, check the `gatewayClassName` in the migration utility output, and set it to `azure-alb-internal` for workloads that move to a private frontend.

- **Managed by ALB Controller:** Set `gatewayClassName: azure-alb-internal` on the Gateway, and ALB Controller creates a private frontend.
- **BYO:** Create the frontend with `az rest`, REST API version 2026-03-01 or later, and `publicNetworkAccess` set to `disabled`. Then set `gatewayClassName: azure-alb-internal` on the Gateway and reference the frontend under `spec.addresses`.

Then create a private endpoint in each client network, approve it, and create a DNS record for your hostname that resolves to the private endpoint's IP address. For the full procedure, see [Configure private ingress with Gateway API](../how-to-private-ingress-gateway-api.md) and [Private ingress with Application Gateway for Containers](../private-ingress.md).

> [!NOTE]
> Clients that reached your current controller's private IP address through VNet peering or VPN connect through a private endpoint instead. Plan the private DNS changes as part of your cutover.
