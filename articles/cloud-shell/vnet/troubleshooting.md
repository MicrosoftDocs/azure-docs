---
description: >
  This article provides instructions for troubleshooting a private virtual network deployment of
  Azure Cloud Shell.
ms.contributor: mbifeld
ms.date: 12/17/2026
ms.topic: troubleshooting
title: Troubleshoot Azure Cloud Shell in a private virtual network
---
# Troubleshoot Azure Cloud Shell in a private virtual network

This article provides instructions for troubleshooting a private virtual network deployment of Azure
Cloud Shell. For best results, and to be supportable, following the deployment instructions in the
[Deploy Azure Cloud Shell in a virtual network using quickstart templates][03] article.

## Verify you have the correct permissions

### Verify subnet access

To connect to Cloud Shell in an existing virtual network, you need read access to the Cloud Shell
container subnet. Without this access, you might see the following error:

> `UserSubnetAuthorizationFailed`: The current user does not have permission to read the specified
> Cloud Shell subnet.

Ask your administrator to assign you the **Reader** role on the Cloud Shell container subnet,
then try connecting again. This role includes the `Microsoft.Network/virtualNetworks/subnets/read`
permission.

### Verify deployment permissions

To deploy Azure Cloud Shell in a virtual network, you must have the **Owner** role assignment on
the subscription. To view and assign roles, see [List owners of a subscription][01].

Unless otherwise noted, all the troubleshooting steps start in **Subscriptions** section of the
Azure portal.

1. Sign in to the [Azure portal][02].
1. On the Azure portal menu, search for **Subscriptions**. Select it from the available options.
1. Select the subscription you want to view.

## Verify resource provider registrations

Azure Cloud Shell needs access to certain Azure resources. That access is made available through
resource providers. The following resource providers must be registered in your subscription:

- **Microsoft.CloudShell**
- **Microsoft.ContainerInstance**
- **Microsoft.Relay**

To see all resource providers, and the registration status for your subscription:

1. Go to the **Settings** section of left menu of your subscription page.
1. Select **Resource providers**.
1. In the search box, enter `cloudshell` to search for the resource provider.
1. Select the **Microsoft.CloudShell** resource provider register from the provider list.
1. Select **Register** to change the status from **unregistered** to **Registered**.
1. Repeat the previous steps for the **Microsoft.ContainerInstance** and **Microsoft.Relay**
   resource providers.

   [![Screenshot of selecting resource providers in the Azure portal.][ss01a]][ss01x]

## Verify Azure Container Instance Service role assignments

The **Azure Container Instance Service** service principal needs the `Network Contributor` role on
the virtual network's container subnet, and the `Contributor` role on the **Relay** namespace.

### Verify virtual network permissions

Verify the permissions by using the following steps:

1. Go to the **Settings** section of left menu of your subscription page.
1. Select **Resource groups**.
1. Select the resource group you provided in the prerequisites for the deployment.
1. Select the virtual network used by your Cloud Shell deployment.
1. On the virtual network page, select **Access control (IAM)** in the left menu.
1. Then select **Role assignments** from the top menu bar.
1. In the search box, enter `container`.
1. Verify that **Azure Container Instance Service** has the `Network Contributor` role at
   **This resource** scope or an inherited scope that applies to the container subnet.

If you scope the role assignment to only the container subnet, it doesn't appear in the Azure portal.
Use Azure CLI or Azure PowerShell to verify the assignment at the subnet scope instead.

If the role is missing, follow [Assign the necessary role][04] to add it. Creating the assignment
requires `Microsoft.Authorization/roleAssignments/write` access on the virtual network or subnet.
The `Owner`, `User Access Administrator`, and `Role Based Access Control Administrator` roles
include this permission.

Also verify that the container subnet is delegated to
`Microsoft.ContainerInstance/containerGroups`. For instructions, see
[Add or remove subnet delegation][05].

### Verify Relay permissions

1. Return to the resource group and select the relay namespace resource with the type of `Relay`.
   The name should be the name of the relay namespace you provided in the deployment template.
1. On relay page, select **Access control (IAM)**, then select **Role assignments** from the top
   menu bar.
1. In the search box, enter `container`.
1. Verify that **Azure Container Instance Service** has the `Contributor` role.

   [![Screenshot showing the network relay role assignments.][ss04a]][ss04x]

## When all else fails, redeploy Cloud Shell for a private virtual network

Before you redeploy Cloud Shell, you must delete the existing deployment. In the prerequisites for
the deployment, you provided a resource group and a virtual network. If you created these resources
specifically for this deployment, then it should be safe to delete them. If you used existing
resources, then you shouldn't delete them.

The following list provides a description of the resources created by the deployment:

- A **Private endpoint** resource named `cloudshellRelayEndpoint`.
- A **Network Interface** resource named `cloudshellRelayEndpoint.nic.<UUID>` where `<UUID>` is a
  unique identifier added to the name.
- A **Virtual Network** resource that you provided from the prerequisites.
- A **Private DNS zone** named `privatelink.servicebus.windows.net`.
- A **Network security group** resource with the name you provided in the deployment template.
- A **microsoft.network/privatednszones/virtualnetworklinks** resource with a name starting the name
  of the relay namespace you provided in the deployment template.
- A **Relay** resource with the name of the relay namespace you provided in the deployment template.
- A **Storage account** resource with the name you provided in the deployment template.

Older deployments might also contain a **microsoft.network/networkprofiles** resource named
`aci-networkProfile-<location>`, where `<location>` is the location of the resource group. Network
profiles are no longer required for Cloud Shell in a virtual network.

After you remove the resources, you can redeploy Cloud Shell by following the steps in the
[Deploy Azure Cloud Shell in a virtual network using quickstart templates][03] article.

You can find these resources by viewing the resource group in the Azure portal.

[![Screenshot of resources created by the deployment.][ss02a]][ss02x]

## Open a support ticket

If you want to open a support ticket, you can do so from the Azure portal. Be sure to capture any
error messages, including the **Correlation Id** and **Activity Id** values. Don't change any
settings or delete any resources until instructed to by a support technician.

Follow these steps to open a support ticket:

1. Select the **Support & Troubleshooting** icon on the top navigation bar in the Azure portal.
1. From the **Support & Troubleshooting** pane, select **Help + support**.
1. Select **Create a support request** at the top of the center pane.
1. Follow the instructions to create a support ticket.

   [![Screenshot of creating a support ticket in the Azure portal.][ss05a]][ss05x]

<!-- link references -->
[01]: /azure/role-based-access-control/role-assignments-list-portal#list-owners-of-a-subscription
[02]: https://portal.azure.com/
[03]: deployment.md
[04]: migrate-container-permissions.md#how-to-assign-the-necessary-role
[05]: /azure/virtual-network/manage-subnet-delegation#delegate-a-subnet-to-an-azure-service

[ss01a]: media/troubleshooting/resource-provider.png
[ss01x]: media/troubleshooting/resource-provider.png#lightbox
[ss02a]: media/troubleshooting/show-resource-group.png
[ss02x]: media/troubleshooting/show-resource-group.png#lightbox
[ss04a]: media/troubleshooting/relay-namespace-role.png
[ss04x]: media/troubleshooting/relay-namespace-role.png#lightbox
[ss05a]: media/troubleshooting/create-support-ticket.png
[ss05x]: media/troubleshooting/create-support-ticket.png#lightbox
