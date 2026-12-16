---
title: How to set up private access in Azure Managed Grafana
titlesuffix: Azure Managed Grafana
description: How to disable public access to your Azure Managed Grafana workspace and configure private endpoints.
#CustomerIntent: As a data professional or developer I want to configure private access to an Azure Managed Grafana workspace.
author: maud-lv
ms.author: malev
ms.service: azure-managed-grafana
ms.topic: how-to 
ms.date: 12/15/2026
ms.custom:
  - how-to
  - devx-track-azurecli
  - sfi-image-nochange
---

# Set up private access

In this guide, you learn how to disable public access to your Azure Managed Grafana workspace and set up private endpoints. Setting up private endpoints in Azure Managed Grafana increases security by limiting incoming traffic only to specific network.

## Prerequisites

- An Azure account with an active subscription. [Create an account for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- An existing Azure Managed Grafana workspace in the Standard tier. [Create one if you haven't already](quickstart-managed-grafana-portal.md).

## Disable public access to a workspace

By default, public access is enabled when you create an Azure Grafana workspace. You can disable it while creating a new workspace or by updating an existing workspace. 

Disabling public access prevents all traffic from accessing the resource unless you go through a private endpoint.

> [!NOTE]
> When private access is enabled, pinging charts using the [*Pin to Grafana*](/azure/azure-monitor/visualize/grafana-plugin#pin-charts-from-the-azure-portal-to-azure-managed-grafana) feature no longer works, as the Azure portal can't access an Azure Managed Grafana workspace on a private IP address.

### Disable public access during workspace creation

### [Portal](#tab/azure-portal)

1. Start the process for [creating a Grafana workspace](./quickstart-managed-grafana-portal.md)
1. In the **Create Grafana Workspace** pane, select the **Networking** tab.
1. Under **Public Access** > **Access Options**, select **Disabled** to disable public access to the Azure Managed Grafana workspace and only allow access through private endpoints.
1. Click **Review + create** when ready.

   :::image type="content" source="media/private-endpoints/disable-public-access-during-creation.png" alt-text="Screenshot of the Azure portal disabling public access during Grafana workspace creation.":::

### [Azure CLI](#tab/azure-cli)

In the CLI, run the [az grafana create](/cli/azure/grafana#az-grafana-create) command and replace the placeholders `<grafana-workspace>` and `<resource-group>` with your own information:

```azurecli-interactive
az grafana create --name <grafana-workspace> ---resource-group <resource-group> --public-network-access disabled
```

---

### Disable public access on an existing workspace

### [Portal](#tab/azure-portal)

1. Navigate to your Azure Managed Grafana workspace in the Azure portal.
1. In the left-hand menu, under **Settings**, select **Networking**.
1. Under **Public Access**, select **Disabled** to disable public access to the Azure Managed Grafana workspace and only allow access through private endpoints. If you already had public access disabled and instead wanted to enable public access to your Azure Managed Grafana workspace, you would select **Enabled**.
1. Select **Save**.

   :::image type="content" source="media/private-endpoints/disable-public-access.png" alt-text="Screenshot of the Azure portal disabling public access.":::

### [Azure CLI](#tab/azure-cli)

In the CLI, run the [az grafana update](/cli/azure/grafana#az-grafana-update) command and replace the placeholders `<grafana-workspace>` and `<resource-group>` with your own information:

```azurecli-interactive
az grafana update --name <grafana-workspace> ---resource-group <resource-group> --public-network-access disabled
```

---

## Create a private endpoint

Once you disabled public access, set up a [private endpoint](../private-link/private-endpoint-overview.md) with Azure Private Link. Private endpoints allow access to your Azure Managed Grafana workspace using a private IP address from a virtual network.

Even if the Grafana instance is configured to use private network only, the traffic to the SSO endpoint (used for Single Sign-on OAuth authentication), goes over public network. Before you integrate the private endpoint with a private DNS zone, read [Configure DNS for the private endpoint](#configure-dns-for-the-private-endpoint).

### [Portal](#tab/azure-portal)

1. In **Networking**, select the **Private Access** tab and then **Add** to start setting up a new private endpoint.

   :::image type="content" source="media/private-endpoints/add-private-endpoint.png" alt-text="Screenshot of the Azure portal selecting Add button.":::

1. Fill out the **Basics** tab with the following information:

    | Parameter              | Description                                                                                                                                                                 | Example                 |
    |------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------|
    | Subscription           | Select an Azure subscription. Your private endpoint must be in the same subscription as your virtual network. You'll select a virtual network later in this how-to guide.   | *MyAzureSubscription*   |
    | Resource group         | Select a resource group or create a new one.                                                                                                                                | *MyResourceGroup*       |
    | Name                   | Enter a name for the new private endpoint for your Azure Managed Grafana workspace.                                                                                          | *MyPrivateEndpoint*     |
    | Network Interface Name | This field is completed automatically. Optionally edit the name of the network interface.                                                                                   | *MyPrivateEndpoint-nic* |
    | Region                 | Select a region. Your private endpoint must be in the same region as your virtual network.                                                                                  | *(US) West Central US*            |

   :::image type="content" source="media/private-endpoints/create-endpoint-basics.png" alt-text="Screenshot of the Azure portal filling out Basics tab.":::

1. Select **Next : Resource >**. Private Link offers options to create private endpoints for different types of Azure resources. The current Azure Managed Grafana workspace is automatically filled in the **Resource** field.

   1. The resource type **Microsoft.Dashboard/grafana** and the target subresource **grafana** indicate that you're creating an endpoint for an Azure Managed Grafana workspace.

   1. The name of your workspace is listed under **Resource**.

       :::image type="content" source="media/private-endpoints/create-endpoint-resource.png" alt-text="Screenshot of the Azure portal filling out Resource tab.":::

1. Select **Next : Virtual Network >**.

   1. Select an existing **Virtual network** to deploy the private endpoint to. If you don't have a virtual network, [create a virtual network](../private-link/create-private-endpoint-portal.md).

   1. Select a **Subnet** from the list.

   1. **Network policy for private endpoints** is disabled by default. Optionally, select **edit** to add a network security group or a route table policy. This change would affect all private endpoints associated to the selected subnet.

   1. Under **Private IP configuration**, select the option to allocate IP addresses dynamically. For more information, see [Private IP addresses](../virtual-network/ip-services/private-ip-addresses.md#allocation-method).

   1. Optionally, you can select or create an **Application security group**. Application security groups allow you to group virtual machines and define network security policies based on those groups.

       :::image type="content" source="media/private-endpoints/create-endpoint-vnet.png" alt-text="Screenshot of the Azure portal filling out virtual network tab.":::

1. Select **Next : DNS >** to configure a DNS record. If you don't want to make changes to the default settings, you can move forward to the next tab.

   1. For **Integrate with private DNS zone**, select **Yes** to integrate your private endpoint with a private DNS zone. You can also use your own DNS servers or create DNS records using the host files on your virtual machines.

   1. A subscription and resource group for your private DNS zone are preselected. You can change them optionally.

    > [!IMPORTANT]
    > The integration adds two records to the zone: one for your workspace, and one for the shared regional SSO endpoint. If the private DNS zone is shared with other teams, or is linked to virtual networks that use other Azure Managed Grafana workspaces, the SSO record breaks sign-in for those workspaces. See [Configure DNS for the private endpoint](#configure-dns-for-the-private-endpoint).

    To learn more about DNS configuration, go to [Name resolution for resources in Azure virtual networks](../virtual-network/virtual-networks-name-resolution-for-vms-and-role-instances.md#name-resolution-that-uses-your-own-dns-server) and [DNS configuration for Private Endpoints](../private-link/private-endpoint-overview.md#dns-configuration). Azure Private Endpoint private DNS zone values for Azure Managed Grafana are listed at [Azure services DNS zone](../private-link/private-endpoint-dns.md#management-and-governance).


      :::image type="content" source="media/private-endpoints/create-endpoint-dns.png" alt-text="Screenshot of the Azure portal filling out DNS tab.":::

1. Select **Next : Tags >** and optionally create tags. Tags are name/value pairs that enable you to categorize resources and view consolidated billing by applying the same tag to multiple resources and resource groups.

1. Select **Next : Review + create >** to review information about your Azure Managed Grafana workspace, private endpoint, virtual network and DNS. You can also select **Download a template for automation** to reuse JSON data from this form later.

1. Select **Create**.

Once deployment is complete, you'll get a notification that your endpoint has been created. If it's autoapproved, you can start accessing your workspace privately. Otherwise, you have to wait for approval.

### [Azure CLI](#tab/azure-cli)

1. To set up your private endpoint, you need a virtual network. If you don't have one yet, create a virtual network with [az network vnet create](/cli/azure/network/vnet#az-network-vnet-create). Replace the placeholder texts `<vnet>`, `<resource-group>`, `<subnet>`, and `<vnet-location>` with the name of your new virtual network,  resource group, and name, and vnet location.

    ```azurecli-interactive
    az network vnet create --name <vnet> --resource-group <resource-group> --subnet-name <subnet> --location <vnet-location>
    ```

    > [!div class="mx-tdBreakAll"]
    > | Placeholder      | Description                                                                                                                                           | Example           |
    > |------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|
    > | `<vnet>`    | Enter a name for your new virtual network. A virtual network enables Azure resources to communicate privately with each other, and with the internet. | `MyVNet`          |
    > | `<resource-group>`      | Enter the name of an existing resource group for your virtual network.                                                                                | `MyResourceGroup` |
    > | `<subnet>`  | Enter a name for your new subnet. A subnet is a network inside a network. This is where the private IP address is assigned.                           | `MySubnet`        |
    > | `<vnet-location>`| Enter an Azure region. Your virtual network must be in the same region as your private endpoint.                                                      | `centralus`       |

1. Run the command [az grafana show](/cli/azure/grafana#az-grafana-show) to retrieve the properties of the Azure Managed Grafana workspace, for which you want to set up private access. Replace the placeholder `<grafana-workspace>` with the name of your workspace.

    ```azurecli-interactive
    az grafana show --name <grafana-workspace>
    ```

    This command generates an output with information about your Azure Managed Grafana workspace. Note down the `id` value. For instance: `/subscriptions/123/resourceGroups/MyResourceGroup/providers/Microsoft.Dashboard/grafana/my-azure-managed-grafana`.

1. Run the command [az network private-endpoint create](/cli/azure/network/private-endpoint#az-network-private-endpoint-create) to create a private endpoint for your Azure Managed Grafana workspace. Replace the placeholder texts `<resource-group>`, `<private-endpoint>`, `<vnet>`, `<private-connection-resource-id>`, `<connection-name>`, and `<location>` with your own information.

    ```azurecli-interactive
    az network private-endpoint create --resource-group <resource-group> --name <private-endpoint> --vnet-name <vnet> --subnet Default --private-connection-resource-id <private-connection-resource-id> --connection-name <connection-name> --location <location> --group-id grafana
    ```

    > [!div class="mx-tdBreakAll"]
    > | Placeholder                        | Description                                                                                                                      | Example                                                                                                        |
    > |------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
    > | `<resource-group>`                 | Enter the name of an existing resource group for your private endpoint.                                                          | `MyResourceGroup`                                                                                              |
    > | `<private-endpoint>`          | Enter a name for your new private endpoint.                                                                                      | `MyPrivateEndpoint`                                                                                            |
    > | `<vnet>`                      | Enter the name of an existing vnet.                                                                                              | `Myvnet`                                                                                                       |
    > | `<private-connection-resource-id>` | Enter your Azure Managed Grafana workspace's private connection resource ID. This is the ID you saved from the output of the previous step. | `/subscriptions/123/resourceGroups/MyResourceGroup/providers/Microsoft.Dashboard/grafana/my-azure-managed-grafana`|
    > | `<connection-name>`                | Enter a connection name.                                                                                                         |`MyConnection`                                                                                                  |
    > | `<location>`                       | Enter an Azure region. Your private endpoint must be in the same region as your virtual network.                                 |`centralus`                                                                                                     |  

---

## Configure DNS for the private endpoint

A private endpoint for an Azure Managed Grafana workspace publishes two DNS names. Both point to the private IP address of the endpoint.

| DNS name | Example | Used for |
|---|---|---|
| Workspace endpoint | `<grafana-workspace>-<hash>.<region-code>.grafana.azure.com` | All requests to your workspace. The name is unique to your workspace. |
| Regional SSO endpoint | `sso.<region-code>.grafana.azure.com` | The Microsoft Entra ID sign-in redirect. The name is shared by every Azure Managed Grafana workspace in the region. |

To reach your workspace privately, you only need a record for the workspace endpoint. Sign-in works without a private record for the SSO endpoint, because the SSO endpoint is always reachable over the public network.

When you select **Integrate with private DNS zone**, or create a private DNS zone group, Azure adds an A record for both names to the `privatelink.grafana.azure.com` zone. The SSO record sends sign-in traffic for **all** workspaces in that region to your private endpoint. That's fine if the zone is used only by your workspace. If the zone is shared, for example a central zone in a hub-and-spoke network that many teams use, users of other workspaces in the same region can't sign in.

If the zone is shared, or might be shared later, remove the `sso.<region-code>` A record from the zone after the private endpoint is created. Then use one of these options, so that the SSO name still resolves to its public address from the linked virtual networks:

- **Enable fallback to internet** on the virtual network links of the zone. When a name has no record in the zone, Azure DNS resolves the public name. For more information, see [Fallback to internet for Azure Private DNS zones](../dns/private-dns-fallback.md).
- **Add a CNAME record** for the SSO name that points to the regional public endpoint. For example, for a workspace in East US 2, add a record named `sso.eus2` with the value `eus2.rp-prod.grafana.azure.com`.

> [!NOTE]
> If you remove the SSO record and don't use either option, the SSO name doesn't resolve (NXDOMAIN) from the linked virtual networks, and sign-in fails. A private DNS zone answers for every name under `privatelink.grafana.azure.com`, including names it has no record for.

Azure doesn't add the SSO record again when you remove it. It's added again only if you delete and recreate the private DNS zone group. If the zone already has a CNAME record for the SSO name, the private DNS zone group can't add the SSO A record and shows a `Failed` provisioning state. The workspace record is still added, and the private endpoint works.

If you use your own DNS servers instead of Azure Private DNS, create a record only for the workspace endpoint.

To check the DNS setup, run the following command from a virtual machine in the linked virtual network. Replace `<region-code>` with the region code from your workspace endpoint. The name must resolve to a public IP address, unless your zone is used only by your own workspace.

```bash
nslookup sso.<region-code>.grafana.azure.com
```

## Manage private link connection

### [Portal](#tab/azure-portal)

Go to **Networking** > **Private Access** in your Azure Managed Grafana workspace to access the private endpoints linked to your workspace.

1. Check the connection state of your private link connection. When you create a private endpoint, the connection must be approved. If the resource for which you're creating a private endpoint is in your directory and you have [sufficient permissions](../private-link/rbac-permissions.md), the connection request will be autoapproved. Otherwise, you must wait for the owner of that resource to approve your connection request. For more information about the connection approval models, go to [Manage Azure Private Endpoints](../private-link/manage-private-endpoint.md#private-endpoint-connections).

1. To manually approve, reject or remove a connection, select the checkbox next to the endpoint you want to edit and select an action item from the top menu.

1. Optionally select the name of the private endpoint to open the private endpoint resource and access more information or to edit the private endpoint.

    :::image type="content" source="media/private-endpoints/create-endpoint-approval.png" alt-text="Screenshot of the Azure portal, manage private endpoint.":::

### [Azure CLI](#tab/azure-cli)

#### Review private endpoint connection details

Run the  [az network private-endpoint-connection list](/cli/azure/network/private-endpoint-connection#az-network-private-endpoint-connection-list) command to review all private endpoint connections linked to your Azure Managed Grafana workspace and check their connection state. Replace the placeholders `<resource-group>` and `<grafana-workspace>` with the name of the resource group and Azure Managed Grafana workspace.

```azurecli-interactive
az network private-endpoint-connection list --resource-group <resource-group> --name <grafana-workspace> --type Microsoft.Dashboard/grafana
```

Optionally, to get the details of a specific private endpoint, use the [az network private-endpoint-connection show](/cli/azure/network/private-endpoint-connection#az-network-private-endpoint-connection-show) command. Replace the placeholder texts `<resource-group>` and `<grafana-workspace>` with the name of the resource group and the name of the Azure Managed Grafana workspace.

```azurecli-interactive
az network private-endpoint-connection show --resource-group <resource-group> --name <grafana-workspace> --type Microsoft.Dashboard/grafana
```

#### Get connection approval

When you create a private endpoint, the connection must be approved. If the resource for which you're creating a private endpoint is in your directory and you have [sufficient permissions](../private-link/rbac-permissions.md), the connection request will be autoapproved. Otherwise, you must wait for the owner of that resource to approve your connection request.

To approve a private endpoint connection, use the [az network private-endpoint-connection approve](/cli/azure/network/private-endpoint-connection#az-network-private-endpoint-connection-approve) command. Replace the placeholder texts `<resource-group>`, `<private-endpoint>`, and `<grafana-workspace>` with the name of the resource group, the name of the private endpoint and the name of the Azure Managed Grafana resource.

```azurecli-interactive
az network private-endpoint-connection approve --resource-group <resource-group> --name <private-endpoint> --type Microsoft.Dashboard/grafana --resource-name <grafana-workspace>
```

For more information about the connection approval models, go to [Manage Azure Private Endpoints](../private-link/manage-private-endpoint.md#private-endpoint-connections).

#### Delete a private endpoint connection

To delete a private endpoint connection, use the [az network private-endpoint-connection delete](/cli/azure/network/private-endpoint-connection#az-network-private-endpoint-connection-delete) command. Replace the placeholder texts `<resource-group>` and `<private-endpoint>` with the name of the resource group and the name of the private endpoint.

```azurecli-interactive
az network private-endpoint-connection delete --resource-group <resource-group> --name <private-endpoint>
```

For more CLI commands, go to [az network private-endpoint-connection](/cli/azure/network/private-endpoint-connection#az-network-private-endpoint-connection)

---

If you have issues with a private endpoint, check the following guide: [Troubleshoot Azure Private Endpoint connectivity problems](/troubleshoot/azure/private-link/troubleshoot-private-endpoint-connectivity-problems).

## Next step

In this how-to guide, you learned how to set up private access from your users to an Azure Managed Grafana workspace. To learn how to configure private access between an Azure Managed Grafana workspace and a data source, see:

> [!div class="nextstepaction"]
> [Connect to a data source privately](how-to-connect-to-data-source-privately.md)
