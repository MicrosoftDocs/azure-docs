---
title: Deploy Azure Machine Learning from the service catalog into a workload
titleSuffix: Azure Enclave
description: Deploy Azure Machine Learning from the service catalog into a workload.
author: aserfass-msft
ms.author: aserfass
ms.service: azure-enclave
ms.topic: how-to
ms.date: 12/18/2026
ai-usage: ai-assisted
---

# Deploy Azure Machine Learning from the service catalog into a workload

In this article, you:

- Deploy an Azure Machine Learning service catalog template into an existing workload from the Azure portal.

> [!NOTE]
>
> This sample deployment is for demonstration and doesn't represent all production hardening, network, or identity best practices.

## Before you begin
- This article assumes basic knowledge of Azure Enclave and networking concepts. For more information, see [Best practices of Azure Enclave](./best-practices.md).

- You need an Azure account with an active subscription. If you don't have one, [create an account for free](https://azure.microsoft.com/free/).

- You need a [community](./what-community.md), [enclave](./what-enclave.md), [workload](./what-workload.md), and at least one [workload resource group](./what-workload.md#workload-resource-group), with permissions to create resources in the workload resource group.

- Enable `General` or `Advanced` [maintenance mode](./maintenance-mode.md) for your enclave. For `General` mode, add the deploying identity to the maintenance-mode principals.

## Prerequisites
1. Identify a subnet for private endpoints. Use a subnet created during enclave creation or [create a new subnet](./create-new-enclave-subnet.md). The subnet must not have [subnet delegation](/azure/virtual-network/subnet-delegation-overview).
1. If `privatelink.api.azureml.ms` isn't linked to the enclave network, plan to select a resource group in `Private DNS Zone RG`. The template can create the zone when needed. For more information, see [Private DNS Zones](./deploy-private-dns-zones-service-catalog.md).
1. Register the `Microsoft.MachineLearningServices`, `Microsoft.Storage`, `Microsoft.KeyVault`, and `Microsoft.Network` resource providers in the subscription.
1. Prepare to select or create the managed identity, Key Vault, and key for customer-managed key (CMK) encryption. If the deployment creates Key Vault role assignments, the deploying identity needs permission to create them, such as Owner or User Access Administrator.

## Deploy the template
1. Go to the [workload](./what-workload.md) for the intended deployment.
1. Select **Add an Azure service**. In **Service catalog**, select your service catalog. In **Template spec**, select **Mission Platform V2 - Common - Machine Learning Workspace**. The **Version** defaults to the most recently published version, displayed as a version number rather than `latest`.
1. After the policy check finishes, select **Next** if it's available.
1. If prompted, select `Yes, I trust the authors`.
1. Select the subscription, enclave, workload, and workload resource group. The enclave selection populates the workload and workload resource groups. Confirm that the displayed maintenance mode is `General` or `Advanced`.
1. Enter **Machine Learning Workspace Name**. The template enables managed network isolation with `AllowOnlyApprovedOutbound` and enables High Business Impact (HBI).
1. Select or create the default dependencies: **Storage Account**, **Container Registry**, and **Application Insights**. Enter the required names for resources you create.
1. Select the **Subnet**. If **Private DNS Zone RG** appears, select a resource group.
1. Select or create the **CMK Managed Identity**, **CMK Key Vault**, and key. Use the new-resource options when the required CMK resources don't exist.
1. Confirm **Enable Diagnostic Settings** and the selected Log Analytics workspace.
1. Review the remaining parameters and customize them as needed. Keep the default values for a first deployment if no customization is required.
1. Select `Review + Create`, and then select `Create`.

Wait for the deployment to complete successfully before taking actions within the deployed resources.

## Validate the deployment
Go to the specified workload resource group and confirm that the deployment created the Machine Learning workspace, Storage account, Container Registry, and Application Insights resources that you selected, along with their private endpoints.

## Delete the deployment
If you don't plan on keeping these resources, clean up unnecessary resources to avoid Azure charges. Before deleting a resource group, confirm that it doesn't contain resources used by other deployments, including shared subnets, private DNS zones, Key Vaults, or managed identities.

## Recommendations
- [Add tags](/azure/azure-resource-manager/management/tag-resources) to service catalog deployments to track ownership, purpose, and deployment version.
- Consider adding an [Azure Policy to enforce and inherit tags](/azure/azure-resource-manager/management/tag-policies).

