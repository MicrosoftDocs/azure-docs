---
title: Deploy Common Dependencies from the service catalog into a workload
titleSuffix: Azure Enclave
description: Deploy Common Dependencies from the service catalog into a workload.
author: aserfass-msft
ms.author: aserfass
ms.service: azure-enclave
ai-usage: ai-assisted
ms.topic: how-to
ms.date: 12/16/2026
---

# Deploy Common Dependencies from the service catalog into a workload

In this article, you:

- Deploy a service catalog template for common dependencies into an existing workload from the portal.

By default, the common dependencies template deploys the following resource categories. You can also select individual resources to deploy.

  - Admin VM
  - Data Collection Endpoint
  - Data Collection Rule
  - [Key Vault](/azure/key-vault/general/overview)
  - [Customer Managed Key (CMK)](/azure/storage/common/customer-managed-keys-overview) for encryption
  - [Disk Encryption Set (DES)](/azure/virtual-machines/disk-encryption#full-control-of-your-keys) for disk encryption
  - [Storage Account](/azure/storage/common/storage-account-overview). See the separate [Storage Account service catalog template](./deploy-storage-account-service-catalog.md) for more deployment customization.
  - [User-assigned managed identity](/entra/identity/managed-identities-azure-resources/how-manage-user-assigned-managed-identities) to securely access your resources within Azure Enclave
  - Private DNS zones and virtual network links, reusing existing zones and links where applicable
  - Recovery Services vault

> [!NOTE]
>
> This sample deployment is just for demonstration purposes and doesn't represent all the best practices for network, systems, or applications administration.

## Before you begin
- This article assumes a basic understanding of networking and Azure Enclave concepts. For more information, see [Best practices of Azure Enclave](./best-practices.md).

- You need an Azure account with an active subscription. If you don't have one, [create an account for free](https://azure.microsoft.com/free/).
- A service catalog that includes the Common Dependencies template. For steps, see [Create a service catalog resource from the Azure portal](./create-service-catalog-portal.md).

- You need a [community](./what-community.md), [enclave](./what-enclave.md), [workload](./what-workload.md), and at least one [workload resource group](./what-workload.md#workload-resource-group) and permissions to create resources inside the workload resource group.

- Enable `General` or `Advanced` [maintenance mode](./maintenance-mode.md) for your enclave. For `General` mode, add the deploying identity to the maintenance-mode principals.

## Prerequisites
- If you don't already have one, create a service catalog resource before deploying service templates. You only need to create the catalog resource once, and then you can reuse it for subsequent service deployments. For setup steps, see [Create a service catalog resource](./create-service-catalog-portal.md).

- Subnet for private endpoints: You can create subnets during enclave creation, or you can [create new subnets](./create-new-enclave-subnet.md) after enclave creation.

The form can create selected dependencies and reuse existing DNS zones where applicable. When deploying an Admin VM without a new disk encryption set, select an existing disk encryption set. A Data Collection Rule requires a Log Analytics workspace. For an enclave, its resource collection must contain exactly one workspace for the form to select it automatically.

## Deploy the template
1. Navigate to the workload for the intended deployment.
1. Select **+Add an Azure service**. In **Service catalog**, select your service catalog from the [service catalog list](./list-service-catalog-templates.md). In **Template spec**, select **Mission Platform V2 - Common - Common Dependency**. The **Version** defaults to the most recently published version and shows its version number rather than `latest`.
1. After the policy check finishes, select **Next** if it's available.


1. If prompted, select `Yes, I trust the authors`.
1. Select the subscription, enclave, workload, and workload resource group. The enclave selection populates the workload and workload resource groups. Confirm that the displayed maintenance mode is `General` or `Advanced`.
1. Confirm the virtual network and **Subnet** selected for private endpoints.
1. To deploy only specific resources, select **No** for **Deploy All Common Dependencies?**, and select the resources in **Resources to Deploy**. Some resources depend on others. For example, creating a disk encryption set for the Admin VM also requires a Key Vault and key.
1. If you choose manual private DNS registration, select the existing Key Vault or Storage private DNS zones shown for the resources you selected. The form displays the resource group for new private DNS zones.
1. For each selected dependency, enter its required name. The form can request **Key Vault Name**, **Key Name**, **User-Assigned Managed Identity Name**, **Disk Encryption Set Name**, **Storage Account Name**, **Data Collection Endpoint Name**, **Data Collection Rule Name**, and **Recovery Services Vault Name**.
1. If **Private DNS services** includes Backup DNS and the region has no automatic mapping, enter **Backup private DNS zone override**.
1. If you deploy the Admin VM, enter **Local administrator password** and **Confirm password**, and select **VM size** and **Admin VM subnet**. If you aren't deploying a disk encryption set, select **Existing disk encryption set**.
1. Review the remaining parameters and customize them as needed. Keep the default values for a first deployment if no customization is required.
1. Select `Review + Create`, and then select `Create`.

Wait for the deployment to complete before you take any actions within your deployed resources.

## Validate the deployment
Go to the specified resource group to confirm the intended resources were created.

## Delete the deployment
If you don't plan on keeping these resources, clean up unnecessary resources to avoid Azure charges. If no other deployments exist in the resource group, the whole resource group can be deleted.

## Recommendations
- [Add tags](/azure/azure-resource-manager/management/tag-resources) to service catalog deployments to track important information for that resource such as:
  - Owner: `<main POC>`
  - Deployer: `<yourName>`
  - Purpose: `<enclave shared resources>`
  - Service Catalog Name: `<Common Dependencies>`
  - Service Catalog Version: `<version you deployed>`
- Consider adding an [Azure Policy to enforce and inherit tags](/azure/azure-resource-manager/management/tag-policies).

## Troubleshooting

### Expiration date doesn't match
If you deploy the Common Dependencies template and see an error stating the expiration date doesn't match for the CMK (Customer Managed Key) resource, you likely already have a CMK (a Key Vault key) with the same name. This error can occur if you deploy the template with the same inputs twice, since the expiration date can't be updated through a redeployment. This error means your CMK already exists and you can use it as-is. If you need to update the CMK, sign in to your Admin VM, and then access the key vault through the portal to make changes. You can also redeploy the Common Dependencies template and change the name of the CMK to create a new CMK.
