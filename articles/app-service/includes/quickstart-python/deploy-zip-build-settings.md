---
author: DavidCBerry13
ms.author: daberry
ms.topic: include
ms.date: 01/29/2022
ms.service: azure-app-service
---
##### [bash](#tab/terminal-bash)

```azurecli
# Change these values to the ones used to create the App Service.
RESOURCE_GROUP_NAME='msdocs-python-webapp-quickstart'
APP_SERVICE_NAME='msdocs-python-webapp-quickstart-123'

az webapp config appsettings set \
    --resource-group $RESOURCE_GROUP_NAME \
    --name $APP_SERVICE_NAME \
    --settings SCM_DO_BUILD_DURING_DEPLOYMENT=true
```

> [!NOTE]
> The `az webapp config appsettings set` output shows `"value": null` for `SCM_DO_BUILD_DURING_DEPLOYMENT` because the Azure CLI redacts app setting values in its output. A `null` value doesn't mean that the setting failed to save.

Optionally, to confirm the value of `SCM_DO_BUILD_DURING_DEPLOYMENT`, run the following command. If the read succeeds and the setting is stored as `true`, the command returns `true`.

```azurecli
az webapp config appsettings list \
    --resource-group $RESOURCE_GROUP_NAME \
    --name $APP_SERVICE_NAME \
    --query "[?name=='SCM_DO_BUILD_DURING_DEPLOYMENT'].value | [0]" \
    --output tsv
```

##### [PowerShell terminal](#tab/terminal-powershell)

```azurecli
# Change these values to the ones used to create the App Service.
$resourceGroupName='msdocs-python-webapp-quickstart'
$appServiceName='msdocs-python-webapp-quickstart-123'

az webapp config appsettings set `
    --resource-group $resourceGroupName `
    --name $appServiceName `
    --settings SCM_DO_BUILD_DURING_DEPLOYMENT=true
```

> [!NOTE]
> The `az webapp config appsettings set` output shows `"value": null` for `SCM_DO_BUILD_DURING_DEPLOYMENT` because the Azure CLI redacts app setting values in its output. A `null` value doesn't mean that the setting failed to save.

Optionally, to confirm the value of `SCM_DO_BUILD_DURING_DEPLOYMENT`, run the following command. If the read succeeds and the setting is stored as `true`, the command returns `true`.

```azurecli
az webapp config appsettings list `
    --resource-group $resourceGroupName `
    --name $appServiceName `
    --query "[?name=='SCM_DO_BUILD_DURING_DEPLOYMENT'].value | [0]" `
    --output tsv
```

---
