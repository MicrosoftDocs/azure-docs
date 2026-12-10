---
title: Create Azure resources from the service catalog in an Azure Enclave workload
description: Create Azure resources from the service catalog in an Azure Enclave workload.
author: aserfass-msft
ms.author: aserfass
ms.topic: overview
ms.service: azure-enclave
ai-usage: ai-assisted
ms.date: 12/04/2026
---

# Tutorial 1-4: Create Azure resources from the service catalog in an Azure Enclave workload

The service catalog enables you to deploy Azure services and streaming applications into Azure Enclave while remaining aligned with policy guardrails and enclave isolation requirements.

In this tutorial, part four of eight, you create Azure resources using service catalog in workloads. You learn how to:

  - Review offered services and versions for your subscription
  - Create a workload service catalog with all templates
  - Deploy an App Service Web App by using the workload service catalog experience

> [!NOTE] 
> 
> The sample deployment is just for demonstration purposes and doesn't represent all the best practices for network, systems, or applications administration.

## Before you begin

- This tutorial assumes a basic understanding of networking and Azure Enclave concepts. For more information, see [Best practices for Azure Enclave](./best-practices.md).
- You need an Azure account with an active subscription. If you don't have one, [create an account for free](https://azure.microsoft.com/free/).
- You need a [community](./what-community.md), [enclave](./what-enclave.md), [workload](./what-workload.md), and at least one [workload resource group](./what-workload.md#workload-resource-group) and permissions to create resources inside the workload resource group.
- Complete the [prerequisites](./deploy-app-service-web-app-service-catalog.md#prerequisites) for an App Service Web App, including subnet delegation for the App Service subnet, as shown in the following screenshot.

![Screenshot showing the subnet delegation prerequisite step.](./media/tutorial-step-four-service-catalog-app-service-subnet-delegate.png)

## Enable enclave maintenance mode

> [!TIP]
> 
> Skip this step if enclave maintenance mode is still turned on since you completed [Tutorial 1-2](./1-2-create-enclaves-inside-community.md).

1. Navigate to the `ve-Enclave-WebApp` enclave and select `Maintenance Mode`.

1. Enter the information needed to enable maintenance mode:
   - `Maintenance Mode`: Select `General`
   - `Principals`: Select `Choose Microsoft Entra principal` and enter your username
   - `Justification`: Select `Networking`
   - Select `Save`

   [ ![Screenshot showing the maintenance mode screen.](./media/service-catalog-app-service-maintenance-mode-input.png) ](./media/service-catalog-app-service-maintenance-mode-input.png#lightbox)

1. Select `Confirm` and allow a few minutes for the enclave to return to `Succeeded` state.

   ![Screenshot showing the popup confirmation box for maintenance mode confirmation.](./media/service-catalog-app-service-maintenance-mode-confirm.png)

## Create the service catalog

1. Search for and select **service catalog** in the search bar at the top of the Azure portal.
1. Select **Create**.
1. For the Service Catalog selector, select **Create new** or select an existing catalog from the dropdown list.
1. Select your preferred subscription and resource group (for example, `myResourceGroup`).
1. Enter a name for the service catalog resource (for example, `sc-fabrikam`) and select **Next**.

   :::image type="content" source="./media/tutorial-step-four-service-catalog-create-basics.png" alt-text="Screenshot showing the subscription, resource group, service catalog resource name, and region completed." border="True" lightbox="./media/tutorial-step-four-service-catalog-create-basics.png":::

1. In **Services**, select the checkbox to select all available templates.

   :::image type="content" source="./media/tutorial-step-four-service-catalog-create-services.png" alt-text="Screenshot showing all service templates selected for creation in this service catalog." border="True" lightbox="./media/tutorial-step-four-service-catalog-create-services.png":::

1. Select **Review + Create**, and then select **Create**.

   :::image type="content" source="./media/service-catalog-resource-overview.png" alt-text="Screenshot showing the service catalog overview page." border="True" lightbox="./media/service-catalog-resource-overview.png":::

## Create Azure web app resources from the service catalog

1. After the [service catalog deployment](#create-the-service-catalog) finishes, go to the `wl-webapp-frontend` workload to create an Azure App Service for your web app.
1. Select `+ Add an Azure Service` from the workload and select the `sc-fabrikam` service catalog from the dropdown list.
1. Select `webappv2` from the list of services and select `Next`.

   :::image type="content" source="./media/tutorial-step-four-service-catalog-web-app-create.png" alt-text="Screenshot showing the Web App selected from the service catalog." border="True" lightbox="./media/tutorial-step-four-service-catalog-web-app-create.png":::

1. Select `Yes, I trust the authors` on the popup titled "Do you trust the authors code?".

   :::image type="content" source="./media/tutorial-step-four-service-catalog-web-app-create-trust.png" alt-text="Screenshot showing the warning popup to trust the authors of the template code." border="True" lightbox="./media/tutorial-step-four-service-catalog-web-app-create-trust.png":::

1. Select your subscription to check for existing Azure Enclave resources.
1. Select the `Enclave-WebApp` enclave, `wl-webapp-frontend` workload, and `rg-webapp-frontend` workload resource group.
1. The virtual network prepopulates based on the enclave definition. Then select the `webapp-subnet` subnet for "outbound" and `common-subnet` for "inbound".
1. For "Private DNS Zone RG", select `rg-webapp-frontend`.
1. Enter all required parameters on each tab and keep the other defaults:
   - `Web App Site Name`: Enter `webapp-frontend-fabrikam`.
   - `App Service Plan Name`: `appserv-plan-webapp`.
1. Select `Review + Create`, and then select `Create`.

Wait for the deployment to complete successfully before taking actions on the deployed resources.

## Validate the deployment

Go to the specified resource group to confirm the intended resources were created.

## Deploy Web App Quickstart (Optional)
Azure App Service has quickstarts for many languages such as the [Python quickstart](/azure/app-service/quickstart-python?tabs=flask%2Cwindows%2Cazure-cli%2Cazure-cli-deploy%2Cdeploy-instructions-azportal%2Cterminal-bash%2Cdeploy-instructions-zip-azcli) or [deploy from a zip file](/azure/app-service/deploy-zip)

## Clean up resources

If you don't plan on keeping these resources, clean up unnecessary resources to avoid Azure charges. If no other deployments exist in the resource group, the whole resource group can be deleted or all App Service resources can be selected and deleted.

## Recommendations

- Review an architecture example for a [basic web application](/azure/architecture/web-apps/app-service/architectures/basic-web-app)
- [Add tags](/azure/azure-resource-manager/management/tag-resources) to service catalog deployments to track important information for that resource such as:
  - Owner: `main POC`
  - Deployer: `yourName`
  - Purpose: `publish abc app to users`
  - Service Catalog Name: `App Service Web App`
  - Service Catalog Version: `version you deployed`
- Consider adding an [Azure Policy to enforce and inherit tags](/azure/azure-resource-manager/management/tag-policies)

## Next steps

In this tutorial, you created Azure resources by using a service catalog in Azure portal.

In the [next tutorial](./1-5-create-enclave-endpoint-connections.md), you'll learn how to create Azure resources in your enclave.
