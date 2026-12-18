---
title: Model deployment types, data residency, and network security in Microsoft Discovery
description: Understand how the model deployment type and Azure region choices affect where Microsoft Discovery processes prompts and responses, and what network controls apply to model traffic.
author: yousefi-msft
ms.author: yousefi
ms.service: azure
ms.topic: concept-article
ms.date: 12/14/2026
ms.custom: security, networking

#CustomerIntent: As a security reviewer or platform administrator, I want to understand how model deployment types and regions affect data residency and network exposure so that I can choose the right configuration before I deploy Microsoft Discovery.
---

# Model deployment types, data residency, and network security in Microsoft Discovery

Microsoft Discovery agents use language models that Microsoft Foundry hosts. Each model deployment has a *deployment type* that determines where Foundry processes your prompts and responses. The deployment type is separate from the Azure regions that you choose for your Discovery resources. Choosing a region doesn't, by itself, restrict where model processing happens.

This article explains what each choice controls, what it doesn't, and what to decide before you deploy. It's for security reviewers, architects, and administrators who must meet data-residency requirements.

> [!IMPORTANT]
> Microsoft Discovery uses the `GlobalStandard` deployment type by default. With `GlobalStandard`, Foundry can process prompts and responses in any Azure geography where the model is deployed. You set the deployment type when you create a deployment, and you can't change it afterward. Decide before you deploy.

## What the deployment type controls

Foundry offers several deployment types for [models that Azure sells directly](/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure). The deployment type sets where Foundry processes prompts and responses. It doesn't change where Foundry stores data at rest, which stays in the Azure geography of your Foundry resource.

