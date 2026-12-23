---
title: Install On-Premises Data Gateway
description: Learn when workflows in Azure Logic Apps need the on-premises data gateway, and install the gateway for managed connectors that access on-premises systems.
services: logic-apps
ms.suite: integration
ms.reviewer: mideboer, azla
ms.topic: how-to
ms.update-cycle: 1095-days
ms.date: 12/22/2026
#Customer intent: As an integration developer who works with Azure Logic Apps, I want to know whether my workflows need the on-premises data gateway, and if so, install and set up the gateway so that my workflows can use managed connectors to access data in on-premises systems.
---

# Install on-premises data gateway for workflows in Azure Logic Apps

[!INCLUDE [logic-apps-sku-consumption-standard](../../includes/logic-apps-sku-consumption-standard.md)]

> [!IMPORTANT]
>
> **Built-in connectors don't use the on-premises data gateway.** If you're building Standard workflows,
> including migrations from BizTalk Server, TIBCO, or MuleSoft, don't install the gateway by default.
> Use [built-in connectors](../connectors/built-in.md) first. These connectors run in the same process as
> the workflow runtime, connect directly to your systems, and don't incur per-call connector charges.
>
> Install the gateway only if you have a Consumption workflow, or if no built-in connector supports the
> operation or authentication that you need. For more information, see [Do you need the data gateway?](#gateway-required)

Some workflows need *managed* connectors that access on-premises data sources through an on-premises data gateway. The data gateway installation works as a bridge that provides quick data transfer and encryption between on-premises data sources and your workflows in Azure Logic Apps.

To set up this on-premises data gateway, you must complete the following tasks:

- Locally install the on-premises data gateway.
- Create an on-premises data gateway resource in Azure that links to the data gateway installation.

When you add a trigger or action to your workflow from a connector that requires the data gateway, you can select the data gateway resource to use with your connection.

This guide shows how to download, install, and set up your local on-premises data gateway so that you can later create the data gateway resource in the Azure portal. You can also learn more about [how the data gateway works](#how-the-gateway-works) later in this article. For more information about the gateway, see [What is an on-premises gateway](/data-integration/gateway/service-gateway-onprem)? To automate gateway installation and management tasks, see the [Data Gateway PowerShell cmdlets in the PowerShell gallery](https://www.powershellgallery.com/packages/DataGateway).

You can use the same gateway installation with other cloud services, such as Power Automate, Power BI, Power Apps, and Azure Analysis Services. For information about how to use the gateway with these services, see these articles:

* [Microsoft Power Automate on-premises data gateway](/power-automate/gateway-reference)
* [Microsoft Power BI on-premises data gateway](/power-bi/service-gateway-onprem)
* [Microsoft Power Apps on-premises data gateway](/powerapps/maker/canvas-apps/gateway-reference)
* [Azure Analysis Services on-premises data gateway](/analysis-services/azure-analysis-services/analysis-services-gateway)

<a name="gateway-required"></a>

## Do you need the data gateway?

The answer depends on your logic app type and the connector that you use:

- **Consumption workflows**: To connect to on-premises data sources, use [managed connectors that provide access through the on-premises data gateway](../connectors/managed.md#on-premises-connectors).

- **Standard workflows**: Use a [built-in connector](/azure/logic-apps/connectors/built-in/reference/) when one meets your requirements. Built-in connectors connect directly to your data source without the gateway. Use a managed connector with the gateway only when no built-in connector supports the operation or authentication that you need.

In the connector gallery, built-in connectors appear under **Built-in**, while managed connectors appear under **Shared**.

The following table shows the recommended starting point for Standard workflows that access common on-premises systems:

| On-premises system | Recommended connector for Standard workflows | Data gateway required? |
|--------------------|----------------------------------------------|------------------------|
| File System, IBM DB2, IBM MQ, SAP | Built-in connector for each system | No |
| SQL Server | **SQL Server** built-in connector. If you must use Windows authentication, use the managed connector. | No, unless you use the managed connector |
| Oracle Database | **Oracle Database** built-in connector (preview, actions only) or **JDBC** built-in connector (actions only) | No |
| Other relational databases, such as IBM Informix, MySQL, PostgreSQL, and Teradata | **JDBC** built-in connector (actions only), if a JDBC driver is available for your database. You must upload the driver to your logic app resource. | No, unless you use the managed connector |
| BizTalk Server, SharePoint Server | Managed connector | Yes |

For the complete list, which includes connectors for FTP, SFTP, RabbitMQ, and mainframe systems, see [Built-in connectors in Azure Logic Apps](../connectors/built-in.md).

### Network access for built-in connectors

Built-in connectors don't need the gateway, but your Standard logic app must have a network path to your on-premises system. Based on where you host your logic app, choose an option:

- **Hosted in Azure**: Set up [virtual network integration](secure-single-tenant-workflow-virtual-network-private-endpoint.md#set-up-outbound-traffic-using-virtual-network-integration) for your logic app. Connect the virtual network to your on-premises network by using [VPN Gateway](../vpn-gateway/vpn-gateway-about-vpngateways.md) or [ExpressRoute](../expressroute/expressroute-introduction.md).

- **Hosted on your own infrastructure**: Use [hybrid deployment](set-up-standard-workflows-hybrid-deployment-requirements.md) to run your workflows in an environment that can reach your on-premises system.

<a name="requirements"></a>

## Prerequisites

* An Azure account and subscription. If you don't have a subscription, create a [free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).

  * Your Azure account needs to use either a work account or school account with the format **`<username>@<organization>.com`**. You can't use Azure B2B (guest) accounts or personal Microsoft accounts, such as accounts with hotmail.com or outlook.com domains.

    > [!NOTE]
    >
    > If you signed up for a Microsoft 365 offering and didn't provide your work email address, 
    > your address might have the format **`username@domain.onmicrosoft.com`**. In this case, 
    > your account is stored in a Microsoft Entra tenant. In most cases, the user principal 
    > name (UPN) for your Azure account is the same as your email address.

    To use a [Visual Studio Standard subscription](https://visualstudio.microsoft.com/vs/pricing/) that's associated with a Microsoft account, follow these steps:

    1. [Create a Microsoft Entra tenant](/entra/identity-platform/quickstart-create-new-tenant), or use the default tenant.
    1. Add a user with a password to the tenant, and give that user access to your Azure subscription.
    1. Now you can sign in during gateway installation with this username and password.

  * Your Azure account must belong only to a single [Microsoft Entra tenant or directory](/entra/fundamentals/whatis). You have to use that account when you install and administer the gateway on your local computer.

  * When you install the gateway, you sign in with your Azure account, which links your gateway installation to your Azure account and only that account. You can't link the same gateway installation across multiple Azure accounts or Microsoft Entra tenants.

  * Later in the Azure portal, you must use the same Azure account to create an Azure gateway resource that's associated with your gateway installation. You can link only one gateway installation and one Azure gateway resource to each other. However, you can use your Azure account to set up different gateway installations that are each associated with an Azure gateway resource. Your logic app workflows can then use these gateway resources in triggers and actions that can access on-premises data sources.

* For local computer operating system and hardware requirements, see the [main guide for how to install the on-premises data gateway](/data-integration/gateway/service-gateway-install).

## Considerations

* Install the on-premises data gateway only on a local computer, not a domain controller. You don't have to install the gateway on the same computer as your data source. You need only one gateway for all your data sources, so you don't have to install the gateway for each data source.

* To minimize latency, install the gateway as close as possible to your data source, or on the same computer, assuming that you have permissions.

* Install the gateway on a local computer that's on a wired network, connected to the internet, always turned on, and doesn't go to sleep. Otherwise, the gateway can't run, and performance might suffer over a wireless network.

* If you plan to use Windows authentication, make sure that you install the gateway on a computer that's a member of the same Active Directory environment as your data sources.

* You can link your gateway installation only to a single Azure account.

* The region that you select for your gateway installation is the same location that you must select when you later create the Azure gateway resource for your logic app workflow. If you're registered for Power BI or Microsoft 365, the default region is the region for that service's tenant. Otherwise, the default region might be the Azure region that's closest to you. You can change the location during gateway installation or later.

  > [!IMPORTANT]
  >
  > During gateway setup, the **Change Region** command is unavailable if you signed in with your 
  > Azure Government account, which is associated with a Microsoft Entra tenant in the 
  > [Azure Government cloud](../azure-government/compare-azure-government-global-azure.md). 
  > The gateway automatically uses the same region as your user account's Microsoft Entra tenant.
  >
  > To continue using your Azure Government account, but set up the gateway to work in the global 
  > multitenant Azure Commercial cloud instead, first sign in during gateway installation with the 
  > **prod@microsoft.com** username. This solution forces the gateway to use the global multitenant 
  > Azure cloud, but still lets you continue using your Azure Government account.

* Your logic app resource and the Azure gateway resource, which you create after you install the gateway, can exist in different Azure resource groups and different Azure subscriptions. If the subscriptions differ, they must exist in the same Microsoft Entra tenant, and you must have administrator permissions on the gateway.

* To update your gateway installation, run the latest installer on the computer that has the gateway. You don't have to uninstall your current gateway first. If you have a gateway cluster, update one gateway member at a time. For more information, see [Update an on-premises data gateway](/data-integration/gateway/service-gateway-update).

  > [!IMPORTANT]
  >
  > Due to security changes in the Microsoft identity platform, interactive sign-in might fail on gateway
  > releases earlier than May 2026, except for patched builds of the January through April 2026 releases.
  > This problem can affect gateway installation, configuration, recovery, updates, and management. For more
  > information, see [Update your on-premises data gateway to avoid sign-in issues](/data-integration/gateway/service-gateway-update-signin).

  As a best practice, make sure that you're using a supported version. Microsoft releases a new update to the on-premises data gateway every month, and currently supports only the last six releases for the on-premises data gateway. If you experience issues with the version that you're using, try [upgrading to the latest version](https://aka.ms/on-premises-data-gateway-installer). Your issue might be resolved in the latest version.

* The gateway has two modes: standard mode and personal mode, which applies only to Power BI. You can't have more than one gateway running in the same mode on the same computer.

* Azure Logic Apps supports read and write operations through the gateway. However, these operations have [limits on their payload size](/data-integration/gateway/service-gateway-onprem#considerations-and-limitations).

<a name="install-gateway"></a>

## Install data gateway

1. [Download and run the gateway installer on a local computer](https://aka.ms/on-premises-data-gateway-installer).

1. Review the minimum requirements, keep the default installation path, accept the terms of use, and select **Install**.

   :::image type="content" source="./media/install-on-premises-data-gateway/review-and-accept-terms-of-use.png" alt-text="Screenshot shows gateway installer with a minimum requirements link, an installation path, and a checkbox that's highlighted for accepting terms.":::

1. If prompted, confirm that the installer can make changes to your computer.

   Installation might take a few minutes.

1. After the gateway installation finishes, provide the email address for your Azure account, and select **Sign in**.

   :::image type="content" source="./media/install-on-premises-data-gateway/sign-in-gateway-install.png" alt-text="Screenshot shows gateway installer with a message about successful installation, a box that contains an email address, and a button for Sign in.":::

1. When you're prompted to pick an account, select your Azure account.

1. Select **Register a new gateway on this computer** > **Next**.

   This step registers your gateway installation with the [gateway cloud service](#how-the-gateway-works).

   :::image type="content" source="./media/install-on-premises-data-gateway/register-gateway-local-computer.png" alt-text="Screenshot shows gateway installer with a message about registering the gateway and the selected option for Register a new gateway on this computer.":::

1. Provide the following information for your gateway installation:

   * A gateway name that's unique across your Microsoft Entra tenant
   * Whether to install additional gateways for [high-availability scenarios](#high-availability-support) by selecting **Add to an existing gateway cluster**.
   * A recovery key that has at least eight characters
   * Confirmation of the recovery key
   
   > [!IMPORTANT]
   >
   > Make sure to save your recovery key in a safe place. You need this key to move, 
   > recover, change ownership, or change the location for the gateway installation.

   :::image type="content" source="./media/install-on-premises-data-gateway/gateway-name-recovery-key.png" alt-text="Screenshot shows gateway installer with input boxes for the gateway name, a recovery key, and confirmation of the recovery key.":::

1. Review the region for the gateway cloud service and [Azure Relay](../azure-relay/relay-what-is-it.md) instance that your gateway installation uses. If you're registered for Power BI or Microsoft 365, the default region is the region for that service's tenant. Otherwise, the default region might be the Azure region that's closest to you.

   :::image type="content" source="./media/install-on-premises-data-gateway/confirm-gateway-region.png" alt-text="Screenshot of part of the gateway installer window. The gateway cloud service region is highlighted.":::

1. To accept the default region, select **Configure**. If the default region isn't the one that's closest to you, you can change the region.

   *Why change the region for your gateway installation?*

   For example, to reduce latency, you might change your gateway's region to the same region as your logic app resource and workflow. Or, you might select the region that's closest to your on-premises data source. Your *gateway resource in Azure* and your logic app workflow can have different locations.

   > [!IMPORTANT]
   >
   > Changing the gateway region restricts the regions where you can use the gateway. If you also want to
   > use this gateway with Power BI, keep the default region. Power BI can use the gateway only in your
   > tenant's default region.

   1. Next to the current region, select **Change Region**.

      :::image type="content" source="./media/install-on-premises-data-gateway/change-gateway-service-region.png" alt-text="Screenshot shows partial gateway installer. Next to the gateway cloud service region, the Change Region option is highlighted.":::

   1. On the next page, open the **Select Region** list, select the region you want, and select **Done**.

      :::image type="content" source="./media/install-on-premises-data-gateway/select-region-gateway-install.png" alt-text="Screenshot shows partial gateway installer with open list named Select Region.":::

1. In the final confirmation window, review the data gateway information. When you're ready, select **Close**.

   This example uses the same account for Azure Logic Apps, Power BI, Power Apps, and Power Automate, so that the gateway is available for all these services.

   :::image type="content" source="./media/install-on-premises-data-gateway/finished-gateway-default-location.png" alt-text="Screenshot shows gateway installer with Close button and green check marks for Power Apps, Power Automate, and Power BI.":::

1. Now [create the Azure resource for your gateway installation](connect-on-premises-data-sources.md).

<a name="communication-settings"></a>

## Check or adjust communication settings

The on-premises data gateway uses [Azure Relay](../azure-relay/relay-what-is-it.md) to connect to the cloud and to set up outbound connections to the gateway's Azure region. If your work environment requires a proxy or firewall to access the internet, this requirement might stop the on-premises data gateway from connecting to the gateway cloud service and Azure Relay. You can adjust the gateway's communication settings.

An example scenario is where you use custom connectors that access on-premises resources by using the on-premises data gateway resource in Azure. If you also have a firewall that limits traffic to specific IP addresses, you must set up the gateway installation to allow access for the corresponding managed connector [outbound IP addresses](logic-apps-limits-and-config.md#outbound). *All* logic app workflows in the same region use the same IP address ranges.

For more information, see the following documentation:

* [Adjust communication settings for the on-premises data gateway](/data-integration/gateway/service-gateway-communication)
* [Configure proxy settings for the on-premises data gateway](/data-integration/gateway/service-gateway-proxy)

<a name="high-availability"></a>

## High availability support

To avoid single points of failure for on-premises data access, you can have multiple gateway installations (standard mode only) with each on a different computer, and set them up as a cluster or group. That way, if the primary gateway is unavailable, data requests are routed to the second gateway, and so on. Because you can install only one standard gateway on a computer, you must install each additional gateway that's in the cluster on a different computer. All the connectors that work with the on-premises data gateway support high availability.

* You must already have at least one gateway installation with the same Azure account as the primary gateway. You also need the recovery key for that installation.

* Your primary gateway must be running the gateway update from November 2017 or later.

* A cluster can have up to 10 gateway members. Ensure that all members run the same gateway version. Different versions might cause unexpected failures.

To install another gateway after you set up your primary gateway:

1. In the gateway installer, select **Add to an existing gateway cluster**.

1. In the **Available gateway clusters** list, select the first gateway that you installed.

1. Enter the recovery key for that gateway.

1. Select **Configure**.

For more information, see [High availability clusters for on-premises data gateway](/data-integration/gateway/service-gateway-install#add-another-gateway-to-create-a-cluster).

<a name="update-gateway-installation"></a>

## Change location, migrate, restore, or take over existing gateway

If you must change your gateway's location, move your gateway installation to a new computer, recover a damaged gateway, or take ownership for an existing gateway, you must have the recovery key that you used during gateway installation.

> [!NOTE]
>
> Before you restore the gateway on the computer that has the original gateway installation, you must 
> first uninstall the gateway on that computer. This action disconnects the original gateway. If you 
> remove or delete a gateway cluster for any cloud service, you can't restore that cluster.

1. Run the gateway installer on the computer where you want to migrate, restore, or take over the gateway.

1. When the installer prompts you, sign in with the same Azure account that you used to install the gateway.

1. Select **Migrate, restore, or takeover an existing gateway** > **Next**.

   :::image type="content" source="./media/install-on-premises-data-gateway/migrate-recover-take-over-gateway.png" alt-text="Screenshot shows gateway installer with the selected option for Migrate, restore, or takeover an existing gateway.":::

1. Select from the available clusters and gateways, and enter the recovery key for the selected gateway.

   :::image type="content" source="./media/install-on-premises-data-gateway/select-existing-gateway.png" alt-text="Screenshot shows gateway installer with values specified for Available gateway clusters, Available gateways, and Recovery key.":::

1. To change the region, select **Change Region**, and then select the new region.

1. When you're ready, select **Configure**.

## Tenant-level administration

Microsoft Entra Global Administrators and Fabric Administrators can view and manage all the on-premises data gateways in a tenant by following these steps:

1. Sign in to the [Power Platform admin center](https://admin.powerplatform.microsoft.com).

1. In the navigation pane, select **Manage**. In the **Manage** pane, under **Data**, select **Data (preview)**.

1. In the upper-right corner of the page, turn on **Tenant administration**.

For more information, see [View and manage on-premises data gateways](/power-platform/admin/onpremises-data-gateway-management).

<a name="restart-gateway"></a>

## Restart gateway

The gateway installation on your local computer runs as a Windows service named **On-premises data gateway service**. By default, this service uses the **NT SERVICE\PBIEgwService** account for its **Log On As** credentials. This account has **Log on as a service** permissions.

> [!NOTE]
>
> Your Windows service account differs from the account that's used for connecting to on-premises 
> data sources and from the Azure account that you use when you sign in to cloud services.

Like any other Windows service, you can start and stop a gateway in various ways. For more information, see [Restart an on-premises data gateway](/data-integration/gateway/service-gateway-restart).

<a name="gateway-cloud-service"></a>

## How the gateway works

Other developers in your organization can access on-premises data if they already have authorized access. However, before these developers can use managed connectors to connect to your on-premises data source, you must install and set up an on-premises data gateway. Usually, an admin is the person who installs and sets up a gateway. These actions might require **Server Administrator** permissions or special knowledge about your on-premises servers.

The gateway helps facilitate faster and more secure behind-the-scenes communication. This communication flows between a user in the cloud, the gateway cloud service, and your on-premises data source. The gateway cloud service encrypts and stores your data source credentials and gateway details. The service also routes queries and their results between the user, the gateway, and your on-premises data source.

The gateway works with firewalls and uses only outbound connections. All traffic originates as secured outbound traffic from the gateway agent. The gateway sends the data from on-premises sources on encrypted channels through [Azure Relay](../azure-relay/relay-what-is-it.md). Azure Relay creates a channel between the gateway and the calling service, but doesn't store any data. All data that travels through the gateway is encrypted.

:::image type="content" source="./media/install-on-premises-data-gateway/how-on-premises-data-gateway-works-flow-diagram.png" alt-text="Architecture diagram shows an on-premises data gateway and data flow between cloud services and on-premises data sources." border="false":::

> [!NOTE]
>
> Depending on the cloud service, you might have to set up a data source for the gateway.

These steps describe what happens when you interact with an element that's connected to an on-premises data source:

1. The cloud service creates a query, along with the encrypted credentials for the data source. The service then sends the query and credentials to the gateway queue for processing.

1. The gateway cloud service analyzes the query and pushes the request to Azure Relay.

1. Azure Relay sends the pending requests to the gateway when the gateway periodically polls for them.

1. The gateway gets the query, decrypts the credentials, and connects to one or more data sources with those credentials.

1. The gateway sends the query to the data source for running.

1. The results are sent from the data source back to the gateway, and then to the gateway cloud service. The gateway cloud service then uses the results.

### Authentication to on-premises data sources

A stored credential is used to connect from the gateway to on-premises data sources. Regardless of the user, the gateway uses the stored credential to connect. There might be authentication exceptions for specific services, such as DirectQuery and LiveConnect for Analysis Services in Power BI.

<a name='azure-ad'></a>

### Microsoft Entra ID

Microsoft cloud services use [Microsoft Entra ID](/entra/fundamentals/whatis) to authenticate users. A Microsoft Entra tenant contains usernames and security groups. Typically, the email address that you use for sign-in is the same as the UPN for your account.

### What is my UPN?

If you're not a domain admin, you might not know your UPN. To find the UPN for your account, run the `whoami /upn` command from your workstation. Although the result looks like an email address, the result is the UPN for your local domain account.

<a name='synchronize-an-on-premises-active-directory-with-azure-ad'></a>

### Synchronize an on-premises Active Directory with Microsoft Entra ID

You must use the same UPN for your on-premises Active Directory accounts and Microsoft Entra accounts. So, make sure that the UPN for each on-premises Active Directory account matches your Microsoft Entra account UPN. The cloud services know only about accounts within Microsoft Entra ID. So, you don't have to add an account to your on-premises Active Directory. If an account doesn't exist in Microsoft Entra ID, you can't use that account.

Here are ways that you can match your on-premises Active Directory accounts with Microsoft Entra ID.

* Add accounts manually to Microsoft Entra ID.

  Create an account in the Azure portal or in the Microsoft 365 admin center. Make sure that the account name matches the UPN for the on-premises Active Directory account.

* Synchronize local accounts to your Microsoft Entra tenant by using the Microsoft Entra Connect tool.

  The Microsoft Entra Connect tool provides options for directory synchronization and authentication setup. These options include password hash sync, pass-through authentication, and federation. If you're not a tenant admin or a local domain admin, contact your IT admin to get Microsoft Entra Connect set up. Microsoft Entra Connect ensures that your Microsoft Entra UPN matches your local Active Directory UPN. This matching helps if you're using Analysis Services live connections with Power BI or single sign-on (SSO) capabilities.

  > [!NOTE]
  >
  > Synchronizing accounts with the Microsoft Entra Connect tool creates new accounts in your Microsoft Entra tenant.

<a name="faq"></a>

## FAQ and troubleshooting

* [On-premises data gateway FAQ](/data-integration/gateway/service-gateway-onprem-faq)
* [Troubleshoot the on-premises data gateway](/data-integration/gateway/service-gateway-tshoot)
* [Monitor and optimize gateway performance](/data-integration/gateway/service-gateway-performance)

## Next steps

* [Connect to on-premises data from logic app workflows](connect-on-premises-data-sources.md)
* [Enterprise integration features](logic-apps-enterprise-integration-overview.md)
* [Managed connectors for Azure Logic Apps](../connectors/managed.md)
* [Built-in connectors for Azure Logic Apps](../connectors/built-in.md)
