---
title: Routing Architecture
titleSuffix: Azure Front Door
description: This article helps you understand the global view aspect of Front Door's architecture.
author: dburkhardtmsft
ms.author: dburkhardt
ms.service: azure-frontdoor
ms.topic: concept-article
ms.date: 02/24/2026
zone_pivot_groups: front-door-tiers
---

# Routing architecture overview

Azure Front Door traffic routing takes place over multiple stages. First, traffic is routed from the client to the Front Door. Then, Front Door uses your configuration to determine the origin to send the traffic to. The Front Door web application firewall, routing rules, rules engine, and caching configuration can all affect the routing process.

::: zone pivot="front-door-standard-premium"

The following diagram illustrates the routing architecture:

:::image type="content" source="media/front-door-routing-architecture/routing-process-classic.png" alt-text="Diagram that shows the Front Door routing architecture, including each step and decision point." lightbox="media/front-door-routing-architecture/routing-process-classic.png":::

::: zone-end

::: zone pivot="front-door-classic"

[!INCLUDE [Azure Front Door (classic) retirement notice](../../includes/front-door-classic-retirement.md)]

The following diagram illustrates the routing architecture:

:::image type="content" source="media/front-door-routing-architecture/routing-process-classic.png" alt-text="Diagram that shows the Front Door routing architecture, including each step and decision point." lightbox="media/front-door-routing-architecture/routing-process-classic.png":::

::: zone-end

The following sections describe these steps in detail.

::: zone pivot="front-door-standard-premium"

## Name resolution to Azure Front Door service returns PoP unicast IP

The client application initiates a connection intended for the origin behind Azure Front Door. The origin's domain name resolves to the Front Door's endpoint. The Front Door platform consumes health and availability signals from all the Front Door PoPs across the world. It determines the optimal PoP to serve the request and returns the unicast IP of that PoP. The client application makes direct connection to the IP address.

>[!WARNING]
>AFD Unicast routing determines the appropriate PoP during DNS resolution. When the end user's location isn't available from the request metadata, routing is based on the location of the DNS resolver. This condition means the request might not be routed to the PoP closest to the user. Learn more here: [Unicast routing architecture](https://github.com/MicrosoftDocs/azure-docs-pr/blob/main/articles/frontdoor/unicast-routing-architecture.md).

## Connect to Azure Front Door PoP Unicast IP

Client makes a direct connection to the returned IP address of the Front Door PoP location.

## Match request to a Front Door profile

When Front Door receives an HTTP request, it uses the request's `Host` header to match the request to the correct customer's Front Door profile. If the request is using a [custom domain name](standard-premium/how-to-add-custom-domain.md), the domain name must be registered with Front Door to enable requests to get matched to your profile.

::: zone-end

::: zone pivot="front-door-classic"

## Select and connect to the Front Door edge location

The user or client application initiates a connection to the Front Door. The connection terminates at an edge location closest to the end user. Front Door's edge location processes the request.

For more information about how requests are made to Front Door, see [Front Door traffic acceleration](front-door-traffic-acceleration.md).

## Match request to a front door

When Front Door receives an HTTP request, it uses the request's `Host` header to match the request to the correct customer's Front Door instance. If the request is using a [custom domain name](front-door-custom-domain.md), the domain name must be registered with Front Door to enable requests to get matched to your Front door.

::: zone-end

The client and server perform a TLS handshake using the TLS certificate you configured for your custom domain name, or by using the Front Door certificate when the `Host` header ends with `*.azurefd.net`.

## Evaluate WAF rules

::: zone pivot="front-door-standard-premium"

If your domain has Web Application Firewall enabled, WAF rules are evaluated.

::: zone-end

::: zone pivot="front-door-classic"

If your frontend has Web Application Firewall enabled, WAF rules are evaluated.

::: zone-end

If a rule gets violated, Front Door returns an error to the client and the request processing stops.

::: zone pivot="front-door-standard-premium"

## Match a route

Front Door matches the request to a route. Learn more about the [route matching process](front-door-route-matching.md).

The route specifies the [origin group](standard-premium/concept-origin.md) that the request should be sent to.

::: zone-end

::: zone pivot="front-door-classic"

## Match a routing rule

Front Door matches the request to a routing rule. Learn more about the [route matching process](front-door-route-matching.md).

The route specifies the [backend pool](front-door-backend-pool.md) that the request should be sent to.

::: zone-end

::: zone pivot="front-door-standard-premium"

## Evaluate rule sets

If you define [rule sets](front-door-rules-engine.md) for the route, they get process in the order configured. [Rule sets can override the origin group](front-door-rules-engine-actions.md#RouteConfigurationOverride) specified in a route. Rule sets can also trigger a redirection response to the request instead of forwarding it to an origin.

::: zone-end

::: zone pivot="front-door-classic"

## Evaluate rules engines

If you define [rules engines](front-door-rules-engine.md) for the route, they get process in the order configured. [Rules engines can override the backend pool](front-door-rules-engine-actions.md#route-configuration-overrides) specified in a routing rule. Rules engines can also trigger a redirection response to the request instead of forwarding it to a backend.

::: zone-end

## Return cached response

::: zone pivot="front-door-standard-premium"

If the Front Door routing rule has [caching](front-door-caching.md) enabled, and the Front Door edge location's cache includes a valid response for the request, then Front Door returns the cached response.

If caching is disabled or no response is available, the request is forwarded to the origin.

::: zone-end

::: zone pivot="front-door-classic"

If the Front Door routing rule has [caching](front-door-caching.md) enabled, and the Front Door edge location's cache includes a valid response for the request, then Front Door returns the cached response.

If caching is disabled or no response is available, the request is forwarded to the backend.

::: zone-end

::: zone pivot="front-door-standard-premium"

## Select origin

Front Door selects an origin to use within the origin group. Origin selection is based on several factors, including:

- Health of each origin, which Front Door monitors by using [health probes](front-door-health-probes.md).
- [Routing method](front-door-routing-methods.md) for your origin group.
- If you enable [session affinity](front-door-routing-methods.md#affinity)

## Forward the request to the origin

Finally, the request is forwarded to the origin.

::: zone-end

::: zone pivot="front-door-classic"

## Select backend

Front Door selects a backend to use within the backend pool. Backend selection is based on several factors, including:

- Health of each backend, which Front Door monitors by using [health probes](front-door-health-probes.md).
- [Routing method](front-door-routing-methods.md) for your backend pool.
- If you have enable [session affinity](front-door-routing-methods.md#affinity)

## Forward the request to the backend

Finally, the request is forwarded to the backend.

::: zone-end

## Next step

::: zone pivot="front-door-standard-premium"

> [!div class="nextstepaction"]
> [Create an Azure Front Door profile](standard-premium/create-front-door-portal.md)

::: zone-end

::: zone pivot="front-door-classic"

> [!div class="nextstepaction"]
> [Create an Azure Front Door (classic) profile](quickstart-create-front-door.md)

::: zone-end
