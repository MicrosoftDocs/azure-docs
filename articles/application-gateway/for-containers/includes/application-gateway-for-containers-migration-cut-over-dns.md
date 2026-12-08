---
author: JackStromberg
ms.author: jstrom
ms.service: azure-application-gateway-containers
ms.topic: include
ms.date: 11/24/2026
---

1. **Lower the TTL** of each record you move to 60 seconds, or the lowest value your provider allows, ahead of time. Wait for the old TTL to expire before you continue.

1. **Point the hostname at the frontend.** Application Gateway for Containers frontends are FQDNs that resolve to anycast IP addresses, so create a **CNAME** record to the frontend FQDN instead of an A record to an IP address. An apex domain can't be a CNAME. Use your DNS provider's alias or CNAME-flattening feature for apex records.

1. **Update upstream systems** at the same time: Azure Front Door origins, Traffic Manager endpoints, and firewall or partner allow lists. Use the frontend FQDN rather than a resolved IP address.

1. **Watch traffic drain** from your current ingress controller, and watch Application Gateway for Containers [metrics](../application-gateway-for-containers-metrics.md) for the new traffic. Plan the cutover for a low-traffic period.

1. Keep the TTL low for a few hours, then raise it back to its normal value.
