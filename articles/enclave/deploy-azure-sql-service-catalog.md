---
title: Deploy Azure SQL from the service catalog into a workload
titleSuffix: Azure Enclave
description: Deploy Azure SQL from the service catalog into a workload.
author: aserfass-msft
ms.author: aserfass
ms.topic: how-to
ms.service: azure-enclave
ms.date: 12/16/2026
---

# Deploy Azure SQL from the service catalog into a workload

In this article, you:

- Deploy a service catalog template for Azure SQL into an existing workload from the Portal.

> [!NOTE]
> 
> This sample deployment is just for demo purposes and doesn't represent all the best practices for network, systems, or applications administration.

## Before you begin
- This article assumes a basic understanding of networking and Azure Enclave concepts. For more information, see [Best practices of Azure Enclave](./best-practices.md).

- You need an Azure account with an active subscription. If you don't have one, [create an account for free](https://azure.microsoft.com/free/).
- You need a service catalog that includes the Azure SQL template. For steps, see [Create a service catalog resource from the Azure portal](./create-service-catalog-portal.md).

- You need a [community](./what-community.md), [enclave](./what-enclave.md), [workload](./what-workload.md), and at least one [workload resource group](./what-workload.md#workload-resource-group) and permissions to create resources inside the workload resource group.

- Enable `General` or `Advanced` [maintenance mode](./maintenance-mode.md) for your enclave. For `General` mode, add the deploying identity to the maintenance-mode principals.

## Prerequisites
- If you don't already have one, create a service catalog resource before deploying service templates. You only need to create the catalog resource once, and then you can reuse it for subsequent service deployments. For setup steps, see [Create a service catalog resource](./create-service-catalog-portal.md).

- Subnet for private endpoints: Use subnets you created during enclave creation, or [create new subnets](./create-new-enclave-subnet.md). The private endpoint subnet must not have [subnet delegation](/azure/virtual-network/subnet-delegation-overview).

- If you plan to enter the Microsoft Entra administrator manually for a new server, have the user's principal name and object ID ready.

- If you enable Microsoft Defender for SQL, the deploying identity needs permissions to configure advanced threat protection, vulnerability assessments, and security alert policies on the SQL server. The Contributor and Owner roles include these permissions.

## Deploy the template
1. Navigate to the workload for the intended deployment.
1. Select **+Add an Azure service**. In **Service catalog**, select your service catalog from the [service catalog list](./list-service-catalog-templates.md). In **Template spec**, select **Mission Platform V2 - Common - SQL Database**. The **Version** defaults to the most recently published version, displayed as its version number rather than `latest`.
1. After the policy check finishes, select **Next** if it's available.


1. If prompted, select `Yes, I trust the authors`.
1. Select the subscription, enclave, workload, and workload resource group. The enclave selection populates the workload and workload resource groups. Confirm that the displayed maintenance mode is `General` or `Advanced`.
1. For `SQL Server`, choose **Create New** or **Use Existing**.
1. If you create a new server, confirm the `Subnet`. If `Private DNS Zone RG` appears, select a resource group.
1. If you create a new server, enter `SQL Server Name` and select a Microsoft Entra user as the administrator. If you enter the administrator manually, provide `Entra Administrator User Principal Name` and `Entra Administrator User Object ID`.
1. For a new server, select or create a `CMK Managed Identity` and `CMK Key Vault`. If you use an existing vault and key, select or enter `CMK - Key Name`.
1. If you use an existing server, choose it in `Select Existing SQL Server`.
1. If you create a database, enter `SQL Database Name`.
1. Review the remaining parameters and customize them as needed. Keep the default values for a first deployment if no customization is required.
1. Select `Review + Create`. If validation passes, select `Create`.

It can take up to 30 minutes to finish all resource creation. Wait for the deployment to be successfully completed before you take any actions within your deployed resources.

When Microsoft Defender for SQL is enabled, the template doesn't initiate an on-demand vulnerability assessment scan in an enclave. Scheduled assessments remain enabled and normally run weekly, so initial results and policy compliance can take up to seven days.

## Validate the deployment
Go to the specified resource group to confirm the intended resources were created.

## Delete the deployment
If you don't plan on keeping these resources, clean up unnecessary resources to avoid Azure charges. If no other deployments exist in the resource group, the whole resource group can be deleted.

## Recommendations
- [Add tags](/azure/azure-resource-manager/management/tag-resources) to service catalog deployments to track important information for that resource such as:
  - Owner: `<main POC>`
  - Deployer: `<yourName>`
  - Purpose: `<prod SQL data>`
  - Service Catalog Name: `<Azure SQL>`
  - Service Catalog Version: `<version you deployed>`
- Consider adding an [Azure Policy to enforce and inherit tags](/azure/azure-resource-manager/management/tag-policies)
