---
author: JackStromberg
ms.author: jstrom
ms.service: azure-application-gateway-containers
ms.topic: include
ms.date: 11/24/2026
---

Your current ingress controller keeps running until you remove it, so rollback only needs DNS:

1. Point the DNS records and upstream systems back at your current controller's frontend IP address.
1. Wait for the TTL to expire.
1. Fix the issue on the Application Gateway for Containers side, validate again, and repeat the cutover.

Rollback gets harder once you delete the Ingress resources or remove the controller. Keep both in place until traffic on your current controller stays at zero.
