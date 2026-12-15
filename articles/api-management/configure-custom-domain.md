---
title: Configure custom domain name for Azure API Management instance
titleSuffix: Azure API Management
description: Configure custom domain names and certificates for Azure API Management endpoints.
services: api-management
ms.service: azure-api-management
ms.topic: how-to
ms.date: 12/01/2026
ms.custom:
  - engagement-fy23
  - build-2025
  - sfi-image-nochange
---

# Configure a custom domain name for your Azure API Management instance

[!INCLUDE [api-management-availability-all-tiers](../../includes/api-management-availability-all-tiers.md)]

Azure API Management assigns an `azure-api.net` subdomain to each service instance. You can also configure a custom domain, such as `api.contoso.com`, for supported API Management endpoints.

API Management accepts requests only when the HTTP host header matches either the default Gateway hostname or a custom hostname configured for the Gateway.

> [!NOTE]
> Custom domain names aren't supported on a [workspace gateway](workspaces-overview.md#workspace-gateway).

[!INCLUDE [api-management-service-update-behavior](../../includes/api-management-service-update-behavior.md)]

## Prerequisites

- An API Management instance. For more information, see [Create an API Management instance](get-started-create-service-instance.md).
- A public custom domain name that you or your organization own.
- DNS records hosted with your DNS provider. The records you need depend on your certificate option, API Management tier, and network architecture. See [DNS configuration](#dns-configuration).
- If you use a custom certificate, a certificate with a public and private key in PFX format. The certificate subject or a subject alternative name (SAN) must match the custom hostname.

## Endpoints that support custom domains

| Endpoint | Default hostname and availability |
| --- | --- |
| **Gateway** | `<apim-service-name>.azure-api.net`. The Gateway is the only configurable endpoint in the Consumption tier. The default Gateway hostname remains available after you add a custom hostname. |
| **Developer portal** | `<apim-service-name>.developer.azure-api.net`. Available in all tiers except Consumption. The default Developer portal hostname remains available after you add a custom hostname. |
| **Management** | `<apim-service-name>.management.azure-api.net`. Classic tiers only. |
| **Self-hosted gateway configuration API** | `<apim-service-name>.configuration.azure-api.net`. |
| **SCM** | `<apim-service-name>.scm.azure-api.net`. Classic tiers only. |

### Considerations

- The Gateway and Developer portal are the endpoints most commonly configured with custom domains.
- You can't remove the default hostname for Gateway and Developer portal endpoints. For other endpoints, configuring a custom hostname can make the default hostname unavailable.
- The Developer, Premium, and Premium v2 tiers support multiple custom Gateway hostnames.
- Wildcard hostnames, such as `*.contoso.com`, are supported in the Developer, Basic, Standard, Standard v2, Premium, and Premium v2 tiers. A hostname-specific certificate takes precedence over a wildcard certificate for matching requests.
- If you configure a custom domain for the Developer portal, enable [CORS](enable-cors-developer-portal.md) for the custom domain so visitors can use the interactive console in API reference pages.

## Domain certificate options

API Management supports certificates that you upload, certificates stored in Azure Key Vault, and free API Management managed certificates for supported tiers and domains.

> [!WARNING]
> If your clients use certificate pinning, use a custom domain with a custom or Key Vault certificate. Don't pin the default certificate or an API Management managed certificate, because you don't control their lifecycle.

# [Custom certificate](#tab/custom)

You can upload a certificate issued by a third-party certificate authority. The certificate must:

- Be exported as a PFX file, encrypted with triple DES, and optionally protected by a password.
- Have a private key of at least 2048 bits.
- Include the intermediate certificates and root certificate in the chain.

> [!IMPORTANT]
> If the certificate chain contains a cross-signed certificate, API Management can return any valid chain. Configure clients to trust each valid chain; you can't select which chain API Management returns.

# [Key Vault certificate](#tab/key-vault)

Store the certificate in Azure Key Vault as a **certificate**, not as a secret. We recommend configuring the certificate to renew automatically.

API Management needs permission to retrieve the certificate from the vault. When you select a Key Vault certificate in the Azure portal, the portal can configure the required access. For command-line tools or the management API, configure access manually:

1. Enable a system-assigned or user-assigned [managed identity](api-management-howto-use-managed-service-identity.md) on the API Management instance.
1. Grant the identity access to the Key Vault certificate. Depending on the vault's authorization model, grant the required secret permissions or assign the **Key Vault Secrets User** role.

[!INCLUDE [api-management-key-vault-certificate-access](../../includes/api-management-key-vault-certificate-access.md)]

The certificate in Key Vault must include the intermediate certificates and root certificate in its chain. If the chain includes a cross-signed certificate, API Management can return any valid chain; configure clients to trust each valid chain.

For tiers with an SLA, API Management automatically detects an autorenewed Key Vault certificate without service downtime. This can take 1 to 2 days. You can start synchronization manually. See [Certificate synchronization and troubleshooting](#certificate-synchronization-and-troubleshooting-for-key-vault-certificates).

# [Managed certificate](#tab/managed)

API Management provides a free managed TLS certificate for supported custom domains. The certificate is renewed automatically.

> [!IMPORTANT]
> **Managed certificate creation resumed on December 1, 2026.** In the classic tiers (Developer, Basic, Standard, and Premium), DigiCert validates domain control using HTTP. Maintain the required [DNS configuration](#dns-configuration) and [network access](#allow-access-to-digicert-ip-addresses) for certificate issuance and renewal. [Learn more about the suspension and resumption](breaking-changes/managed-certificates-suspension-august-2025.md).

> [!NOTE]
> The free managed TLS certificate is in preview.

### Limitations

- Available only for the Gateway endpoint.
- Not supported in the v2 tiers or with the self-hosted gateway.
- Not available in the France South or South Africa West regions.
- Available only in Azure public cloud.
- Requires a fully qualified domain name, such as `api.contoso.com`; root domains such as `contoso.com` aren't supported.
- Supports public domain names only.
- Can be configured only when updating an existing API Management instance, not during instance creation.

### Allow access to DigiCert IP addresses

Allow inbound HTTP validation requests from the [current DigiCert validation IP addresses](https://knowledge.digicert.com/alerts/ip-address-domain-validation) on port 80. The requests must reach the API Management gateway and the validation response must be returned to DigiCert.

Review network security groups, firewalls, web application firewalls, proxies, and other restrictions along the request path. Allow validation traffic at the public entry point and allow any intermediary to reach API Management. The source address seen by API Management might be the intermediary's address rather than DigiCert's address.

For API Management deployed in an internal virtual network, a publicly reachable Application Gateway can forward validation requests to the internal API Management gateway. Preserve the custom hostname and request path, and ensure that redirects, rewrites, or security rules don't prevent validation.

> [!NOTE]
> After changing network or policy rules, test API access and verify that the intended restrictions remain in place.

For virtual network requirements, see [VNet configuration settings](virtual-network-reference.md#required-ports).

---

## Set a custom domain name - portal

Choose the steps for the certificate type you want to use.

# [Custom certificate](#tab/custom-portal)

1. In the [Azure portal](https://portal.azure.com/), open your API Management instance.
1. In the left menu, select **Custom domains**.
1. Select **+ Add**, or select an existing endpoint to update.
1. Select the endpoint type and enter the custom hostname, such as `api.contoso.com`.
1. Under **Certificate**, select **Custom**.
1. Select **Certificate file**, upload the PFX file, and enter its password if it has one.
1. For the Gateway endpoint, configure options such as **Negotiate client certificate** or **Default SSL binding**, as needed.
1. Select **Add** or **Update**, then select **Save**.

# [Key Vault certificate](#tab/key-vault-portal)

1. In the [Azure portal](https://portal.azure.com/), open your API Management instance.
1. In the left menu, select **Custom domains**.
1. Select **+ Add**, or select an existing endpoint to update.
1. Select the endpoint type and enter the custom hostname, such as `api.contoso.com`.
1. Under **Certificate**, select **Key Vault**, then select the subscription and Key Vault.
1. Select the certificate and the managed identity that API Management uses to access the vault.
1. For the Gateway endpoint, configure options such as **Negotiate client certificate** or **Default SSL binding**, as needed.
1. Select **Add** or **Update**, then select **Save**.

# [Managed certificate](#tab/managed-portal)

1. In the [Azure portal](https://portal.azure.com/), open your API Management instance.
1. In the left menu, select **Custom domains**.
1. Select **+ Add**, or select an existing Gateway endpoint to update.
1. Enter the custom hostname, such as `api.contoso.com`.
1. Under **Certificate**, select **Managed**.
1. Copy the **TXT record** name and value displayed by API Management and create the record with your DNS provider. Configure DNS routing as described in [DNS configuration](#dns-configuration). For the Consumption tier, also configure the CNAME record shown in the portal.
1. Configure any Gateway options you need, such as **Negotiate client certificate** or **Default SSL binding**.
1. Select **Add** or **Update**, then select **Save**.

---

## DNS configuration

Configure DNS records according to the certificate type, API Management tier, and network architecture.

# [Custom certificate](#tab/custom-dns)

Create a DNS record for the custom hostname that directs clients to the API Management Gateway. A CNAME record typically points to the API Management service hostname, such as `<apim-service-name>.azure-api.net`. Follow your DNS provider's guidance for root domains, which don't support standard CNAME records.

# [Key Vault certificate](#tab/key-vault-dns)

Create a DNS record for the custom hostname that directs clients to the API Management Gateway. A CNAME record typically points to the API Management service hostname, such as `<apim-service-name>.azure-api.net`. Follow your DNS provider's guidance for root domains, which don't support standard CNAME records.

# [Managed certificate](#tab/managed-dns)

The DNS ownership record and the DNS routing record serve different purposes. Configure both as required for your tier.

### Domain ownership TXT record

Create the TXT record shown in the portal to verify ownership of the custom domain with API Management:

- **Name:** The custom domain prefixed with `apimuid`, such as `apimuid.api.contoso.com`.
- **Value:** The domain ownership identifier provided by your API Management instance.

You can also obtain the identifier by calling the [Get Domain Ownership Identifier](/rest/api/apimanagement/current-ga/api-management-service/get-domain-ownership-identifier) REST API.

### Developer, Basic, Standard, and Premium tiers

Configure public DNS so requests for your custom domain reach the API Management gateway, either directly or through an intermediary:

- Use a **CNAME** record to point to a hostname.
- Alternatively, use an **A** record to point to a public IPv4 address.

A CNAME pointing directly to the default API Management gateway hostname isn't required for these tiers. DigiCert's HTTP validation requests must reach the API Management gateway and receive the validation response over port 80. If you use an intermediary, configure it to forward the validation request with the custom hostname and request path preserved. Maintain this route for issuance and renewal.

If applicable CAA records restrict certificate issuance for your domain, ensure that they authorize DigiCert.

### Consumption tier

Configure both the API Management ownership TXT record and a CNAME record from your custom domain to the default API Management gateway hostname, `<apim-service-name>.azure-api.net`.

> [!CAUTION]
> In the Consumption tier, keep the CNAME pointing to the default API Management gateway hostname. Changing it to point to a front end can cause managed-certificate renewal to fail.

---

## Certificate synchronization and troubleshooting for Key Vault certificates

If API Management can't access a Key Vault certificate after it is renewed or rotated, it continues to use the cached certificate until it can retrieve the updated version. An expired cached certificate can interrupt Gateway traffic. An upstream service that relies on the expired certificate can also affect traffic.

### Synchronize certificates

In the Azure portal, select **Sync certificates** on the command bar to start synchronization when certificate thumbprints change. This can avoid waiting for the automatic synchronization job, which can take several hours or longer.

:::image type="content" source="media/configure-custom-domain/synchronize-key-vault-certificates.png" alt-text="Screenshot of command to synchronize hostname certificates from Azure Key Vault in the Azure portal." lightbox="media/configure-custom-domain/synchronize-key-vault-certificates.png":::

### View synchronization logs

Select **View sync logs** on the command bar to see diagnostic information when certificate synchronization fails.

### Restore Key Vault access

API Management can display warnings when it detects an access problem with the Key Vault used by a custom domain. Select **Restore** on the warning to restore access according to the vault's authorization model. API Management assigns the **Key Vault Secrets User** role for an Azure RBAC-based vault or grants **Get** permission for an access-policy-based vault.

If certificate rotation fails, verify that:

- The managed identity used to access the Key Vault exists and is enabled.
- The identity has the required permissions.
- If API Management is deployed in a virtual network, outbound connectivity to the `AzureKeyVault` service tag is allowed.

## How API Management selects a TLS certificate

For a Gateway custom domain, API Management selects the server certificate during the TLS handshake based on the client's Server Name Indication (SNI) value.

### Clients that send SNI

API Management can respond to requests for a configured custom hostname or the default Gateway hostname. It uses the hostname in the SNI value to select the corresponding certificate.

### Clients that don't send SNI

If a client doesn't send SNI:

- If the Gateway has one custom hostname, API Management uses that hostname's certificate.
- If multiple custom hostnames are configured, you can designate a default certificate by setting `defaultSslBinding` to `true`. In the Azure portal, select **Default SSL binding**.
- If no default SSL binding is configured, API Management uses the certificate for the default `*.azure-api.net` Gateway hostname.

## Support for large request payloads with client certificates

API Management supports HTTPS requests with payloads larger than 40 KB when clients use certificates. To request a client certificate during TLS connection setup, set `negotiateClientCertificate` to `true` for the Gateway hostname. In the portal, select **Negotiate client certificate**.

This setting applies to the Gateway hostname, so the client certificate is requested for all connections to that hostname. You can configure multiple Gateway custom hostnames to work around this limitation; support depends on the service tier.

## Standard v2 custom-domain DNS limitation

In the Standard v2 tier, the Gateway requires a publicly resolvable DNS name. A custom Gateway hostname can't be restricted to a private DNS zone.

If you need to use a private domain name while restricting public access to the Gateway, you can configure Application Gateway to receive requests for the private hostname and route them to the API Management Gateway endpoint. For an example, see [Application Gateway with private endpoint custom names](https://github.com/Azure/agw-pep-custom-names).

[!INCLUDE [api-management-custom-domain](../../includes/api-management-custom-domain.md)]

[!INCLUDE [api-management-standard-v2-limitation](../../includes/api-management-standard-v2-limitation.md)]

## Related content

- [Upgrade and scale your service](upgrade-and-scale.md)
- [Use managed identities in Azure API Management](api-management-howto-use-managed-service-identity.md)
