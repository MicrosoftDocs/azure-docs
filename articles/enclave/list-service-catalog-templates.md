---
title: Service catalog services and deployment guides
description: List service catalog templates and deployment guidance for each template.
author: aserfass-msft
ms.author: aserfass
ai-usage: ai-assisted
ms.topic: overview
ms.date: 12/09/2026
---

# Common service catalog templates and deployment guides

Use this article to map the current service catalog templates to deployment guidance.

## Service templates

| Template | Template ID | Description | Deployment guide |
|--|--|--|--|
| AI Foundry | `aiFoundryV2` | Deploys Azure AI Foundry resources for AI workload scenarios in an enclave-aligned architecture. | [Deploy Azure AI Foundry from the service catalog](./deploy-ai-foundry-service-catalog.md) |
| AI Search | `aiSearchV2` | Deploys Azure AI Search resources for indexing and query scenarios. | [Deploy Azure AI Search from the service catalog](./deploy-ai-search-service-catalog.md) |
| Azure Kubernetes Service (AKS) | `aksV2` | Deploys an AKS cluster aligned to Azure Enclave deployment patterns. | [Deploy Azure Kubernetes Service from the service catalog](./deploy-azure-kubernetes-service-service-catalog.md) |
| Azure Container Instance | `azureContainerInstanceV2` | Deploys Azure Container Instances for lightweight container workloads. |  |
| Azure Container Registry | `azureContainerRegistryV2` | Deploys Azure Container Registry (ACR) for container image storage. | [Deploy Azure Container Registry from the service catalog](./deploy-azure-container-registry-service-catalog.md) |
| Azure Cosmos DB | `azureCosmosDbV2` | Deploys Azure Cosmos DB for globally distributed NoSQL data workloads. | [Deploy Azure Cosmos DB from the service catalog](./deploy-azure-cosmos-db-service-catalog.md) |
| Azure Data Explorer | `azureDataExplorerV2` | Deploys Azure Data Explorer resources for telemetry and analytics workloads. |  |
| Azure Data Factory | `azureDataFactoryV2` | Deploys Azure Data Factory resources for data integration workflows. |  |
| Azure SQL Managed Instance | `azureSqlManagedInstanceV2` | Deploys Azure SQL Managed Instance for managed SQL Server compatibility workloads. |  |
| Azure SQL Database | `azureSqlV2` | Deploys Azure SQL Database resources aligned with enclave policy requirements. | [Deploy Azure SQL from the service catalog](./deploy-azure-sql-service-catalog.md) |
| Azure Virtual Desktop | `azureVirtualDesktopV2` | Deploys Azure Virtual Desktop components for remote desktop workloads. |  |
| Common Dependencies | `commonDependencyV2` | Deploys shared prerequisites such as key, identity, and encryption dependencies commonly used by other resources. | [Deploy Common Dependencies from the service catalog](./deploy-common-dependencies-service-catalog.md) |
| App Service Deployment Slot | `deploymentSlotV2` | Deploys deployment slot resources for staged App Service releases. |  |
| Enclave Management | `enclaveMgmtV2` | A template to guide the creation of Azure Enclave environments. | [Deploy Enclave Management from the service catalog](./deploy-enclave-management-service-catalog.md) |
| Event Grid | `eventGridV2` | Deploys Event Grid resources for event routing and integration patterns. |  |
| Event Hub | `eventHubV2` | Deploys Event Hubs resources for streaming ingestion scenarios. |  |
| App Service Function App | `functionAppV2` | Deploys an Azure Functions app aligned to enclave deployment requirements. | [Deploy App Service Function App from the service catalog](./deploy-app-service-function-app-service-catalog.md) |
| HPC Workload | `hpcWorkloadV2` | Deploys a high-performance computing workload baseline for enclave scenarios. |  |
| Key Vault | `keyVaultV2` | Deploys Azure Key Vault for secrets, keys, and certificate management. | [Deploy Key Vault from the service catalog](./deploy-key-vault-service-catalog.md) |
| Log Analytics | `logAnalyticsV2` | Deploys Log Analytics workspace resources for centralized monitoring. |  |
| Logic Apps | `logicAppV2` | Deploys Logic Apps resources for integration and automation workflows. |  |
| Machine Learning | `machineLearningV2` | Deploys Azure Machine Learning resources for model training and inference workflows. | [Deploy Azure Machine Learning from the service catalog](./deploy-machine-learning-service-catalog.md) |
| Azure OpenAI | `openaiV2` | Deploys Azure OpenAI resources for generative AI workloads. | [Deploy Azure OpenAI from the service catalog](./deploy-azure-openai-service-catalog.md) |
| PostgreSQL | `postgresqlV2` | Deploys Azure Database for PostgreSQL resources. | [Deploy Azure Database for PostgreSQL from the service catalog](./deploy-postgresql-service-catalog.md) |
| Azure Cache for Redis | `redisCacheV2` | Deploys Azure Cache for Redis for low-latency caching workloads. | [Deploy Azure Cache for Redis from the service catalog](./deploy-redis-cache-service-catalog.md) |
| Service Bus | `serviceBusV2` | Deploys Azure Service Bus messaging resources. | [Deploy Azure Service Bus from the service catalog](./deploy-service-bus-service-catalog.md) |
| Static Web App | `staticWebAppV2` | Deploys Azure Static Web Apps resources for static front-end hosting. |  |
| Storage Account | `storageAccountV2` | Deploys Azure Storage Account resources aligned to enclave policy controls. | [Deploy a Storage Account from the service catalog](./deploy-storage-account-service-catalog.md) |
| Synapse Analytics | `synapseV2` | Deploys Synapse Analytics resources for enterprise analytics scenarios. |  |
| Virtual Machine | `virtualMachineV2` | Deploys Azure Virtual Machine resources for enclave workloads. | [Deploy Virtual Machine from the service catalog](./deploy-virtual-machine-service-catalog.md) |
| App Service Web App | `webappV2` | Deploys Azure App Service Web App resources. | [Deploy App Service Web App from the service catalog](./deploy-app-service-web-app-service-catalog.md) |

## Related content

- [What is the service catalog?](./what-service-catalog.md)
- [Create a service catalog resource from the Azure portal](./create-service-catalog-portal.md)
- [Deploy a service catalog template by using Azure CLI](./deploy-template-service-catalog-azure-cli.md)
