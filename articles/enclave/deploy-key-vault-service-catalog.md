---
title: Deploy a Key Vault from the service catalog into a workload
titleSuffix: Azure Enclave
description: Deploy a Key Vault from the service catalog into a workload
author: aserfass-msft
ms.author: aserfass
ms.service: azure-enclave
ai-usage: ai-assisted
ms.topic: how-to
ms.date: 12/16/2026
---

# Deploy a Key Vault from the service catalog into a workload

In this article, you learn how to:

- Deploy a service catalog template for a Key Vault into an existing workload from the Azure portal.

> [!NOTE]
> 
> This sample deployment is just for demonstration purposes and doesn't represent all the best practices for network, systems, or applications administration.

## Before you begin
- This article assumes a basic understanding of networking and Azure Enclave concepts. For more information, see [Best practices of Azure Enclave](./best-practices.md).

- You need an Azure account with an active subscription. If you don't have one, [create an account for free](https://azure.microsoft.com/free/).
- You need a service catalog that includes the Key Vault template. For steps, see [Create a service catalog resource from the Azure portal](./create-service-catalog-portal.md).

- You need a [community](./what-community.md), [enclave](./what-enclave.md), [workload](./what-workload.md), and at least one [workload resource group](./what-workload.md#workload-resource-group), with permissions to create resources in the workload resource group.

- Enable the required [maintenance mode](./maintenance-mode.md) (for example, `General` mode) for your enclave, and include the deploying principal.

## Prerequisites
- If you don't already have one, create a service catalog resource before deploying service templates. You only need to create the catalog resource once, and then you can reuse it for subsequent service deployments. For setup steps, see [Create a service catalog resource](./create-service-catalog-portal.md).

Before you deploy, identify an existing subnet for the private endpoint and plan for private DNS resolution.

- Create or identify a subnet for the private endpoint. You can use a subnet created during enclave creation or [create a new subnet](./create-new-enclave-subnet.md). The private endpoint subnet must not have [subnet delegation](/azure/virtual-network/subnet-delegation-overview).
- The template can use an existing linked private DNS zone or create and link a zone when the selected registration option requires one. For manual registration, identify the appropriate existing Key Vault private DNS zone. For more information, see the [Private DNS Zones service catalog template](./deploy-private-dns-zones-service-catalog.md).

## Deploy the template
1. Go to the workload where you want to deploy the Key Vault.
1. Select **+Add an Azure service**. In **Service catalog**, select your service catalog from the [service catalog list](./list-service-catalog-templates.md); in **Template spec**, select **Mission Platform V2 - Common - Key Vault**. The **Version** defaults to the most recently published version, displayed as its version number rather than `latest`.
1. After the policy check finishes, select **Next** if it's available.


1. If prompted, select `Yes, I trust the authors`.
1. Select the subscription, enclave, workload, and workload resource group. The enclave selection populates the workload and workload resource groups. Confirm that the displayed maintenance mode is `General` or `Advanced`.
1. Enter **Key Vault Name**. Set **Generate Keys in Key Vault?** to **Yes** if you need generated keys.
1. Select the **Subnet**. If **Private DNS Zone RG** appears, select a resource group.
1. Review the remaining parameters and customize them as needed. Keep the default values for a first deployment if no customization is required.
1. Select `Review + Create`. If validation passes, select `Create`.

Deployment time depends on the resources and configuration. Wait for the deployment to complete successfully before using the deployed resources.

## Validate the deployment
Go to the specified resource group and confirm that the deployment created the Key Vault and a private endpoint. A Key Vault using the Premium SKU isn't a separate Managed HSM resource.

## Delete the deployment
If you don't plan on keeping these resources, delete the Key Vault and private endpoint to avoid Azure charges. Before deleting a resource group, confirm that it doesn't contain resources used by other deployments, including shared subnets, private DNS zones, managed identities, or keys.

## Recommendations
- [Add tags](/azure/azure-resource-manager/management/tag-resources) to service catalog deployments to track important information for that resource such as:
  - Owner: `<main POC>`
  - Deployer: `<yourName>`
  - Purpose: `<shared secrets>`
  - Service Catalog Name: `<Key Vault>`
  - Service Catalog Version: `<version you deployed>`
- Consider adding an [Azure Policy to enforce and inherit tags](/azure/azure-resource-manager/management/tag-policies).
