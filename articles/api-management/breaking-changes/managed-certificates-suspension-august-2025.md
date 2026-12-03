---
title: Azure API Management - Managed certificates resumed for custom domains (December 2026)
description: Creation of Azure-managed certificates for custom domains in API Management was suspended from August 15, 2025, through November 30, 2026. Creation resumed on December 1, 2026.
services: api-management
ms.service: azure-api-management
ms.topic: reference
ai-usage: ai-assisted
ms.date: 12/01/2026
---

# Creation of managed certificates resumed on December 1, 2026

[!INCLUDE [premium-dev-standard-basic.md](../../../includes/api-management-availability-premium-dev-standard-basic.md)]

> [!IMPORTANT]
> Creation of Azure-managed certificates for custom domains in API Management was suspended from August 15, 2025, through November 30, 2026. **Creation resumed on December 1, 2026.** Existing managed certificates could renew during the suspension when DNS and network requirements were met.

In the classic service tiers, Azure API Management offers [free, managed TLS certificates for custom domains](../configure-custom-domain.md#domain-certificate-options) in preview. Managed certificates help secure the gateway endpoint without requiring you to purchase and manage your own certificate.

The suspension supported DigiCert's transition to a new domain control validation (DCV) platform and away from its legacy CNAME delegation DCV workflow. This change doesn't deprecate the standard CNAME DCV workflow, in which DigiCert validates a random value in a CNAME record.

For API Management managed certificates in the classic tiers, DigiCert validates domain control by sending an HTTP request to the custom domain. The request must reach the API Management gateway and receive the validation response.

## Is my service affected by this?

If you use or plan to create a managed certificate in the Developer, Basic, Standard, or Premium tier, ensure that your DNS and network configuration supports certificate validation and renewal.

New managed certificates can now be created. Existing managed certificates continue to renew automatically when the required DNS and network configuration is maintained.

> [!NOTE]
> The Consumption tier uses a different managed-certificate flow. See the [Consumption DNS requirements](#dns-records-for-the-consumption-tier) later in this article. Managed certificates aren't supported in the v2 tiers.

## What is the deadline for the change?

The suspension ended on November 30, 2026, and creation of managed certificates resumed on December 1, 2026.

The DNS and network requirements for certificate validation and renewal continue to apply.

## What do I need to do?

For new and existing managed certificates:

1. [Allow DigiCert validation requests](#step-1-allow-access-to-digicert-ip-addresses) to reach your API Management gateway.
1. [Configure DNS records](#step-2-configure-dns-records) for domain ownership verification and routing.
1. If your API Management instance is deployed in a virtual network, [review the required network connectivity](#step-3-review-virtual-network-connectivity).

Keep these configurations in place so that the certificate can be renewed automatically.

### Step 1: Allow access to DigiCert IP addresses

Allow inbound HTTP validation requests from the [current DigiCert validation IP addresses](https://knowledge.digicert.com/alerts/ip-address-domain-validation) on port 80. The requests must reach the API Management gateway, and the validation response must be returned to DigiCert.

Review any network security groups, firewalls, web application firewalls, proxies, or other restrictions along the request path. Update the applicable rules to allow validation traffic while maintaining the other restrictions required by your organization.

#### Direct connection to API Management

If the custom domain routes directly to the API Management gateway, allow inbound traffic from the DigiCert validation IP addresses to the gateway on port 80.

If you use network security groups or firewall rules to restrict inbound traffic, verify that those rules permit the required requests. Review API Management IP-filter policies if they apply to the validation traffic.

#### Connection through an intermediary

If an intermediary such as Azure Application Gateway is in front of API Management:

1. Allow DigiCert validation traffic on port 80 at the public entry point.
1. Configure the intermediary to forward the validation request to the API Management gateway and return the response to DigiCert.
1. Preserve the custom hostname and request path. Ensure that redirects, rewrites, or security rules don't prevent validation from succeeding.
1. Allow the intermediary to reach API Management. The source address seen by API Management might be the intermediary's address rather than the original DigiCert address.

> [!NOTE]
> After changing network or policy rules, test access to your APIs and verify that the intended restrictions remain in place.

#### API Management in an internal virtual network

For API Management deployed in an internal virtual network, you can use a publicly reachable Application Gateway as the front end. For example:

`DigiCert → custom domain → Application Gateway → API Management gateway`

Configure public DNS to resolve the custom domain to the Application Gateway public endpoint. Configure an HTTP listener and routing rule so that validation requests on port 80 are forwarded to the API Management backend with the custom hostname preserved.

The API Management gateway can remain internal; it doesn't need to be exposed directly to the public internet. For information about this architecture, see [Integrate API Management in an internal virtual network with Application Gateway](../api-management-howto-integrate-internal-vnet-appgateway.md).

> [!IMPORTANT]
> If you use an Azure Front Door managed certificate for the same custom domain, use a certificate that you manage for the API Management custom domain instead of an API Management managed certificate.

### Step 2: Configure DNS records

Configure a DNS ownership record and DNS routing for the custom domain. These records have different purposes: the TXT record verifies ownership with API Management, while the routing record directs requests to the appropriate endpoint.

#### DNS records for Developer, Basic, Standard, or Premium tier

1. Create the TXT record provided by API Management in your DNS zone:
   - **Name:** The custom domain prefixed with `apimuid`, such as `apimuid.api.contoso.com`.
   - **Value:** The domain ownership identifier provided by your API Management instance.

   The portal displays the record name and value when you configure a managed certificate. You can also obtain the identifier by using the [Get Domain Ownership Identifier API](/rest/api/apimanagement/current-ga/api-management-service/get-domain-ownership-identifier).

1. Configure public DNS so that requests for the custom domain reach API Management, either directly or through an intermediary:
   - Use a **CNAME** record to point to a hostname, such as the default API Management gateway hostname or an intermediary's public hostname.
   - Alternatively, use an **A** record to point to the public IPv4 address of API Management or the intermediary.

   A CNAME pointing directly to the default API Management hostname isn't required for these tiers. Regardless of the record you use, DigiCert's HTTP validation requests must reach the API Management gateway.

1. If your domain uses Certification Authority Authorization (CAA) records, ensure that the applicable records authorize DigiCert to issue the certificate.

Keep the TXT record and routing configuration in place. The TXT record doesn't replace the routing record or DigiCert's HTTP validation.

#### DNS records for the Consumption tier

For the Consumption tier, create both:

- The API Management-provided `apimuid` TXT record for domain ownership verification.
- A CNAME record from the custom domain to the default API Management gateway hostname, `<apim-service-name>.azure-api.net`.

Changing the CNAME to point to a front end can cause managed-certificate renewal to fail. For more information, see [Configure a custom domain name](../configure-custom-domain.md#dns-configuration).

### Step 3: Review virtual network connectivity

If your API Management instance is deployed in a virtual network, maintain the required inbound and outbound network rules for the service.

These rules include outbound connectivity on port 80 for certificate validation and management, and inbound connectivity on port 3443 from the `ApiManagement` service tag for the management endpoint. These requirements are separate from the inbound port 80 access required for DigiCert validation requests.

For the complete list of required rules, see [API Management virtual network configuration settings](../virtual-network-reference.md#required-ports).

## Help and support

If you have questions, get answers from community experts in [Microsoft Q&A](https://aka.ms/apim/azureqa/change/captcha-2022). If you have a support plan and need technical help, create a [support request](https://portal.azure.com/#view/Microsoft_Azure_Support/HelpAndSupportBlade/~/overview).

## Related content

- [Configure a custom domain name](../configure-custom-domain.md)
- [Upcoming breaking changes and feature retirements](overview.md)