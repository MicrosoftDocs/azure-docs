---
title: Deploy a Storage Account from the service catalog into a workload
titleSuffix: Azure Enclave
description: Deploy a Storage Account from the service catalog into a workload
author: aserfass-msft
ms.author: aserfass
ms.topic: how-to
ms.service: azure-enclave
ms.date: 12/16/2026
---

# Deploy a Storage Account from the service catalog into a workload

In this article, you:

- Deploy a service catalog template for a Storage Account into an existing workload from the Portal.

> [!NOTE]
> 
> This sample deployment is just for demonstration purposes and doesn't represent all the best practices for network, systems, or applications administration.

## Before you begin
- This article assumes a basic understanding of networking and Azure Enclave concepts. For more information, see [Best practices of Azure Enclave](./best-practices.md).

- You need an Azure account with an active subscription. If you don't have one, [create an account for free](https://azure.microsoft.com/free/).
- You need a service catalog that includes the Storage Account template. For steps, see [Create a service catalog resource from the Azure portal](./create-service-catalog-portal.md).

- You need a [community](./what-community.md), [enclave](./what-enclave.md), [workload](./what-workload.md), and at least one [workload resource group](./what-workload.md#workload-resource-group) and permissions to create resources inside the workload resource group.

- Enable the required [maintenance mode](./maintenance-mode.md) (for example, `General` mode) for your enclave.

## Prerequisites
- If you don't already have one, create a service catalog resource before deploying service templates. You only need to create the catalog resource once, and then you can reuse it for subsequent service deployments. For setup steps, see [Create a service catalog resource](./create-service-catalog-portal.md).

- Subnet for private endpoints: Use subnets you created during enclave creation, or [create new subnets](./create-new-enclave-subnet.md). The private endpoint subnet must not have [subnet delegation](/azure/virtual-network/subnet-delegation-overview).

The deployment form requires a customer-managed key (CMK), a Key Vault, and a managed identity. You can create or select these resources in the form. If you choose manual DNS registration, have the private DNS zones for the Storage services you select available or create them with the [Private DNS Zones template](./deploy-private-dns-zones-service-catalog.md).

## Deploy the template
1. Navigate to the workload for the intended deployment.
1. Select **+Add an Azure service**. In **Service catalog**, select your service catalog from the [service catalog list](./list-service-catalog-templates.md). In **Template spec**, select **Mission Platform V2 - Common - Storage Account**. The **Version** defaults to the most recently published version and shows its version number rather than `latest`.
1. After the policy check finishes, select **Next** if it's available.


1. If prompted, select `Yes, I trust the authors`.
1. Select the subscription, enclave, workload, and workload resource group. The enclave selection populates the workload and workload resource groups. Confirm that the displayed maintenance mode is `General` or `Advanced`.
1. Confirm the `Subnet`. If `Private DNS Zone RG` appears, select a resource group.
1. Enter `Storage Account Name`.
1. Select or create a `Managed Identity` and `Key Vault`. If you create a vault and a separate `Private DNS Zone RG` appears for it, select a resource group. If you use an existing key, enter its exact name in `Encryption Key Name`.
1. Review the remaining parameters and customize them as needed. Keep the default values for a first deployment if no customization is required.
1. Select `Review + Create`. If validation passes, select `Create`.

It can take up to 15+ minutes to finish all resource creation. Wait for the deployment to be successfully completed before you take any actions within your deployed resources.

## Validate the deployment
Go to the specified resource group and confirm that the storage account and the private endpoints for the selected services were created.

## Delete the deployment
If you don't plan on keeping these resources, clean up unnecessary resources to avoid Azure charges. If no other deployments exist in the resource group, the whole resource group can be deleted.

## Recommendations
- [Add tags](/azure/azure-resource-manager/management/tag-resources) to service catalog deployments to track important information for that resource such as:
  - Owner: `<main POC>`
  - Deployer: `<yourName>`
  - Purpose: `<training data>`
  - Service Catalog Name: `<Storage Account>`
  - Service Catalog Version: `<version you deployed>`
- Consider adding an [Azure Policy to enforce and inherit tags](/azure/azure-resource-manager/management/tag-policies)
