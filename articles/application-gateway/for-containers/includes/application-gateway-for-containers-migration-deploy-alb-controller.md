---
author: JackStromberg
ms.author: jstrom
ms.service: azure-application-gateway-containers
ms.topic: include
ms.date: 11/24/2026
---

Install ALB Controller in the same cluster as your current ingress controller. ALB Controller acts only on its own GatewayClasses and ingress classes, so your existing Ingress resources keep serving traffic through your current controller while you migrate.

Follow one of these articles:

- [Deploy ALB Controller with Helm](../quickstart-deploy-application-gateway-for-containers-alb-controller-helm.md) (recommended). Install version 1.13.0, which needs Kubernetes 1.32 or later. This version implements Gateway API v1.6.2 and includes CORS, HTTPRoute timeouts, request mirroring, private frontends, and JWT validation.
- [Deploy ALB Controller with the ALB Controller add-on](../quickstart-deploy-application-gateway-for-containers-alb-controller-addon.md). The ALB Controller add-on is in preview and works with AKS Standard and AKS Automatic clusters. If you use AKS Automatic, you must use the ALB Controller add-on.

If you install with Helm on a cluster that already has Gateway API CRDs, such as from the [AKS managed Gateway API installation](/azure/aks/managed-gateway-api), set `albController.installGatewayApiCRDs=false`. The ALB Controller add-on uses the managed Gateway API installation, so it needs no extra setting.

Check that the controller is running and the GatewayClass is accepted:

```bash
kubectl get pods -n azure-alb-system
kubectl get gatewayclass azure-alb-external -o jsonpath='{.status.conditions[?(@.type=="Accepted")].status}'
```
