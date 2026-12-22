---
title: Deploy Service Bus from the service catalog into a workload
titleSuffix: Azure Enclave
description: Deploy Service Bus from the service catalog into a workload.
author: aserfass-msft
ms.author: aserfass
ms.topic: how-to
ms.service: azure-enclave
ai-usage: ai-assisted
ms.date: 12/16/2026
---

# Deploy Service Bus from the service catalog into a workload

Azure Enclave is a cloud networking service that provides organizations with highly sensitive data the ability to quickly deploy and manage workloads across Commercial and air-gapped Azure clouds at scale. In this quickstart, you:

- Deploy a service catalog template for a Service Bus into an existing workload from the Portal.

> [!NOTE]
> 
> This sample deployment is just for demo purposes and doesn't represent all the best practices for network, systems, or applications administration.

## Before you begin
- This quickstart assumes a basic understanding of networking and Azure Enclave concepts. For more information, see [Concepts and best practices of Azure Enclave](./best-practices.md).

- You need an Azure account with an active subscription. If you don't have one, [create an account for free](https://azure.microsoft.com/free/).
- You need a service catalog that includes the Service Bus template. For steps, see [Create a service catalog resource from the Azure portal](./create-service-catalog-portal.md).

- You need a [community](./what-community.md), [enclave](./what-enclave.md), [workload](./what-workload.md), and at least one [workload resource group](./what-workload.md#workload-resource-group) and permissions to create resources inside the workload resource group.

- Enable the required [maintenance mode](./maintenance-mode.md) (for example, `General` mode) for your enclave.

## Prerequisites
- If you don't already have one, create a service catalog resource before deploying service templates. You only need to create the catalog resource once, and then you can reuse it for subsequent service deployments. For setup steps, see [Create a service catalog resource](./create-service-catalog-portal.md).

- Subnet for private endpoints: Use subnets you created during enclave creation, or [create new subnets](./create-new-enclave-subnet.md). The private endpoint subnet must not have [subnet delegation](/azure/virtual-network/subnet-delegation-overview).

The deployment form requires a customer-managed key (CMK), a Key Vault, and a managed identity. You can create or select these resources in the form. If you create the identity or Key Vault, the deploying identity needs permission to create Key Vault role assignments. If you use both an existing identity and an existing Key Vault, assign the identity the Key Vault Crypto User role on the vault before deployment.

If you choose manual DNS registration, have the Service Bus private DNS zone available or create it with the [Private DNS Zones template](./deploy-private-dns-zones-service-catalog.md). When creating a Key Vault, its private DNS registration can require a separate zone or resource group.

## Deploy the template
1. Navigate to the workload for the intended deployment.
1. Select **+Add an Azure service**. In **Service catalog**, select your service catalog from the [service catalog list](./list-service-catalog-templates.md). In **Template spec**, select **Mission Platform V2 - Common - Service Bus**. The **Version** defaults to the most recently published version and shows its version number instead of `latest`.
1. After the policy check finishes, select **Next** if it's available.


1. If prompted, select `Yes, I trust the authors`.
1. Select the subscription, enclave, workload, and workload resource group. The enclave selection populates the workload and workload resource groups. Confirm that the displayed maintenance mode is `General` or `Advanced`.
1. Enter **Service Bus Name**.
1. Confirm the **Subnet**. If a new Service Bus private DNS zone is required, select its resource group in **Service Bus DNS Zone Resource Group**.
1. Select or create a **CMK Managed Identity** and **CMK Key Vault**. For an existing vault, select an existing key in **CMK - Key Name** or use **Create New Key**.
1. If you create a Key Vault and **Key Vault DNS Zone Resource Group** appears, select a resource group.
1. Review the remaining parameters and customize them as needed. Keep the default values for a first deployment if no customization is required.
1. Select `Review + Create`. If validation passes, select `Create`.

It can take up to 30 minutes to finish all resource creation. Wait for the deployment to be successfully completed before you take any actions within your deployed resources.

## Validate the deployment
Go to the specified resource group and confirm that the Service Bus namespace and private endpoint were created. From an authorized client with network access to the enclave, verify that the namespace resolves to its private endpoint and that you can connect with an authorized identity.

## Delete the deployment
If you don't plan on keeping these resources, clean up unnecessary resources to avoid Azure charges. If no other deployments exist in the resource group, the whole resource group can be deleted.

## Recommendations
- [Add tags](/azure/azure-resource-manager/management/tag-resources) to service catalog deployments to track important information for that resource such as:
  - Owner: `<main POC>`
  - Deployer: `<yourName>`
  - Purpose: `<service comms>`
  - Service Catalog Name: `<Service Bus>`
  - Service Catalog Version: `<version you deployed>`
- Consider adding an [Azure Policy to enforce and inherit tags](/azure/azure-resource-manager/management/tag-policies)
