---
title: B2B Enterprise Integration Workflows
description: Learn about automated B2B workflows for enterprise integration in Azure Logic Apps.
services: logic-apps
ms.suite: integration
author: divyaswarnkar
ms.author: divswa
ms.reviewers: estfan, azla
ms.topic: overview
ms.update-cycle: 365-days
ms.date: 12/23/2026
# Customer intent: As a B2B enterprise integration developer, I want to learn about building B2B workflows in Azure Logic Apps.
---

# B2B enterprise integration workflows with Azure Logic Apps

For business-to-business (B2B) solutions and seamless communication between organizations, you can build automated, scalable, enterprise integration workflows by using Azure Logic Apps, which includes the Enterprise Integration Pack (EIP).

## What is the Enterprise Integration Pack?

If you're familiar with Microsoft BizTalk Server, the EIP follows similar concepts and makes B2B capabilities easy to use. However, one major difference is that the EIP is architecturally based on *integration accounts*. These accounts are cloud-based containers in Azure that simplify how you store, manage, and use B2B artifacts for B2B communication, including trading partners, agreements, maps, schemas, certificates, and so on.

With these artifacts, you can build B2B workflows and integration solutions that connect cloud services, including software as a service (SaaS) apps, on-premises systems, and custom apps. Azure Logic Apps offers [1,400+ connectors](/connectors/connector-reference/connector-reference-logicapps-connectors). For example, you can create and run custom code from your workflows using built-in connectors or the Azure Functions connector.

[Enterprise integration connectors](../connectors/managed.md#enterprise-connectors) help you exchange business documents with trading partners. Azure Logic Apps supports communication protocols such as [AS2](logic-apps-enterprise-integration-as2.md), standards for B2B message exchanges such as [RosettaNet](logic-apps-enterprise-integration-rosettanet.md), and electronic data interchange (EDI) standards such as [X12](logic-apps-enterprise-integration-x12.md) and [EDIFACT](logic-apps-enterprise-integration-edifact.md). You can transform messages into formats your systems can process and use encryption and digital signatures to protect messages.

## What do I need to get started?

* An Azure account and subscription. [Get a free Azure account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).

* A [Consumption or Standard logic app resource](logic-apps-overview.md#resource-environment-differences). To create, manage, and deploy logic app resources, you can use the Azure portal, [Visual Studio Code](quickstart-create-logic-apps-visual-studio-code.md), or [PowerShell](/powershell/module/az.logicapp).

* The artifacts your workflow uses, such as [trading partners](logic-apps-enterprise-integration-partners.md), [agreements](logic-apps-enterprise-integration-agreements.md), [maps](logic-apps-enterprise-integration-maps.md), [schemas](logic-apps-enterprise-integration-schemas.md), and [certificates](logic-apps-enterprise-integration-certificates.md).

### When do I need an integration account?

Your logic app resource type and the connectors you use determine where you store your artifacts and whether you need to link an [integration account](enterprise-integration/create-integration-account.md).

| Scenario | What to set up |
| --- | --- |
| **Consumption** workflow that uses B2B artifacts | Add the artifacts to an integration account and link the account to your logic app resource. |
| **Standard** workflow that only uses maps or schemas stored in the logic app | Upload the maps or schemas directly to the logic app resource. You don't need an integration account for these artifacts, which you can use across workflows in the same logic app resource. |
| **Standard** workflow that uses trading partners and agreements | Store partners and agreements in an integration account. Follow your connector's prerequisites: [AS2](logic-apps-enterprise-integration-as2.md#prerequisites), [X12](logic-apps-enterprise-integration-x12.md#prerequisites), and [RosettaNet](logic-apps-enterprise-integration-rosettanet.md#prerequisites) require you to link the account. |

When you link an integration account, use the same Azure subscription and region for both the account and the logic app resource.

### Tools for creating maps and schemas

To create a map for a Standard workflow, use [Data Mapper in Visual Studio Code](create-maps-data-transformation-visual-studio-code.md). To create maps or schemas by using the Enterprise Integration Tools extension for Visual Studio 2019, see the [map](logic-apps-enterprise-integration-maps.md) and [schema](logic-apps-enterprise-integration-schemas.md) guides.

## Try the AS2 send and receive sample

1. Open the [AS2 send and receive sample](https://github.com/Azure/azure-quickstart-templates/tree/master/quickstarts/microsoft.logic/logic-app-as2-send-receive) and select **Deploy to Azure**.
1. After deployment, open the **Contoso-AS2Receive** logic app workflow and copy the URL generated by its **Request** trigger.
1. In the **FabrikamSales-AS2Send** logic app workflow, paste that URL into the **HTTP** action's **URI** field. Save the workflow before running the sample.

## Related content

* [Create trading partners](logic-apps-enterprise-integration-partners.md)
* [Create agreements](logic-apps-enterprise-integration-agreements.md)
* [Add schemas](logic-apps-enterprise-integration-schemas.md)
* [Add maps](logic-apps-enterprise-integration-maps.md)
* [Migrate from BizTalk Server](biztalk-server-to-azure-integration-services-overview.md)
