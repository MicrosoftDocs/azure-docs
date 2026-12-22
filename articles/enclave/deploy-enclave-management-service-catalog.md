---
title: Deploy Enclave Management from the service catalog
titleSuffix: Azure Enclave
description: Deploy the Enclave Management template from the service catalog in Azure Enclave.
author: aserfass-msft
ms.author: aserfass
ms.service: azure-enclave
ai-usage: ai-assisted
ms.topic: how-to
ms.date: 12/11/2026
---

# Deploy Enclave Management from the service catalog

Use the Enclave Management template to create or update Azure Enclave environment resources by using a guided deployment in the Azure portal.

In this article, you:

- Deploy the Enclave Management service catalog template.

## Before you begin

- This article assumes a basic understanding of Azure Enclave concepts and networking patterns. For more information, see [Best practices of Azure Enclave](./best-practices.md).
- You need an Azure account with an active subscription. If you don't have one, [create an account for free](https://azure.microsoft.com/free/).
- You need a [service catalog](./what-service-catalog.md) that includes the Enclave Management template.
- You need permission to deploy resources at the scope used by your service catalog deployment.

## Prerequisites

- If you don't already have one, [create a service catalog](./create-service-catalog-portal.md) resource before deploying service templates. You only need to create the catalog resource once, and then you can reuse it for subsequent service deployments. For setup steps, see [Create a service catalog resource from the Azure portal](./create-service-catalog-portal.md).
- Required providers registered in the target subscription. [Learn more](./onboard.md)
- Any required naming, IP range, and governance values prepared for your deployment.

## Deploy the template for a new Azure Enclave environment

1. Go to your [workload](./what-workload.md) resource service catalog deployment experience in the Azure portal.
1. Select `+ Add an Azure Service`.
1. In the [service catalog list](./list-service-catalog-templates.md), select `Enclave Management`, confirm the template version (default: `latest`), and then select `Next`.
1. Select `Yes, I trust the authors` on the popup titled "Do you trust the authors code?".

   :::image type="content" source="./media/tutorial-step-four-service-catalog-web-app-create-trust.png" alt-text="Screenshot showing the warning popup to trust the authors of the template code." border="True" lightbox="./media/tutorial-step-four-service-catalog-web-app-create-trust.png":::

1. Enter or select the following values:
   - **Subscription**: select your subscription.
   - **Region**: select your region.
   - **Enclave name**: Enter name for your enclave (for example, `ve-project1`).
   - **Community name**: enter a name for your community (for example, `cmt-research`).
   - **Directory user or group**: select who manages your key vault.
   - **Session host local administrator password**: enter your password and enter again under **confirm password**.
   - **Desktop users groups**: select who can use the desktops.
   - **Alert email addresses**: enter an email address for alerts.
   - **Directory principal**: select your maintenance mode principal(s).
   - (Optional) select to enable **ExpressRoute** or **Site-to-site VPN** connectivity according to your requirements.
   - Keep the other default values in the template or customize to your requirements.
1. Select `Review + Create`, and then select `Create`.

## Validate the deployment

After deployment finishes:

- Confirm the deployment status is `Succeeded`.
- Verify that the expected Azure Enclave environment resources were created or updated based on your selected options.
- Review outputs and resource names to confirm they match your deployment intent.

## Delete the deployment

If this deployment was only for testing, remove the resources you created to avoid unnecessary Azure charges.

## Recommendations

- Record the template name and version you deployed for change tracking.
- Add [tags](/azure/azure-resource-manager/management/tag-resources) for ownership, purpose, and environment.
- Keep a known-good parameter set for repeatable deployments.

## Related content

- [What is the service catalog?](./what-service-catalog.md)
- [List service catalog templates](./list-service-catalog-templates.md)
- [Deploy a service catalog template by using Azure CLI](./deploy-template-service-catalog-azure-cli.md)
