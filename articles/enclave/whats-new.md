---
title: What's new in Azure Enclave?
description: Learn about recent Azure Enclave feature updates and preview capabilities.
author: aserfass-msft
ms.author: aserfass
ms.topic: concept-article
ms.service: azure-enclave
ai-usage: ai-assisted
ms.date: 12/18/2026
---

# What's new in Azure Enclave?

Azure Enclave is updated regularly. Use this article to track recent feature updates, preview capabilities, known limitations, and related documentation.

This article includes:

- [Recently released features](#recently-released)
- [Product preview features](#product-preview-features)

For service announcements, see the [Azure updates page](https://azure.microsoft.com/updates?filters=%5B%22Virtual+Enclaves%22%5D).

## Recently released

The current stable `Microsoft.Mission` API version is `2026-04-01` (see the [Azure Enclave API reference](https://aka.ms/ae/api)). Features that require a preview API version are listed separately with the earliest supported version. A preview API version is distinct from a product feature being in preview.

### Available today

These features are available through the stable API where applicable, or don't require a preview Mission API version. This article describes API availability, not general availability. Product preview features are identified separately.

#### December 2026

| Feature | Description | Documentation |
|---------|-------------|---------------|
| Prevent resources outside Azure Enclaves | Azure Enclave enforces workload boundaries across deployment methods and prevents resources from being created outside approved enclave boundaries. | [What is a workload?](./what-workload.md) |
| Built-in customer feedback | Send feedback about Azure Enclave directly from the Azure portal. | — |

#### November 2026

| Feature | Description | Documentation |
|---------|-------------|---------------|
| Change Analysis portal integration | Azure Monitor Change Analysis is integrated into Community, Enclave, and Workload monitoring for faster environment troubleshooting. | [Observability in Azure Enclave](./observability.md)<br>[Change analysis in Azure Enclave](./change-analysis.md) |

#### October 2026

| Feature | Description | Documentation |
|---------|-------------|---------------|
| Azure Enclave General Availability | The Azure Enclave service announced general availability (GA) in Azure. | [What is Azure Enclave?](./what-azure-enclave.md) |

#### September 2026

| Feature | Description | Documentation |
|---------|-------------|---------------|
| Explicit workload and managed-resource permissions | Community and enclave managers can explicitly define permissions for managed resource groups and workloads, preventing unwanted role inheritance. | [Role-based access control](./role-based-access-controls.md) |

#### July 2026

| Feature | Description | Documentation |
|---------|-------------|---------------|
| Azure Enclave public preview and Approvals | Azure Enclave entered public preview in Azure and the Approvals feature entered public preview. | [Configure approval settings](./configure-approvals.md) |

#### June 2026

| Feature | Description | Documentation |
|---------|-------------|---------------|
| Azure Local resource support | Azure Enclave policy guardrails support the resource types required for Azure Local integration scenarios. | [Azure Enclave and Azure Local integration](./azure-local-integration.md) |

#### May 2026

| Feature | Description | Documentation |
|---------|-------------|---------------|
| Deny assignments for workload resources | Deny assignments protect workload and enclave managed resource groups from unauthorized changes while allowing configured administrative exceptions. | [Role-based access control](./role-based-access-controls.md) |
| Azure Data Transfer integration | Azure Enclave can redirect users to Azure Data Transfer to move data between enclaves. | — |

#### March 2026

| Feature | Description | Documentation |
|---------|-------------|---------------|
| Service Tags for community endpoints | Community endpoint rules support Azure Service Tags, which simplify firewall rule management for Azure services. Service Tags represent groups of IP address prefixes that Azure maintains automatically. Supported protocols include TCP, UDP, ICMP, and ANY. | [What is a community endpoint?](./what-community-endpoint.md) |
| FQDN rules for community endpoints | Community endpoints support FQDN destinations. Azure Firewall uses application rules for HTTP and HTTPS and network rules for TCP and UDP. FQDN rules require a supported firewall SKU and use one protocol and one port per rule. | [What is a community endpoint?](./what-community-endpoint.md) |
| Community endpoints for supported services | Community endpoints can target supported service tags and FQDN tags. Supported destinations depend on the Azure Enclave API and runtime. | [Create a community endpoint](./create-community-endpoint-portal.md) |
| Transit hub interconnection | Enclave connections support transit hub source connections within a community, which helps define traffic paths between trusted external network connections. | [What is an enclave connection?](./what-enclave-connection.md) |
| Simplified S2S connections | Transit hubs support gateway, ExpressRoute, and peering connection patterns for trusted external networks. | [What is a transit hub?](./what-transit-hub.md) |

### Requires a preview API version

The following features require the listed preview API version or a later supported version.

#### December 2026

| Feature | API version | Description | Documentation |
|---------|-------------|-------------|---------------|
| Service catalog v2 | `2026-11-01-preview` | Customers can edit Azure Enclave templates and create their own service templates for workload deployment. | [What is the service catalog?](./what-service-catalog.md) |
| Enclave virtual-network DNS updates | `2026-11-01-preview` | Enclave managers can update DNS servers without entering maintenance mode. | [Understand domain name services](./understand-domain-name-service.md)<br>[Update DNS servers in the portal](./create-enclave-portal.md#update-dns-servers) |
| Smaller community address spaces | `2026-07-01-preview` | Community owners can deploy communities smaller than `/16`, reserving less private IP address space. | [What is a community?](./what-community.md)<br>[Address space planning](./1-1-create-community.md#address-space-planning) |

#### October 2026

| Feature | API version | Description | Documentation |
|---------|-------------|-------------|---------------|
| Share and synchronize community endpoints | `2026-05-01-preview` | Community managers can share community endpoints across communities and keep endpoint configuration synchronized. | [Create a community endpoint](./create-community-endpoint-portal.md) |
| Expand an enclave address space | `2026-07-01-preview` | Enclave managers can expand an existing enclave's address space without redeploying enclave resources. | [What is an enclave?](./what-enclave.md) |
| Automatic subnet configuration for AKS | `2026-08-01-preview` | Azure Enclave applies the required network security group and route configuration to AKS subnets while preserving enclave network boundaries. | [Deploy an AKS workload](./2-4-deploy-kubernetes-workload.md) |

#### August 2026

| Feature | API version | Description | Documentation |
|---------|-------------|-------------|---------------|
| MSISR policy guardrails | `2026-08-01-preview` | Azure Enclave governance includes tested MSISR policies and initiatives, with policy effects configurable for individual enclaves. | [Configure community governance](./configure-community-governance.md) |

## Product preview features

Product preview status is separate from API-version status. For example, Approvals is a product preview feature, while its resource API supports stable version `2026-04-01` and later.

| Type of preview | Feature | Description | Documentation |
|-----------------|---------|-------------|-------------|
| Preview | Approvals | When configured, the Approvals stage supports resource actions until an approval callback completes. Coverage is action and resource specific. | [Configure approval settings](./configure-approvals.md) |
| Preview | Azure Enclave topology | View your Azure Enclave networking topology in the Azure portal and export the diagrams. Requires a feature flag. | [Resource topology in Azure Enclave](./resource-topology.md)<br>[Azure portal with feature flag (commercial)](https://portal.azure.com/?feature.topology=true#home)<br>[Azure portal with feature flag (Azure Government)](https://portal.azure.us/?feature.topology=true#home) |

## Next steps

For more information about Azure Enclave, see:
- [What is Azure Enclave?](./what-azure-enclave.md)
- [Azure Enclave frequently asked questions](./azure-enclave-faq.md)
