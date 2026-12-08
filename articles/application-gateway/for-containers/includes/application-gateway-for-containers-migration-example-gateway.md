---
author: JackStromberg
ms.author: jstrom
ms.service: azure-application-gateway-containers
ms.topic: include
ms.date: 11/24/2026
---

The example uses a shared Gateway that the platform team owns in `alb-infra`, and an HTTPRoute that the application team owns in `store`.

**Copy the certificate Secret.** Copy the existing certificate Secret next to the Gateway. During validation, DNS still points at your current ingress controller, so reuse the current certificate until you cut over. See [Step 5](#step-5-configure-tls-certificates).

```bash
kubectl get secret store-tls -n store -o json \
  | jq '{apiVersion, kind, type, data, metadata: {name: .metadata.name, namespace: "alb-infra"}}' \
  | kubectl apply -f -
```

**Create the Gateway.** It has an HTTP listener for redirects and an HTTPS listener for the application. `allowedRoutes` accepts HTTPRoutes from namespaces labeled `agc-routes: "true"`.

```bash
kubectl label namespace store agc-routes=true

kubectl apply -f - <<EOF
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: shared-gateway
  namespace: alb-infra
  annotations:
    alb.networking.azure.io/alb-namespace: alb-infra
    alb.networking.azure.io/alb-name: alb
spec:
  gatewayClassName: azure-alb-external
  listeners:
  - name: http
    port: 80
    protocol: HTTP
    allowedRoutes:
      namespaces:
        from: Selector
        selector:
          matchLabels:
            agc-routes: "true"
  - name: https-store
    port: 443
    protocol: HTTPS
    hostname: store.contoso.com
    allowedRoutes:
      namespaces:
        from: Selector
        selector:
          matchLabels:
            agc-routes: "true"
    tls:
      mode: Terminate
      certificateRefs:
      - kind: Secret
        group: ""
        name: store-tls
EOF
```

For a BYO deployment, replace the two annotations with `alb.networking.azure.io/alb-id: $RESOURCE_ID`, and add the frontend under `spec`:

```yaml
addresses:
- type: alb.networking.azure.io/alb-frontend
  value: frontend-01
```
