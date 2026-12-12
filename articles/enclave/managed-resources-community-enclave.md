---
title: Managed resources in Azure Enclave community and enclave resource groups
description: Learn what Azure Enclave-managed resources are created in community and enclave managed resource groups and why each resource exists.
author: aserfass-msft
ms.author: aserfass
ms.topic: concept-article
ms.service: azure-enclave
ai-usage: ai-assisted
ms.date: 10/28/2026
---

# Managed resources in community and enclave resource groups

When you create a community or enclave, Azure Enclave creates a managed resource group and deploys resources into it that Azure Enclave helps you manage. This article explains the purpose of those resources so you can understand what Azure Enclave manages on your behalf.

> [!IMPORTANT]
> Azure Enclave manages these resources as part of the service. You can make manual changes to these managed resources but changes can cause configuration drift and break enclave functionality.

## Community managed resource group resources

The community managed resource group contains resources for the network hub and governance resources.

| Resource type | Purpose |
|---|---|
| Azure Virtual WAN and Virtual hub resources | Provides the shared hub network and routing foundation for connected enclaves and community-level connectivity. |
| Azure Firewall and Firewall policy | Enforces network egress and traffic control guardrails for community traffic paths. |
| Log Analytics workspace | Central destination for community and managed-resource diagnostics and operational monitoring. |
| User-assigned managed identity: `<community-name>-policy-enforcement-msi` | Execution identity for Azure Policy assignments and remediation at community scope, including policy-driven deployments such as diagnostic settings. |

## Enclave managed resource group resources

The enclave managed resource group contains the network isolation boundary and supporting platform resources for each enclave.

| Resource type | Purpose |
|---|---|
| Virtual network and subnets | Defines the enclave network boundary and subnet layout used by enclave-hosted resources. |
| Network security groups | Applies subnet-level and workload-facing traffic controls within the enclave network boundary. |
| User-assigned managed identity: `<enclave-name>-policy-enforcement-msi` | Execution identity for enclave/workload Azure Policy assignments and policy enforcement workflows. |
| Storage account for flow logs | Stores enclave virtual network flow logs used for network observability and auditing. |
| Key Vault for flow-log encryption | Stores and manages keys used for flow-log storage encryption scenarios. |
| (Optional) Log Analytics workspace | Stores enclave diagnostics and monitoring data when enclave-level logging is enabled. |
| (Optional) Azure Bastion, Bastion subnet, and public IP address | Provides secure administrative access paths (RDP and SSH) without exposing public inbound access on managed virtual machines. |

## User-assigned managed identities in enclave managed resource groups

Azure Enclave creates or uses the following identities for policy enforcement and flow-log/CMK scenarios:

| Identity name pattern | Created for | Purpose |
|---|---|---|
| `<enclave-name>-policy-enforcement-msi` | Enclave | Identity used by enclave/workload Azure Policy assignments and policy enforcement workflows. |
| `<enclave-name>-flowlog-msi` | Enclave | Identity used by flow log operations. Azure Enclave grants this identity `Storage Blob Data Contributor` on the enclave flow-log storage account. |
| `<enclave-name>-storage-msi` | Enclave | Identity used for customer-managed key (CMK) encryption scenarios. Azure Enclave grants this identity `Key Vault Crypto Service Encryption User` on the Key Vault used by flow-log storage encryption. |

## Related content

- [Azure Enclave resource groups](./azure-enclave-resource-groups.md)
- [What is a community?](./what-community.md)
- [What is an enclave?](./what-enclave.md)
- [Maintenance mode](./maintenance-mode.md)
