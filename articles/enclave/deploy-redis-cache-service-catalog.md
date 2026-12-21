---
title: Deploy Azure Cache for Redis from the service catalog into a workload
titleSuffix: Azure Enclave
description: Deploy Azure Cache for Redis from the service catalog into a workload.
author: aserfass-msft
ms.author: aserfass
ms.service: azure-enclave
ms.topic: how-to
ms.date: 12/18/2026
ai-usage: ai-assisted
---

# Deploy Azure Cache for Redis from the service catalog into a workload

In this article, you:

- Deploy an Azure Cache for Redis service catalog template into an existing workload from the Azure portal.

> [!NOTE]
>
> This sample deployment is for demonstration and doesn't represent all production hardening, network, or identity best practices.

## Before you begin
- This article assumes basic knowledge of Azure Enclave and networking concepts. For more information, see [Best practices of Azure Enclave](./best-practices.md).

- You need an Azure account with an active subscription. If you don't have one, [create an account for free](https://azure.microsoft.com/free/).

- You need a [community](./what-community.md), [enclave](./what-enclave.md), [workload](./what-workload.md), and at least one [workload resource group](./what-workload.md#workload-resource-group), with permissions to create resources in the workload resource group.

- Enable `General` or `Advanced` [maintenance mode](./maintenance-mode.md) for your enclave. For `General` mode, add the deploying identity to the maintenance-mode principals.

> [!IMPORTANT]
> Azure Cache for Redis is scheduled for retirement on September 30, 2028. Existing instances remain available until then. Microsoft recommends Azure Managed Redis for new deployments. Before deploying Azure Cache for Redis, review the [retirement FAQ](/azure/azure-cache-for-redis/retirement-faq).

## Prerequisites
1. Register the `Microsoft.Cache` and `Microsoft.Network` resource providers in the subscription. The deployment form requires them to be registered before you continue.
1. Identify a non-delegated subnet for the Redis private endpoint. Use a subnet created during enclave creation or [create a new subnet](./create-new-enclave-subnet.md).
1. If `privatelink.redis.cache.windows.net` isn't linked to the enclave network, plan to select `Private DNS Zone RG`. The template can create the zone in the selected resource group.

## Deploy the template
1. Go to the [workload](./what-workload.md) for the intended deployment.
1. Select **Add an Azure service**. In **Service catalog**, select your service catalog. In **Template spec**, select **Mission Platform V2 - Common - Azure Cache for Redis**. The **Version** defaults to the most recently published version, displayed as a version number rather than `latest`.
1. After the policy check finishes, select **Next** if it's available.
1. If prompted, select `Yes, I trust the authors`.
1. Select the subscription, enclave, workload, and workload resource group. The enclave selection populates the workload and workload resource groups. Confirm that the displayed maintenance mode is `General` or `Advanced`.
1. Enter **Redis Cache Name**. The default is Standard SKU with C0 (250 MB).
1. Confirm the **Subnet**. In many enclave deployments, the form selects **AppSubnet** automatically. If **Private DNS Zone RG** appears, select a resource group.
1. Keep Microsoft Entra authentication enabled and access-key authentication disabled if they match your requirements. At least one authentication mode must remain enabled.
1. Confirm **Enable Diagnostic Settings** and the selected Log Analytics workspace.
1. Review the remaining parameters and customize them as needed. Keep the default values for a first deployment if no customization is required.
1. Select `Review + Create`, and then select `Create`.

Wait for the deployment to complete successfully before taking actions within the deployed resources.

## Validate the deployment
Go to the specified workload resource group and confirm that the deployment created the Redis cache and private endpoint. Confirm that public network access is disabled and that the private DNS zone resolves the cache from the enclave network.

## Delete the deployment
If you don't plan on keeping these resources, clean up unnecessary resources to avoid Azure charges. Before deleting a resource group, confirm that it doesn't contain resources used by other deployments, including shared subnets, private DNS zones, Key Vaults, or managed identities.

## Recommendations
- [Add tags](/azure/azure-resource-manager/management/tag-resources) to service catalog deployments to track ownership, purpose, and deployment version.
- Consider adding an [Azure Policy to enforce and inherit tags](/azure/azure-resource-manager/management/tag-policies).