| Deployment type | SKU name | Where Foundry processes prompts and responses | Support in Microsoft Discovery |
| --- | --- | --- | --- |
| [Global Standard](/azure/foundry/foundry-models/concepts/deployment-types#global-standard) | `GlobalStandard` | Any Azure geography where the model is deployed | Default |
| [Data Zone Standard](/azure/foundry/foundry-models/concepts/deployment-types#data-zone-standard) | `DataZoneStandard` | Within the Microsoft-defined data zone (US, EU, or Asia Pacific) | Supported. Set when you create the resource. |
| [Standard (regional)](/azure/foundry/foundry-models/concepts/deployment-types#standard) | `Standard` | Within the Azure geography that you specify | Not documented for Discovery. Contact your Microsoft account team before you plan around it. |
| [Provisioned types](/azure/foundry/foundry-models/concepts/deployment-types#global-provisioned) | For example, `GlobalProvisionedManaged` | Varies by type | Not supported |

For the complete list of deployment types and their behavior, see [Deployment types for Microsoft Foundry Models](/azure/foundry/foundry-models/concepts/deployment-types).

### What Global Standard means for your data

- Foundry routes each request dynamically to available capacity. The location of processing can change from request to request.
- Processing can occur in any Azure geography where the model is deployed, including geographies outside your workspace's region and outside your country or union.
- Data at rest, such as stored data and the abuse monitoring data store, stays in the geography of your Foundry resource.
- Foundry models are stateless. Prompts and completions aren't stored in the model, and Microsoft doesn't use them to train the base models.

Global Standard offers the highest default quota and the broadest model availability, which is why it's the default.

### What Data Zone Standard changes

- Foundry processes prompts and responses only within the Microsoft-defined data zone that contains your Foundry resource. The EU data zone follows the [Azure EU Data Boundary](/privacy/eudb/eu-data-boundary-learn).
- A data zone isn't a single region or country. Foundry can process requests in any region inside the zone, and Microsoft can add regions to a zone without prior notice.
- Data at rest is unaffected. It stays in the geography of your Foundry resource.
- Foundry tracks quota separately for each deployment type, so Global Standard quota doesn't satisfy a Data Zone Standard deployment. The scope of the quota depends on the model. For models that use subscription-level quota management, Data Zone Standard deployments of the same model share one quota pool per data zone, such as the EU. For other models, quota is per region. Check the **Scope** column on the **Quota** page in the Foundry portal. For details, see [Foundry Models quotas and limits](/azure/foundry/foundry-models/quotas-limits#subscription-level-quota-management) and [Manage quota](/azure/foundry/openai/how-to/quota#introduction-to-quota).
- Model availability differs by deployment type and region. Check [region availability for Data Zone Standard](/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure-region-availability#data-zone-standard) before you commit to a region.

For Microsoft's authoritative statement about how Foundry processes and stores data, see [Data, privacy, and security for Models sold by Azure in Microsoft Foundry](/azure/foundry/responsible-ai/openai/data-privacy).

## Which Discovery model deployments are affected

Discovery creates more than one model deployment for you. Each has its own deployment type.

| Model deployment | Created when | How you set the deployment type |
| --- | --- | --- |
| Chat model deployment (`chatModelDeployments`) | You create it under a workspace | The `skuName` property. See [Set the deployment type for a chat model deployment](#set-the-deployment-type-for-a-chat-model-deployment). |
| Built-in Discovery Engine deployment | Discovery creates it with the workspace | Contact your Microsoft account team for the current configuration. |
| Bookshelf model deployments | Discovery creates them with the bookshelf | Contact your Microsoft account team for the current configuration. |

You can use Data Zone Standard for workspace and bookshelf resources, but you configure it when you create those resources. Setting `skuName` on a chat model deployment doesn't change the built-in Discovery Engine deployment. To keep processing within a data zone, configure every model deployment that handles your data.

For the models that Discovery supports for agents, see [Select models for agents](how-to-select-models-for-agents.md). For the models that Foundry offers and the deployment types that each supports, see [Foundry Models sold by Azure](/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure). The Discovery [quota requirements](concept-quota-reservation.md#copilot-service-models) list [GPT-5.4](/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-54) as the recommended model.

## How regions and deployment types work together

Region placement and deployment type answer different questions.

| Choice | What it controls | What it doesn't control |
| --- | --- | --- |
| Home region | The location of Discovery control-plane resources and their managed resource groups | Where Foundry processes prompts and responses |
| Workload region (the `discovery.overridemrgregion` tag in a [cross-region deployment](how-to-deploy-across-regions.md)) | The location of resources inside the managed resource groups, including the Foundry account that holds your model deployments, and the data those resources store at rest | Where Foundry processes prompts and responses under Global Standard |
| Deployment type | Where Foundry processes prompts and responses | Where Discovery and Foundry store data at rest |

For example, a workspace with its managed resources in an EU region and a `GlobalStandard` model deployment keeps data at rest in that region. Foundry can still process the prompts and responses of that workspace in any Azure geography where the model is deployed. The same workspace with a `DataZoneStandard` deployment keeps processing within the EU data zone, which can include regions other than the workspace's region.

## Model traffic and network security

Consider the following points when you review how model calls move through a Discovery deployment:

- **Where the models run.** Microsoft hosts the models in Microsoft's Azure environment. The compute that serves a model request isn't deployed into your subscription or your virtual network. The model deployment resource, and the Foundry account that contains it, are in the managed resource group in your subscription.
- **Network controls protect access, not processing location.** Network security perimeters and private endpoints restrict who can reach the Foundry account and other managed resources. They don't change where Foundry processes a request. The deployment type does. For the controls that Discovery applies, see [Network security for Microsoft Discovery](concept-network-security.md).
- **Discovery creates the model deployments.** Discovery provisions the model deployments for a workspace and a bookshelf when you create them. Calls from Discovery agents to those deployments don't pass through a gateway that you operate. If your organization requires all model traffic to pass through your own gateway, contact your Microsoft account team before you deploy.
- **Abuse monitoring.** Foundry can store samples of prompts and responses that its abuse monitoring system flags. That data store is in the geography of your Foundry resource. For details, see the [Foundry data privacy article](/azure/foundry/responsible-ai/openai/data-privacy).

For the complete set of trust boundaries and data flows, see [Data flows and threat model for Microsoft Discovery](concept-data-flows-threat-model.md).

## Choose a deployment type

Use your requirements to choose a deployment type before you create the workspace.

| If your requirement is | Choose |
| --- | --- |
| No restriction on where Foundry processes prompts and responses | `GlobalStandard`, the default |
| Processing must stay within the EU, US, or Asia Pacific data zone | `DataZoneStandard`, configured when you create each resource |
| Processing must stay within a single Azure region or a single country | Neither type meets this requirement. Contact your Microsoft account team before you deploy. |
| Reserved throughput | Provisioned deployment types aren't supported for Discovery |

> [!NOTE]
> This article provides technical information. It isn't a legal or compliance commitment. For Microsoft's data-residency and data-handling commitments, see the [Microsoft Trust Center](https://www.microsoft.com/trust-center/privacy), your Microsoft product terms, and [Azure data residency](https://azure.microsoft.com/explore/global-infrastructure/data-residency/).

## Before you deploy

1. Agree on your data-residency requirements with your compliance owner. Decide whether a data zone is specific enough, or whether you need processing in a single region or country.
1. Select the home region and, for a cross-region deployment, the workload region. See [Deploy Microsoft Discovery across Azure regions](how-to-deploy-across-regions.md).
1. Confirm that the region supports the services that your workspace and bookshelf need. See [Feature availability across cloud regions - Microsoft Foundry](/azure/foundry/reference/region-support) and, for bookshelves, [Supported regions for Foundry IQ (Azure AI Search)](/azure/search/search-region-support). Confirm that your model supports the deployment type in that region. See [Region availability for Foundry Models sold by Azure](/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure-region-availability).
1. Confirm that your subscription has quota for the deployment type that you chose. See [Quota and capacity requirements](concept-quota-reservation.md), [Foundry Models quotas and limits](/azure/foundry/foundry-models/quotas-limits), and, to check available capacity by location and deployment type, [Programmatically check quota and capacity](/azure/foundry/openai/how-to/quota#programmatically-check-quota-and-capacity).
1. Set the deployment type when you create each model deployment. You can't change it afterward. To use a different type, create a new resource with the type that you want.
1. Record the deployment type and regions that you chose as evidence for your security assessment.

> [!NOTE]
> The documented onboarding-tool quota requirement of 450,000 tokens per minute (TPM) for GPT-5.4 is for Global Standard. If you plan to use Data Zone Standard, contact your Microsoft account team before you run the onboarding tool.

## Set the deployment type for a chat model deployment

The `skuName` property of a chat model deployment sets its deployment type. The following Bicep example creates a chat model deployment that uses `DataZoneStandard`:

```bicep
resource chatModelDeployment 'Microsoft.Discovery/workspaces/chatModelDeployments@2026-06-01' = {
  parent: workspace
  name: chatModelDeploymentName
  location: location
  properties: {
    modelFormat: chatModelFormat
    modelName: chatModelName
    skuName: 'DataZoneStandard'
  }
}
```

For the property reference, see [Microsoft.Discovery workspaces/chatModelDeployments](/azure/templates/microsoft.discovery/2026-06-01/workspaces/chatmodeldeployments). Confirm that the model supports the deployment type in your region before you deploy. See [Region availability for Foundry Models sold by Azure](/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure-region-availability#data-zone-standard).

## Related content

- [Quota and capacity requirements](concept-quota-reservation.md)
- [Select models for agents](how-to-select-models-for-agents.md)
- [Deploy Microsoft Discovery across Azure regions](how-to-deploy-across-regions.md)
- [Network security for Microsoft Discovery](concept-network-security.md)
- [Data flows and threat model for Microsoft Discovery](concept-data-flows-threat-model.md)
- [Security and compliance overview for Microsoft Discovery](concept-security-overview.md)
- [Deployment types for Microsoft Foundry Models](/azure/foundry/foundry-models/concepts/deployment-types)
- [Foundry Models sold by Azure](/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure)
- [Region availability for Foundry Models sold by Azure](/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure-region-availability)
- [Foundry Models quotas and limits](/azure/foundry/foundry-models/quotas-limits)
- [Manage Azure OpenAI in Foundry Models quota](/azure/foundry/openai/how-to/quota)
- [Data, privacy, and security for Models sold by Azure in Microsoft Foundry](/azure/foundry/responsible-ai/openai/data-privacy)
- [What is the EU Data Boundary?](/privacy/eudb/eu-data-boundary-learn)
