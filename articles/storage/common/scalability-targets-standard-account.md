---
title: Scalability and performance targets for Azure Blob storage accounts
titleSuffix: Azure Storage
description: Learn about scalability and performance targets for Azure Blob storage accounts.
services: storage
author: alijamil

ms.service: azure-storage
ms.topic: concept-article
ms.date: 12/08/2026
ms.author: alijamil
ms.subservice: storage-common-concepts
# Customer intent: "As a cloud architect, I want to understand the scalability and performance targets for Azure Blob storage accounts, so that I can ensure that our storage solutions meet our application demands."
---

# Scalability and performance targets for Azure Blob Storage

This article lists the scalability and performance targets for Blob Storage in standard storage accounts, the configuration limits for storage accounts, and the limits for management operations through the Azure Storage resource provider. Blob storage accounts have no architectural limits on capacity, throughput, or request rate; scale is bounded by the available capacity of the Azure region. For guidance on planning for scale, see [Designing for scalability and performance with Azure Blob Storage](../blobs/storage-designing-for-best-practices-blob.md).

In all cases, the request rate and bandwidth that your storage account achieves depend on the size of objects stored, the access patterns used, and the type of workload your application performs. Test your service to determine whether its performance meets your requirements. Where possible, avoid sudden spikes in traffic and keep traffic well distributed across partitions.

When your application reaches the limit of what a partition can handle for your workload, Azure Storage begins to return 503 (Server Busy) or 500 (Operation Timeout) responses. If 503 errors occur, use an exponential backoff policy for retries, which reduces the load on the partition and eases spikes in traffic to it.

The service-level agreement (SLA) for Azure Storage accounts is available at [SLA for Storage Accounts](https://azure.microsoft.com/support/legal/sla/storage/v1_5/).


<a id="scale-targets-for-standard-storage-accounts-and-disk-access-resources"></a>

## Scale targets for Blob Storage

The following table lists targets for Blob Storage in a standard storage account. Ingress is all data sent to the account; egress is all data received from it.

| Resource | Target |
| --- | --- |
| Maximum storage account capacity | No limit<sup>1</sup> |
| Maximum request rate per storage account | No limit<sup>1</sup> |
| Maximum ingress per storage account | No limit<sup>1</sup> |
| Maximum egress per storage account | No limit<sup>1</sup> |
| Maximum number of blob containers and blobs per storage account | No limit |
| Maximum number of directories and subdirectories per storage account (hierarchical namespace enabled) | No limit |
| Maximum size of a single blob container | No limit |
| Maximum size of a block blob | Approximately 190.7 TiB (service version 2019-12-12 and later) |
| Target throughput for a single block blob | Up to the throughput available to the storage account<sup>2</sup> |

<sup>1</sup> Standard storage accounts have no architectural limit on capacity, request rate, ingress, or egress. Throughput and transaction rates scale with your data footprint and demand: as the amount of data you store grows, so do the throughput and transactions per second you can use. If you plan to store more than 100 PiB of data, use more than 1 Tbps of throughput, or perform more than 1 million transactions per second, contact Microsoft by opening a [support request](https://azure.microsoft.com/support/faq/) or emailing [azurestoragefeedback@microsoft.com](mailto:azurestoragefeedback@microsoft.com). For very high throughput per terabyte stored or consistently low latency, see [Turbo tier](../blobs/access-tiers-overview.md).

<sup>2</sup> Throughput for a single blob depends on several factors, including concurrency, request size, performance tier, the speed of the source for uploads, and the destination for downloads. To take advantage of high-throughput block blobs, upload larger blobs or blocks: call Put Blob or Put Block with a blob or block size greater than 256 KiB.

## Request rate targets for Blob Storage

Request rate targets apply per blob and per partitioned prefix, not to the account as a whole. A partitioned prefix is a range of blob names with a shared prefix that one index partition serves. For higher request rates on your most active data, use [Turbo tier](../blobs/access-tiers-overview.md).

| Request type | Applies to | Hot, cool, and cold tiers | Turbo tier (preview) |
| --- | --- | --- | --- |
| Write | Partitioned prefix | Up to 3,500 requests per second | Up to 9,000 requests per second |
| Read | Single blob | Up to 5,500 requests per second | Up to 50,000 requests per second |

### Block and blob sizes by service version

The maximum block and blob sizes depend on the service version you use for the request.

| Service version | Maximum block size (Put Block) | Maximum blob size (Put Block List) | Maximum blob size in a single write (Put Blob) |
| --- | --- | --- | --- |
| 2019-12-12 and later | 4,000 MiB | Approximately 190.7 TiB (4,000 MiB x 50,000 blocks) | 5,000 MiB |
| 2016-05-31 through 2019-07-07 | 100 MiB | Approximately 4.75 TiB (100 MiB x 50,000 blocks) | 256 MiB |
| Before 2016-05-31 | 4 MiB | Approximately 195 GiB (4 MiB x 50,000 blocks) | 64 MiB |

### Append blobs

The following targets apply to append blobs.

| Resource | Target |
| --- | --- |
| Maximum number of blocks in an append blob | 50,000 blocks |
| Maximum size of a block in an append blob | 4 MiB |
| Maximum size of an append blob | Approximately 195 GiB (4 MiB x 50,000 blocks) |

### Storage account configuration limits

The following table lists configuration limits for standard storage accounts.

| Resource | Limit |
| --- | --- |
| Maximum number of IP address rules per storage account | 400 |
| Maximum number of virtual network rules per storage account | 400 |
| Maximum number of resource instance rules per storage account | 200 |
| Maximum number of private endpoints per storage account | 200 |
| Maximum number of storage accounts with standard endpoints per region per subscription | 250 by default, up to 1,000 by self-service quota request<sup>3</sup> |

<sup>3</sup> You can request up to 1,000 storage accounts with standard endpoints per region per subscription through a self-service quota request in the Azure portal, Azure CLI, or Azure PowerShell, with no support ticket. For more information, see [Increase Azure Storage account quotas](/azure/quotas/storage-account-quota-requests).

### Scale targets for the Azure Storage resource provider

The following limits apply only when you perform management operations through Azure Resource Manager with the Azure Storage resource provider. They apply per subscription, per region of the resource in the request. For the number of storage accounts you can create per region per subscription, see [Storage account configuration limits](#storage-account-configuration-limits).

| Resource | Limit |
| --- | --- |
| Storage account management operations (read) | 800 per 5 minutes |
| Storage account management operations (write) | 10 per second / 1,200 per hour |
| Storage account management operations (list) | 100 per 5 minutes |

## See also

- [Scalability targets for the Azure Storage resource provider](../common/scalability-targets-resource-provider.md)
- [Azure subscription limits and quotas](../../azure-resource-manager/management/azure-subscription-service-limits.md)