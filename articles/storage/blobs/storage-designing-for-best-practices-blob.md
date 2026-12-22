---
title: Designing for scalability and performance with Azure Blob Storage
titleSuffix: Azure Storage
description: Learn how Azure Blob Storage scales and how to design standard storage accounts for capacity, throughput, request rates, and workload performance.
services: storage
author: alijamil

ms.service: azure-blob-storage
ms.topic: concept-article
ms.date: 12/08/2026
ms.author: alijamil
ai-usage: ai-assisted

# Customer intent: As a developer or cloud architect, I want to understand how Azure Blob Storage scales and how to optimize workload performance, so that I can plan storage capacity, choose appropriate access tiers, and avoid performance bottlenecks.
---

# Designing for scalability and performance with Azure Blob Storage

> [!NOTE]
> This guidance applies to standard storage accounts. General-purpose v1 accounts are retired. For migration guidance, see [Azure Storage general-purpose v1 account migration overview](../common/general-purpose-version-1-account-migration-overview.md).

Azure Blob Storage is massively scalable object storage for almost any workload. Standard storage accounts have no architectural limits on capacity, throughput, or transaction rate. A single storage account can hold exabytes of data and serve tens to hundreds of terabits per second of throughput and millions of transactions per second, without sharding across accounts. Blob Storage continuously monitors demand and automatically scales the resources behind each storage account, up to the available capacity of the Azure region where the account resides.

For account-level and management limits, such as the number of storage accounts per region per subscription and network rules per account, see [Scalability and performance targets for Azure Blob Storage](../common/scalability-targets-standard-account.md).

## How standard storage accounts scale

Standard storage accounts serve the full range of object storage workloads, from data lakes, analytics, backup, and archive to AI training and cloud-native applications. Capacity scales from petabytes to exabytes in a single account. Use [access tiers](access-tiers-overview.md) (Turbo, hot, cool, cold, and archive) to match storage performance and cost to how your data is accessed.

