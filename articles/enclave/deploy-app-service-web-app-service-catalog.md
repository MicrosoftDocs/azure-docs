---
title: Deploy an App Service Web App from the service catalog into a workload
titleSuffix: Azure Enclave
description: Deploy an App Service Web App from the service catalog into a workload.
author: aserfass-msft
ms.author: aserfass
ms.service: azure-enclave
ai-usage: ai-assisted
ms.topic: how-to
ms.date: 12/16/2026
---

# Deploy an App Service Web App from the service catalog into a workload

Azure Enclave is a cloud networking service that provides organizations with highly sensitive data the ability to quickly deploy and manage workloads across Commercial and air-gapped Azure clouds at scale. In this article, you:

- Deploy a Web App template from your [service catalog](./what-service-catalog.md) into an existing workload resource group from the Azure portal.
- Review an architecture example for a [basic web application](/azure/architecture/web-apps/app-service/architectures/basic-web-app)

> [!NOTE]
> 
> This sample deployment is just for demonstration purposes and doesn't represent all the best practices for network, systems, or applications administration.

## Before you begin
- This article assumes a basic understanding of networking and Azure Enclave concepts. For more information, see [Best practices of Azure Enclave](./best-practices.md).

- You need an Azure account with an active subscription. If you don't have one, [create an account for free](https://azure.microsoft.com/free/).
- You need a service catalog that includes the Web App template. For steps, see [Create a service catalog resource from the Azure portal](./create-service-catalog-portal.md).

- You need a service catalog that includes the Web App template. For steps, see [Create a service catalog resource from the Azure portal](./create-service-catalog-portal.md).

- You need a [community](./what-community.md), [enclave](./what-enclave.md), [workload](./what-workload.md), and at least one [workload resource group](./what-workload.md#workload-resource-group), with permissions to create resources in the workload resource group.

- Enable the required [maintenance mode](./maintenance-mode.md) (for example, `General` mode) for your enclave.

## Prerequisites
- If you don't already have one, create a service catalog resource before deploying service templates. You only need to create the catalog resource once, and then you can reuse it for subsequent service deployments. For setup steps, see [Create a service catalog resource](./create-service-catalog-portal.md).
- Subnets for private endpoints and App Service integration: Use subnets you create during enclave creation or [create new subnets](./create-new-enclave-subnet.md) after enclave creation. The private endpoint subnet shouldn't have [subnet delegation](/azure/virtual-network/subnet-delegation-overview).
  - Create a private endpoint subnet. A `/26` subnet, such as `10.0.2.0/26`, is an example size and isn't a universal requirement.
    - Don't delegate this subnet
    - Use this subnet for private endpoint resources
  - Create an App Service integration subnet. A `/26` subnet, such as `10.0.2.64/26`, is an example size and isn't a universal requirement.
    - Add subnet delegation `Microsoft.Web/serverFarms`
    - Use this subnet for App Service resources

  > [!NOTE]
  > 
  > You can't resize a subnet once resources are deployed inside the subnet.

## Deploy the template
1. Go to the [workload](./what-workload.md) for the intended deployment.
1. Select **+Add an Azure service**. In **Service catalog**, select your service catalog from the [service catalog list](./list-service-catalog-templates.md). In **Template spec**, select **Mission Platform V2 - Common - Web App**. The **Version** defaults to the most recently published version, such as `2.86`, not `latest`.
1. After the policy check finishes, select **Next** if it's available.


1. If prompted, select `Yes, I trust the authors`.
1. Select the subscription, enclave, workload, and workload resource group. The enclave selection populates the workload and workload resource groups. Confirm that the displayed maintenance mode is `General` or `Advanced`.
1. Select the **VNet Integration Subnet (Outbound)** and **Private Endpoint Subnet (Inbound)**.
1. Select a resource group for **Private DNS Zone RG**.
1. Enter a **Web App Name**.
1. Enter an **App Service Plan Name**.
1. Review the remaining parameters and customize them as needed. Keep the default values for a first deployment if no customization is required.
1. Select `Review + Create`. If validation passes, select `Create`.

Wait for the deployment to complete successfully before you take any actions within the deployed resources.

## Validate the deployment
Go to the specified resource group and confirm that the deployment created the expected resources, including an App Service, App Service plan, private endpoint, and network interface.

## Delete the deployment
If you don't plan on keeping these resources, clean up unnecessary resources to avoid Azure charges. Before deleting a resource group, confirm that it doesn't contain resources used by other deployments, including shared subnets, private DNS zones, CMK resources, Key Vaults, or managed identities.

## Recommendations
- [Add tags](/azure/azure-resource-manager/management/tag-resources) to service catalog deployments to track important information for that resource such as:
  - Owner: `<main POC>`
  - Deployer: `<yourName>`
  - Purpose: `<prod user web app>`
  - Service Catalog Name: `<App Service Web App>`
  - Service Catalog Version: `<version you deployed>`
- Consider adding an [Azure Policy to enforce and inherit tags](/azure/azure-resource-manager/management/tag-policies)
