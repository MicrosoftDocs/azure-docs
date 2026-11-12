---
title: Azure Enclave FAQ
description: See answers to frequently asked questions about Azure Enclave.
author: aserfass-msft
ms.author: aserfass
ms.topic: concept-article
ms.service: azure-enclave
ai-usage: ai-assisted
ms.date: 10/30/2026
---

# Azure Enclave frequently asked questions

This article answers common questions about Azure Enclave, including planning, usage, billing, configuration, and connections.

## Overview

### What is Azure Enclave?

Azure Enclave is a hub-and-spoke network architecture with built-in network isolation and policy enforcement. For more information, see [What is Azure Enclave?](./what-azure-enclave.md).

### Why should I use Azure Enclave?

Azure Enclave creates a secure foundation in a known configuration so you can pursue compliance approval faster and deploy workloads with Azure Enclave-managed boundaries. For more information, see [Why use Azure Enclave?](./why-azure-enclave.md)

### How does Azure Enclave work?

Azure Enclave uses a managed community-and-enclave model. A community provides shared network controls, and each enclave provides isolated workload boundaries. You connect approved endpoints with enclave connections, and Azure Enclave applies policy and routing controls across those paths. For architecture details, see [What is Azure Enclave?](./what-azure-enclave.md).

### Are Azure Enclave and confidential compute enclaves related?

Azure Enclave and confidential compute enclaves address different security boundaries. Azure Enclave provides isolated virtual networks, workload boundaries, and policy controls for Azure resources. Confidential compute enclaves are hardware-based trusted execution environments that protect data while it's being processed. You can use confidential compute technologies within an Azure Enclave workload when your application requires protection for data in use.

For more information, see [Application development for confidential computing](/azure/confidential-computing/application-development) and [Confidential computing enclaves](/azure/confidential-computing/confidential-computing-enclaves).

### What is the pricing for Azure Enclave?

Azure Enclave pricing includes an hourly charge per enclave plus charges for the managed resources. The managed resources create the layers of secure enclave isolation and include Virtual WAN, Azure Firewall, virtual networks, and optional Log Analytics based on your deployment. For current rates, see [Azure Enclave pricing](./azure-enclave-pricing.md).

### What are the benefits of using Azure Enclave?

Azure Enclave helps you deploy secure-by-design network boundaries, enforce policy consistently, and separate workloads with controlled connectivity. It can reduce setup effort for regulated environments by using a known architecture and managed Azure Enclave components. For more information, see [Why use Azure Enclave?](./why-azure-enclave.md)

### Where can I learn to use Azure Enclave?

Start with [What is Azure Enclave?](./what-azure-enclave.md), review the [learn Azure Enclave article](./azure-enclave-learn.md), then create resources in a [tutorial](./1-1-create-community.md) or [sample templates](./azure-enclave-templates.md) to deploy reference architectures. Review the [best practices](./best-practices.md) article when you're ready to start planning a production design. For service limits, see [quotas and region availability](./quotas-region-availability.md).

## Customer planning

### Is Azure Enclave generally available?

Yes. Azure Enclave is generally available for production workloads. For current service scope and availability details, see [What is Azure Enclave?](./what-azure-enclave.md) and [Quotas and region availability in Azure Enclave](./quotas-region-availability.md). 

### Where can I find a quickstart for Azure Enclave?

You can deploy customized individual components from the Azure portal. Azure Enclave also provides quickstart reference architectures. For more information, see [Azure Enclave templates](./azure-enclave-templates.md).

### Can Azure Enclave resources scale across multiple subscriptions?

