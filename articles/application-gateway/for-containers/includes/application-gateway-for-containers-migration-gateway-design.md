---
author: JackStromberg
ms.author: jstrom
ms.service: azure-application-gateway-containers
ms.topic: include
ms.date: 11/24/2026
---

Plan for a small number of shared Gateways rather than one Gateway per application. Each frontend serves one Gateway, so a shared Gateway lets many applications use the same frontend. Platform teams typically own the Gateway and its certificates, and application teams own their HTTPRoutes. When application teams also need to manage their own hostnames, listeners, and certificates, use [ListenerSet](../multi-team-shared-gateway.md) with ALB Controller 1.13.0 or later. The platform team authorizes namespaces on the shared Gateway, and each team attaches its listeners without editing the Gateway. For the steps, see [Configure a multi-team shared gateway with Gateway API ListenerSet](../how-to-multi-team-listeners-gateway-api.md).
