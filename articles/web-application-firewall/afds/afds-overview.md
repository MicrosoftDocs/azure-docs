---
title: What Is Azure Web Application Firewall on Azure Front Door?
description: Learn how Azure Web Application Firewall protects Azure Front Door applications and how WAF policies, attachment scopes, rules, modes, and actions work.
author: gunjanj
ms.author: gunjanj
ms.service: azure-web-application-firewall
ms.topic: concept-article
ms.date: 10/22/2026

# Customer intent: As a security administrator, I want to configure Azure Web Application Firewall policies on Azure Front Door, so that I can protect my web applications from malicious attacks and ensure compliance with security standards while maintaining high availability.
---

# Azure Web Application Firewall on Azure Front Door

**Applies to:** :heavy_check_mark: Front Door Standard/Premium :heavy_check_mark: Front Door (classic) :heavy_check_mark: CDN Standard from Microsoft (classic)

Azure Web Application Firewall on Azure Front Door provides centralized protection for your web applications. A web application firewall (WAF) defends your web services against common exploits and vulnerabilities. It keeps your service highly available for your users and helps you meet compliance requirements.

Azure Web Application Firewall on Azure Front Door is a global and centralized solution. It's deployed on Azure network edge locations around the globe. WAF-enabled web applications inspect every incoming request delivered by Azure Front Door at the network edge.

A WAF prevents malicious attacks close to the attack sources before they enter your virtual network. You get global protection at scale without sacrificing performance. A WAF policy easily links to any Azure Front Door profile in your subscription. New rules can be deployed within minutes, so you can respond quickly to changing threat patterns.

:::image type="content" source="../media/overview/wafoverview.png" alt-text="Screenshot that shows Azure Web Application Firewall.":::

[!INCLUDE [ddos-waf-recommendation](~/reusable-content/ce-skilling/azure/includes/ddos-waf-recommendation.md)]

Azure Front Door has [two tiers](../../frontdoor/standard-premium/overview.md):

- Standard
- Premium