Yes, communities and enclaves can exist in one subscription or in separate subscriptions within the same tenant. Separate subscriptions allow different organizations to pay for the resources associated with each enclave if that fits your use case. For more information, see [Multi-subscription deployment architecture](./azure-enclave-resource-groups.md#multi-subscription-deployment-architecture).

### Which regions is Azure Enclave available in today?

For current regional availability, see [Products available by region](https://azure.microsoft.com/explore/global-infrastructure/products-by-region/table) and [Quotas and region availability in Azure Enclave](./quotas-region-availability.md).

You can also query the current regions allowed for communities with the Azure CLI.

```azurecli
az provider show --namespace Microsoft.Mission --query "resourceTypes[?resourceType=='communities'].locations"
```

### Where does Azure Enclave keep service data?

Azure Enclave processes and stores service data for any supported region. This service data includes resource metadata, service audit and diagnostic logs, and service-managed replication and recovery copies.

Residency covers the geography, not a single region. Customer-managed workloads and configured data transfers follow the relevant services and your configuration and can cross geography boundaries. See [Data residency](./quotas-region-availability.md#data-residency) for scope and customer responsibilities.

### What roles are used to manage permissions for Azure Enclave resources?

Azure Enclave includes roles to help you manage your environments with least privilege. Verified role names include Community Owner, Community Contributor, Community Reader, Enclave Owner, Enclave Contributor, Enclave Reader, and Enclave Approver. For more information, see [Role-based access controls](./role-based-access-controls.md).

## Using Azure Enclave

### Why is a workload resource group linked to a workload resource?

A workload provides the Azure Enclave control-plane link between your enclave and one or more workload resource groups. The link lets Azure Enclave apply and manage the workload-level guardrails at each linked resource-group scope while you continue to deploy and operate your own Azure resources inside those resource groups.

For more information, see [What is a workload?](./what-workload.md#architecture-of-a-workload) and [Azure Enclave resource groups](./azure-enclave-resource-groups.md).

### How does policy flowdown work in Azure Enclave?

Policy assignments are applied directly at the scope of each linked workload resource group. The effective policy set comes from the enclave governed service list, or from the community governed service list when the enclave doesn't define one. This model gives all workloads in an enclave a consistent policy baseline while still evaluating compliance where resources are actually deployed.

For more information, see [What is a workload?](./what-workload.md#why-use-a-workload), [What is Azure Enclave?](./what-azure-enclave.md), and [Policy compliance exemptions](./policy-compliance-exemptions.md).

### At what scopes can I customize the built-in Azure Policy guardrails?

Guardrails are primarily enforced at linked workload resource-group scope, with baseline configuration and governance controlled from community and enclave settings. If you need an exception for a specific deployment, create a policy exemption at the affected workload resource-group scope and keep the rest of the enclave policy baseline unchanged.

For more information, see [Policy compliance exemptions](./policy-compliance-exemptions.md), [What is a workload?](./what-workload.md), and [What is a community?](./what-community.md).

### Why use a dedicated hub?

Use a dedicated hub when you need either a predictable internet egress SNAT IP for a group of enclaves or higher VNet-to-VNet throughput than pooled capacity provides. A dedicated hub has a specific Azure Firewall public IP, so enclaves that use that hub share the same SNAT public IP for internet egress.


### How do I create a resource that isn't in the Azure service allow list?

If you're deploying an Azure service into a workload resource group and see the error `Do not allow creation of resource types outside of the allowlist`, the service isn't allowed by the assigned Azure Policy. You can create a policy exemption for the workload resource group.

1. In the Azure portal, go to the workload resource group.
1. In the left menu, select `Governance`, and then select `Policy compliance`.
1. Search for `Allow`, and then select the policy assignment for your workload resource group.
1. Select `Create exemption`.
1. Select `Review + create`, and then select `Create`.

After the exemption update finishes, redeploy the service that was previously denied. For more information, see [Policy compliance exemptions](./policy-compliance-exemptions.md).

### How do I prevent the creation of new Azure Enclave resource types?

If you're a cloud engineer and want to restrict the creation of new Communities in your subscription, you can use Azure Policy to prevent deployment of specific resource types.

Currently, Azure Enclave recommends following the [Tutorial: Disallow resource types in your cloud environment](/azure/governance/policy/tutorials/disallowed-resources) and defining the business logic your organization desires. The `Not allowed resource types` and `Allowed resource types` policies are linked in the tutorial.

As an example, to prevent deploying communities to a subscription, assign the `Not allowed resource type` [policy definition](https://portal.azure.com/#blade/Microsoft_Azure_Policy/PolicyDetailBlade/definitionId/%2fproviders%2fMicrosoft.Authorization%2fpolicyDefinitions%2f6c112d4e-5bc7-47ae-a041-ea2d9dccd749) while including `Microsoft.Mission/communities` in the parameter list of not allowed resource types.

### Can I move my enclave?

Moving the enclave resource itself isn't supported. Additionally, moves aren't supported for some of the resources deployed in the enclave managed resource group (for example Azure Bastion, IP Groups, and user-assigned managed identity). [Learn more](/azure/azure-resource-manager/management/move-support-resources).

Workload resources that allow moving can be moved according to the move options supported for that resource type. For example, you could make a virtual machine image and move the image to recreate or replicate a virtual machine in a new enclave.

## Billing

### How does billing work for Azure Enclave?

You pay for:

1. Each enclave on an hourly basis.
1. Resources managed by Azure Enclave to create community and enclave boundaries.
1. Workloads that you deploy within your enclaves.

Managed resources for Azure Enclave include:

- [Virtual WAN](/azure/virtual-wan/virtual-wan-about) for the community.
- [Azure Firewall](/azure/firewall/overview) for the community.
- [Virtual Network](/azure/virtual-network/virtual-networks-overview) for the enclave.
- Network security groups for enclave subnets.
- [Log Analytics](/azure/azure-monitor/logs/log-analytics-overview), if selected for the community, enclave, or both.

For more information, see [Azure Enclave pricing](./azure-enclave-pricing.md).

The cost of the enclave includes the community, community endpoints, enclave endpoints, enclave connections, and transit hub.

### Are partial hours pro-rated?
Enclaves deployed during part of an hour are charged for the full hour.

## Enclave configuration

### Can I add a firewall to my enclave virtual network, in addition to the community firewall?

Adding a virtual network firewall isn't a recommended pattern. Azure Enclave manages network traffic through community and enclave networking resources.

## Connections

### What access is allowed by default?

Azure Enclave configures the required Azure egress for managed resources. For communities that use a non-Basic firewall, it creates a default outbound firewall policy rule for Key Management Service (KMS) over TCP port 1688.

### How can I quickly stop resource access to a URL or IP?

For example, if you need to quickly block or remove access from a resource like a virtual machine to a problematic website, you can:

- Delete the enclave connection, such as from your enclave to a community endpoint that allows access to a problematic website or IP address.
- Remove the virtual machine's subnet from the enclave connection.
- If you have access to the community or enclave endpoint, remove the problematic website or IP address from the endpoint rules.

### How can I make deployments faster?

When you create templates to create Azure Enclave resources, you can make use of the enclaves connection batching by sending connections at the same time. Batching allows a larger batch of enclave connections to be created at the same time, which is faster than creating the connections one at a time. In your templates, you can configure a batch of enclave connections to deploy only once all enclave endpoints and community endpoints are created. Enclave connections to a transit hub can be batched separately once the transit hub is created.

In Bicep, you can batch enclave connections intentionally by adding a `dependsOn` section to each enclave connection resource. The `dependsOn` array should include all community and enclave endpoints for which you want to create connections in the same batch.

```bicep
dependsOn: [
  myCommunityEndpoint1
  myEnclaveEndpoint1
  myEnclaveEndpoint2
]
```

> [!NOTE]
>
> Bicep linter might show a warning like `Warning no-unnecessary-dependson: Remove unnecessary dependsOn entry` for one or more resources in `dependsOn`. You can suppress this warning by adding `#disable-next-line no-unnecessary-dependson` to the line before the `dependsOn` entry.
