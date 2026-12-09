---
title: Migrate to Application Gateway for Containers
description: Plan a migration from Application Gateway Ingress Controller (AGIC) or ingress-nginx to Application Gateway for Containers, including the side-by-side approach, deployment choices, the migration utility, and the differences to plan for.
services: application gateway
author: JackStromberg
ms.service: azure-application-gateway-containers
ms.topic: concept-article
ms.date: 12/08/2026
ms.author: jstrom
# Customer intent: As a Kubernetes administrator, I want to understand how a migration to Application Gateway for Containers works and what changes, so that I can plan the move of my Ingress workloads without downtime.
---

# Migrate to Application Gateway for Containers

You can move HTTP and HTTPS workloads from Application Gateway Ingress Controller (AGIC) or ingress-nginx to Application Gateway for Containers without downtime. This article describes the approach that every migration uses, the decisions to make before you start, and how Application Gateway for Containers differs from the controller you run today. For step-by-step instructions, use the guide for your current controller.

## Choose a migration guide

Check the `.spec.controller` field of the IngressClass that your Ingress resources use:

```bash
kubectl get ingressclass -o custom-columns=NAME:.metadata.name,CONTROLLER:.spec.controller
```

| Current controller | IngressClass `.spec.controller` | Migration guide |
|---|---|---|
| Application Gateway Ingress Controller (AGIC), installed as the AKS add-on or with Helm | `azure/application-gateway` | [Migrate from AGIC to Application Gateway for Containers](migrate-from-agic-to-application-gateway-for-containers.md) |
| Community ingress-nginx, from the [kubernetes/ingress-nginx](https://github.com/kubernetes/ingress-nginx) project | `k8s.io/ingress-nginx` | [Migrate from ingress-nginx to Application Gateway for Containers](migrate-from-ingress-nginx-to-application-gateway-for-containers.md) |
| [Managed NGINX ingress with the application routing add-on](/azure/aks/app-routing) | `webapprouting.kubernetes.azure.com/nginx`, or a value that starts with `approuting.kubernetes.azure.com/` | [Migrate from ingress-nginx to Application Gateway for Containers](migrate-from-ingress-nginx-to-application-gateway-for-containers.md) |

Older Ingress resources might select their controller with the `kubernetes.io/ingress.class` annotation instead of `ingressClassName`. The guides include commands that find both.

## How the migration works

Every migration runs Application Gateway for Containers next to your current ingress controller in the same cluster, and moves clients over with a DNS change:

![A diagram showing Application Gateway for Containers and an existing ingress controller serving the same backends through separate frontends during migration.](./media/how-to-migrate-from-agic-to-agc/migrate-from-agic-to-agc.png)

Both controllers serve the same backend pods through separate frontends. Each controller acts only on its own ingress classes and GatewayClasses, so your existing Ingress resources keep working while you build and test their replacements. Your current controller's frontend is an IP address, from Application Gateway for AGIC or Azure Load Balancer for ingress-nginx. An Application Gateway for Containers frontend is an FQDN in the format `*.fzXX.alb.azure.com`.

Both guides use the same steps:

| Phase | Steps | What happens |
|---|---|---|
| Assess | Step 1 | Inventory the Ingress resources, annotations, and controller settings you depend on, and the external systems that point at the current frontend. |
| Deploy | Steps 2 and 3 | Install ALB Controller and create an Application Gateway for Containers resource. |
| Translate | Steps 4 through 6 | Convert each Ingress resource to Gateway API resources, and configure certificates and private frontends. |
| Validate | Step 7 | Test the new frontend directly, while clients still use your current controller. |
| Cut over | Step 8 | Point DNS at the new frontend and watch traffic drain from the current controller. Roll back by reverting DNS. |
| Decommission | Step 9 | Remove the old Ingress resources and controller after all workloads are moved. |

Repeat Steps 4 through 8 for each hostname or group of hostnames. You don't need to move everything at once. Workloads that depend on features without an equivalent, listed in [Known limits and differences](#known-limits-and-differences), can move last.

## Plan your deployment

Make these decisions before you start. Each guide links to the detailed steps.

- **API.** Application Gateway for Containers supports Gateway API and the Kubernetes Ingress API. The guides migrate to Gateway API, which is the recommended API and the one the migration utility produces. Some features, such as WAF policies and frontend TLS policies, are available only with Gateway API.
- **ALB Controller installation.** Install ALB Controller with [Helm](quickstart-deploy-application-gateway-for-containers-alb-controller-helm.md) or with the [ALB Controller add-on](quickstart-deploy-application-gateway-for-containers-alb-controller-addon.md). AKS Automatic clusters require the add-on.
- **Deployment strategy.** With a [deployment managed by ALB Controller](quickstart-create-application-gateway-for-containers-managed-by-alb-controller.md), you create an `ApplicationLoadBalancer` resource in the cluster and ALB Controller creates the Azure resources. With a [BYO deployment](quickstart-create-application-gateway-for-containers-byo-deployment.md), you create the Azure resources yourself and reference the frontend from each Gateway under `spec.addresses`. See [deployment strategies](overview.md#deployment-strategies).
- **Gateway ownership.** Plan for a few shared Gateways that a platform team owns, with HTTPRoutes that application teams own. Use [ListenerSet](multi-team-shared-gateway.md) when application teams also manage their own hostnames and certificates.
- **Size.** Count routing rules before you start. Rules are counted per match and per hostname, and a resource supports 200. Spread hostnames across more than one Application Gateway for Containers resource if you need more. Each ALB Controller can manage up to five.
- **Private frontends.** Workloads that use a private IP address today can move to a [private frontend](private-ingress.md) (preview), which clients reach through Azure Private Link private endpoints.
- **Networking.** The cluster uses Azure CNI or Azure CNI Overlay, and you need a subnet with at least 250 available IP addresses to delegate to Application Gateway for Containers. Pods see traffic from addresses in that subnet.

## Migration utility

The [Application Gateway for Containers Migration Utility](https://github.com/Azure/Application-Gateway-for-Containers-Migration-Utility) reads Ingress resources and writes Gateway API resources for Application Gateway for Containers. Its output uses the `azure-alb-external` GatewayClass, the deployment annotations for your strategy, and Application Gateway for Containers policy resources such as `RoutePolicy`, `HealthCheckPolicy`, `FrontendTLSPolicy`, `BackendTLSPolicy`, and `WebApplicationFirewallPolicy`. It also writes a report that lists each annotation as completed, warning, not supported, or error, with a recommendation.

| Option | Description |
|---|---|
| `cluster` or `files` | Read Ingress resources from the current kubeconfig context, or from YAML files. The utility doesn't change anything in your cluster. |
| `--provider` | `agic` (default) or `nginx`. |
| `--ingress-class` | The ingress class to convert. Defaults to `azure/application-gateway` for AGIC. Pass it explicitly for ingress-nginx. |
| `--managed-subnet-id` or `--byo-resource-id` | The delegated subnet for a deployment managed by ALB Controller, or the Application Gateway for Containers resource for BYO. |
| `--waf-id` | An Azure WAF policy resource ID for the generated WAF policy resource. |
| `--output-dir` or `--output-file` | Where to write the generated YAML. |

Each guide shows how to run the utility for its controller, and what to review in the output.

## Known limits and differences

These differences apply whichever controller you migrate from. Each guide also lists the features of its controller that have no equivalent.

| Area | Application Gateway for Containers | What to use |
|---|---|---|
| Scale per resource | 200 routing rules, 200 routes, 200 listeners, 100 backend services, 100 certificate references, 5,000 endpoints, 5 frontends, and 1 association. See [limits](/azure/azure-resource-manager/management/azure-subscription-service-limits#azure-application-gateway-for-containers-limits). Routing rules are counted per match and per hostname, not per HTTPRoute rule. Each `matches` entry counts as one rule, a rule with no `matches` counts as one, and the total is multiplied by the number of hostnames the route serves. For example, an HTTPRoute with two hostnames and one rule that has three matches uses six routing rules. | Spread hostnames across more than one Application Gateway for Containers resource. Each ALB Controller can manage up to five Application Gateway for Containers resources. To use fewer routing rules, reduce the number of matches, for example by replacing several specific paths with one broader `PathPrefix`. Grouping matches into one HTTPRoute rule doesn't reduce the count. |
| Listener ports and protocols | HTTP and HTTPS on ports 80 and 443. Clients can connect with HTTP/1.1 or HTTP/2. HTTP/2 support is always enabled. | For other ports, TCP, UDP, or TLS passthrough, use a `Service` of type `LoadBalancer`. |
| Backend protocols | HTTP, HTTPS, and gRPC. | Serve other protocols over HTTP or HTTPS. |
| Timeouts | Request timeout of 60 seconds by default, set per route, covering the full request. HTTP and stream idle timeout of 5 minutes. Backend connect timeout of 5 seconds. See [request timeouts](application-gateway-for-containers-components.md#request-timeouts). | Set `timeouts.request` on the HTTPRoute rule, or `0s` for long streams. |
| Connection draining | Always on and not configurable. When a backend fails its health probe or a pod is removed, open connections stay until the client disconnects. | No action needed. |
| Request size and buffering | Request body size and buffering aren't configurable. When a WAF policy is attached, its request body limits apply. | Check large uploads during validation. |
| Headers | Header modifiers set static values. Application Gateway for Containers [adds three request headers](application-gateway-for-containers-components.md#modifications-to-the-request): `x-forwarded-for`, `x-forwarded-proto`, and `x-request-id`. | Set dynamic headers in the application, and read the client IP address from `x-forwarded-for`. Use `x-request-id` to correlate requests with access logs. |
| Health probes | Probes each backend and only routes to backends that pass. Uses a `HealthCheckPolicy`, then the pod's readiness probe, then a default `GET /` with `Host: localhost` that expects 200 through 299. | Configure a [`HealthCheckPolicy`](custom-health-probe.md) for applications that don't return a 2xx status code to the readiness probe or the default probe. |
| Session affinity | Cookie-based affinity through `RoutePolicy`. Cookie path, domain, and SameSite use defaults. No hash-based affinity by client IP, header, or URI. | Move ingress-nginx or AGIC cookie affinity to a `RoutePolicy`. If your application depends on a specific cookie path, domain, or SameSite value, or on `upstream-hash-by`, change the application to use the default cookie or to not need affinity. Shared session state, such as a cache, avoids the dependency altogether. |
| TLS | TLS 1.2 and 1.3. [Predefined TLS policies](tls-policy.md) are available only with Gateway API. Certificates come from Kubernetes Secrets, not directly from Azure Key Vault or the Secrets Store CSI driver. Client certificate details stay at the frontend. | Sync Key Vault certificates into Secrets, or use cert-manager. If backends need the client certificate, terminate mTLS in the application. |
| Authentication | [JWT validation](jwt-validation.md) (preview) for bearer tokens. No basic authentication, and no external authentication service. | Authenticate in the application, or route to an authentication proxy as the backend. |
| Source IP restrictions | NSG rules on the association subnet apply to the whole frontend. [WAF](web-application-firewall.md) custom rules can filter by IP address per listener. | Use NSG rules for frontend-wide restrictions. Use WAF custom rules when you need IP filtering per listener. |
| WAF | Default Rule Set 2.1, attached to a Gateway, listener, or route with Gateway API. Rate limits use WAF rate-limit custom rules. | From AGIC, move policies on CRS 3.x to DRS 2.1. From ingress-nginx with ModSecurity, rebuild your rules as a WAF policy, and replace rate-limit annotations with rate-limit custom rules. Rule IDs differ between rule sets, so remap exclusions and rule overrides, and validate in Detection mode before switching to Prevention. |
| Private frontends | Preview. Reached through Azure Private Link private endpoints, not a private IP address in your virtual network. Requires ALB Controller installed with Helm. | See [Private ingress with Application Gateway for Containers](private-ingress.md). |
| Networking | Azure CNI or Azure CNI Overlay. | Migrate kubenet clusters to [Azure CNI Overlay](/azure/aks/update-azure-cni). |

## Next steps

- [Migrate from AGIC to Application Gateway for Containers](migrate-from-agic-to-application-gateway-for-containers.md)
- [Migrate from ingress-nginx to Application Gateway for Containers](migrate-from-ingress-nginx-to-application-gateway-for-containers.md)
- [Application Gateway for Containers components](application-gateway-for-containers-components.md)
