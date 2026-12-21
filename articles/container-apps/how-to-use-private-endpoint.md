---
title: Use a private endpoint with an Azure Container Apps environment
description: Learn how to use a private endpoint with an Azure Container Apps environment.
services: container-apps
author: craigshoemaker
ms.service: azure-container-apps
ms.custom:
  - devx-track-azurepowershell
  - devx-track-azurecli
  - devx-track-bicep
  - ignite-2024
  - build-2025
ms.topic:  how-to
ms.date: 12/14/2026
ms.author: cshoe
zone_pivot_groups: azure-portal-cli-bicep
---

# Use a private endpoint with an Azure Container Apps environment

In this article, you learn how to use a private endpoint to securely access your Azure Container App without exposing it to the public Internet.

A private endpoint uses a private IP address from your virtual network (VNet). This endpoint connects you privately and securely to a service powered by [Azure Private Link](/azure/private-link/private-link-overview).

> [!IMPORTANT]
> There are [additional charges](./private-endpoints-with-dns.md#billing) for enabling private endpoints in both the Dedicated and Consumption plans.

::: zone pivot="azure-portal"

## Prerequisites

- Azure account with an active subscription.
  - If you don't have one, you [can create one for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).

## Create a container app

Begin by signing in to the [Azure portal](https://portal.azure.com).

1. Search for **Container Apps** in the top search bar.
1. Select **Container Apps** in the search results.
1. Select the **Create** button.

1. In the *Create Container App* page, in the *Basics* tab, enter the following values.

    | Setting | Action |
    |---|---|
    | Subscription | Select your Azure subscription. |
    | Resource group | Select the **Create new resource group** link and enter **my-container-apps**. |
    | Container app name |  Enter **my-container-app**. |
    | Deployment source | Select **Container image**. |
    | Region | Select **Central US**. |

1. In the *Create Container Apps Environment* field, select the **Create new environment** link.

1. In the *Create Container Apps Environment* page, in the *Basics* tab, enter the following values:

    | Setting | Value |
    |--|--|
    | Environment name | Enter **my-environment**. |
    | Zone redundancy | Select **Disabled** |

1. Select the **Networking** tab.

1. Set *Public Network Access* to **Disable: Block all incoming traffic from the public internet.** By default, public network access is enabled, which means private endpoints are disabled.

1. Leave **Use your own virtual network** set to **No**.
    You can use an existing VNet, but private endpoints are only supported by workload profiles environments, which require a subnet with a minimum CIDR range of `/27` or larger. To learn more about subnet sizing, see the [networking architecture overview](./custom-virtual-networks.md#subnet).

1. Set *Enable private endpoints* to **Yes**.

1. Set **Private endpoint name** to **my-private-endpoint**.

1. In the *Private endpoint virtual network* field, select the **Create new** link.

1. In the *Create Virtual Network* page, set **Virtual Network** to **my-private-endpoint-vnet**. Select **OK**.

1. In the *Private endpoint virtual network Subnet* field, select the **Create new** link.

1. In the *Create Subnet* page, set **Subnet Name** to **my-private-endpoint-vnet-subnet**. Select **OK**.

1. Leave *DNS* set to **Azure Private DNS Zone**.

1. Select **Create**.

1. In the *Create Container App* page, select the **Container** tab.

1. Select **Use quickstart image**.

<!-- Deploy the container app -->
[!INCLUDE [container-apps-create-portal-deploy.md](../../includes/container-apps-create-portal-deploy.md)]

4. When you browse to the container app endpoint, you see the following message:

    ```
    The public network access on this managed environment is disabled. To connect to this managed environment, please use the Private Endpoint from inside your virtual network. To learn more https://aka.ms/PrivateEndpointTroubleshooting.
    ```

::: zone-end

::: zone pivot="azure-cli"

## Prerequisites

- Azure account with an active subscription.
  - If you don't have one, you [can create one for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).

- The latest version of the [Azure CLI](/cli/azure/install-azure-cli). To ensure you're running the latest version, run the following command.

    ```azurecli
    az upgrade
    ```

- The latest version of the Azure Container Apps extension for the Azure CLI. To ensure you're running the latest version, run the following command.

    ```azurecli
    az extension add --name containerapp --upgrade --allow-preview true
    ```

    > [!NOTE]
    > Starting in May 2024, Azure CLI extensions no longer enable preview features by default. To access Container Apps [preview features](./whats-new.md), install the Container Apps extension with `--allow-preview true`.

For more information about prerequisites and setup, see [Quickstart: Deploy your first container app with containerapp up](get-started.md?tabs=bash).

## Set environment variables

Set the following environment variables.

```azurecli
RESOURCE_GROUP="my-container-apps"
LOCATION="centralus"
ENVIRONMENT_NAME="my-environment"
CONTAINERAPP_NAME="my-container-app"
VNET_NAME="my-vnet"
SUBNET_NAME="my-subnet"
PRIVATE_ENDPOINT="my-private-endpoint"
PRIVATE_ENDPOINT_CONNECTION="my-private-endpoint-connection"
PRIVATE_DNS_ZONE="privatelink.${LOCATION}.azurecontainerapps.io"
DNS_LINK="my-dns-link"
```

## Create an Azure resource group

Create a resource group to organize the services related to your container app deployment.

```azurecli
az group create \
    --name $RESOURCE_GROUP \
    --location $LOCATION
```

## Create a virtual network

1. Create an Azure virtual network (VNet). You can use an existing VNet, but private endpoints are only supported by workload profiles environments, which require a subnet with a minimum CIDR range of `/27` or larger. To learn more about subnet sizing, see the [networking architecture overview](./custom-virtual-networks.md#subnet).

    ```azurecli
    az network vnet create \
        --resource-group $RESOURCE_GROUP \
        --name $VNET_NAME \
        --location $LOCATION \
        --address-prefix 10.0.0.0/16
    ```

1. Create a subnet to associate with the VNet and to contain the private endpoint.

    ```azurecli
    az network vnet subnet create \
        --resource-group $RESOURCE_GROUP \
        --vnet-name $VNET_NAME \
        --name $SUBNET_NAME \
        --address-prefixes 10.0.0.0/21
    ```

1. Retrieve the subnet ID. You use this ID to create the private endpoint.

    ```azurecli
    SUBNET_ID=$(az network vnet subnet show \
        --resource-group $RESOURCE_GROUP \
        --vnet-name $VNET_NAME \
        --name $SUBNET_NAME \
        --query "id" \
        --output tsv)
    ```

## Create an environment

1. Create the Container Apps environment. Private endpoints are only supported in workload profiles environments, which is the default type for new environments.

    ```azurecli
    az containerapp env create \
        --name $ENVIRONMENT_NAME \
        --resource-group $RESOURCE_GROUP \
        --location $LOCATION
    ```

1. Retrieve the environment ID. You use this ID to configure the environment.

    ```azurecli
    ENVIRONMENT_ID=$(az containerapp env show \
        --resource-group $RESOURCE_GROUP \
        --name $ENVIRONMENT_NAME \
        --query "id" \
        --output tsv)
    ```

1. Disable public network access for the environment. This setting is needed to enable private endpoints.

    ```azurecli
    az containerapp env update \
        --id $ENVIRONMENT_ID \
        --public-network-access Disabled
    ```

## Create a private endpoint

Create the private endpoint in the environment and subnet you created previously.

```azurecli
az network private-endpoint create \
    --resource-group $RESOURCE_GROUP \
    --location $LOCATION \
    --name $PRIVATE_ENDPOINT \
    --subnet $SUBNET_ID \
    --private-connection-resource-id $ENVIRONMENT_ID \
    --connection-name $PRIVATE_ENDPOINT_CONNECTION \
    --group-id managedEnvironments
```

### Configure the private DNS zone

1. Retrieve the private endpoint IP address. You use this address to add a DNS record to your private DNS zone.

    ```azurecli
    PRIVATE_ENDPOINT_IP_ADDRESS=$(az network private-endpoint show \
        --name $PRIVATE_ENDPOINT \
        --resource-group $RESOURCE_GROUP \
        --query 'customDnsConfigs[0].ipAddresses[0]' \
        --output tsv)
    ```

1. Retrieve the environment default domain. You use this domain to add a DNS record to your private DNS zone.

    ```azurecli
    DNS_RECORD_NAME=$(az containerapp env show \
        --id $ENVIRONMENT_ID \
        --query 'properties.defaultDomain' \
        --output tsv | sed 's/\..*//')
    ```

1. Create a private DNS zone.

    ```azurecli
    az network private-dns zone create \
        --resource-group $RESOURCE_GROUP \
        --name $PRIVATE_DNS_ZONE
    ```

1. Create a link between your VNet and your private DNS zone.

    ```azurecli
    az network private-dns link vnet create \
        --resource-group $RESOURCE_GROUP \
        --zone-name $PRIVATE_DNS_ZONE \
        --name $DNS_LINK \
        --virtual-network $VNET_NAME \
        --registration-enabled false
    ```

1. Add a record for your private endpoint to your private DNS zone.

    ```azurecli
    az network private-dns record-set a add-record \
        --resource-group $RESOURCE_GROUP \
        --zone-name $PRIVATE_DNS_ZONE \
        --record-set-name $DNS_RECORD_NAME \
        --ipv4-address $PRIVATE_ENDPOINT_IP_ADDRESS
    ```

## Deploy a container app

Deploy a container app in your environment. This container app simply uses the quickstart image.

When you browse to the container app endpoint, you receive `ERR_CONNECTION_CLOSED` because your container app environment has public access disabled. Instead, you access your container app using your private endpoint.

```azurecli
az containerapp up \
    --name $CONTAINERAPP_NAME \
    --resource-group $RESOURCE_GROUP \
    --location $LOCATION \
    --environment $ENVIRONMENT_NAME \
    --image mcr.microsoft.com/k8se/quickstart:latest \
    --target-port 80 \
    --ingress external \
    --query properties.configuration.ingress.fqdn
```

::: zone-end

::: zone pivot="bicep"

## Prerequisites

- An Azure account with an active subscription. If you don't have one, [create a free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- The latest [Azure CLI](/cli/azure/install-azure-cli) and [Bicep CLI](../azure-resource-manager/bicep/install.md#azure-cli). Run the Azure CLI commands in Bash.

## Create the Bicep file

The template creates a workload profiles environment with a Consumption profile and public network access disabled. The environment uses a Microsoft-managed network. The virtual network in the template hosts the private endpoint, not the environment.

The private endpoint targets the `managedEnvironments` subresource. A [private DNS zone group](../private-link/private-endpoint-dns-integration.md#private-dns-zone-group) manages the DNS record for the private endpoint, and a virtual network link makes the zone available to clients in the virtual network.

The container app uses external ingress so clients outside the Container Apps environment can reach it through the private endpoint. Disabling public network access on the environment prevents those clients from reaching the app over the public internet.

Save the following template as `main.bicep`.

```bicep
param location string = resourceGroup().location
param vnetName string
param subnetName string

resource vnet 'Microsoft.Network/virtualNetworks@2024-05-01' = {
  name: vnetName
  location: location
  properties: {
    addressSpace: {
      addressPrefixes: ['10.0.0.0/16']
    }
    subnets: [
      {
        name: subnetName
        properties: {
          addressPrefix: '10.0.0.0/24'
          privateEndpointNetworkPolicies: 'Disabled'
        }
      }
    ]
  }
}

resource containerAppsEnvironment 'Microsoft.App/managedEnvironments@2025-07-01' = {
  name: 'my-environment'
  location: location
  properties: {
    publicNetworkAccess: 'Disabled'
    workloadProfiles: [
      {
        name: 'Consumption'
        workloadProfileType: 'Consumption'
      }
    ]
  }
}

resource containerApp 'Microsoft.App/containerApps@2025-07-01' = {
  name: 'my-container-app'
  location: location
  properties: {
    environmentId: containerAppsEnvironment.id
    workloadProfileName: 'Consumption'
    configuration: {
      ingress: {
        external: true
        targetPort: 80
      }
    }
    template: {
      containers: [
        {
          name: 'quickstart'
          image: 'mcr.microsoft.com/k8se/quickstart:latest'
          resources: {
            cpu: json('0.25')
            memory: '0.5Gi'
          }
        }
      ]
    }
  }
}

resource privateEndpoint 'Microsoft.Network/privateEndpoints@2024-05-01' = {
  name: 'my-private-endpoint'
  location: location
  properties: {
    subnet: {
      id: vnet.properties.subnets[0].id
    }
    privateLinkServiceConnections: [
      {
        name: 'container-apps-connection'
        properties: {
          privateLinkServiceId: containerAppsEnvironment.id
          groupIds: ['managedEnvironments']
        }
      }
    ]
  }
}

resource privateDnsZone 'Microsoft.Network/privateDnsZones@2024-06-01' = {
  name: 'privatelink.${location}.azurecontainerapps.io'
  location: 'global'
}

resource dnsVnetLink 'Microsoft.Network/privateDnsZones/virtualNetworkLinks@2024-06-01' = {
  parent: privateDnsZone
  name: 'my-dns-link'
  location: 'global'
  properties: {
    registrationEnabled: false
    virtualNetwork: {
      id: vnet.id
    }
  }
}

resource dnsZoneGroup 'Microsoft.Network/privateEndpoints/privateDnsZoneGroups@2024-05-01' = {
  parent: privateEndpoint
  name: 'default'
  properties: {
    privateDnsZoneConfigs: [
      {
        name: 'container-apps'
        properties: {
          privateDnsZoneId: privateDnsZone.id
        }
      }
    ]
  }
}

output containerAppFqdn string = containerApp.properties.configuration.ingress.fqdn
```

## Deploy the Bicep file

Sign in to Azure with `az login` if you're running the Azure CLI locally. In the directory where you saved `main.bicep`, create a resource group and deploy the template.

```azurecli
RESOURCE_GROUP="my-container-apps"
LOCATION="centralus"
VNET_NAME="my-vnet"
SUBNET_NAME="my-subnet"

az group create --name "$RESOURCE_GROUP" --location "$LOCATION"

az deployment group create \
    --resource-group "$RESOURCE_GROUP" \
    --template-file main.bicep \
    --parameters vnetName="$VNET_NAME" subnetName="$SUBNET_NAME" \
    --query properties.outputs.containerAppFqdn.value \
    --output tsv
```

Save the fully qualified domain name (FQDN) returned by the deployment. Use it as `<CONTAINER_APP_ENDPOINT>` when you test the connection.

::: zone-end

## Verify the private endpoint connection

In this section, you create a virtual machine associated to your VNet so you can access the container app you defined using your private endpoint.

::: zone pivot="azure-portal"

### Create a virtual machine (VM)

Begin by signing in to the [Azure portal](https://portal.azure.com).

1. Search for **Virtual machines** in the top search bar.
1. Select **Virtual machines** in the search results.
1. Select **Create**.

1. In the *Create a virtual machine* page on the *Basics* tab, enter the following values.

    | Setting | Action |
    |---|---|
    | Subscription | Select your Azure subscription. |
    | Resource group | Select **my-container-apps**. |
    | Virtual machine name | Enter **azurevm**. |
    | Region | Select **Central US**. |
    | Availability options | Select **No infrastructure redundancy required**. |
    | Security type | Select **Standard**. |
    | Image | Select **Windows Server 2022 Datacenter : Azure Edition - x64 Gen2**. |
    | Username | Enter **azureuser**. |
    | Password | Enter a password. |
    | Confirm password | Enter the password again. |
    | Public inbound ports | Select **None**. |

1. In the *Networking* tab, enter the following values.

    | Setting | Action |
    |---|---|
    | Virtual network | Select **my-private-endpoint-vnet**. |
    | Subnet | Select **my-private-endpoint-vnet-subnet (10.0.0.0/23)**. |
    | Public IP | Select **None**. |
    | NIC network security group | Select **Advanced**. |

1. Select **Review + Create**.

1. Select **Create**.

::: zone-end

::: zone pivot="azure-cli,bicep"

### Set environment variables

Set the following environment variables.

```azurecli
VM_NAME="azurevm"
VM_ADMIN_USERNAME="azureuser"
```

### Create a virtual machine (VM)

Run the following command.

```azurecli
az vm create \
    --resource-group $RESOURCE_GROUP \
    --name $VM_NAME \
    --image Win2022Datacenter \
    --public-ip-address "" \
    --vnet-name $VNET_NAME \
    --subnet $SUBNET_NAME \
    --admin-username $VM_ADMIN_USERNAME
```

After you run this command, you're prompted for an administrator password for your VM.

The administrator username must be between 1 and 20 characters long.

The administrator password has the following requirements:
- Must be between 12 and 123 characters long.
- Must have three of the following characters: 1 lower case character, 1 upper case character, 1 number, and 1 special character.

::: zone-end

### Test the connection

1. Begin by signing in to the [Azure portal](https://portal.azure.com).

1. Search for the VM you created in the top search bar and select it from the search results.

1. In the *Overview* page for the VM, select **Connect**, then select **Connect via Bastion**.

1. In the *Bastion* page, select **Deploy Bastion**.

1. Set **Username** and **VM Password** to the username and password you used when you created the VM.

1. Select **Connect**.

1. After you connect, run PowerShell in the VM.

1. In PowerShell, run the following command. Replace the \<PLACEHOLDERS\> with your values.

    ```powershell
    nslookup <CONTAINER_APP_ENDPOINT>
    ```

    The output is similar to the following example, with your values replacing the \<PLACEHOLDERS\>.

    ```
    Server:  UnKnown
    Address:  168.63.129.16

    Non-authoritative answer:
    Name:    <ENVIRONMENT_DEFAULT_DOMAIN>.privatelink.<LOCATION>.azurecontainerapps.io

    Address:  10.0.0.4
    Aliases:  <CONTAINER_APP_ENDPOINT>
    ```

1. Open a browser in the VM.

1. Browse to the container app endpoint. You see the output for the quickstart container app image.

## Clean up resources

If you're not going to continue to use this application, you can remove the **my-container-apps** resource group. This action deletes the Azure Container Apps instance and all associated services.

::: zone pivot="azure-cli,bicep"

> [!CAUTION]
> The following command deletes the specified resource group and all resources contained within it. If resources outside the scope of this guide exist in the specified resource group, they'll also be deleted.

```azurecli
az group delete --name $RESOURCE_GROUP
```

::: zone-end

## Related content

- [Azure Private Link](/azure/private-link/private-link-overview)
- [Azure private endpoint overview](/azure/private-link/private-endpoint-overview)
