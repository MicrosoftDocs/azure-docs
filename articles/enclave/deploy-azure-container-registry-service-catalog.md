---
title: Deploy Azure Container Registry (ACR) from the service catalog into a workload
titleSuffix: Azure Enclave
description: Deploy Azure Container Registry (ACR) from the service catalog into a workload.
author: aserfass-msft
ms.author: aserfass
ms.topic: how-to
ms.service: azure-enclave
ms.date: 12/16/2026
---

# Deploy Azure Container Registry (ACR) from the service catalog into a workload

Azure Enclave is a cloud networking service that provides organizations with highly sensitive data the ability to quickly deploy and manage workloads across Commercial and air-gapped Azure clouds at scale. In this quickstart, you:

- Deploy a service catalog template for an Azure Container Registry into an existing workload from the Portal.

> [!NOTE]
> 
> This sample deployment is just for demo purposes and doesn't represent all the best practices for network, systems, or applications administration.

> [!WARNING]
> 
> If you plan on using this template with the [Azure Kubernetes Service (AKS) Template](./deploy-azure-kubernetes-service-service-catalog.md) in the same enclave, perform the AKS Templates prerequisite steps first because you delete and recreate the enclave's subnets.

## Before you begin

This quickstart assumes a basic understanding of networking and Azure Enclave concepts. For more information, see [Best practices of Azure Enclave](./best-practices.md).

- You need an Azure account with an active subscription. If you don't have one, [create an account for free](https://azure.microsoft.com/free/).
- You need a service catalog that includes the Azure Container Registry template. For steps, see [Create a service catalog resource from the Azure portal](./create-service-catalog-portal.md).

- You need a [community](./what-community.md), [enclave](./what-enclave.md), [workload](./what-workload.md), and at least one [workload resource group](./what-workload.md#workload-resource-group) and permissions to create resources inside the workload resource group.

- Enable the required [maintenance mode](./maintenance-mode.md) (for example, `General` mode) for your enclave.

## Prerequisites
- If you don't already have one, create a service catalog resource before deploying service templates. You only need to create the catalog resource once, and then you can reuse it for subsequent service deployments. For setup steps, see [Create a service catalog resource](./create-service-catalog-portal.md).

- Subnet for private endpoints: Use subnets you created during enclave creation, or [create new subnets](./create-new-enclave-subnet.md). The private endpoint subnet must not have [subnet delegation](/azure/virtual-network/subnet-delegation-overview).

> [!NOTE]
> 
> You can't resize a subnet once resources are deployed inside the subnet.

The deployment form includes private DNS registration and optional CMK choices. You can create or select the supported key, Key Vault, and managed identity resources in the form. If you choose manual DNS registration, have the required zone available or create it with the [Private DNS Zones template](./deploy-private-dns-zones-service-catalog.md).

## Deploy the template

1. Navigate to the workload for the intended deployment.
1. Select `+Add an Azure service`. In `Service catalog`, select your service catalog from the [service catalog list](./list-service-catalog-templates.md); in `Template spec`, select `Mission Platform V2 - Common - Container Registry`. The `Version` defaults to the most recently published version, displayed as its version number rather than `latest`.
1. After the policy check finishes, select **Next** if it's available.


1. If prompted, select `Yes, I trust the authors`.
1. Select the subscription, enclave, workload, and workload resource group. The enclave selection populates the workload and workload resource groups. Confirm that the displayed maintenance mode is `General` or `Advanced`.
1. Enter `Azure Container Registry Name`.
1. Confirm the `Subnet`. Select a resource group for `Private DNS Zone RG`.
1. For CMK encryption, select **CMK Managed Identity**, **CMK Key Vault**, and **CMK - Key Name**. Use **Create New** options when you need to create those resources.
1. Review the remaining parameters and customize them as needed. Keep the default values for a first deployment if no customization is required.
1. Select `Review + Create`. If validation passes, select `Create`.

It can take a few minutes to finish all resource creation. Wait for the deployment to be successfully completed before you take any actions within your deployed resources.

## Validate the deployment

Go to the workload resource Group to confirm the intended resources were created. Including: Container registry and Private endpoint.

## Delete the deployment

If you don't plan on keeping these resources, clean up unnecessary resources to avoid Azure charges. If no other deployments exist in the resource group, the whole resource group can be deleted.

## Recommendations

- [Add tags](/azure/azure-resource-manager/management/tag-resources) to service catalog deployments to track important information for that resource such as:
  - Owner: `<main POC>`
  - Deployer: `<yourName>`
  - Purpose: `<dev/test containers>`
  - Service Catalog Name: `<Container Registry>`
  - Service Catalog Version: `<version you deployed>`
- Consider adding an [Azure Policy to enforce and inherit tags](/azure/azure-resource-manager/management/tag-policies)

## Next Steps

- Deploy any needed tools onto the management VM (examples: docker cli, Azure PowerShell modules, ...)
- Read the [AKS Template](./deploy-azure-kubernetes-service-service-catalog.md) documentation to see if you would like to use it.
