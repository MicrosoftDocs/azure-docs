---
title: Deploy Azure Cosmos DB from the service catalog into a workload
titleSuffix: Azure Enclave
description: Deploy Azure Cosmos DB from the service catalog into a workload.
author: aserfass-msft
ms.author: aserfass
ms.topic: how-to
ms.service: azure-enclave
ai-usage: ai-assisted
ms.date: 12/16/2026
---

# Deploy Azure Cosmos DB from the service catalog into a workload

Azure Enclave is a cloud networking service that helps organizations with highly sensitive data quickly deploy and manage workloads across Commercial and air-gapped Azure clouds at scale. In this article, you:

- Deploy a service catalog template for an Azure Cosmos DB account into an existing workload from the Portal.

> [!NOTE]
>
> This sample deployment is just for demo purposes and doesn't represent all the best practices for network, systems, or applications administration.

## Before you begin
- This article assumes a basic understanding of networking and Azure Enclave concepts. For more information, see [Best practices of Azure Enclave](./best-practices.md).

- You need an Azure account with an active subscription. If you don't have one, [create an account for free](https://azure.microsoft.com/free/).
- You need a service catalog that includes the Azure Cosmos DB template. For steps, see [Create a service catalog resource from the Azure portal](./create-service-catalog-portal.md).

- You need a [community](./what-community.md), [enclave](./what-enclave.md), [workload](./what-workload.md), and at least one [workload resource group](./what-workload.md#workload-resource-group) and permissions to create resources inside the workload resource group.

- Enable the required [maintenance mode](./maintenance-mode.md) (for example, `General` mode) for your enclave.

## Prerequisites
- If you don't already have one, create a service catalog resource before deploying service templates. You only need to create the catalog resource once, and then you can reuse it for subsequent service deployments. For setup steps, see [Create a service catalog resource](./create-service-catalog-portal.md).

- The template uses the virtual network and a non-delegated private endpoint subnet from the selected enclave. Confirm the subnet and its available IP capacity in the deployment form. You can't resize a subnet after resources are deployed in it.

The deployment form displays the selected enclave's maintenance mode. The selected mode confirms whether the deployment can use that enclave. The form also provides private DNS zone and customer-managed key (CMK) choices.

## Deploy the template
1. Navigate to the workload for the intended deployment.
1. Select **+Add an Azure service**. In **Service catalog**, select your service catalog from the [service catalog list](./list-service-catalog-templates.md). In **Template spec**, select **Mission Platform V2 - Common - Cosmos DB**. The **Version** defaults to the most recently published version and shows its version number rather than `latest`.
1. After the policy check finishes, select **Next** if it's available.


1. If prompted, select `Yes, I trust the authors`.
1. Select the subscription, enclave, workload, and workload resource group. The enclave selection populates the workload and workload resource groups. Confirm that the displayed maintenance mode is `General` or `Advanced`.
1. Enter `CosmosDB Account Name`.
1. Select a resource group for `Private DNS Zone RG` when the field appears.
1. For `CMK Managed Identity`, select an existing identity or choose **Create New** and enter `New CMK Managed Identity Name`.
1. For `CMK Key Vault`, select an existing vault or choose **Create New** and enter `New CMK Key Vault Name`.
1. For an existing vault, select or enter an existing `CMK - Key Name`, or choose **Create New Key**. A new key uses the default name `cmk-key` unless you customize it.
1. Review the remaining parameters and customize the values as needed. Keep the default values for a first deployment if no customization is required.
1. Select `Review + Create`. If validation passes, select `Create`.

It can take up to 30 minutes to finish all resource creation. Wait for the deployment to be successfully completed before you take any actions within your deployed resources.

## Validate the deployment
Go to the workload resource group and confirm that the Azure Cosmos DB account and private endpoint were created.

## Delete the deployment
If you don't plan on keeping these resources, clean up unnecessary resources to avoid Azure charges. If no other deployments exist in the resource group, the whole resource group can be deleted.

## Recommendations
- [Add tags](/azure/azure-resource-manager/management/tag-resources) to service catalog deployments to track important information for that resource such as:   
  - Owner: `<main POC>`
  - Deployer: `<yourName>`
  - Purpose: `<cosmos db account purpose>`
  - Service Catalog Name: `<Cosmos DB>`
  - Service Catalog Version: `<version you deployed>`
- Consider adding an [Azure Policy to enforce and inherit tags](/azure/azure-resource-manager/management/tag-policies)
