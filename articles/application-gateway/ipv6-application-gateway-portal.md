---
title: Configure Application Gateway with a frontend public IPv6 address using the Azure portal
titleSuffix: Azure Application Gateway
description: Learn how to configure Application Gateway with a frontend public IPv6 address. 
services: application-gateway
author: diberry
ms.topic: how-to
ms.date: 12/17/2026
ms.author: diberry
ms.service: azure-application-gateway
ms.custom:
  - mvc
  - mode-ui
  - sfi-image-nochange
# Customer intent: As a network engineer, I want to configure an application gateway with a frontend public IPv6 address, so that I can ensure dual stack connectivity and effectively manage traffic between my infrastructure and users.
---

# Configure Application Gateway with a frontend public IPv6 address using the Azure portal


[Azure Application Gateway](overview.md) supports dual stack (IPv4 and IPv6) frontend connections from clients. To use IPv6 frontend connectivity, you need to create a new Application Gateway. Currently you can't upgrade existing IPv4 only Application Gateways to dual stack (IPv4 and IPv6) Application Gateways. Also, currently backend IPv6 addresses aren't supported.

In this article, you use the Azure portal to create an IPv6 Azure Application Gateway and test it to ensure it works correctly. You assign listeners to ports, create rules, and add resources to a backend pool. For the sake of simplicity, a simple setup is used with two public frontend IP addresses (IPv4 and IPv6), a basic listener to host a single site on the application gateway, a basic request routing rule, and two virtual machines (VMs) in the backend pool.

To support IPv6 connectivity, you must create a dual stack VNet. This dual stack VNet has subnets for both IPv4 and IPv6. Azure VNets already [provide dual-stack capability](../virtual-network/ip-services/ipv6-overview.md). 

For more information about the components of an application gateway, see [Application gateway components](application-gateway-components.md).

## Overview

The Azure portal is used to create an IPv6 Azure Application Gateway. Testing is performed to verify it works correctly.

