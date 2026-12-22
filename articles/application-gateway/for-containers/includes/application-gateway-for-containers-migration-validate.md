---
author: JackStromberg
ms.author: jstrom
ms.service: azure-application-gateway-containers
ms.topic: include
ms.date: 11/24/2026
---

Test Application Gateway for Containers directly while clients still use your current ingress controller. Use `curl --resolve` to pin your hostname to the new frontend.

```bash
HOST='<hostname to test, such as store.contoso.com>'
CURRENT_IP='<frontend IP address of your current ingress controller, from Step 1>'
AGC_FQDN=$(kubectl get gateway <gateway-name> -n <gateway-namespace> -o jsonpath='{.status.addresses[0].value}')
agcIp=$(dig +short "$AGC_FQDN" | tail -1)

# New path through Application Gateway for Containers
curl -sS -o /dev/null -w '%{http_code}\n' --resolve "$HOST:443:$agcIp" "https://$HOST/"

# Existing path through your current ingress controller
curl -sS -o /dev/null -w '%{http_code}\n' --resolve "$HOST:443:$CURRENT_IP" "https://$HOST/"

# HTTP to HTTPS redirect
curl -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' --resolve "$HOST:80:$agcIp" "http://$HOST/"
```

Check these items against the new frontend before you cut over:

- **Every hostname and path**, not only one URL. Include paths that relied on regular expressions or rewrites.
- **Certificates.** The certificate chain and SAN list match what clients expect. Don't use `--insecure`.
- **Redirects and headers.** Compare status codes and response headers with the existing path, including header name casing if clients depend on it.
- **Application behavior.** Test POST requests with bodies, authentication, large uploads, and long-running responses such as downloads, streaming, WebSockets, and gRPC, and confirm the request timeout on each route fits them.
- **Client IP address and request headers.** Applications read the client IP address from `x-forwarded-for`. Application Gateway for Containers [adds three request headers](../application-gateway-for-containers-components.md#modifications-to-the-request): `x-forwarded-for`, `x-forwarded-proto`, and `x-request-id`. Update applications that read other headers your current controller adds.
- **Network policies.** Backend pods see Application Gateway for Containers traffic coming from addresses in the association subnet. If Kubernetes network policies only allow traffic from your current controller, also allow the association subnet's address range.
- **Load.** Run a probe loop for several minutes and watch for intermittent 5xx responses or status conditions that change.
- **Backend health.** Application Gateway for Containers runs its own [health probes](../custom-health-probe.md) against each backend and stops sending traffic to backends that fail them. It uses a `HealthCheckPolicy` if you define one, then the pod's readiness probe. If neither exists, the default probe sends `GET /` with the `Host` header `localhost`, and treats only status codes 200 through 299 as healthy. If your application returns a redirect, 401, or 404 for that request, requests fail with a 5xx error even though the pods are ready. Configure a `HealthCheckPolicy` with a path, host, and status codes that your application returns.
- **Status.** The Gateway shows `Programmed`, and each HTTPRoute shows `Accepted` and `ResolvedRefs`.

If something fails, fix it on the Application Gateway for Containers side. Clients aren't affected until you change DNS.
