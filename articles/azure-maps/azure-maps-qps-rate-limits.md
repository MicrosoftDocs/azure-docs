---
title: Azure Maps QPS rate limits
description: Azure Maps limitation on the number of Queries Per Second.
author: faterceros
ms.author: aterceros
ms.date: 08/28/2026
ms.topic: quickstart
ms.service: azure-maps
ms.subservice: general
---

# Azure Maps QPS rate limits

Azure Maps doesn't have any maximum daily limits on the number of requests that can be made, however there are limits to the maximum number of queries per second (QPS).

The following table shows the default QPS usage limit for each Azure Maps service.

| Azure Maps service | Default QPS limit |
| ------------------ | :---------------: |
| Copyright service | 10 |
| Geolocation service | 50 |
| Render service - Road tiles | 500 |
| Render service - Satellite tiles | 250 |
| Render service - Static maps | 50 |
| Render service - Traffic tiles | 50 |
| Render service - Weather tiles | 100 |
| Route service - Batch | 10 |
| Route service - single request | 50 |
| Search service - Batch | 10 |
| Search service - single request | 500 |
| Search service - single request reverse | 250 |
| Search service - single request geocode autocomplete | 100 |
| Timezone service | 50 |
| Traffic service | 50 |
| Weather service | 50 |

When you reach a QPS limit, the service returns an HTTP 429 error. To request an increase for an eligible limit, create an Azure Maps *Technical* support request in the [Azure portal].

## Strategies for Reducing QPS usage

Before requesting an increase in QPS limit, consider revisit the architecture of your application to see if a more optimial solution could be implemented. In most cases high QPS requirements are a by product of a basic solution that works but isn't scalable. The higher the QPS, the more billable transactions that will be generated which can create unexpected costs. Here are some common scenarios with basic solutions that work but can generate a high volume of requests and costs, and an optimial solution that is much more scalable:

* Geocoding a large number of addresses
    * **Basic solution** - Make a request for each address to the geocoding service.
    * **Optimial solution** - Leverage the [Batch Geocoding API] to geocode up to a hundred addresses per request. Store the results (allowed by the terms of use). Leverage data store for repeat address requests rather than calling the geocoding service again.
* Calculating estimated arrival time of a tracked vehicle
    * **Basic solution**: Make requests to the routing service for each vehicle to calculate a new route
    * **Optimial solution #1**: Cache the route path from the routing service and only request a new route if the vehicle is off the perscribed path. Here is an open source solution that leverages Azure Maps to [calculate Estimated Times of Arrival].
    * **Optimial solution #2**: If a visible route line isn't required, leverage the [Route Matrix API] and calculate remaining travel times in batches for multiple vehicles. This not only reduces the number of requests to the routing service, but can significantly reduce costs as the Matrix service generates one (1) transaction for four (4) matrix cells (routes).

## Next steps

Learn more about Azure Maps transactions and usage metrics with the following resources. 

> [!div class="nextstepaction"]
> [Understand Azure Maps transactions]

> [!div class="nextstepaction"]
> [View Azure Maps API usage metrics]

[Azure portal]: https://portal.azure.com/
[Batch Geocoding API]: /rest/api/maps/search/get-geocoding-batch
[calculate Estimated Times of Arrival]: https://github.com/rbrundritt/AzureMapsRouteEtaService
[Route Matrix API]: /rest/api/maps/route/post-route-matrix
[Understand Azure Maps transactions]: understanding-azure-maps-transactions.md
[View Azure Maps API usage metrics]: how-to-view-api-usage.md