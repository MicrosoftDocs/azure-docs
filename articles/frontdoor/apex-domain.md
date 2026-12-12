---
title: 'Apex domains in Azure Front Door'
description: Learn about apex domains when using Azure Front Door.
author: dburkhardtmsft
ms.author: dburkhardt
ms.service: azure-frontdoor
ms.topic: concept-article
ms.date: 12/10/2026
---

# Apex domains in Azure Front Door

**Applies to:** :heavy_check_mark: Front Door Standard :heavy_check_mark: Front Door Premium

Apex domains, also called *root domains*, or *naked domains*, are at the root of a Domain Name System (DNS) zone and don't contain subdomains. For example, `contoso.com` is an apex domain.

Azure Front Door supports apex domains, but requires special considerations. This article describes how apex domains work in Azure Front Door.

To add a root or apex domain to your Azure Front Door profile, see [Onboard a root or apex domain on your Azure Front Door profile](apex-domain-onboard.md).

## DNS CNAME flattening

The DNS protocol prevents the assignment of CNAME records at the zone apex. For example, if your domain is `contoso.com`, you can create a CNAME record for `myapplication.contoso.com`, but you can't create a CNAME record for `contoso.com` itself.

Azure Front Door doesn't expose the frontend public IP address associated with your Azure Front Door endpoint. So, you can't map an apex domain to an Azure Front Door IP address.

> [!WARNING]
> Don't create an A record with the public IP address of your Azure Front Door endpoint. Your Azure Front Door endpoint's public IP address might change and we don't provide any guarantees that it will remain the same.

However, this problem can be resolved by using alias records in Azure DNS. Unlike CNAME records, alias records are created at the zone apex. You can point a zone apex record to an Azure Front Door profile that has public endpoints. Multiple application owners can point to the same Azure Front Door endpoint used for any other domain within their DNS zone. For example, `contoso.com` and `www.contoso.com` can point to the same Azure Front Door endpoint.

Mapping your apex or root domain to your Azure Front Door profile uses *CNAME flattening*, sometimes called *DNS chasing*. CNAME flattening is where a DNS provider recursively resolves CNAME entries until it resolves an IP address. Azure DNS supports this functionality for Azure Front Door endpoints.

> [!NOTE]
> Other DNS providers support CNAME flattening or DNS chasing. However, Azure Front Door recommends using Azure DNS for hosting your apex domains.

## TXT record validation

To validate a domain, you need to create a DNS TXT record. The name of the TXT record must be of the form `_dnsauth.{subdomain}`. Azure Front Door provides a unique value for your TXT record when you start to add the domain to Azure Front Door.

For example, suppose you want to use the apex domain `contoso.com` with Azure Front Door. First, you should add the domain to your Azure Front Door profile, and note the TXT record value that you need to use. Then, you should configure a DNS record with the following properties:

| Property | Value |
|--|--|
| Record name | `_dnsauth` |
| Record value | *use the value provided by Azure Front Door* |
| Time to live (TTL) | 1 hour |

## Azure Front Door-managed TLS certificate rotation

This section describes renewal of existing managed certificates. It doesn't change the DNS TXT validation requirements when you first add an apex domain.

Azure Front Door Standard and Premium support automatic renewal of managed TLS certificates for apex domains by using HTTP file-token validation. Front Door starts renewing managed certificates 45 days before they expire. When automatic validation succeeds, you don't need to update a DNS TXT record for that renewal.

Automatic validation requires traffic for the apex domain to reach Front Door. If traffic is routed to another service instead, validation can fail. Front Door retries periodically and can complete renewal after traffic returns to Front Door.

If automatic validation doesn't complete, you can revalidate domain ownership by using a DNS TXT record. When the domain shows **Pending revalidation**, select that status and then select **Regenerate**. Update the `_dnsauth` TXT record at your DNS provider with the newly generated validation value, rather than a value from a previous renewal. You can use this method even while traffic is routed to another service.

For more information about renewal conditions and certificate-expiration monitoring, see [Renew Azure Front Door-managed certificates](domain.md#renew-azure-front-door-managed-certificates).

## Next steps

To add a root or apex domain to your Azure Front Door profile, see [Onboard a root or apex domain on your Azure Front Door profile](apex-domain-onboard.md).
