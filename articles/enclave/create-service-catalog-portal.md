---
title: Create a service catalog resource from the Azure portal
description: Learn how to create a service catalog resource in Azure Enclave by using the Azure portal.
author: aserfass-msft
ms.author: aserfass
ms.service: azure-enclave
ai-usage: ai-assisted
ms.topic: how-to
ms.date: 12/09/2026
---

# Create a service catalog resource from the Azure portal

The Azure Enclave service catalog helps you quickly deploy policy-aligned Azure services into enclave workloads by using curated templates.

In this article, you create a service catalog resource and select the available service templates.

## Prerequisites

- An Azure subscription. If needed, create a [free Azure account](https://azure.microsoft.com/free/).
- Permissions to create resources in the target Azure subscription and resource group.

> [!NOTE]
> You can create a service catalog without the other Azure Enclave resources unless you're going to create it within a workload resource group.

## Sign in to Azure

Sign in to the [Azure portal](https://portal.azure.com).

## Create a service catalog resource

1. Search for and select **service catalog** in the search bar at the top of the Azure portal.
1. Select **Create**.
1. For the Service Catalog selector, select **Create new** or select an existing catalog from the list.
1. Select the target subscription and resource group.
1. Enter a name for the service catalog resource (for example, `sc-fabrikam`) and select **Next**.

   :::image type="content" source="./media/tutorial-step-four-service-catalog-create-basics.png" alt-text="Screenshot showing service catalog basics values, including subscription, resource group, and catalog name." border="True" lightbox="./media/tutorial-step-four-service-catalog-create-basics.png":::

1. In **Services**, select the templates to include in this service catalog.

   :::image type="content" source="./media/tutorial-step-four-service-catalog-create-services.png" alt-text="Screenshot showing service template selection during service catalog creation." border="True" lightbox="./media/tutorial-step-four-service-catalog-create-services.png":::

1. Select **Review + Create**, and then select **Create**.

## Update templates in your service catalog

When newer template versions are available, you can update templates directly from the service catalog experience in Azure portal:

1. Navigate to your service catalog resource.
1. Review templates that show available updates.
1. Update templates by using either:
   - **Update all to latest** to update all eligible templates.
   - **Update to latest** on an individual template row to update only that template.

   :::image type="content" source="./media/service-catalog-resource-service-update.png" alt-text="Screenshot showing the messages you see when a template update is available but not yet deployed in your service catalog." border="True" lightbox="./media/service-catalog-resource-service-update.png":::
   
1. Select **Apply** to commit the selected template updates.

After you apply updates, new deployments from that catalog use the updated template versions.

## Validate the service catalog resource

After deployment, verify that the service catalog resource appears in your selected resource group and that the expected services are listed.

## Next steps

- [List of service catalog templates](./list-service-catalog-templates.md)
- [Deploy a service catalog template by using Azure CLI](./deploy-template-service-catalog-azure-cli.md)
- [Tutorial 1-4: Create Azure resources from the service catalog in an Azure Enclave workload](./1-4-use-service-catalog-create-azure-resources-workloads.md)