You learn how to:
* Set up a [dual-stack network](#dual-stack)
* Create an application gateway with [IPv6 frontend](#frontends-tab)
* Create a virtual machine and install IIS for [testing](#test-the-application-gateway)

You can also complete this quickstart using [Azure PowerShell](ipv6-application-gateway-powershell.md).

## Regions and availability

The IPv6 Application Gateway is available to all public cloud regions where Application Gateway v2 SKU is supported. It's also available in [Microsoft Azure operated by 21Vianet](https://www.azure.cn/) and [Azure Government](https://azure.microsoft.com/overview/clouds/government/)

## Limitations

* Only v2 SKU supports a frontend with both IPv4 and IPv6 addresses
* A public IPv6 listener and a private IPv6 listener can't share a frontend port. Configure them with different frontend ports.
* IPv6 backends are currently not supported
* IPv6 private Link is currently not supported
* IPv6-only Application Gateway is currently not supported. Application Gateway must be dual stack (IPv6 and IPv4)
* Application Gateway Ingress Controller (AGIC) doesn't support IPv6 configuration
* Existing IPv4 application gateways can't be upgraded to dual stack application gateways

> [!NOTE]
> Web Application Firewall (WAF) on a dual-stack Application Gateway inspects IPv6 traffic the same way it inspects IPv4 traffic, and custom rules support IPv6 addresses and ranges. Geo-based custom rules for IPv6 traffic require feature registration. For more information, see [IPv6 geo-based custom rules](../web-application-firewall/ag/custom-rules-geo-based-ipv6.md).

## Prerequisites

An Azure account with an active subscription is required.  If you don't already have an account, you can [create an account for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).

Sign in to the [Azure portal](https://portal.azure.com) with your Azure account.



## Create an application gateway

Create the application gateway using the tabs on the **Create application gateway** page.

1. On the Azure portal menu or from the **Home** page, select **Create a resource**.
2. Under **Categories**, select **Networking** and then select **Application Gateway** in the **Popular Azure services** list.

### Basics tab

1. On the **Basics** tab, enter the following values for the application gateway settings:

   - **Subscription**: Select your subscription. For example, **_mysubscription**.
   - **Resource group**: Select a resource group. If one doesn't exist, select **Create new** to create it. For example, **myresourcegroupAG**.
   - **Application gateway name**: Enter a name for the application gateway.  For example, **myappgw**.
   - **IP address type**: Select **Dual stack (IPv4 & IPv6)**.

     :::image type="content" source="./media/ipv6-application-gateway-portal/ipv6-app-gateway.png" alt-text="Screenshot of create new application gateway Basics tab with IP address type set to dual stack.":::
     
2. **Configure virtual network**: For Azure to communicate between the resources that you create, a dual stack virtual network is needed. You can either create a new dual stack virtual network or choose an existing dual stack network. In this example, you create a new dual stack virtual network at the same time that you create the application gateway. 

    Application Gateway instances are created in separate subnets. One dual-stack subnet and one IPv4-only are created in this example: The IPv4 and IPv6 subnets (provisioned as one dual-stack subnet) are assigned to the application gateway. The IPv4 subnet is for the backend servers.

    > [!NOTE]
    > [Virtual network service endpoint policies](../virtual-network/virtual-network-service-endpoint-policies-overview.md) aren't currently supported in an Application Gateway subnet.
    <a name="dual-stack"></a>
    Under **Configure virtual network**, create a new virtual network by selecting **Create new**. In the **Create virtual network** pane, enter the following values to create the virtual network and two subnets:

    - **Name**: Enter a name for the virtual network. For example, **myVNet**.
    - **Subnet name** (Application Gateway subnet): The **Subnets** grid shows a subnet named **default**. Change the name of this subnet to **myAGSubnet**.
    - **Address range** - The default IPv4 address ranges for the VNet and the subnet are 10.0.0.0/16 and 10.0.0.0/24, respectively. The default IPv6 address ranges for the VNet and the subnet are ace:cab:deca::/48 and ace:cab:deca::/64, respectively. If you see different default values, you might have an existing subnet that overlaps with these ranges.

    :::image type="content" source="./media/ipv6-application-gateway-portal/ipv6-create-vnet-subnet.png" alt-text="Screenshot of create new application gateway virtual network configuration with dual-stack address ranges.":::
    
    > [!NOTE] 
    > The application gateway subnet can contain only application gateways. No other resources are allowed. 

    Select **OK** to close the **Create virtual network** window and save the new virtual network and subnet settings.

3. Select **Next: Frontends**.

### Frontends tab

1. On the **Frontends** tab, verify **Frontend IP address type** is set to **Public**.

   > [!IMPORTANT]
   > For a [private only Application Gateway](./application-gateway-private-deployment.md), you can configure private IPv6 frontend IPs, but you must also configure a private IPv4 address. In other words, a private-only Application Gateway requires both private IPv4 and private IPv6 addresses.

1. Select **Add new** for the **Public IP address**, enter a name for the public IP address, and select **OK**. For example, **myAGPublicIPAddress**. 

     :::image type="content" source="./media/ipv6-application-gateway-portal/ipv6-frontends.png" alt-text="Screenshot of create new application gateway Frontends tab with public IP address configuration.":::

    > [!NOTE]
    > IPv6 Application Gateway supports up to 4 frontend IP addresses: two IPv4 addresses (Public and Private) and two IPv6 addresses (Public and Private)


1. Select **Next: Backends**.

### Backends tab

The backend pool is used to route requests to the backend servers that serve the request. Backend pools can be composed of NICs, Virtual Machine Scale Sets, public IP addresses, internal IP addresses, fully qualified domain names (FQDN), and multitenant backends like Azure App Service. In this example, you create an empty backend pool with your application gateway and then add backend targets to the backend pool.

1. On the **Backends** tab, select **Add a backend pool**.

1. In the **Add a backend pool** pane, enter the following values to create an empty backend pool:

    - **Name**: Enter a name for the backend pool. For example, **myBackendPool**.
    - **Add backend pool without targets**: Select **Yes** to create a backend pool with no targets. Backend targets are added after creating the application gateway.

1. Select **Add** to save the backend pool configuration and return to the **Backends** tab.

     :::image type="content" source="./media/ipv6-application-gateway-portal/ipv6-backend.png" alt-text="Screenshot of create new application gateway Backends tab with backend pool configuration.":::

1. On the **Backends** tab, select **Next: Configuration**.

### Configuration tab

On the **Configuration** tab, the frontend and backend pool are connected with a routing rule.

1. Under **Routing rules**, select **Add a routing rule**.

1. In the **Add a routing rule** pane, enter the following values:

    - **Rule name**: Enter a name for the rule. For example, **myRoutingRule**.
    - **Priority**: Enter a value between 1 and 20000, where 1 represents highest priority and 20000 represents lowest. For example, enter a priority of **100**.

1. A routing rule requires a listener. On the **Listener** tab, enter the following values:

    - **Listener name**: Enter a name for the listener. For example, **myListener**.
    - **Frontend IP**: Select **Public IPv6**.
  
      Accept the default values for the other settings on the **Listener** tab and then select the **Backend targets** tab.

   :::image type="content" source="./media/ipv6-application-gateway-portal/ipv6-listener.png" alt-text="Screenshot of create new application gateway listener configuration with Public IPv6 selected.":::

1. On the **Backend targets** tab, select your backend pool for the **Backend target**. For example, **myBackendPool**.

1. For the **Backend setting**, select **Add new**. The backend setting determines the behavior of the routing rule. In the **Add backend setting** pane, enter a backend settings name. For example, **myBackendSetting**. 

1. Accept the default values for other settings and then select **Add**. 

     :::image type="content" source="./media/ipv6-application-gateway-portal/ipv6-backend-setting.png" alt-text="Screenshot of create new application gateway backend setting configuration.":::

1. In the **Add a routing rule** pane, select **Add** to save the routing rule and return to the **Configuration** tab.

     :::image type="content" source="./media/ipv6-application-gateway-portal/ipv6-routing-rule.png" alt-text="Screenshot of create new application gateway routing rule configuration.":::

1. Select **Next: Tags**, select **Next: Review + create**, and then select **Create**. Deployment of the application gateway takes a few minutes.

## Assign a DNS name to the frontend IPv6 address

A DNS name makes testing easier for the IPv6 application gateway. You can assign a public DNS name using your own domain and registrar, or you can create a name in azure.com. To assign a name in azure.com:

1. From the Azure portal Home page, search for **Public IP addresses**.
1. Select **MyAGPublicIPv6Address**.
1. Under **Settings**, select **Configuration**.
1. Under **DNS name label (optional)**, enter a name. For example, **myipv6appgw**.
1. Select **Save**.
1. Copy the FQDN to a text editor for access later. In the following example, the FQDN is **myipv6appgw.westcentralus.cloudapp.azure.com**.

     :::image type="content" source="./media/ipv6-application-gateway-portal/assign-dns.png" alt-text="Screenshot of assigning a DNS name to the public IPv6 address.":::

## Add a backend subnet

A backend IPv4 subnet is required for the backend targets. The backend subnet is IPv4-only.

1. On the portal Home page, search for Virtual Networks and select the **MyVNet** virtual network.
1. Next to **Address space**, select **10.0.0.0/16**.
1. Under **Settings**, select **Subnets**.
1. Select **+ Subnet** to add a new subnet.
1. Under **Name**, enter **MyBackendSubnet**.
1. The default address space is **10.0.1.0/24**. Select **Save** to accept this and all other default settings.

     :::image type="content" source="./media/ipv6-application-gateway-portal/backend-subnet.png" alt-text="Screenshot of creating a backend subnet.":::

## Add backend targets

Next, a backend target is added to test the application gateway:

1. One [VM is created](#create-a-virtual-machine): **myVM** and used as a backend target. You can also use existing virtual machines if they're available.
1. [IIS is installed](#install-iis-for-testing) on the virtual machine to verify that the application gateway was created successfully.
1. The backend server (VM) is [added to the backend pool](#add-backend-servers-to-backend-pool).

> [!NOTE]
> Only one virtual machine is deployed here as backend target because we are only testing connectivity. You can add multiple virtual machines if you also wish to test load balancing.

### Create a virtual machine

Application Gateway can route traffic to any type of virtual machine used in the backend pool. A Windows Server 2019 Datacenter virtual machine is used in this example.

1. On the Azure portal menu or from the **Home** page, select **Create a resource**.
1. Select **Windows Server 2019 Datacenter** in the **Popular** list. The **Create a virtual machine** page appears.
1. Enter the following values on the **Basics** tab:
    - **Resource group**: Select **myResourceGroupAG**.
    - **Virtual machine name**: Enter **myVM**.
    - **Region**: Select the same region where you created the application gateway.
    - **Username**: Enter a name for the administrator user name.
    - **Password**: Enter a password.
    - **Public inbound ports**: **None**.
1. Accept the other defaults and then select **Next: Disks**.  
1. Accept the **Disks** tab defaults and then select **Next: Networking**.
1. Next to **Virtual network**, verify that **myVNet** is selected. 
1. Next to **Subnet**, verify that **myBackendSubnet** is selected.
1. Next to **Public IP**, select **None**.
1. Select **Next: Management**, **Next: Monitoring**, and then next to **Boot diagnostics** select **Disable**.
1. Select **Review + create**.
1. On the **Review + create** tab, review the settings, correct any validation errors, and then select **Create**.
1. Wait for the virtual machine creation to complete before continuing.

### Install IIS for testing

In this example, you install IIS on the virtual machines to verify Azure created the application gateway successfully.

1. Open Azure PowerShell.

   Select **Cloud Shell** from the top navigation bar of the Azure portal and then select **PowerShell** from the drop-down list. 

1. Run the following command to install IIS on the virtual machine. Change the *Location* parameter if necessary: 

    ```azurepowershell
    Set-AzVMExtension `
      -ResourceGroupName myResourceGroupAG `
      -ExtensionName IIS `
      -VMName myVM `
      -Publisher Microsoft.Compute `
      -ExtensionType CustomScriptExtension `
      -TypeHandlerVersion 1.4 `
      -SettingString '{"commandToExecute":"powershell Add-WindowsFeature Web-Server; powershell Add-Content -Path \"C:\\inetpub\\wwwroot\\Default.htm\" -Value $($env:computername)"}' `
      -Location WestCentralUS
    ```

    See the following example:

    :::image type="content" source="./media/ipv6-application-gateway-portal/install-extension.png" alt-text="Screenshot of installing the IIS custom extension in Cloud Shell.":::

### Add backend servers to backend pool

1. On the Azure portal menu, select **Application gateways** or search for and select **Application gateways*. Then select **myAppGateway**.
1. Under **Settings**, select **Backend pools** and then select **myBackendPool**.
1. Under **Backend targets**, **Target type**, select **Virtual machine** from the drop-down list.
1. Under **Target**, select the **myVM** network interface from the drop-down list.

    :::image type="content" source="./media/ipv6-application-gateway-portal/ipv6-backend-pool.png" alt-text="Screenshot of adding a backend server to the backend pool.":::

1. Select **Save**.
1. Wait for the deployment to complete before proceeding to the next step. Deployment takes a few minutes.

## Test the application gateway

IIS isn't required to create the application gateway. It's installed here to verify that you're able to successfully connect to the IPv6 interface of the application gateway. 

Previously, we assigned the DNS name **myipv6appgw.westcentralus.cloudapp.azure.com** to the public IPv6 address of the application gateway. To test this connection:

1. Paste the DNS name into the address bar of your browser to connect to it.
1. Check the response. A valid response of **myVM** verifies that the application gateway was successfully created and can successfully connect with the backend.

   :::image type="content" source="./media/ipv6-application-gateway-portal/ipv6-test-connection.png" alt-text="Screenshot of testing the IPv6 connection to the application gateway.":::

    > [!IMPORTANT]
    > If the connection to the DNS name or IPv6 address fails, it might be because you can't browse IPv6 addresses from your device. To check if this is your problem, also test the IPv4 address of the application gateway. If the IPv4 address connects successfully, then it's likely you don't have a public IPv6 address assigned to your device. If this is the case, you can try testing the connection with a [dual-stack VM](../virtual-network/ip-services/create-vm-dual-stack-ipv6-portal.md).

## Clean up resources

When you no longer need the resources that you created with the application gateway, delete the resource group. When you delete the resource group, you also remove the application gateway and all the related resources.

To delete the resource group:

1. On the Azure portal menu, select **Resource groups** or search for and select **Resource groups**.
1. On the **Resource groups** page, search for **myResourceGroupAG** in the list, then select it.
1. On the **Resource group page**, select **Delete resource group**.
1. Enter **myResourceGroupAG** under **TYPE THE RESOURCE GROUP NAME** and then select **Delete**

## Next steps

- [What is Azure Application Gateway v2?](overview-v2.md)
