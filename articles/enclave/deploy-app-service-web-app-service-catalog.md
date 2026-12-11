---
title: Deploy an App Service Web App from the service catalog into a workload
titleSuffix: Azure Enclave
description: Deploy an App Service Web App from the service catalog into a workload.
author: aserfass-msft
ms.author: aserfass
ms.service: azure-enclave
ai-usage: ai-assisted
ms.topic: how-to
ms.date: 12/09/2026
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

- You need a [community](./what-community.md), [enclave](./what-enclave.md), [workload](./what-workload.md), and at least one [workload resource group](./what-workload.md#workload-resource-group), with permissions to create resources in the workload resource group.

- Enable the required [maintenance mode](./maintenance-mode.md) (for example, `General`) for your enclave so the deployment can add Private Link resources to the enclave managed resource group.

## Prerequisites
1. If you don't already have one, create a service catalog resource before deploying service templates. You only need to create the catalog resource once, and then you can reuse it for subsequent service deployments. For setup steps, see [Create a service catalog resource](./create-service-catalog-portal.md).

If your organization's policies require Customer-Managed Keys (CMK) encryption, create the required key and managed identity before deployment. Use the [Common Dependencies service catalog template](./deploy-common-dependencies-service-catalog.md) to create these resources.

1. Prepare subnets before deployment. Use subnets created during enclave setup or [create new subnets](./create-new-enclave-subnet.md).
  - Create or identify a subnet for App Service private endpoints.
    - Don't delegate this subnet.
    - Associate required NSG rules per your organization standards.
  - Create or identify a subnet for App Service VNet integration.
    - Add subnet delegation `Microsoft.Web/serverFarms`.
    - Associate required NSG rules per your organization standards.
  - A `/26` subnet is a common starting point for each subnet, but size requirements depend on your workload.

  > [!NOTE]
  > 
  > You can't resize a subnet once resources are deployed inside the subnet.

## Deploy the template
1. Go to the [workload](./what-workload.md) where you want to create your new web app.
1. Select `+ Add an Azure Service` and select your service catalog from the list.
1. Select `webappv2` from the list of services and select `Next`.
1. Select `Yes, I trust the authors` in the trust prompt.

   ![Screenshot showing the App Service template selected from the service catalog list.](./media/service-catalog-list-app-service.png)

1. Select your subscription.
1. Select the target enclave, workload, and workload resource group.
1. Use the prepopulated virtual network from the enclave definition, then select:
   - The subnet you prepared for outbound App Service VNet integration.
   - The subnet you prepared for inbound private endpoint traffic.
1. For `Private DNS Zone RG`, select the resource group that contains your App Service private DNS zone.
1. Enter required parameters and keep other defaults:
   - `Web App Site Name`: Enter a unique web app name for your environment (for example, `webapp-frontend-fabrikam`).
   - `App Service Plan Name`: Enter a plan name that matches your naming convention (for example, `appserv-plan-webapp`).
1. Select `Review + Create` then `Create`.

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