Azure Web Application Firewall is natively integrated with Azure Front Door Premium with full capabilities. For Azure Front Door Standard, only [custom rules](#custom-authored-rules) are supported.

## Protection

Azure Web Application Firewall protects your:

- Web applications from web vulnerabilities and attacks without modifications to back-end code.
- Web applications from malicious bots with the IP Reputation Rule Set.
- Applications against DDoS attacks. For more information, see [Application DDoS protection](../application-ddos-protection.md).

## WAF policy and rules

You can configure a [WAF policy](waf-front-door-create-portal.md) and associate that policy to one or more Azure Front Door domains for protection. A WAF policy consists of two types of security rules:

- Custom rules that you create.
- Managed rule sets that are a collection of Azure-managed preconfigured sets of rules.

When both are present, custom rules are processed before processing the rules in a managed rule set. A rule is made of a match condition, a priority, and an action. Action types supported are *Allow*, *Block*, *Log*, *Redirect*, and *Anomaly score* (for Default Rule Set 2.0 or later). You can create a fully customized policy that meets your specific application protection requirements by combining managed and custom rules.

> [!IMPORTANT]
> The HTTP DDoS ruleset is an exception to this processing order. It's evaluated before custom rules, and custom rules configured with the *Allow* action don't bypass it. For more information, see [HTTP DDoS ruleset](http-ddos-ruleset.md).

Rules within a policy are processed in a priority order. Priority is a unique integer that defines the order of rules to process. A smaller integer value denotes a higher priority, and those rules are evaluated before rules with a higher integer value. After a rule is matched, the corresponding action that you defined in the rule is applied to the request. After such a match is processed, rules with lower priorities aren't processed further.

A web application delivered by Azure Front Door can have only one WAF policy associated with it at a time. However, you can have an Azure Front Door configuration without any WAF policies associated with it. If a WAF policy is present, it's replicated to all of Microsoft's edge locations to ensure consistent security policies across the world.

### Policy attachment scopes

With Azure Front Door, you can attach WAF policies at multiple scopes so you can balance broad protection with targeted controls:

- **Profile-level policy**: Applies a shared baseline policy across the Azure Front Door profile.
- **Domain-level policy**: Applies policy settings to specific domains in the profile.
- **Route-level policy**: Applies the most specific policy to selected routes.

You can use one scope or combine scopes based on your deployment needs.

### Policy precedence

When more than one policy scope applies to a request, Azure Front Door WAF uses the most specific scope:

1. **Route-level policy**
2. **Domain-level policy**
3. **Profile-level policy**

For example, if a request matches both a profile-level policy and a route-level policy, Azure Front Door WAF applies the route-level policy for that request.

> [!TIP]
> Start with a profile-level baseline policy, and then apply domain-level or route-level policies only where you need different protections.

## WAF modes

You can configure a WAF policy to run in two modes:

- **Detection**: When a WAF runs in detection mode, it only monitors and logs the request and its matched WAF rule to WAF logs. It doesn't take any other actions. You can turn on logging diagnostics for Azure Front Door. When you use the portal, go to the **Diagnostics** section.
- **Prevention**: In prevention mode, a WAF takes the specified action if a request matches a rule. If a match is found, no further rules with lower priority are evaluated. Any matched requests are also logged in the WAF logs.

## WAF actions

WAF customers can choose to run from one of the actions when a request matches a rule's conditions:

- **Allow**: The request passes through the WAF and is forwarded to the origin. No further lower priority rules can block this request.
- **Block**: The request is blocked and the WAF sends a response to the client without forwarding the request to the origin.
- **Log**: The request is logged in the WAF logs and the WAF continues evaluating lower priority rules.
- **Redirect**: The WAF redirects the request to the specified URI. The URI specified is a policy-level setting. After configuration, all requests that match the **Redirect** action are sent to that URI.
- **Anomaly score**: The total anomaly score is increased incrementally when a rule with this action is matched. This default action is for Default Rule Set 2.0 or later. It isn't applicable for the Bot Manager Rule Set.

## WAF rules

A WAF policy can consist of two types of security rules:

- Custom rules, authored by you, and managed rule sets
- Azure-managed preconfigured sets of rules

### Custom-authored rules

To configure custom rules for a WAF, use the following controls:

- **IP allow list and block list**: Control access to your web applications based on a list of client IP addresses or IP address ranges. Both IPv4 and IPv6 address types are supported. Configure this list to either block or allow requests where the source IP matches an IP in the list.
- **Geographic-based access control**: Control access to your web applications based on the country code that's associated with a client's IP address.
- **HTTP parameters-based access control**: Base rules on string matches in HTTP/HTTPS request parameters. Examples include query strings, POST args, Request URI, Request Header, and Request Body.
- **Request method-based access control**: Base rules on the HTTP request method of the request. Examples include GET, PUT, or HEAD.
- **Size constraint**: Base rules on the lengths of specific parts of a request, such as query string, Uri, or Request Body.
- **Rate limiting rules**: A rate limiting rule limits abnormally high traffic from any client IP address. You might configure a threshold on the number of web requests allowed from a client IP during a one-minute or five-minute duration. On Azure Front Door Premium, you can also group the count by country/region, autonomous system number (ASN), or JA4 client fingerprint (preview). This rule is distinct from an IP list-based allow/block custom rule that either allows all or blocks all requests from a client IP. Rate limits can be combined with other match conditions, such as HTTP(S) parameter matches for granular rate control.

### Azure-managed rule sets

Azure-managed rule sets provide an easy way to deploy protection against a common set of security threats. Because Azure manages these rule sets, it updates the rules as needed to protect against new attack signatures. The Azure-managed Default Rule Set includes rules against the following threat categories:

- Cross-site scripting
- Java attacks
- Local file inclusion
- PHP injection attacks
- Remote command execution
- Remote file inclusion
- Session fixation
- SQL injection protection
- Protocol attackers

Custom rules are always applied before rules in the Default Rule Set are evaluated. If a request matches a custom rule, the corresponding rule action is applied. The request is either blocked or passed through to the back end. No other custom rules or the rules in the Default Rule Set are processed. You can also remove the Default Rule Set from your WAF policies.

For more information, see [Web Application Firewall Default Rule Set rule groups and rules](waf-front-door-drs.md).

### Bot protection rule set

Enable a managed bot protection rule set to take custom actions on requests from all bot categories.

The rule set supports three bot categories: *Bad*, *Good*, and *Unknown*. The WAF platform manages and dynamically updates bot signatures.

- **Bad**: Bad bots are bots with malicious IP addresses and bots that falsified their identities. Bad bots include malicious IP addresses that come from the Microsoft Threat Intelligence feed’s high confidence IP Indicators of Compromise and IP reputation feeds. Bad bots also include bots that identify themselves as good bots but their IP addresses don’t belong to legitimate bot publishers.
- **Good**: Good bots are trusted user agents. Good bot rules are categorized into multiple categories to provide granular control over WAF policy configuration. These categories include verified search engine bots (such as Googlebot and Bingbot), validated link checker bots, verified social media bots (such as Facebookbot and LinkedInBot), verified advertising bots, verified content checker bots, and validated miscellaneous bots.
- **Unknown**: Unknown bots are user agents without additional validation. Unknown bots also include malicious IP addresses that come from the Microsoft Threat Intelligence feed’s medium confidence IP Indicators of Compromise.

The WAF platform manages and dynamically updates bot signatures. You can set custom actions to block, allow, log, or redirect for different types of bots.

:::image type="content" source="../media/afds-overview/botprotect2.png" alt-text="Screenshot that shows a bot protection rule set." lightbox="../media/afds-overview/botprotect2.png":::

If bot protection is enabled, incoming requests that match bot rules are blocked, allowed, or logged based on the configured action. Bad bots are blocked, good bots are allowed, and unknown bots are logged by default. You can set custom actions to block, allow, log, or JS challenge for different types of bots. You can access WAF logs from a storage account, event hub, log analytics, or send logs to a partner solution.

The Bot Manager 1.1 rule set is available on Azure Front Door premium version.

For more information, see [Azure WAF’s Bot Manager 1.1 and JavaScript Challenge: Navigating the Bot Threat Terrain](https://techcommunity.microsoft.com/t5/azure-network-security-blog/azure-waf-s-bot-manager-1-1-and-javascript-challenge-navigating/ba-p/4249652).


## Configuration

You can configure and deploy all WAF policies by using the Azure portal, REST APIs, Azure Resource Manager templates, and Azure PowerShell. You can also configure and manage Azure WAF policies at scale by using Firewall Manager integration. For more information, see [Use Azure Firewall Manager to manage Azure Web Application Firewall policies](../shared/manage-policies.md).

## Monitoring

Monitoring for a WAF on Azure Front Door is integrated with Azure Monitor to track alerts and easily monitor traffic trends. For more information, see [Azure Web Application Firewall monitoring and logging](waf-front-door-monitor.md).

## Related content

- [Configure a WAF policy by using the Azure portal](waf-front-door-create-portal.md)
- [Web Application Firewall DRS rule groups and rules](waf-front-door-drs.md)
- [Best practices for Web Application Firewall on Azure Front Door](waf-front-door-best-practices.md)
