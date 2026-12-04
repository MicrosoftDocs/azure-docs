---
title: Data residency in Azure Storage Mover
description: Learn where Azure Storage Mover processes and stores your data and metadata, depending on the migration scenario.
author: rajsinghmsa
ms.author: singra
ms.service: azure-storage-mover
ms.topic: concept-article
ms.date: 12/03/2026
---

# Data residency in Azure Storage Mover

When you create a Storage Mover resource, you choose the Azure region it's deployed to. The Azure Storage Mover service runs in this Azure region and stores some metadata information related to your migration job in that region. Whether your file and object content passes through that region depends on the migration scenario.

To see which Azure regions Azure Storage Mover is available in, check [Product availability by region](https://azure.microsoft.com/explore/global-infrastructure/products-by-region/table).

The following table explains data residency based on the migration scenario.

| Migration scenario | Does your data pass through the Storage Mover resource region? | What's stored in the Storage Mover resource region |
|---|---|---|
| **Agent-based** (on-premises SMB/NFS to Azure) | No. The on-premises agent reads data and file and folder metadata from the source and writes them directly to the target storage account. | Control messages, migration job metadata, and copy logs. |
| **Other cloud to Azure over public endpoints** (for example, AWS S3 to Azure Blob Storage) | No. Data is copied directly from the source storage to the target storage. | Migration job metadata, job and copy logs, and transfer checkpoint information. |
| **Intra-Azure Blob to Blob or Files to Files**, including cross-tenant and private network enabled storage accounts | No. Data is copied server-to-server between storage accounts, even when the storage accounts use private endpoints. | Same as above. |
| **All other private networking scenarios** (on-premises to Azure, other clouds to Azure) | **Yes.** Data streams through Storage Mover compute in the Storage Mover resource region. | Same as above. |

- **Control messages**: Service-to-agent communication used to orchestrate and monitor migration jobs, such as job instructions and status updates.
- **Migration job metadata**: Configuration metadata that the service stores, including projects, endpoints, agent registrations, job definitions, and job run history.
- **Job and copy logs**: Logs of migration job runs and copy operations. These logs include item paths, such as the relative paths of files and folders that failed to copy.

## Data persistence

Storage Mover never stores (stages) your data in the Storage Mover resource region. When data does pass through the region (private networking scenarios), it's handled only in transit with subsecond latency. Nothing is kept after the data is written to the target.

## Recommendations

- If your data must stay within a specific geography, deploy the Storage Mover resource in a region in that geography. This matters most for migrations over private networking, where data passes through the Storage Mover resource region.
- Job metadata and logs, including file and folder paths, are always stored in the Storage Mover resource region. Consider this when you choose a region if your file or folder names contain sensitive information.

For more help choosing a region, see [Select an Azure region for your deployment](deployment-planning.md#select-an-azure-region-for-your-deployment).
