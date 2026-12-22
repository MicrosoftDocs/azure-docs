---
title: What is Azure Firewall?
description: Azure Firewall is a cloud-native, intelligent network firewall security service that offers top-tier threat protection for your Azure cloud workloads.
author: diberry
ms.author: diberry
ms.service: azure-firewall
ms.topic: overview
ms.custom: mvc, references_regions
ms.date: 11/04/2026
# Customer intent: As an administrator, I want to evaluate Azure Firewall so I can determine if I want to use it.
---

# What is Azure Firewall?

Azure Firewall is a cloud-native, intelligent network firewall security service that offers top-tier threat protection for your Azure cloud workloads. It's a fully stateful firewall as a service, featuring built-in high availability and unlimited cloud scalability. Azure Firewall inspects both east-west and north-south traffic. To understand these traffic types, see [east-west and north-south traffic](/azure/well-architected/security/networking#scope-of-influence).

Azure Firewall is available in three SKUs: Basic, Standard, and Premium.

> [!NOTE]
> Azure Firewall is one of the services that make up the Network Security category in Azure. Other services in this category include [Azure DDoS Protection](../ddos-protection/ddos-protection-overview.md) and [Azure Web Application Firewall](../web-application-firewall/overview.md). Each service has its own unique features and use cases. For more information on this service category, see [Network Security](../networking/security/network-security.md).

## Azure Firewall Basic

Azure Firewall Basic is designed for small and medium-sized businesses (SMBs) to secure their Azure cloud environments. It provides essential protection at an affordable price.

:::image type="content" source="media/overview/firewall-basic-diagram.png" alt-text="Architecture diagram illustrating Azure Firewall Basic deployment in a cloud environment.":::

Key limitations of Azure Firewall Basic include:

- Supports Threat Intel *alert mode* only
- Fixed scale unit with two virtual machine backend instances
- Recommended for environments with an estimated throughput of 250 Mbps

For more information, see [Azure Firewall features by SKU](features-by-sku.md#azure-firewall-basic-features).

## Azure Firewall Standard

Azure Firewall Standard offers L3-L7 filtering and threat intelligence feeds directly from Microsoft Cyber Security. It can alert you to and block traffic from or to known malicious IP addresses and domains. It updates in real time to protect against new and emerging threats.

:::image type="content" source="media/overview/firewall-standard.png" alt-text="Architecture diagram illustrating Azure Firewall Standard deployment with L3-L7 filtering and threat intelligence capabilities.":::

For more information, see [Azure Firewall features by SKU](features-by-sku.md#azure-firewall-standard-features).

## Azure Firewall Premium

Azure Firewall Premium provides advanced capabilities, including signature-based IDPS for rapid attack detection by identifying specific patterns. These patterns can include byte sequences in network traffic or known malicious instruction sequences used by malware. With over 67,000 signatures in more than 50 categories, updated in real time, it protects against new and emerging exploits such as malware, phishing, coin mining, and Trojan attacks.

:::image type="content" source="media/overview/firewall-premium.png" alt-text="Architecture diagram illustrating Azure Firewall Premium deployment with advanced security capabilities including signature-based intrusion detection and prevention system (IDPS).":::

For more information, see [Azure Firewall features by SKU](features-by-sku.md#azure-firewall-premium-features).

Azure Firewall AI Security (preview) is an optional add-on for Azure Firewall Premium. It adds capabilities for AI traffic protection, file and application-request analysis, data loss prevention, and policy insights. For the protection model and links to feature guidance, see [Azure Firewall AI Security concepts](ai-security-concepts.md).

## Feature comparison

To compare all Azure Firewall SKU features, see [Choose the right Azure Firewall SKU to meet your needs](choose-firewall-sku.md).

## Azure Firewall Manager

Azure Firewall Manager provides a central place to manage Azure Firewalls across multiple subscriptions. It uses firewall policies to apply a common set of network and application rules and configurations to the firewalls in your tenant.

Firewall Manager supports firewalls in both virtual network and Virtual WAN (Secure Virtual Hub) environments. Secure Virtual Hubs use the Virtual WAN route automation solution to simplify routing traffic to the firewall with just a few steps.

To learn more, see [Azure Firewall Manager](../firewall-manager/overview.md).

## Pricing and SLA

For pricing details, see [Azure Firewall pricing](https://azure.microsoft.com/pricing/details/azure-firewall/).

For SLA information, see [Service Level Agreements (SLA) for Online Services](https://www.microsoft.com/licensing/docs/view/Service-Level-Agreements-SLA-for-Online-Services?lang=1).

## Supported regions

For a list of supported regions, see [Azure products available by region](https://azure.microsoft.com/global-infrastructure/services/?products=azure-firewall).

## What's new

To learn about the latest updates, see [Azure updates](https://azure.microsoft.com/updates?filters=%5B%22Azure+Firewall%22%5D).

## Known problems

For known problems, see [Azure Firewall known issues](firewall-known-issues.md).

## Next steps

- [Quickstart: Create an Azure Firewall and a firewall policy - ARM template](../firewall-manager/quick-firewall-policy.md)
- [Quickstart: Deploy Azure Firewall with Availability Zones - ARM template](deploy-template.md)
- [Tutorial: Deploy and configure Azure Firewall by using the Azure portal](tutorial-firewall-deploy-portal.md)
- [Learn module: Introduction to Azure Firewall](/training/modules/introduction-azure-firewall/)
- [Learn more about Azure network security](../networking/security/index.yml)
