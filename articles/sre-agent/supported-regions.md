---
title: Supported Regions for Azure SRE Agent
description: Find Azure regions where Azure SRE Agent is available and learn how to check region availability for your subscription.
ms.topic: reference
ms.service: azure-sre-agent
ms.date: 08/19/2026
author: craigshoemaker
ms.author: cshoe
ms.ai-usage: ai-assisted
#customer intent: As an Azure administrator, I want to know which regions support Azure SRE Agent so that I can deploy my agent in the appropriate location.
ms.custom: references_regions
---

# Supported regions for Azure SRE Agent

Azure SRE Agent is available in select Azure regions. This reference lists the currently supported regions and provides guidance on choosing a region for your agent.

## Available regions

The following table lists the Azure regions where you can deploy Azure SRE Agent.

| Region | Canonical name | Geographic area |
|---|---|---|
| Australia East | `australiaeast` | Asia Pacific |
| Brazil South | `brazilsouth` | South America |
| Canada Central | `canadacentral` | Canada |
| Central India | `centralindia` | Asia Pacific |
| Central US | `centralus` | United States |
| East Asia | `eastasia` | Asia Pacific |
| East US 2 | `eastus2` | United States |
| France Central | `francecentral` | Europe |
| Italy North | `italynorth` | Europe |
| Japan East | `japaneast` | Asia Pacific |
| Japan West | `japanwest` | Asia Pacific |
| Korea Central | `koreacentral` | Asia Central |
| North Central US | `northcentralus` | United States |
| Poland Central | `polandcentral` | Europe |
| South Africa North | `southafricanorth` | Africa |
| South India | `southindia` | Asia Pacific |
| Southeast Asia | `southeastasia` | Asia Pacific |
| Spain Central | `spaincentral` | Europe |
| Sweden Central | `swedencentral` | Europe |
| Switzerland West | `switzerlandwest` | Europe |
| UK South | `uksouth` | Europe |
| UK West | `ukwest` | Europe |
| West Central US | `westcentralus` | United States |
| West US 2 | `westus2` | United States |
| West US 3 | `westus3` | United States |

## Check your available regions

To see which regions are available for your subscription, follow these steps:

1. Go to [sre.azure.com](https://sre.azure.com).
1. Select **Create agent**.
1. Choose your **Subscription** from the dropdown.
1. Open the **Region** dropdown.

The dropdown displays all regions available for your subscription.

### No regions appear

If the **Region** dropdown is empty, you're not registered for Azure SRE Agent. [Submit a registration request](https://github.com/microsoft/sre-agent/issues/new?labels=registration&title=Subscription+registration+request) with your subscription ID.

## Region selection guidance

Use the following recommendations when you choose a region for your agent.

| Scenario | Recommendation |
|---|---|
| Data residency requirements | Choose a region in your required geography and check the [inference location](data-privacy.md#model-inference) for your provider. |
| Cross-region resources | Your agent can access resources in any region where you grant permissions. The agent region determines where the agent compute runs. |

> [!NOTE]
>Your agent deploys to a single region in a single subscription. However, with appropriate permissions on its managed identity, the agent can manage resources across any region or subscription in your Azure environment.

### Model provider availability in Europe

OpenAI Direct is the default for new agents in supported European regions, including UK South and UK West. It's also available in other supported public Azure regions except East Asia.

| Agent region | Anthropic EU data zone in the portal | Anthropic EU data zone through the API |
| --- | --- | --- |
| France Central, Italy North, Poland Central, Spain Central, Sweden Central, Switzerland West | Yes | Yes |
| UK South, UK West | No | No |

See [Configure Anthropic inference in the EU](model-provider-selection.md#configure-anthropic-inference-in-the-eu).

## Frequently asked questions

This section answers common questions about Azure SRE Agent region support.

### Can I deploy agents to multiple regions?

Each agent is deployed to a single region. To operate in multiple regions, create a separate agent in each region.

### Can I change an agent's region after creation?

No. You set the region during agent creation and can't change it afterward. Create a new agent to use a different region.

### Can I request a new region?

Yes. [Submit a new region request](https://github.com/microsoft/sre-agent/issues/new?labels=region-request&title=New+region+request) with the region you need and your use case.

## Next step

> [!div class="nextstepaction"]
> [Create your agent](./create-agent.md)

## Related content

- [Create an agent](create-agent.md)
- [Supported regions overview](supported-regions.md)
- [Network requirements](network-requirements.md)
- [Data privacy](data-privacy.md)
