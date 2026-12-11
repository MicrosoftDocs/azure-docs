---
title: "Quickstart: Create an Azure App Configuration store"
author: maud-lv
ms.author: malev
description: "In this quickstart, you learn how to create an App Configuration store and create key-values in Azure App Configuration."
ms.service: azure-app-configuration
ms.devlang: csharp
ms.custom: devx-track-csharp, mode-other
ms.topic: quickstart
ms.date: 06/22/2026

#Customer intent: As an Azure developer, I want to create an app configuration store to manage all my app settings in one place using Azure App Configuration.
---
# Quickstart: Create an Azure App Configuration store

Azure App Configuration is an Azure service designed to help you centrally manage your app settings and feature flags. In this quickstart, you learn how to create an App Configuration store and a key-value to the App Configuration store.

## Prerequisites

An Azure account with an active subscription. [Create one for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).

## Create an App Configuration store

### [Portal](#tab/azure-portal)

1. On the Azure portal's homepage, enter *App Configuration* in the search box at the top and select **App Configuration** from the search results.

    :::image type="content" source="media/azure-app-configuration-create/azure-portal-find-app-configuration.png" alt-text="Screenshot of the Azure portal that shows the App Configuration service in the search bar.":::

1. Select **Create** or **Create app configuration**.

    :::image type="content" source="media/azure-app-configuration-create/azure-portal-select-create-app-configuration.png" alt-text="Screenshot of the Azure portal that shows the button to launch the creation of an App Configuration store.":::

1. In the **Basics** tab, enter the following settings:

    | Setting                          | Suggested value            | Description                                                                                                                                                                                                                                                                                                                                                   |
    |----------------------------------|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | **Subscription**                 | Your subscription          | Select the Azure subscription that you want to use to create an App Configuration store. If your account has only one subscription, it's automatically selected and the **Subscription** list isn't displayed.                                                                                                                                                           |
    | **Resource group**               | *AppConfigTestResources*   | Select or create a resource group for your App Configuration store resource. A resource group can be used to organize and manage multiple resources at the same time, such as deleting multiple resources in a single operation by deleting their resource group. For more information, see [Manage Azure resource groups by using the Azure portal](../azure-resource-manager/management/manage-resource-groups-portal.md). |
    | **Location**                     | *Central US*               | Use **Location** to specify the geographic location in which your app configuration store is hosted. For the best performance, create the resource in the same region as other components of your application.                                                                                                                                                |
    | **Resource name**                | Globally unique name       | Enter a unique resource name to use for the App Configuration store resource. The name must be a string between 5 and 50 characters and contain only numbers, letters, and the `-` character. The name can't start or end with the `-` character.                                                                                                             |
    | **Pricing tier**                 | *Free*                     | Select the **Free** tier. Other tiers enable access to additional features, such as geo-replication and soft-delete. For more information, see the [App Configuration pricing page](https://azure.microsoft.com/pricing/details/app-configuration).                                                                                                                                                                                               |
        
    :::image type="content" source="media/azure-app-configuration-create/azure-portal-basic-tab.png" alt-text="Screenshot of the Azure portal that shows the basic tab of the creation for with the free tier selected.":::

1. Select **Review + create** to validate your settings.
1. Select **Create**. The deployment might take a few minutes.
1. After the deployment finishes, go to the App Configuration resource. Select **Settings** > **Access keys**. Make a note of the primary read-only key connection string. You'll use this connection string later to configure your application to communicate with the App Configuration store that you created.

### [Azure CLI](#tab/azure-cli)

To create an App Configuration store, start by creating a resource group for your new service.

### Create a resource group

Create a resource group with the [az group create](/cli/azure/group#az-group-create) command. The following example creates a resource group in the Central US region. Replace _`<ResourceGroupName>`_ with a name for your resource group.

```azurecli
az group create --name <ResourceGroupName> --location centralus
```

### Create an App Configuration store

Create a new store with the [az appconfig create](/cli/azure/appconfig/#az-appconfig-create) command and replace the placeholder _`<AppConfigurationStoreName>`_ with a unique resource name for your App Configuration store.

```azurecli
az appconfig create --location centralus --name <AppConfigurationStoreName> --resource-group <ResourceGroupName>
```

---

> [!NOTE]
> App Configuration store limits vary by tier:
> - **Free tier**: Limited to 3 stores per region per subscription
> - **Developer, Standard, and Premium tiers**: Unlimited stores per subscription
>
> For more information, see [Azure App Configuration pricing](https://azure.microsoft.com/pricing/details/app-configuration/).
If you're following another tutorial to use the App Configuration store, you can go back to your original tutorial as the store should be ready. To continue with this tutorial, follow the steps below.

## Create a key-value

### [Portal](#tab/azure-portal)

 1. Select **Configuration management** > **Configuration explorer** > **Create** > **Key-value** to add a key-value to a store. For example:

    | Key                                | Value                               |
    |------------------------------------|-------------------------------------|
    |*TestApp:Settings:TextAlign*        | *center*                            |
  
1. Leave **Label** and **Content Type** with their default values, then select **Apply**. For more information about labels and content types, go to [Keys and values](concept-key-value.md).

    :::image type="content" source="media/azure-app-configuration-create/azure-portal-create-key-value.png" alt-text="Screenshot of the Azure portal that shows the configuration settings to create a key-value.":::

### [Azure CLI](#tab/azure-cli)

Add a key-value to the App Configuration store using the [az appconfig kv set](/cli/azure/appconfig/#az-appconfig-kv-set) command. Replace the placeholder _`<AppConfigurationStoreName>`_ with the name of the App Configuration store:

```azurecli
az appconfig kv set --name <AppConfigurationStoreName> --key TestApp:Settings:TextAlign --value center
```

---

> [!TIP]
> Consider using the [Azure MCP Server tools for App Configuration](/azure/developer/azure-mcp-server/tools/app-configuration) for a quick way to manage  your App Configuration store using natural language prompts. These tools allow you to list configuration stores, list, create, search, lock, unlock, and update key-values settings through conversational AI interactions.

## Clean up resources

When no longer needed, delete the resource group. Deleting a resource group also deletes the resources in it.

> [!WARNING]
> Deleting a resource group is irreversible.

### [Portal](#tab/azure-portal)

1. In the Azure portal, search for and select **Resource groups**.

1. Select the resource group you would like to delete and then select **Delete resource group**.

1. Type the resource group name to verify, and then select **Delete**.

### [Azure CLI](#tab/azure-cli)

Replace the placeholder _`<ResourceGroupName>`_ with the name of the resource group that contains the App Configuration store:

```azurecli
az group delete --name <ResourceGroupName>
```

---

## Next step

Advance to the next article to learn how to create an ASP.NET Core app with Azure App Configuration to centralize storage and management of its application settings.

> [!div class="nextstepaction"]
> [Quickstart ASP.NET Core](quickstart-aspnet-core-app.md)
