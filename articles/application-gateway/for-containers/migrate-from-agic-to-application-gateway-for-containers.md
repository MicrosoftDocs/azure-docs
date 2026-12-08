---
title: Migrate from Application Gateway Ingress Controller (AGIC) to Application Gateway for Containers
description: Learn how to move workloads from Application Gateway Ingress Controller (AGIC) to Application Gateway for Containers, with an annotation mapping, converted manifests, and a side-by-side cutover.
services: application gateway
author: mbender-ms
ms.service: azure-application-gateway-containers
ms.topic: how-to
ms.date: 12/08/2026
ms.author: mbender
# Customer intent: As a Kubernetes administrator, I want to migrate services from Application Gateway Ingress Controller to Application Gateway for Containers, so that I can use improved performance, scaling, and Gateway API without downtime during the transition.
---

# Migrate from Application Gateway Ingress Controller (AGIC) to Application Gateway for Containers

This article shows you how to move HTTP and HTTPS workloads from Application Gateway Ingress Controller (AGIC) to Application Gateway for Containers. It covers AGIC installed as the AKS add-on and AGIC installed with Helm.

Application Gateway for Containers is the successor to AGIC. It supports both Gateway API and the Kubernetes Ingress API, and it reconciles the intent you declare in either API with the current state of the cluster, such as pods, routes, and health probes. It also adds features that AGIC doesn't have, such as gRPC, jwt validation, traffic splitting, and much more.

You run Application Gateway for Containers alongside AGIC, translate and validate each workload, and then move clients over with a DNS change. Because both run at the same time, you can roll back by reverting DNS until you remove AGIC. This article migrates your workloads to Gateway API, and the annotation mapping also lists the Ingress API equivalents. For the decisions to make before you start, and the differences that apply to every migration, see [Migrate to Application Gateway for Containers](migrate-to-application-gateway-for-containers.md).

## Migration approach

The migration follows the same pattern for every workload:

