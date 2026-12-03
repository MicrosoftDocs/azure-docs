---
title: Configure Ingress for your app in Azure Container Apps
description: How to configure ingress for your container app
services: container-apps
author: craigshoemaker
ms.service: azure-container-apps
ms.topic: how-to
ms.date: 11/07/2025
ms.author: cshoe
ms.custom: devx-track-azurecli
zone_pivot_groups: arm-azure-cli-portal
---

# Configure ingress for your app in Azure Container Apps

This article shows you how to enable [ingress](ingress-overview.md) features for your container app. Ingress is an application-wide setting. Changes to ingress settings apply to all revisions simultaneously, and don't generate new revisions.

## Ingress settings

You can set the following ingress template properties:

| Property | Description | Values | Required |
|---|---|---|---|
| `allowInsecure` | Allows insecure traffic to your container app. When set to `true`, HTTP requests to port 80 aren't automatically redirected to port 443 using HTTPS, allowing insecure connections.| `false` (default), `true` enables insecure connections| No |
| `clientCertificateMode` | Client certificate mode for mTLS authentication. `Ignore` indicates server drops client certificate on forwarding. `Accept` indicates server forwards client certificate but doesn't require a client certificate. `Require` indicates server requires a client certificate. | `Required`, `Accept`, `Ignore` (default) | No |
| `customDomains` | Custom domain bindings for Container Apps' hostnames. See [Custom domains and certificates](custom-domains-certificates.md) | An array of bindings | No |
| `exposedPort` | (TCP ingress only) The port TCP listens on. If `external` is `true`, the value must be unique in the Container Apps environment. | A port number from `1` to `65535`. (can't be `80` or `443`) | No |
| `external` | Allow ingress to your app from outside its Container Apps environment. |`true` or `false`(default) | Yes |
| `ipSecurityRestrictions` | IP ingress restrictions. See [Set up IP ingress restrictions](ip-restrictions.md) | An array of rules | No |
| `stickySessions.affinity` | Enables [session affinity](sticky-sessions.md). | `none` (default), `sticky` | No |
| `targetPort` | The port your container app listens to for incoming requests. | Set this value to the port number that your container app uses. For HTTP ingress, your application ingress endpoint is always exposed on port `443`. | Yes |
| `traffic` | [Traffic splitting](traffic-splitting.md) weights split between revisions. | An array of rules | No |
| `transport` | The transport protocol type. | `auto` (default) detects HTTP/1 or HTTP/2, `http` for HTTP/1, `http2` for HTTP/2, `tcp` for TCP. | No |

### Automatic port detection

If your container app has HTTP ingress enabled and you don't set a target port, Azure Container Apps automatically detects the target port by scanning all listening ports on your container. If there's only one port detected, that port is set as the target port for your container app. If there's more than one port detected, the container app doesn't automatically set the target port, and you need to set the target port manually. 
 
- Automatic port detection only works for HTTP traffic, not TCP traffic.
- If you have HTTP health probes listening on ports 80 or 443, this configuration can interfere with automatic port detection. The default ingress configuration uses TCP health probes. For more information, see [health probes](health-probes.md).

## Enable ingress

You can configure ingress for your container app by using the Azure CLI, an ARM template, or the Azure portal.

::: zone pivot="azure-cli"

The `az containerapp ingress enable` command enables ingress for your container app. You must specify the target port, and you can optionally set the exposed port if your transport type is `tcp`.

```azurecli
az containerapp ingress enable \
    --name <app-name> \
    --resource-group <resource-group> \
    --target-port <target-port> \
    --exposed-port <tcp-exposed-port> \
    --transport <transport> \
    --type <external>
    --allow-insecure
```

`az containerapp ingress enable` ingress arguments:

| Option | Property | Description | Values | Required |
| --- | --- | --- | --- | --- |
| `--type` | external | Allow ingress to your app from anywhere, or limit ingress to its internal Container Apps environment. | `external` or `internal` | Yes |
|`--allow-insecure` | allowInsecure | Allow HTTP connections to your app. | | No |
| `--target-port` | targetPort | The port your container listens to for incoming requests. | Set this value to the port number that your container uses. Your application ingress endpoint is always exposed on port `443`. | Yes |
|`--exposed-port` | exposedPort | (TCP ingress only) A port for TCP ingress. If `external` is `true`, the value must be unique in the Container Apps environment if ingress is external. | A port number from `1` to `65535`. (can't be `80` or `443`) | No |
|`--transport` | transport | The transport protocol type. | auto (default) detects HTTP/1 or HTTP/2, `http` for HTTP/1, `http2` for HTTP/2, `tcp` for TCP. | No |

> [!NOTE]
> On an internal environment, `--type external` doesn't expose your app to the public internet, because the environment has no public endpoint. It makes the app reachable from your virtual network through the environment's internal load balancer. Using `--type internal` limits the app to other container apps in the same environment, and clients elsewhere in your virtual network receive an HTTP 404 response. For more information, see [How ingress visibility interacts with the environment type](ingress-overview.md#how-ingress-visibility-interacts-with-the-environment-type).
 
::: zone-end

::: zone pivot="azure-portal"

Enable ingress for your container app by using the portal.

You can enable ingress when you create your container app, or you can enable ingress for an existing container app.
- To configure ingress when you create your container app, select **Ingress** from the **App Configuration** tab of the container app creation wizard.
- To configure ingress for an existing container app, select **Ingress** from the **Settings** menu of the container app resource page.

### Enabling ingress for your container app

You can configure ingress when you create your container app by using the Azure portal.

1. Set **Ingress** to **Enabled**.
1. Configure the ingress settings for your container app.
1. Select **Limited to Container Apps Environment** for internal ingress or **Accepting traffic from anywhere** for external ingress.

    On an internal environment, **Accepting traffic from anywhere** doesn't expose your app to the public internet. It makes the app reachable from your virtual network through the environment's internal load balancer. For more information, see [How ingress visibility interacts with the environment type](ingress-overview.md#how-ingress-visibility-interacts-with-the-environment-type).

1. Select the **Ingress Type**: **HTTP** or **TCP** (TCP ingress is only available in environments configured with a virtual network).
1. If *HTTP* is selected for the **Ingress Type**, select the **Transport**: **Auto**, **HTTP/1** or **HTTP/2**. 
1. Select **Insecure connections** if you want to allow HTTP connections to your app.
1. Enter the **Target port** for your container app.
1. If you selected **TCP** for the **Transport** option, enter the **Exposed port** for your container app. The exposed port number can be `1` to `65535`. (can't be `80` or `443`)

The **Ingress** settings page for your container app also allows you to configure **IP Restrictions**. For information to configure IP restriction, see [IP Restrictions](ip-restrictions.md).

::: zone-end

::: zone pivot="azure-resource-manager"

Enable ingress for your container app by using the `ingress` configuration property. Set the `external` property to `true`, and set your `transport` and `targetPort` properties. 
- Set the `external` property to *true* for external ingress or *false* for internal ingress.
- Set the `transport` to `auto` to detect HTTP/1 or HTTP/2, `http` for HTTP/1, `http2` for HTTP/2, or `tcp` for TCP.
- Set the `targetPort` to the port number that your container uses. Your application ingress endpoint is always exposed on port `443`.
- Set the `exposedPort` property if transport type is `tcp` to a port for TCP ingress. The value must be unique in the Container Apps environment if ingress is external. A port number from `1` to `65535`. (can't be `80` or `443`)

```json
{
  ...
  "configuration": {
    "ingress": {
        "external": true,
        "transport": "tcp",
        "targetPort": 80,
        "exposedPort": 8080,
    },
  }
}
```

::: zone-end

::: zone pivot="azure-cli"

## Disable ingress

Disable ingress for your container app by using the `az containerapp ingress` command.

```azurecli
az containerapp ingress disable \
    --name <app-name> \
    --resource-group <resource-group> \
```

::: zone-end

::: zone pivot="azure-portal"

You can disable ingress for your container app by using the portal.

1. Select **Ingress** from the **Settings** menu of the container app page.
1. Deselect the **Ingress** **Enabled** setting.
1. Select **Save**.

:::image type="content" source="media/ingress/screenshot-disable-ingress.png" alt-text="Screenshot of disabling container app ingress.":::

::: zone-end

::: zone pivot="azure-resource-manager"

Disable ingress for your container app by omitting the `ingress` configuration property from `properties.configuration` entirely.

::: zone-end

## <a name="use-additional-tcp-ports"></a>Use other TCP ports

You can expose extra TCP ports from your application. For more information, see the [ingress concept article](ingress-overview.md#additional-tcp-ports).

> [!NOTE]
> [Built-in authentication and authorization](authentication.md) (Easy Auth) only applies to the main HTTP ingress port and doesn't protect traffic on additional TCP ports. If traffic on additional ports requires authentication and authorization, handle it in your application.

> [!NOTE]
> To use this feature, you need the container apps CLI extension. Run `az extension add -n containerapp` to install the latest version of the container apps CLI extension.


::: zone pivot="azure-cli"

You can add extra TCP ports through the CLI by referencing a YAML file with your TCP port configurations.

```azurecli
az containerapp create \
    --name <app-name> \
    --resource-group <resource-group> \
    --yaml <your-yaml-file>
```

The following example shows a YAML file you can reference in the preceding CLI command. The configuration for the extra TCP ports is under `additionalPortMappings`.

```yml
location: northcentralus
name: multiport-example
properties:
  configuration:
    activeRevisionsMode: Single
    ingress:
      additionalPortMappings:
      - exposedPort: 21025
        external: false
        targetPort: 1025
      allowInsecure: false
      external: true
      targetPort: 1080
      traffic:
      - latestRevision: true
        weight: 100
      transport: http
  managedEnvironmentId: <env id>
  template:
    containers:
    - image: maildev/maildev
      name: maildev
      resources:
        cpu: 0.25
        memory: 0.5Gi
    scale:
      maxReplicas: 1
      minReplicas: 1
  workloadProfileName: Consumption
type: Microsoft.App/containerApps
```

::: zone-end

::: zone pivot="azure-portal"

:::image type="content" source="media/ingress/additional-tcp-ingress-ports-portal.png" lightbox="media/ingress/additional-tcp-ingress-ports-portal.png" alt-text="Screenshot of adding extra TCP ports for Container Apps ingress through the portal.":::

1. Expand the **Additional TCP ports** section within the Ingress blade.
1. Add extra TCP ports that your application accepts traffic on in the _Target port_ field. If you leave _Exposed port_ empty, it uses the same value as _Target port_.
1. Change the _Ingress traffic_ field as needed. This field configures where ingress traffic is limited to for each port.
4. When finished, click **Save**.

::: zone-end

::: zone pivot="azure-resource-manager"

The following ARM template provides an example of how you can add extra ports to your container apps. Add each extra port under `additionalPortMappings` within the `ingress` section for `configuration` within `properties` for the container app. The following example shows how to add extra ports:

```json
{
  ...
  "properties": {
    ...
    "configuration": {
      "ingress": {
        ...
        "additionalPortMappings": [
          {
            "external": false
            "targetPort": 80
            "exposedPort": 12000
          }
        ]
      }
    }
  ...
}
```

::: zone-end

## Next steps

> [!div class="nextstepaction"]
> [Ingress in Azure Container Apps](ingress-overview.md)
