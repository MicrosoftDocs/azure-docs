---
title: Connect to On-Premises Data Sources
description: Access on-premises data sources from workflows in Azure Logic Apps by creating an on-premises data gateway resource in the Azure portal.
services: logic-apps
ms.suite: integration
ms.reviewers: estfan, mideboer, azla
ms.topic: how-to
ms.update-cycle: 1095-days
ms.date: 12/22/2026
ms.custom: sfi-image-nochange
#Customer intent: As an integration developer who works with Azure Logic Apps, I want my workflow to use connectors that access on-premises data sources by creating a data gateway resource in the Azure portal.
---

# Connect to on-premises data sources from Azure Logic Apps

[!INCLUDE [logic-apps-sku-consumption-standard](../../includes/logic-apps-sku-consumption-standard.md)]

> [!IMPORTANT]
>
> **Built-in connectors don't use the on-premises data gateway.** If you're building Standard workflows,
> including migrations from BizTalk Server, TIBCO, or MuleSoft, use [built-in connectors](../connectors/built-in.md)
> first. You need the gateway only if you have a Consumption workflow, or if no built-in connector supports the
> operation or authentication that you need. For more information, see
> [Do you need the data gateway?](install-on-premises-data-gateway-workflows.md#gateway-required)

Some workflows need *managed* connectors that access on-premises data sources through an on-premises data gateway. To set up this on-premises data gateway, complete the following tasks:

- Install the on-premises data gateway on a local computer.

- Create an on-premises data gateway resource in Azure for the local data gateway.

When you add a trigger or action to your workflow from a connector that requires the data gateway, you can select the data gateway resource to use with your connection.

- In Consumption logic app workflows, connectors access on-premises data sources through the on-premises data gateway. For the available connectors, see [On-premises connectors](../connectors/managed.md#on-premises-connectors). If you expose your on-premises system through an API in Azure API Management, you can also [call that API from your workflow](set-up-security-permissions.md#secure-outbound-requests).

- In Standard logic app workflows, you can directly access on-premises data sources and resources in Azure virtual networks by using [built-in service provider connectors](/azure/logic-apps/connectors/built-in/reference/), which don't require the on-premises data gateway. Instead, you provide information that authenticates your identity and authorizes access to your data source. Your logic app must also have network access to your data source. Use a managed connector with the on-premises data gateway only if no built-in connector meets your requirements.

This guide shows how to create the Azure data gateway resource after you [install the on-premises gateway on your local computer](install-on-premises-data-gateway-workflows.md).

For more information, see the following documentation:

* [Connectors that can access on-premises data sources](../connectors/managed.md#on-premises-connectors)
* [How the gateway works](install-on-premises-data-gateway-workflows.md#gateway-cloud-service)

For information about how to use a gateway with other services, see the following documentation:

* [Microsoft Power Automate on-premises data gateway](/power-automate/gateway-reference)
* [Microsoft Power BI on-premises data gateway](/power-bi/service-gateway-onprem)
* [Microsoft Power Apps on-premises data gateway](/powerapps/maker/canvas-apps/gateway-reference)
* [Azure Analysis Services on-premises data gateway](/analysis-services/azure-analysis-services/analysis-services-gateway)

<a name="supported-connections"></a>

## Supported data sources

In Azure Logic Apps, the on-premises data gateway supports [on-premises connectors](../connectors/managed.md#on-premises-connectors) for the following data sources. For Standard workflows, check the built-in alternative first, which doesn't need the gateway.

| Managed connector (uses the gateway) | Built-in alternative for Standard workflows (no gateway) |
|--------------------------------------|----------------------------------------------------------|
| [BizTalk Server](/connectors/biztalk) | None |
| [File System](/connectors/filesystem) | [File System](/azure/logic-apps/connectors/built-in/reference/filesystem/) |
| [HTTP with Microsoft Entra ID](/connectors/webcontents) | [HTTP](../connectors/connectors-native-http.md) ** |
| [IBM DB2](/connectors/db2) | [DB2](/azure/logic-apps/connectors/built-in/reference/db2/) |
| [IBM Informix](/connectors/informix) (preview) | [JDBC](/azure/logic-apps/connectors/built-in/reference/jdbc/) * |
| [IBM MQ](/connectors/mq) (deprecated and unavailable starting August 2026) | [MQ](/azure/logic-apps/connectors/built-in/reference/mq/) |
| [MySQL](/connectors/mysql) | [JDBC](/azure/logic-apps/connectors/built-in/reference/jdbc/) * |
| [Oracle Database](/connectors/oracle) | [Oracle Database (preview)](../connectors/connectors-create-api-oracledatabase.md) or [JDBC](/azure/logic-apps/connectors/built-in/reference/jdbc/) * |
| [PostgreSQL](/connectors/postgresql) | [JDBC](/azure/logic-apps/connectors/built-in/reference/jdbc/) * |
| [SAP](/connectors/sap) | [SAP](/azure/logic-apps/connectors/built-in/reference/sap/) |
| [SharePoint Server](/connectors/sharepointonline) | None |
| [SQL Server](/connectors/sql) | [SQL Server](/azure/logic-apps/connectors/built-in/reference/sql/) |
| [Teradata](/connectors/teradata) | [JDBC](/azure/logic-apps/connectors/built-in/reference/jdbc/) * |

\* The JDBC built-in connector provides only actions, not triggers, and requires that you upload a JDBC driver for your database.

\*\* The HTTP built-in connector isn't a direct replacement. The managed connector calls services on behalf of a signed-in user. Before you switch, check that the HTTP built-in connector supports the authentication that your service requires.

Built-in and managed connectors can differ in their operations and authentication types. Before you choose, [compare built-in and managed connectors](../connectors/built-in.md#choose-between-built-in-and-managed-connectors).

You can also create [custom connectors](custom-connector-overview.md) that connect to data sources over HTTP or HTTPS by using REST or SOAP. Although a gateway itself doesn't incur extra costs, the [Azure Logic Apps pricing model](logic-apps-pricing.md) applies to connectors and other Azure Logic Apps operations.

## Limitations

Azure Logic Apps supports read and write operations through the data gateway, but these operations have [limits on their payload size](/data-integration/gateway/service-gateway-onprem#considerations-and-limitations).

## Prerequisites

* You already [installed an on-premises data gateway on a local computer](install-on-premises-data-gateway-workflows.md). This data gateway installation must exist before you can create a data gateway resource that links to this installation. You can install only one standard mode data gateway per local computer.

* Some managed connectors require that you install a database client or provider on the computer that has the data gateway installation. For the supported versions and installation steps, see the reference page for your connector:

  | Connector | Required client or provider |
  |-----------|-----------------------------|
  | [MySQL](/connectors/mysql) | MySQL Connector/NET |
  | [Oracle Database](/connectors/oracle) | Oracle Data Access Client (ODAC) |
  | [PostgreSQL](/connectors/postgresql) | Npgsql ADO.NET provider |
  | [Teradata](/connectors/teradata) | .NET Data Provider for Teradata |

* You have the [same Azure account](install-on-premises-data-gateway-workflows.md#requirements) that you used for your gateway installation. This Azure account must belong only to a single [Microsoft Entra tenant or directory](/entra/fundamentals/whatis). You have to use the same Azure account to create your gateway resource in Azure because only the gateway administrator can create the gateway resource in Azure. Service principals currently aren't supported.

  * When you create a data gateway resource in Azure, you select a data gateway installation to link with your gateway resource and only that gateway resource. Each gateway resource can link to only one gateway installation. You can't select a gateway installation that's already associated with another gateway resource.

  * Your logic app resource and gateway resource don't have to exist in the same Azure subscription. In triggers and actions where you use the gateway resource, you can select a different Azure subscription that has a gateway resource, but only if that subscription exists in the same Microsoft Entra tenant or directory as your logic app resource. You also have to have administrator permissions on the gateway, which another administrator can set up for you. For more information, see [Data Gateway: Automation using PowerShell - Part 1](https://community.fabric.microsoft.com/t5/Power-BI-Community-Blog/Data-Gateway-Automation-using-PowerShell-Part-1/ba-p/1117330) and [PowerShell: Data Gateway - Add-DataGatewayClusterUser](/powershell/module/datagateway/add-datagatewayclusteruser).

    > [!NOTE]
    > You can link a data gateway installation to only one data gateway resource, which exists in a single Azure subscription.
    > You can't link the same installation to more gateway resources in other subscriptions.
    > To submit product feedback, see [Microsoft Azure Feedback Forum](https://feedback.azure.com/d365community/forum/79b1327d-d925-ec11-b6e6-000d3a4f06a4).

<a name="create-gateway-resource"></a>

## Create Azure gateway resource

After you install the data gateway on a local computer, create the Azure resource for your data gateway.

1. Sign in to the [Azure portal](https://portal.azure.com) with the same Azure account that you used to install the gateway.

1. In the Azure portal search box, enter **on-premises data gateway**, and then select **On-premises data gateways**.

   :::image type="content" source="./media/connect-on-premises-data-sources/search-for-on-premises-data-gateway.png" alt-text="Screenshot shows Azure portal search box with the words, on-premises data gateway. The results list shows the selected option, On-premises data gateways.":::

1. Under **On-premises data gateways**, select **Create**.

   :::image type="content" source="./media/connect-on-premises-data-sources/add-azure-data-gateway-resource.png" alt-text="Screenshot shows the page for On-premises data gateways with the selected option for Create.":::

1. Under **Create a gateway**, provide the following information for your gateway resource. When you're done, select **Review + create**.

   | Property | Description |
   |----------|-------------|
   | **Subscription** | Select the Azure subscription for the Azure account that you used for the gateway installation. The default subscription is based on the Azure account that you used to sign in. |
   | **Resource group** | Select the [Azure resource group](../azure-resource-manager/management/overview.md) that you want to use. |
   | **Name** | Enter a name for your gateway resource that contains only letters, numbers, hyphens (`-`), underscores (`_`), parentheses (`(`, `)`), or periods (`.`). |
   | **Region** | Select the same region or location that you selected for the gateway cloud service during [gateway installation](install-on-premises-data-gateway-workflows.md). Otherwise, your gateway installation doesn't appear in the **Installation Name** list. Your logic app resource location can differ from your gateway resource location. |
   | **Installation Name** | Select a gateway installation, which appears in the list only when these conditions are met: <p><p>- The gateway installation uses the same region as the gateway resource that you want to create. <br>- The gateway installation isn't linked to another Azure gateway resource. <br>- The gateway installation is linked to the same Azure account that you're using to create the gateway resource. <br>- Your Azure account belongs to a single [Microsoft Entra tenant or directory](/entra/fundamentals/whatis) and is the same account that you used for the gateway installation. <p><p>For more information, see [Frequently asked questions](#frequently-asked-questions). |

   The following example shows a gateway installation that's in the same region as your gateway resource and is linked to the same Azure account:

   :::image type="content" source="./media/connect-on-premises-data-sources/on-premises-data-gateway-create-connection.png" alt-text="Screenshot shows the page for Create a gateway. The Name, Region, and other boxes contain values. The button, Review + create, appears selected.":::

1. On the validation page that appears, confirm all the information that you provided, and select **Create**.

<a name="connect-logic-app-gateway"></a>

## Connect to on-premises data

After you create your gateway resource and associate your Azure subscription with this resource, you can create a connection between your logic app workflow and your on-premises data source by using the gateway.

1. In the Azure portal, create or open your logic app workflow in the designer.

1. Add a trigger or action from a connector that supports on-premises connections through the data gateway.

   > [!NOTE]
   >
   > In Consumption logic app workflows, if a connector has a [managed version](../connectors/managed.md#on-premises-connectors) 
   > and a [built-in version](../connectors/built-in.md), use the managed version, which includes the gateway selection capability. 
   > In Standard logic app workflows, built-in connectors that connect to on-premises data sources don't need to use the gateway.

1. For the trigger or action, provide the following information:

   1. If an option exists to connect through an on-premises data gateway, select that option.
   1. Under **Gateway**, from the **Subscription** list, select the Azure subscription that has your gateway resource.

      Your logic app resource and gateway resource don't have to exist in the same Azure subscription. You can select from other Azure subscriptions that each have a gateway resource, but only if:

      * These subscriptions exist in the same Microsoft Entra tenant or directory as your logic app resource.
      * You have administrator permissions on the gateway, which another administrator can set up for you.
     
      For more information, see [Data Gateway: Automation using PowerShell - Part 1](https://community.fabric.microsoft.com/t5/Power-BI-Community-Blog/Data-Gateway-Automation-using-PowerShell-Part-1/ba-p/1117330) and [PowerShell: Data Gateway - Add-DataGatewayClusterUser](/powershell/module/datagateway/add-datagatewayclusteruser).
  
   1. From the **Connection Gateway** list, select the gateway resource that you want to use. This list shows the available gateway resources in your selected subscription. Each gateway resource is linked to a single gateway installation.

      > [!NOTE]
      >
      > The **Connection Gateway** list includes gateway resources in other regions because 
      > your logic app resource's location can differ from your gateway resource's location. 

   1. Provide a unique connection name and other required information, which depends on the connection that you want to create.

      A unique connection name helps you easily find your connection later, especially if you create multiple connections. If applicable, also include the qualified domain for your username.

      The following example for a Consumption workflow shows sample information for a SQL Server connection:
 
      :::image type="content" source="./media/connect-on-premises-data-sources/logic-app-gateway-connection.png" alt-text="Screenshot shows SQL Server managed connector with values in the Connection Name, Authentication Type, and other parameter boxes.":::

1. When you're done, select **Create**.

Your gateway connection is now ready for your logic app workflow to use.

## Edit connection

To update the settings for a connection that uses the on-premises data gateway, you can edit your connection.

### [Consumption](#tab/consumption)

1. To find all the API connections for your Consumption logic app resource, on your logic app menu, under **Development Tools**, select **API connections**.
 
   :::image type="content" source="./media/connect-on-premises-data-sources/logic-app-api-connections.png" alt-text="Screenshot shows Azure portal, Consumption logic app resource, and resource menu. On resource menu, under Development Tools, API connections is selected.":::

1. Select the connection that you want to edit. On the connection pane, go to the connection menu, under **General**, select **Edit API connection**.

1. Make the changes that you want.

   > [!TIP]
   >
   > If your updates don't take effect, try 
   > [stopping and restarting the gateway Windows service](install-on-premises-data-gateway-workflows.md#restart-gateway)
   > for your gateway installation.

To find all API connections associated with your Azure subscription, use one of the following options:

* In the Azure portal search box, enter **api connections**, and select **API Connections**.
* From the Azure portal menu, select **All resources**. Set the **Type** filter to **API Connection**.

### [Standard](#tab/standard)

1. To find all the API connections for your Standard logic app resource, on your logic app menu, under **Workflows**, select **Connections**.

1. On the **Connections** page, select **API Connections**.

1. On the **API Connections** tab, select the connection that you want to edit.

1. On the connection page, go to the connection menu, under **General**, select **Edit API connection**.

---

<a name="change-delete-gateway-resource"></a>

## Delete gateway resource

To create a different gateway resource, link your gateway installation to a different gateway resource, or remove the gateway resource, you can delete the gateway resource without affecting the gateway installation.

1. In the Azure portal, open your gateway resource.

1. On the gateway resource toolbar, select **Delete**.

   :::image type="content" source="./media/connect-on-premises-data-sources/delete-on-premises-data-gateway.png" alt-text="Screenshot shows on-premises data gateway resource in the Azure portal. On the toolbar, Delete is selected.":::

<a name="faq"></a>

## Frequently asked questions

**Q**: Why doesn't my gateway installation appear when I create my gateway resource in Azure? <br/>
**A**: This issue can happen for these reasons:

* Your Azure account isn't the same account that you used for the gateway installation on your local computer. Check that you signed in to the Azure portal with the same identity that you used for the gateway installation. Only the gateway administrator can create the gateway resource in Azure. Service principals currently aren't supported.

* Your Azure account doesn't belong to only a single [Microsoft Entra tenant or directory](/entra/fundamentals/whatis). Check that you're using the same Microsoft Entra tenant or directory that you used during gateway installation.

* Your gateway resource and gateway installation don't exist in the same region. Make sure that your gateway installation uses the same region where you want to create the gateway resource in Azure. However, your logic app resource's location can differ from your gateway resource location.

* Your gateway installation is already associated with another gateway resource. Each gateway resource can link to only one gateway installation, and each gateway installation can link to only one gateway resource. So, you can't select a gateway installation that's already associated with another gateway resource. These installations don't appear in the **Installation Name** list.

  To review your gateway registrations in the Azure portal, find all your Azure resources that have the **On-premises data gateway** resource type across *all* your Azure subscriptions. To unlink a gateway installation from a different gateway resource, see [Delete gateway resource](#delete-gateway-resource).

## Next steps

* [Secure your logic apps](set-up-security-permissions.md)
* [Common examples and scenarios for logic apps](./logic-apps-examples-and-scenarios.md)
