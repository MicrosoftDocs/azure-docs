---
title: Azure DDoS Protection features
description: Learn Azure DDoS Protection features
services: ddos-protection
author: diberry
ms.service: azure-ddos-protection
ms.topic: concept-article
ms.date: 10/29/2026
ms.author: diberry
# Customer intent: As a network security administrator, I want to implement Azure DDoS Protection, so that I can ensure my organization's resources are safeguarded against DDoS attacks through automatic mitigation, real-time monitoring, and tailored protection policies.
---
# Azure DDoS Protection features

The following sections outline the key features of the Azure DDoS Protection service.

## Always-on traffic monitoring

Azure DDoS Protection monitors actual traffic utilization and constantly compares it against the thresholds defined in the DDoS Policy. When the traffic threshold is exceeded, DDoS mitigation is initiated automatically. When traffic returns below the thresholds, the mitigation is stopped.

:::image type="content" source="./media/ddos-protection-overview/mitigation.png" alt-text="Screenshot of Azure DDoS Protection Mitigation." lightbox="./media/ddos-protection-overview/mitigation.png":::

During mitigation, traffic sent to the protected resource is redirected by the DDoS protection service and several checks are performed, such as:

- Ensure packets conform to internet specifications and aren't malformed.
- Interact with the client to determine if the traffic is potentially a spoofed packet (for example: SYN Auth or SYN Cookie or by dropping a packet for the source to retransmit it).
- Rate-limit packets, if no other enforcement method can be performed.

Azure DDoS Protection drops attack traffic and forwards the remaining traffic to its intended destination. Within a few minutes of attack detection, you're notified using Azure Monitor metrics. By configuring logging on DDoS Protection telemetry, you can write the logs to available options for future analysis. Metric data in Azure Monitor for DDoS Protection is retained for 30 days.

## Adaptive real-time tuning

The complexity of attacks (for example, multivector DDoS attacks) and the application-specific behaviors of tenants call for per-customer, tailored protection policies. The service accomplishes this need by using two insights:

- Automatic learning of per-customer (per-Public IP) traffic patterns for Layer 3 and 4.

- Minimizing false positives, considering that the scale of Azure allows it to absorb a significant amount of traffic.

:::image type="content" source="./media/ddos-best-practices/ddos-protection-real-time-tuning.png" alt-text="Diagram of how DDoS Protection works." lightbox="./media/ddos-best-practices/ddos-protection-real-time-tuning.png":::

<a id="custom-detection-thresholds-preview"></a>

## Custom detection thresholds

If your workload needs fixed, protocol-specific detection thresholds instead of adaptive auto-tuning, create a DDoS Protection custom policy. A custom policy lets you set inbound TCP, UDP, and TCP SYN thresholds, in packets per second, for supported public IP endpoints across compute, container, and networking resources. The policy association uses a public IP address or resource-specific IP configuration, depending on the resource and management interface. When you set a custom threshold for a protocol, automatic tuning is disabled for that protocol on the protected endpoint. For supported resources and limitations, see the [custom policy overview](ddos-custom-policy-overview.md).

## Source-based mitigation rules