1. **Assess** the Ingress resources, annotations, and Application Gateway settings you depend on ([Step 1](#step-1-assess-your-agic-deployment)).
1. **Deploy** ALB Controller and an Application Gateway for Containers resource next to AGIC ([Steps 2](#step-2-deploy-alb-controller) and [3](#step-3-create-the-application-gateway-for-containers-resource)).
1. **Translate** each Ingress resource to Gateway API resources, with certificates and optional private frontends ([Steps 4](#step-4-translate-your-ingress-resources-to-gateway-api) through [6](#step-6-optional-configure-private-frontends)).
1. **Validate** the new frontend directly, while clients still use Application Gateway ([Step 7](#step-7-validate-before-you-change-dns)).
1. **Cut over** by changing DNS, then watch traffic drain from Application Gateway ([Step 8](#step-8-cut-over-dns)).
1. **Decommission** AGIC and its Application Gateway after all workloads are moved ([Step 9](#step-9-decommission-agic)).

Repeat Steps 4 through 8 for each hostname or group of hostnames. You don't need to move everything at once.

AGIC and ALB Controller use different ingress classes, so each controller only acts on its own resources. AGIC uses the ingress class `azure-application-gateway`, or the `kubernetes.io/ingress.class: azure/application-gateway` annotation, and Application Gateway for Containers uses `azure-alb-external`. Each one also has its own frontend: AGIC uses the public or private IP address of Application Gateway, and Application Gateway for Containers uses a frontend FQDN in the format `*.fzXX.alb.azure.com`.

## Prerequisites

- An AKS cluster in a [region where Application Gateway for Containers is available](overview.md#supported-regions).
- The cluster uses [Azure CNI](/azure/aks/configure-azure-cni) or [Azure CNI Overlay](/azure/aks/concepts-network-azure-cni-overlay). If your cluster uses kubenet, [migrate it to Azure CNI Overlay](/azure/aks/update-azure-cni) first.
- Workload identity and the OIDC issuer are enabled on the cluster.
- A new subnet with at least 250 available IP addresses (a /24 or larger) that you can delegate to Application Gateway for Containers. Don't reuse the Application Gateway subnet.
- Read access to the Application Gateway that AGIC manages.
- Azure CLI with the `alb` extension, Helm 3, `kubectl`, and [`jq`](https://jqlang.org/).
- Access to change the DNS records for the hostnames you migrate.

## Step 1: Assess your AGIC deployment

Before you change anything, build an inventory of what AGIC serves today, which AGIC annotations those workloads rely on, and which settings live on the Application Gateway itself.

### Find AGIC and its Application Gateway

# [AGIC add-on](#tab/agic-addon)

Find the Application Gateway that the add-on manages:

```azurecli-interactive
az aks show --resource-group <resource-group> --name <cluster-name> \
  --query addonProfiles.ingressApplicationGateway.config
```

Set its resource ID from the `effectiveApplicationGatewayId` value. The rest of this article uses it.

```bash
APPGW_ID='<effectiveApplicationGatewayId>'
```

# [AGIC with Helm](#tab/agic-helm)

Find the Helm release, and read the Application Gateway it manages from the release values:

```bash
helm list -A | grep -i ingress-azure
```

Set the release name and namespace from the `helm list` output. The rest of this article uses them.

```bash
AGIC_RELEASE='<AGIC Helm release name>'
AGIC_NAMESPACE='<AGIC namespace>'

helm get values "$AGIC_RELEASE" -n "$AGIC_NAMESPACE"
```

Note `appgw.usePrivateIP`, which serves every Ingress on the private frontend IP address, and `appgw.shared`, which means the Application Gateway also serves configuration that AGIC doesn't manage. Set the resource ID from `appgw.subscriptionId`, `appgw.resourceGroup`, and `appgw.name`:

```bash
APPGW_ID='/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.Network/applicationGateways/<name>'
```

---

### Review Application Gateway settings

Some AGIC behavior comes from settings on the Application Gateway rather than from Ingress resources. The migration utility doesn't read them, so record them now:

```azurecli-interactive
az network application-gateway show --ids "$APPGW_ID" \
  --query "{frontendIPs: frontendIPConfigurations[].{name: name, privateIP: privateIPAddress, publicIP: publicIPAddress.id}, wafPolicy: firewallPolicy.id, sslCertificates: sslCertificates[].name, trustedRootCertificates: trustedRootCertificates[].name, sslProfiles: sslProfiles[].name, rewriteRuleSets: rewriteRuleSets[].name}"
```

- **Frontend IP addresses.** Use them later to compare the old and new paths.
- **WAF policy.** A policy associated with the whole gateway applies to every Ingress. Plan to attach an equivalent policy to the Gateway in Application Gateway for Containers.
- **Certificates and SSL profiles.** The `appgw-ssl-certificate`, `appgw-trusted-root-certificate`, and `appgw-ssl-profile` annotations refer to these by name. See [Step 5](#step-5-configure-tls-certificates).
- **Rewrite rule sets.** The `rewrite-rule-set` annotation refers to these by name. Recreate each rule as a Gateway API filter.

If the gateway is shared, also list the targets that AGIC must not change. They belong to configuration outside AGIC, which you migrate separately.

```bash
kubectl get azureingressprohibitedtargets -A
```

### Inventory Ingress resources and annotations

Build a regular expression from the AGIC ingress classes, and a `jq` helper that selects the Ingress resources that use them. Ingress resources without a class are included and shown as `<default>`. Count them only if the cluster's default IngressClass is an AGIC class.

```bash
CLASS_REGEX="^($(kubectl get ingressclass -o json | jq -r \
  '[(.items[] | select(.spec.controller == "azure/application-gateway") | .metadata.name), "azure/application-gateway"]
   | unique | map(gsub("\\."; "\\.")) | join("|")'))$"

JQ_AGIC='def cls: (.spec.ingressClassName // .metadata.annotations["kubernetes.io/ingress.class"] // "<default>");
         def agic($re): select(cls | test($re) or . == "<default>");'
```

List each Ingress with its class, hostnames, number of path rules, and AGIC annotations:

```bash
kubectl get ingress -A -o json | jq -r --arg re "$CLASS_REGEX" "$JQ_AGIC"'
  .items[] | agic($re)
  | [.metadata.namespace, .metadata.name, cls,
     ([.spec.rules[]? | .host // "*"] | unique | join(",")),
     ([.spec.rules[]?.http.paths[]?] | length),
     ([(.metadata.annotations // {}) | keys[]
        | select(startswith("appgw.ingress.kubernetes.io/"))
        | sub("appgw.ingress.kubernetes.io/"; "")] | join(","))]
  | @tsv' | column -t -s $'\t'
```

Count how often each annotation is used, so you can prioritize the mapping work:

```bash
kubectl get ingress -A -o json | jq -r --arg re "$CLASS_REGEX" "$JQ_AGIC"'
  [.items[] | agic($re) | (.metadata.annotations // {}) | keys[]
   | select(startswith("appgw.ingress.kubernetes.io/"))]
  | group_by(.) | map([length, .[0]]) | sort_by(-.[0])[] | @tsv'
```

Get totals so you can size your deployment, and check them against the [known limits](migrate-to-application-gateway-for-containers.md#known-limits-and-differences). Each Ingress path on a host becomes one routing rule, so the host and path rules total is a close estimate of the routing rules you need. Add one rule for each hostname that gets an HTTP to HTTPS redirect.

```bash
kubectl get ingress -A -o json | jq -r --arg re "$CLASS_REGEX" "$JQ_AGIC"'
  [.items[] | agic($re)] as $ing
  | "Ingress resources: \($ing | length)",
    "Hostnames: \([$ing[] | .spec.rules[]? | .host // "*"] | unique | length)",
    "Host and path rules: \([$ing[] | .spec.rules[]?.http.paths[]?] | length)",
    "Backend services: \([$ing[] | .metadata.namespace as $ns
        | .spec.rules[]?.http.paths[]?.backend.service.name // empty | "\($ns)/\(.)"] | unique | length)"'
```

### Record upstream dependencies

List anything outside the cluster that points at the Application Gateway IP addresses: DNS records and their TTL values, Azure Front Door origins, Traffic Manager endpoints, firewall allow lists, and partner allow lists. Application Gateway for Containers frontends are FQDNs, so you need to change each of these during cutover.

## Step 2: Deploy ALB Controller

[!INCLUDE [Deploy ALB Controller](includes/application-gateway-for-containers-migration-deploy-alb-controller.md)]

AGIC and ALB Controller can run in the same cluster, whether you installed AGIC as the AGIC add-on or with Helm. The AGIC add-on and the ALB Controller add-on are separate add-ons.

## Step 3: Create the Application Gateway for Containers resource

[!INCLUDE [Create the Application Gateway for Containers resource](includes/application-gateway-for-containers-migration-create-resource.md)]

## Step 4: Translate your Ingress resources to Gateway API

[!INCLUDE [Gateway design](includes/application-gateway-for-containers-migration-gateway-design.md)]

### Annotation mapping

The following table maps AGIC annotations (prefix `appgw.ingress.kubernetes.io/`) to Application Gateway for Containers. The **Migration utility** column shows whether the [migration utility](#generate-gateway-api-resources-with-the-migration-utility) converts the annotation: **Yes** means it does, **Partial** means you need to finish or fix the result, and **No** means you configure it yourself.

| AGIC annotation | Gateway API | Ingress API | Migration utility | Notes and workarounds |
|---|---|---|---|---|
| `backend-path-prefix` | [`URLRewrite` filter](how-to-url-rewrite-gateway-api.md) with `ReplacePrefixMatch` | [`IngressExtension` rewrite](how-to-url-rewrite-ingress-api.md) | Yes | |
| `backend-hostname` | `URLRewrite` with `hostname` | `IngressExtension` rewrite | Yes | Sets the `Host` header sent to the backend. |
| `backend-protocol: https` | [`BackendTLSPolicy`](how-to-end-to-end-tls-gateway-api.md) | `BackendTLSPolicy` | Yes | |
| `appgw-trusted-root-certificate` | `BackendTLSPolicy` CA certificate | `BackendTLSPolicy` CA certificate | Partial | AGIC refers to a root certificate uploaded to Application Gateway. Put the CA certificate in a Kubernetes Secret that the policy references. |
| `ssl-redirect` | [`RequestRedirect`](how-to-url-redirect-gateway-api.md) with `scheme: https` on a route bound to the port 80 listener | [`IngressExtension` `requestRedirect`](how-to-url-redirect-ingress-api.md) on a second Ingress for port 80 | Partial | The utility's redirect has no status code, so Gateway API's default of 302 applies. Set `statusCode` to the code your clients get from Application Gateway today. |
| `appgw-ssl-certificate` | `certificateRefs` on the Gateway listener, pointing to a Secret | `spec.tls` `secretName` | No | AGIC refers to a certificate stored on Application Gateway. Import it into a Kubernetes Secret. See [Step 5](#step-5-configure-tls-certificates). |
| `appgw-ssl-profile` | [`FrontendTLSPolicy`](tls-policy.md) with a predefined policy | Not supported | Yes | Predefined policy names and cipher suites differ from Application Gateway. See [predefined TLS policies](tls-policy.md#predefined-tls-policy). |
| `cookie-based-affinity` | [`RoutePolicy` `sessionAffinity`](session-affinity.md?tabs=session-affinity-gateway-api) | [`IngressExtension` `sessionAffinity`](session-affinity.md?tabs=session-affinity-ingress-api) | Yes | |
| `request-timeout` | HTTPRoute `timeouts.request` | [`IngressExtension` backend settings timeouts](api-specification-kubernetes.md#alb.networking.azure.io/v1.IngressTimeouts) | Partial | The utility writes a `RoutePolicy`. Move the value to the HTTPRoute `timeouts` field, which takes precedence (ALB Controller 1.11.1 and later). The timeout covers the whole request, including streaming. The default is 60 seconds. |
| `connection-draining`, `connection-draining-timeout` | Not configurable | Not configurable | No | Connection draining is always on. Remove these annotations. |
| `health-probe-hostname`, `health-probe-port`, `health-probe-path`, `health-probe-status-codes`, `health-probe-interval`, `health-probe-timeout`, `health-probe-unhealthy-threshold` | [`HealthCheckPolicy`](custom-health-probe.md) | `HealthCheckPolicy` | Yes | |
| `rewrite-rule-set` | [`RequestHeaderModifier`, `ResponseHeaderModifier`](how-to-header-rewrite-gateway-api.md), `URLRewrite` | [`IngressExtension` rewrite rules](how-to-header-rewrite-ingress-api.md) | No | The rule set is defined on Application Gateway. Recreate each rule as a filter. Header modifiers set static values. |
| `rewrite-rule-set-custom-resource` | `RequestHeaderModifier`, `ResponseHeaderModifier`, `URLRewrite` | `IngressExtension` rewrite rules | Yes | |
| `hostname-extension` | Add the hostnames to the HTTPRoute `hostnames` | Add a rule for each hostname | Yes | |
| `use-private-ip` | Private frontend with the `azure-alb-internal` GatewayClass (preview) | Private frontend (preview) | No | See [Step 6](#step-6-optional-configure-private-frontends). |
| `waf-policy-for-path` | [`WebApplicationFirewallPolicy`](web-application-firewall.md) that targets the route | Not supported | Yes | Pass the Azure WAF policy resource ID to the utility with `--waf-id`. A policy can also target a Gateway or listener. |
| `override-frontend-port` | Not supported | Not supported | No | Only ports 80 and 443 are supported. Keep these workloads on AGIC. |
| `rule-priority` | Not needed | Not needed | No | Gateway API orders matches by precedence: exact paths before prefixes, and longer prefixes before shorter ones. |

WebSockets and server-sent events work without extra configuration. See [WebSockets](websockets.md) and [Server-sent events](server-sent-events.md).

For annotations not listed here, see [AGIC features without an equivalent](#agic-features-without-an-equivalent) and the [known limits](migrate-to-application-gateway-for-containers.md#known-limits-and-differences) that apply to every migration.

### Generate Gateway API resources with the migration utility

The [Application Gateway for Containers Migration Utility](https://github.com/Azure/Application-Gateway-for-Containers-Migration-Utility) reads Ingress resources that use AGIC annotations and writes Gateway API resources for Application Gateway for Containers, with a report that shows how it handled each annotation. The utility doesn't change anything in your cluster. For an overview of its options, see [Migration utility](migrate-to-application-gateway-for-containers.md#migration-utility).

1. Build the utility for your platform. It requires Go 1.25 or later. To build binaries for every platform, run `./build.sh` instead, which writes them to `bin/`.

    ```bash
    git clone https://github.com/Azure/Application-Gateway-for-Containers-Migration-Utility.git
    cd Application-Gateway-for-Containers-Migration-Utility
    go build -o agc-migration ./cmd
    ```

1. Convert your Ingress resources. AGIC is the utility's default provider, and it selects Ingress resources with the class `azure/application-gateway` by default. If the report doesn't list every Ingress you found in [Step 1](#inventory-ingress-resources-and-annotations), run it again with `--ingress-class` set to the class name those Ingress resources use.

    For a deployment managed by ALB Controller:

    ```bash
    ./agc-migration cluster --managed-subnet-id $ALB_SUBNET_ID --output-dir ./agc-output
    ```

    The output includes an `ApplicationLoadBalancer` resource for the subnet. If you already created one in [Step 3](#step-3-create-the-application-gateway-for-containers-resource), delete the generated one and point the Gateway's `alb-name` and `alb-namespace` annotations at yours.

    For a BYO deployment:

    ```bash
    ./agc-migration cluster --byo-resource-id $RESOURCE_ID --output-dir ./agc-output
    ```

    The generated Gateway has the `alb.networking.azure.io/alb-id` annotation but no frontend. A BYO Gateway must define its frontend, so add the frontend you created under `spec.addresses`, as shown in the [example](#example-convert-an-ingress).

    To convert manifests from source control instead of a live cluster, use `files` in place of `cluster` and pass the YAML files. Add `--waf-id` with an Azure WAF policy resource ID if you use `waf-policy-for-path`.

1. Read the report. Each annotation is listed as completed, warning, not supported, or error, with a recommendation. Plan manual work for everything that isn't completed.

1. Review the generated resources, and make these changes before you apply them:

    - **One Gateway for everything.** The utility creates one Gateway for all the Ingress resources it converts. Move it to a platform namespace and restrict `allowedRoutes` if you need to.
    - **HTTP to HTTPS redirects.** Set `statusCode` on each redirect to match Application Gateway.
    - **Timeouts.** Replace each timeout `RoutePolicy` with `timeouts.request` on the HTTPRoute rule, and delete the `RoutePolicy` if nothing else uses it.
    - **Not converted.** Add certificates from `appgw-ssl-certificate`, rules from `rewrite-rule-set`, and the settings you recorded from the Application Gateway, such as a gateway-wide WAF policy, as shown in the [annotation mapping](#annotation-mapping).
    - **Private frontends.** Check the GatewayClass for workloads that used `use-private-ip`. See [Step 6](#step-6-optional-configure-private-frontends).

1. Apply the reviewed resources and check their status, as shown in the [example](#example-convert-an-ingress).

> [!NOTE]
> If you stay on the Ingress API, create new Ingress resources with `ingressClassName: azure-alb-external`, and keep the AGIC ones until cutover. Don't change the class of an existing Ingress. AGIC stops serving it immediately and removes its configuration from Application Gateway, before DNS points at the new frontend.

### Example: convert an Ingress

The following Ingress runs on AGIC. It serves `store.contoso.com`, strips the `/api` prefix before sending requests to `store-api`, redirects HTTP to HTTPS, and probes the backend on `/healthz`.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: store
  namespace: store
  annotations:
    appgw.ingress.kubernetes.io/backend-path-prefix: "/"
    appgw.ingress.kubernetes.io/ssl-redirect: "true"
    appgw.ingress.kubernetes.io/health-probe-path: "/healthz"
spec:
  ingressClassName: azure-application-gateway
  tls:
  - hosts:
    - store.contoso.com
    secretName: store-tls
  rules:
  - host: store.contoso.com
    http:
      paths:
      - path: /api/
        pathType: Prefix
        backend:
          service:
            name: store-api
            port:
              number: 8080
```

When you run the migration utility on this Ingress, it creates the Gateway, an HTTPRoute with the rewrite, a redirect, and a `HealthCheckPolicy`. The following steps show the result after review.

[!INCLUDE [Example Gateway](includes/application-gateway-for-containers-migration-example-gateway.md)]

**Create the HTTPRoutes.** The first one redirects HTTP to HTTPS. This example uses 301. Use the status code your clients get from Application Gateway today. The second one strips `/api` and sends requests to `store-api`.

```bash
kubectl apply -f - <<EOF
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: store-https-redirect
  namespace: store
spec:
  parentRefs:
  - name: shared-gateway
    namespace: alb-infra
    sectionName: http
  hostnames:
  - store.contoso.com
  rules:
  - filters:
    - type: RequestRedirect
      requestRedirect:
        scheme: https
        statusCode: 301
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: store
  namespace: store
spec:
  parentRefs:
  - name: shared-gateway
    namespace: alb-infra
    sectionName: https-store
  hostnames:
  - store.contoso.com
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /api
    filters:
    - type: URLRewrite
      urlRewrite:
        path:
          type: ReplacePrefixMatch
          replacePrefixMatch: /
    backendRefs:
    - name: store-api
      port: 8080
EOF
```

**Create the health probe.** The `HealthCheckPolicy` replaces the `health-probe-path` annotation.

```bash
kubectl apply -f - <<EOF
apiVersion: alb.networking.azure.io/v1
kind: HealthCheckPolicy
metadata:
  name: store-api-health
  namespace: store
spec:
  targetRef:
    group: ""
    kind: Service
    name: store-api
    namespace: store
  default:
    interval: 5s
    timeout: 3s
    healthyThreshold: 1
    unhealthyThreshold: 3
    http:
      host: store.contoso.com
      path: /healthz
      match:
        statusCodes:
        - start: 200
          end: 299
EOF
```

**Check the status.** Check that the Gateway is programmed and the routes are accepted, and get the frontend FQDN.

```bash
kubectl get gateway shared-gateway -n alb-infra -o yaml
kubectl get httproute -n store store -o jsonpath='{.status.parents[*].conditions}'
kubectl get gateway shared-gateway -n alb-infra -o jsonpath='{.status.addresses[0].value}'
```

## Step 5: Configure TLS certificates

[!INCLUDE [Configure TLS certificates](includes/application-gateway-for-containers-migration-tls-certificates.md)]

How you get each certificate into a Secret depends on how AGIC referenced it:

- **`spec.tls` on the Ingress.** The certificate is already in a Secret. Copy it next to the Gateway, as in the [example](#example-convert-an-ingress).
- **`appgw-ssl-certificate`.** The certificate is stored on Application Gateway, usually as a reference to Azure Key Vault. Download it from Key Vault and create a Secret from it. A certificate that was uploaded directly to Application Gateway can't be exported with its private key, so get it from its original source.

    ```bash
    az keyvault secret download --vault-name <vault-name> --name <certificate-name> \
      --encoding base64 --file store.pfx
    openssl pkcs12 -in store.pfx -nocerts -nodes -out store.key -passin pass:
    openssl pkcs12 -in store.pfx -nokeys -out store.crt -passin pass:
    kubectl create secret tls store-tls -n alb-infra --cert store.crt --key store.key
    ```

- **`appgw-trusted-root-certificate`.** Put the CA certificate that Application Gateway trusted for the backend in a Secret, and reference it from a `BackendTLSPolicy`. See [end-to-end TLS](how-to-end-to-end-tls-gateway-api.md).

## Step 6: (Optional) Configure private frontends

Private frontends are in **preview**. Consider them for:

- Ingress resources with the `use-private-ip: "true"` annotation, or every Ingress if the AGIC Helm release sets `appgw.usePrivateIP`.
- Workloads that only internal clients or other clusters call, which you can take off the internet as part of the move.

[!INCLUDE [Configure private frontends](includes/application-gateway-for-containers-migration-private-frontends.md)]

## Step 7: Validate before you change DNS

[!INCLUDE [Validate before you change DNS](includes/application-gateway-for-containers-migration-validate.md)]

For AGIC, also check:

- **Headers that Application Gateway adds.** Application Gateway adds six headers to requests forwarded to backends: X-Forwarded-For, X-Forwarded-Port, X-Forwarded-Proto, X-Original-Host, X-Original-URL, and X-AppGw-Trace-Id. Application Gateway for Containers adds three: X-Forwarded-For, X-Forwarded-Proto, and X-Request-Id. Check whether your applications depend on headers that Application Gateway for Containers doesn't automatically add, and update them as needed.
- **Health probes.** AGIC built Application Gateway probes from the pod's readiness probe or the `health-probe-*` annotations. Confirm that each backend has a readiness probe or a `HealthCheckPolicy` that Application Gateway for Containers can use.
- **Gateway-level settings.** The WAF policy, rewrite rules, and certificates you recorded from the Application Gateway in [Step 1](#review-application-gateway-settings) are in place.

## Step 8: Cut over DNS

[!INCLUDE [Cut over DNS](includes/application-gateway-for-containers-migration-cut-over-dns.md)]

For AGIC, watch traffic drain with the Application Gateway [metrics](/azure/application-gateway/application-gateway-metrics). Before you continue to Step 9, wait at least the old DNS TTL plus the connection draining timeout configured on Application Gateway, so that clients have resolved the new record and open connections have closed.

## Roll back

[!INCLUDE [Roll back](includes/application-gateway-for-containers-migration-roll-back.md)]

## Step 9: Decommission AGIC

After you move all hostnames and Application Gateway serves no traffic, remove AGIC.

1. Delete the Ingress resources that you migrated. AGIC removes their configuration from Application Gateway.

    ```bash
    kubectl delete ingress store -n store
    ```

1. Remove the controller.

    # [AGIC add-on](#tab/agic-addon)

    ```azurecli-interactive
    az aks disable-addons --resource-group <resource-group> --name <cluster-name> --addons ingress-appgw
    ```

    # [AGIC with Helm](#tab/agic-helm)

    ```bash
    helm uninstall "$AGIC_RELEASE" -n "$AGIC_NAMESPACE"
    ```

    ---

1. Delete the Application Gateway, and its public IP address and WAF policy, if nothing else uses them. If the gateway is shared, remove only the configuration that AGIC managed.

    ```azurecli-interactive
    az network application-gateway delete --ids "$APPGW_ID"
    ```

    > [!NOTE]
    > If you enabled the AGIC add-on with an Application Gateway that you created yourself, disabling the add-on doesn't delete it. Delete it manually.

1. Remove DNS records, firewall rules, and monitoring that refer to the old IP addresses.

1. Switch any temporary certificate copies to their long-term source, such as cert-manager with HTTP-01 on the new frontend.

## AGIC features without an equivalent

Application Gateway for Containers listens only on ports 80 and 443. Keep workloads that need a listener on another port, such as ones that use `override-frontend-port`, on AGIC, and migrate your other workloads. For the differences that apply to every migration, see [Known limits and differences](migrate-to-application-gateway-for-containers.md#known-limits-and-differences).

## Next steps

- [Migrate to Application Gateway for Containers](migrate-to-application-gateway-for-containers.md)
- [Application Gateway for Containers components](application-gateway-for-containers-components.md)
- [Custom health probes for Application Gateway for Containers](custom-health-probe.md)
- [Web Application Firewall on Application Gateway for Containers](web-application-firewall.md)
- [Private ingress with Application Gateway for Containers](private-ingress.md)