Throughput and transaction rates scale with your data footprint and demand: as the amount of data you store in an account grows, so do the throughput and transactions per second you can use against that data. Accounts that store exabytes of data can reach tens to hundreds of terabits per second, and Turbo tier is the most capable tier for throughput and transactions per second. If your workload needs a planned level of capacity, throughput, and transactions per second, see [Plan capacity and performance with reservations](#plan-capacity-and-performance-with-reservations).

## Workloads that need very high throughput or consistently low latency

If your workload needs more throughput or transactions per second than your data footprint supports, or consistently low latency, consider Turbo tier. Turbo tier is an access tier within your standard storage account that delivers higher throughput, higher transaction rates, and lower latency for your most performance-demanding data, while the rest of your data stays on the hot, cool, or cold tiers in the same account and namespace. You can size Turbo for 10% to 100% of your account's data based on your workload. [Request access to the Turbo tier preview](https://aka.ms/BlobTurboTier).

| If your workload needs | Start with |
| --- | --- |
| Large-scale storage for any volume of data | Standard storage account with Turbo, hot, cool, cold, or archive tiers |
| A planned level of capacity, throughput, and transactions per second | Workload planning with your Microsoft account team; consider reserved capacity for eligible storage costs |
| Very high throughput or transaction rates per terabyte stored, or consistently low latency | Turbo tier (preview) |
| More than 100 PiB of data, 1 Tbps of throughput, or 1 million transactions per second | Contact Microsoft |

For workloads larger than 100 PiB of data, 1 Tbps of throughput, or 1 million transactions per second, open a [support request](https://azure.microsoft.com/support/faq/) or email the Azure Storage team at [azurestoragefeedback@microsoft.com](mailto:azurestoragefeedback@microsoft.com).

## Capacity and performance scaling by Azure region

Scaling is dynamic. Resources scale up as demand grows and scale down as demand subsides. The available headroom for a workload varies with regional capacity and network bandwidth. Throughput and request rates scale with your data footprint and demand within the available capacity of the region, whether a workload uses one storage account or many.

The highest scale is available in Azure's recommended regions. For each region's category, see [Available Azure services by region types and categories](/azure/reliability/availability-service-by-category). Some smaller regions have lower available capacity and aren't intended for the largest-scale deployments.

These considerations apply to storage only. Large workloads also depend on compute, networking, and other Azure services in the same region, so confirm that capacity as part of your regional plan.

> [!IMPORTANT]
> If you plan to store more than 100 PiB of data, need more than 1 Tbps of throughput or more than 1 million transactions per second, or aren't sure whether a region can support your workload, contact the Azure Storage team before you deploy by opening a [support request](https://azure.microsoft.com/support/faq/) or emailing [azurestoragefeedback@microsoft.com](mailto:azurestoragefeedback@microsoft.com).

## Scale within one storage account

Because a single storage account scales with demand, you don't need to shard data across multiple accounts to reach higher scale. Sharding adds routing logic, fragmented inventories, monitoring overhead, and cross-account data movement. It doesn't create additional capacity, throughput, or transactions per second, because regional capacity is shared across accounts. Design storage accounts around security, governance, data residency, and lifecycle needs rather than anticipated capacity, throughput, or request-rate ceilings.

:::image type="content" source="media/storage-designing-for-best-practices-blob/storage-account-automatic-scale-out.png" alt-text="Diagram showing one storage account scaling storage resources and index partitions automatically within Azure regional capacity.":::

<a id="performance-checklist"></a>

## Design and best practices for optimizing performance

Automatic scaling is progressive, not instantaneous. Object size, request patterns, concurrency, network conditions, and how blob names distribute activity all affect observed performance.

Blob Storage distributes the blob index across partitions to deliver scalable performance. The partition key for a blob is the account name, container name, and blob name, and index ranges are load-balanced across the system. When requests concentrate on a narrow range of blob names, the partition serving that range can become a hot partition. During a rapid increase in request rate, the service might temporarily return 503 (Server Busy) or 500 (Operation Timeout) responses while it splits and rebalances index partitions. Your data isn't moved during this process; only the index is redistributed.

Larger objects and blocks improve throughput, and entropy in blob names spreads request load across index partitions. They address different bottlenecks and work best together.

- **Use larger objects and blocks where possible.** Larger objects and blocks move more data per request. For block sizes of 256 KiB or larger, Blob Storage automatically distributes block data across multiple partitions, which raises throughput for a single blob.

- **Add entropy to blob names.** Each write updates the blob index, even when blocks are 256 KiB or larger. Workloads that write many similarly named blobs, for example names that start with a timestamp, can still create index hot spots. Introduce variation early in the blob name, such as a short hash prefix, to spread writes across index ranges.

- **Set the block size in your client.** In AzCopy, use the `--block-size-mb` option. In the Azure Storage client libraries, set `StorageTransferOptions.MaximumTransferSize` (.NET), `ParallelTransferOptions.setBlockSizeLong` (Java), `max_block_size` (Python), or `blockSize` (JavaScript).

- **Retry with exponential backoff and ramp gradually.** Use the retry policies built into the client libraries rather than retrying immediately at full rate, and increase request rates progressively so scaling can keep pace.

- **Identify your application in the user agent.** Set `Diagnostics.ApplicationId` in `BlobClientOptions` (.NET), `ClientOptions.setApplicationId` (Java), the `user_agent` keyword argument (Python), `userAgentOptions.userAgentPrefix` (JavaScript), or the `AZCOPY_USER_AGENT_PREFIX` environment variable (AzCopy).

## Plan capacity and performance with reservations

For lower storage costs, consider [Azure Storage reserved capacity](storage-blob-reserved-capacity.md). A reservation provides a billing discount for a fixed amount of eligible Blob Storage or Azure Data Lake Storage capacity over a one-year or three-year term. Reserved capacity provides a billing discount and doesn't change the state of your storage resources or guarantee throughput or transaction rates.

If your workload needs a planned level of capacity, throughput, and transactions per second in a region, contact your Microsoft account team to discuss regional capacity and performance requirements and whether a reservation is appropriate.

## Next steps

- [Performance checklist for developers (Azure Blob Storage)](storage-performance-checklist-developers.md)
- [Scalability and performance targets for Azure Blob Storage](../common/scalability-targets-standard-account.md?toc=/azure/storage/blobs/toc.json)
- [Latency in Blob Storage](storage-blobs-latency.md)
- [Status and error codes](/rest/api/storageservices/Status-and-Error-Codes2)