Use [DDoS custom policy mitigation rules](ddos-custom-policy-overview.md#source-based-mitigation-rules) to drop TCP or UDP traffic from specified source IP ranges or skip source-level mitigations for trusted sources. Destination-level mitigations still apply to permitted sources.

## DDoS Protection telemetry, monitoring, and alerting

Azure DDoS Protection exposes rich telemetry via [Azure Monitor](/azure/azure-monitor/overview). You can configure alerts for any of the Azure Monitor metrics that DDoS Protection uses. You can integrate logging with Splunk (Azure Event Hubs), Azure Monitor logs, and Azure Storage for advanced analysis via the Azure Monitor Diagnostics interface.

### Peacetime telemetry (preview)

For eligible protected public IP addresses, peacetime telemetry makes existing DDoS-specific metrics available during normal operation as well as during mitigation. Use these metrics to understand TCP, UDP, SYN, and aggregate traffic patterns, compare packet rates with mitigation triggers, and configure workload-specific traffic alerts without waiting for an attack.

The feature changes metric availability, not the underlying protection or mitigation-policy behavior. It doesn't change when mitigation flow logs, reports, or protection notifications are generated. For preview eligibility and viewing guidance, see [Monitor Azure DDoS Protection](monitor-ddos-protection.md#peacetime-telemetry-availability-preview).

### Azure DDoS Protection mitigation policies

In the Azure portal, select **Monitor** > **Metrics**. In the **Metrics** pane, select the resource group, select a resource type of **Public IP Address**, and select your Azure public IP address. DDoS metrics are visible in the **Available metrics** pane.

DDoS Protection applies three auto-tuned mitigation policies (TCP SYN, TCP, and UDP) for each public IP of the protected resource, in the virtual network that has DDoS enabled. You can view the policy thresholds by selecting the metric **Inbound packets to trigger DDoS mitigation**.

:::image type="content" source="./media/ddos-best-practices/ddos-protection-mitigation-metrics.png" alt-text="Screenshot of available metrics and metrics chart." lightbox="./media/ddos-best-practices/ddos-protection-mitigation-metrics.png":::

The policy thresholds are auto-configured via machine learning-based network traffic profiling. DDoS mitigation occurs for an IP address under attack only when the policy threshold is exceeded.

For more information, see [View and configure DDoS Protection telemetry](telemetry.md).

### Metric for an IP address under DDoS attack

The metric **Under DDoS attack or not** reports **0** when no attack was reported for that measurement and **1** when an attack was reported. With **Max** aggregation, a displayed **1** means at least one reported value in the interval was **1**, not necessarily that an attack is still active when you view the chart. Missing data isn't a reported **0**.

:::image type="content" source="./media/ddos-best-practices/ddos-protection-ddos-attack.png" alt-text="Screenshot of Under DDoS attack or not metric and chart." lightbox="./media/ddos-best-practices/ddos-protection-ddos-attack.png":::

We recommend [configuring an alert on this metric](alerts.md). The alert evaluates reported measurements over its lookback period. Traffic data or dropped packets alone don't establish that an attack occurred.

For more information, see [Manage Azure DDoS Protection using the Azure portal](manage-ddos-protection.md).

## NAT Gateway StandardV2 protection (preview)

Azure DDoS Protection supports StandardV2 IPv4 and IPv6 public IP addresses associated with NAT Gateway StandardV2. Configure Network Protection on the associated virtual network or IP Protection on an individual public IP address. No NAT gateway-specific DDoS configuration is required. Standard SKU NAT Gateway isn't supported. You can associate a custom policy with an eligible individual StandardV2 public IP address.

For subnet, public IP, prefix, and availability requirements, see [DDoS protection for NAT Gateway StandardV2](ddos-protection-nat-gateway-standardv2.md).

## Web application firewall for resource attacks

Specific to resource attacks at the application layer, you should configure a web application firewall (WAF) to help secure web applications. A WAF inspects inbound web traffic to block SQL injections, cross-site scripting, DDoS, and other Layer 7 attacks. Azure provides [WAF as a feature of Application Gateway](../web-application-firewall/ag/ag-overview.md) for centralized protection of your web applications from common exploits and vulnerabilities. There are other WAF offerings available from Azure partners that might be more suitable for your needs via the [Azure Marketplace](https://azuremarketplace.microsoft.com/marketplace/apps?search=WAF&page=1).

Even web application firewalls are susceptible to volumetric and state exhaustion attacks. We strongly recommend enabling DDoS Protection on the WAF virtual network to help protect from volumetric and protocol attacks. For more information, see the [Azure DDoS Protection reference architectures](ddos-protection-reference-architectures.md) section.

## Protection Planning

Planning and preparation are crucial to understand how a system will perform during a DDoS attack. Designing an incident management response plan is part of this effort.

If you have DDoS Protection, make sure that it's enabled on the virtual network of internet-facing endpoints. Configuring DDoS alerts helps you constantly watch for any potential attacks on your infrastructure.

Monitor your applications independently. Understand the normal behavior of an application. Prepare to act if the application is not behaving as expected during a DDoS attack.

Learn how your services will respond to an attack by [testing through DDoS simulations](test-through-simulations.md).

## Next steps

- Learn more about [reference architectures](ddos-protection-reference-architectures.md).
