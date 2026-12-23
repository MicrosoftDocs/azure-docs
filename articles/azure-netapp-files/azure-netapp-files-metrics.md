---
title: Metrics for Azure NetApp Files
description: Azure NetApp Files provides metrics on allocated storage, actual storage usage, volume I/OPS, and latency. Use these metrics to understand usage and performance.
services: azure-netapp-files
author: b-hchen
ms.service: azure-netapp-files
ms.topic: concept-article
ms.date: 09/11/2026
ms.author: anfdocs
# Customer intent: As a cloud storage administrator, I want to analyze performance and usage metrics for Azure NetApp Files, so that I can optimize storage provisioning and ensure efficient operation of my storage resources.
---
# Metrics for Azure NetApp Files

Azure NetApp Files provides metrics on allocated storage, actual storage usage, volume I/OPS, and latency. By analyzing these metrics, you can gain a better understanding on the usage pattern and volume performance of your NetApp accounts.  

>[!IMPORTANT]
>These metrics are for the Flexible, Standard, Premium, and Ultra service levels. <!-- For Elastic zone-redundant storage, see [Metrics for Azure NetApp Files' Elastic zone-redundant storage](elastic-metrics.md). -->

## Definitions 

Understanding the terminology related to performance and capacity in Azure NetApp Files is essential to understanding the metrics available:  

- **Capacity pool**: A capacity pool is how capacity is billed in Azure NetApp Files. Capacity pools contain one or more volumes. 
- **Volume quota**: The amount of capacity provisioned to an Azure NetApp Files volume. For Auto QoS volumes, throughput is proportional to volume size. For Manual QoS, you set the throughput independently from the volume capacity. For more information, see [QoS types for capacity pools](azure-netapp-files-understand-storage-hierarchy.md#qos_types).
- **Throughput**: The amount of data transmitted across the wire (read/write/other) between Azure NetApp Files and the client. Throughput in Azure NetApp Files is measured in bytes per second. 
- **Latency**: Latency is the amount of time for a storage operation to complete within storage from the time it arrives to the time it's processed and is ready to be sent back to the client. Azure NetApp Files measures latency in milliseconds (ms).

## Metric collection interval

Unless otherwise specified, Azure NetApp Files metrics represent values over a five-minute average. As a result, reported metric values reflect the average activity during that interval rather than instantaneous values. Short-duration spikes or transient workload behavior might not be fully visible in the reported metrics.

Metrics with collection interval explicitly describe their collection or reporting methodology in the metric definition.

For example, suppose throughput is sampled repeatedly during a 5-minute interval. During those 5 minutes:

   Minute 1: 100 MiB/s 
   
   Minute 2: 120 MiB/s
   
   Minute 3: 500 MiB/s (brief spike)
   
   Minute 4: 110 MiB/s
   
   Minute 5: 120 MiB/s

The metric shown for that interval might be approximately: 
(100 + 120 + 500 + 110 + 120) / 5 = 190 MiB/s

Instead of showing the instantaneous peak of 500 MiB/s, Azure Monitor displays the aggregated value of about 190 MiB/s for that 5-minute collection interval.

### Why does this matter?

If you're troubleshooting Azure NetApp Files performance, a very short spike (for example, a 30-second burst to maximum throughput) might be diluted by the other 4½ minutes of lower activity. The graph might look relatively smooth even though the workload experienced brief periods of saturation. Interpret the metric as "average behavior during the 5-minute interval", and not "what happened at a specific second".

## About storage performance operation metrics 

An operation in Azure NetApp Files is defined as _something_ that happens during a client/server conversation. For instance, when a client requests a file to be read from Azure NetApp Files, read and other operations are sent and received between the client and server.  

When monitoring the Azure NetApp Files volume, read and write operations are self-explanatory. Also included in the metrics is a metric called **Other IOPS**, meaning any operation that isn't a read or write. The **Other IOPS** metric encompasses operations such as metadata, which is present alongside most read and write operations.

The following types of metadata operations are included in the **Other IOPS** metric: 

**NFSv3** 

NFSv3 metadata calls included in **Other IOPS** as covered in [RFC-1813](https://www.rfc-editor.org/rfc/rfc1813): 

- Procedure 0: NULL - Do nothing 
- Procedure 1: GETATTR - Get file attributes 
- Procedure 2: SETATTR - Set file attributes 
- Procedure 3: LOOKUP - Lookup filename 
- Procedure 4: ACCESS - Check Access Permission 
- Procedure 5: READLINK - Read from symbolic link 
- Procedure 8: CREATE - Create a file 
- Procedure 9: MKDIR - Create a directory 
- Procedure 10: SYMLINK - Create a symbolic link 
- Procedure 11: MKNOD - Create a special device 
- Procedure 12: REMOVE - Remove a File 
- Procedure 13: RMDIR - Remove a Directory 
- Procedure 14: RENAME - Rename a File or Directory 
- Procedure 15: LINK - Create Link to an object 
- Procedure 16: READDIR - Read From Directory 
- Procedure 17: READDIRPLUS - Extended read from directory 
- Procedure 18: FSSTAT - Get dynamic file system information 
- Procedure 19: FSINFO - Get static file system Information 
- Procedure 20: PATHCONF - Retrieve POSIX information 
- Procedure 21: COMMIT - Commit cached data on a server to stable storage 

**NFSv4.1** 

NFSv4.1 metadata calls included in **Other IOPS** as covered in [RFC-7530](https://www.rfc-editor.org/rfc/rfc7530): 

- Procedure 0: NULL – Do nothing 
- Procedure 1: COMPOUND – Combining multiple NFS operations into a single request 
- Operation 3: ACCESS – Check access rights 
- Operation 4: CLOSE – Close file 
- Operation 5: COMMIT – Commit cached data 
- Operation 6: CREATE - Create a nonregular file object 
- Operation 7: DELEGPURGE - Purge delegations awaiting recovery 
- Operation 8: DELEGRETURN - Return delegation 
- Operation 9: GETATTR - Get attributes 
- Operation 10: GETFH - Get current filehandle 
- Operation 11: LINK - Create link to a file 
- Operation 12: LOCK - Create lock 
- Operation 13: LOCKT - Test for Lock 
- Operation 14: LOCKU - Unlock file 
- Operation 15: LOOKUP - Look Up filename 
- Operation 16: LOOKUPP - Look Up parent directory 
- Operation 17: NVERIFY - Verify difference in attributes 
- Operation 18: OPEN - Open a regular file 
- Operation 19: OPENATTR - Open named attribute directory 
- Operation 20: OPEN_CONFIRM - Confirm open 
- Operation 21: OPEN_DOWNGRADE - Reduce open file access 
- Operation 22: PUTFH - Set current filehandle 
- Operation 23: PUTPUBFH - Set public filehandle 
- Operation 24: PUTROOTFH - Set root filehandle 
- Operation 26: READDIR - Read directory 
- Operation 27: READLINK - Read symbolic link 
- Operation 28: REMOVE - Remove file system object 
- Operation 29: RENAME - Rename directory entry 
- Operation 30: RENEW - Renew a lease 
- Operation 32: SAVEFH - Save current filehandle 
- Operation 33: SECINFO - Obtain available security 
- Operation 34: SETATTR - Set attributes 
- Operation 35: SETCLIENTID - Negotiate client ID 
- Operation 36: SETCLIENTID_CONFIRM - Confirm client ID 
- Operation 37: VERIFY - Verify same attributes 
- Operation 39: RELEASE_LOCKOWNER – Release lock-owner state 

**SMB (includes SMB2 and SMB3.x)** 

SMB commands included in **Other IOPS** with opcode value: 

| SMB command | Opcode value | 
| - | - |
| SMB2 NEGOTIATE | 0x0000 |
| SMB2 SESSION_SETUP | 0x0001 |
| SMB2 LOGOFF | 0x0002 |
| SMB2 TREE_CONNECT | 0x0003 |
| SMB2 TREE_DISCONNECT | 0x0004 |
| SMB2 CREATE | 0x0005 |
| SMB2 CLOSE | 0x0006 |
| SMB2 FLUSH | 0x0007 |
| SMB2 LOCK | 0x000A |
| SMB2 IOCTL | 0x000B |
| SMB2 CANCEL | 0x000C |
| SMB2 ECHO | 0x000D |
| SMB2 QUERY_DIRECTORY | 0x000E |
| SMB2 CHANGE_NOTIFY | 0x000F | 
| SMB2 QUERY_INFO | 0x0010 |
| SMB2 SET_INFO | 0x0011 |
| SMB2 OPLOCK_BREAK | 0x0012 | 

## Ways to access metrics 

Azure NetApp Files metrics are natively integrated into Azure monitor. From within the Azure portal, you can find metrics for Azure NetApp Files capacity pools and volumes from two locations:

- From [Azure monitor](/azure/azure-monitor/platform/monitor-azure-resource), select **Metrics** then choose a capacity pool or volume. Select **Metric** to view the available metrics:
   
    :::image type="content" source="./media/azure-netapp-files-metrics/metrics-select-pool-volume.png" alt-text="Screenshot that shows how to access Azure NetApp Files metrics for capacity pools or volumes." lightbox="./media/azure-netapp-files-metrics/metrics-select-pool-volume.png":::

    >[!TIP]
    >For [cache volumes](#cache-volume-metrics), select the **Scope** field and then enter the cache's full resource ID in the search filter. 
  	
- From the Azure NetApp Files capacity pool or volume, select **Metrics**. Then select **Metric** to view the available metrics:
   
    :::image type="content" source="./media/azure-netapp-files-metrics/metrics-navigate-volume.png" alt-text="Snapshot that shows how to navigate to the Metric pull-down." lightbox="./media/azure-netapp-files-metrics/metrics-navigate-volume.png":::

## Subscription quota metrics

Subscription quota metrics display subscription-level quotas relative to the imposed limits. These metrics are displayed in two columns: the available limit and the consumption by your subscription.

:::image type="content" source="./media/azure-netapp-files-metrics/subscription-quota.png" alt-text="Screenshot of subscription quota metrics." lightbox="./media/azure-netapp-files-metrics/subscription-quota.png":::

- *Accounts per subscription*

    Number of NetApp accounts per region 

- *Capacity pools per subscription*

    Number of capacity pools per subscription

- *Snapshots per volume*

    Number of snapshots per volume

- *Buckets per volume*

    Number of buckets per volume

- *Total backup enabled volumes per subscription*

    Maximum number of volumes that can be backed up per subscription 

- *Total cool access volumes per subscription* 

    Total number of cool access volumes per subscription 

- *Volumes per subscription*

    Total number of volumes per subscription

- *Volumes per capacity pool*

    Total number of volumes per capacity pool

- *Total DP volumes per subscription* 

    Total number of data protection volumes per subscription (destination volumes)

- *Short-term clone volumes per source volume*

    Total number of short-term clone volumes per source volume

- *Short-term clone volumes per subscription*

    Total number of short-term clone volumes per subscription

- *Ransomware protection volumes per subscription*

    Total number of volumes protected with advanced ransomware protection per subscription

- *Total TIBs per subscription* 

    Total regional capacity per subscription 

## <a name="capacity_pools"></a>Usage metrics for capacity pools

- *Pool Allocated Size*   
    The provisioned size of the pool.

- *Pool Allocated to Volume Size*  
    The total of volume quota (GiB) in a given capacity pool (that is, the total of the volumes' provisioned sizes in the capacity pool).  
    This size is the size you selected during volume creation.  

- *Pool Consumed Size*  
    The total of logical space (GiB) used across volumes in a capacity pool.  

- *Total Snapshot Size for the Pool*    
    The sum of snapshot size from all volumes in the pool.

## <a name="volumes"></a>Usage metrics for volumes

Azure NetApp Files provides metrics on allocated storage, actual storage usage, volume I/OPS, and latency. Use these metrics to understand usage and performance.

- *Percentage Volume Consumed Size*

    The percentage of the volume consumed, including snapshots.  
    Aggregation metrics (for example, min, max) aren't supported for percentage volume consumed size.
- *Volume Allocated Size* 
  
    The provisioned size of a volume
- *Volume Quota Size*    

    The quota size (GiB) the volume is provisioned with.   
- *Volume Consumed Size*   

    Logical size of the volume (used bytes).  
    This size includes logical space used by active file systems and snapshots.  
- *Volume Snapshot Size*   
 
   The size of all snapshots in a volume.  
- *Volume Inodes Quota*
    
    The volume's maximum allowed [inodes (or `maxfiles`)](maxfiles-concept.md) if the limit was increased via support request. If the limit hasn't been increased via support request, this metric's value is 0.

- *Volume Inodes Total*

    The volume's maximum allowed [inodes (or `maxfiles`)](maxfiles-concept.md) based on the volume size.
- *Volume Inodes Used*

    The volume's used [inodes (or `maxfiles`)](maxfiles-concept.md).

- *Volume Inodes Percentage* 

    The percentage of the volume's available [inodes (or `maxfiles`)](maxfiles-concept.md) consumed.

    If the volume inode limit has been increased by a support request, the percentage is calculated based on Volume Inodes Quota metric. If the volume inode limit is the default value based on the volume size, the percentage is calculated based on the Volume Inodes Total metric.

- *Throughput limit reached*
    
    Throughput limit reached is a boolean metric that denotes the volume is hitting its QoS limits. If the metric displays 1, the volume has reached its throughput, and throughput for this volume will be throttled. The value 0 means this limit hasn't yet been reached.

     > [!NOTE] 
     > The "Throughput limit reached" metric is collected every 5 minutes. If the limit has been reached during the previous five-minute window, it means the limit has been reached in that window. 
    
    If the volume is hitting the throughput limit, it's not sized appropriately for the application's demands. To resolve throughput issues:

    - Resize the volume: 

        To avoid throttling, increase the volume's size to allocate more throughput.
        
    - Modify the service level:
    
        The Premium and Ultra service levels in Azure NetApp Files cater to workloads with higher throughput requirements. [Moving the volume to a capacity pool in a higher service level](dynamic-change-volume-service-level.md) automatically increases these limits for the volume. 
    - Change the workloads/application:

        Consider repurposing the volume and delegating a different volume with a larger size and/or in a higher service level to meet your application requirements. If it's an NFS volume, consider changing mount options to reduce data flow if your application supports those changes.

    :::image type="content" source="./media/azure-netapp-files-metrics/throughput-limit-reached.png" alt-text="Screenshot that shows Azure NetApp Files metrics a line graph demonstrating throughput limit reached." lightbox="./media/azure-netapp-files-metrics/throughput-limit-reached.png":::

- *QoS Latency Delta*
    
    QoS Latency Delta represents the total QoS latency for a volume over a time period.
    
    :::image type="content" source="./media/azure-netapp-files-metrics/quality-of-service-latency-delta.png" alt-text="Screenshot that shows Azure NetApp Files metrics displaying the total latency for the exceeded throughput." lightbox="./media/azure-netapp-files-metrics/quality-of-service-latency-delta.png":::


## Performance metrics for volumes

> [!NOTE] 
> Volume latency for *Average Read Latency* and *Average Write Latency* is measured within the storage service and doesn't include network latency.

- *Average Read Latency*   
    The average roundtrip time (RTT) for reads from the volume in milliseconds.
- *Average Write Latency*   
    The average roundtrip time (RTT) for writes from the volume in milliseconds.
- *Read IOPS*   
    The number of read operations to the volume per second.
- *Write IOPS*   
    The number of write operations to the volume per second.
- *Other IOPS* 

    The number of [other operations](#about-storage-performance-operation-metrics) to the volume per second. 
- *Total IOPS*

    A sum of the write, read, and other operations to the volume per second. 

## <a name="replication"></a>Volume replication metrics

> [!NOTE] 
> * Network transfer size (for example, the *Volume replication total transfer* metrics) might differ from the source or destination volumes of a cross-region replication. This behavior is a result of efficient replication engine being used to minimize the network transfer cost.
> * Volume replication metrics are currently populated for replication destination volumes and not the source of the replication relationship.

- *Is volume replication status healthy*   
    The condition of the replication relationship. A healthy state is denoted by `1`. An unhealthy state is denoted by `0`. For more information about interpreting healthy and unhealthy replication states, including scenarios where a replication relationship temporarily reports an unhealthy status while a transfer is still in progress, see [Display health and monitor status of replication relationship in Azure NetApp Files](cross-region-replication-display-health-status.md).

- *Is volume replication transferring*    
    Whether the status of the volume replication is transferring. 

- *Volume replication lag time* <br>
    The delay between when data is written to the source volume and when it’s available on the destination volume.

> [!NOTE]
> When assessing the health status of the volume replication, consider the volume replication lag time. If the lag time is greater than the replication schedule, the replication volume doesn't catch up to the source before the next scheduled update starts. To resolve this issue, adjust the replication schedule. 

- *Volume replication last transfer duration*   
    The time taken for the most recent replication session to transfer all changed data (example: blocks, snapshots) from the source volume to the destination volume. 

- *Volume replication last transfer size*    
    The total amount of data transferred during the most recent replication session from a source volume to its destination volume.
  
- *Volume replication progress*    
    The total amount of data in bytes transferred for the current transfer operation. 

- *Volume replication total transfer*   
    The cumulative volume of data transferred from the source volume to the destination volume throughout the entire lifetime of the replication relationship. 

## Throughput metrics for capacity pools   

* *Pool allocated throughput*    
    Sum of the throughput of all the volumes belonging to the pool.
    
* *Provisioned throughput for the pool*   
    Provisioned throughput of this pool.

## Throughput metrics for volumes   

* *Read throughput*   

    Read throughput in bytes per second.
    
* *Total throughput*   
    Sum of all throughput in bytes per second.

* *Write throughput*    

    Write throughput in bytes per second.

* *Other throughput*   

    Other throughput (that isn't read or write) in bytes per second.

* *Total throughput*

    Sum of all throughput (read, write, and other) in bytes per second.

## Volume backup metrics  

* *Is Volume Backup Enabled*   

    Shows whether backup is enabled for the volume. `1` is enabled. `0` is disabled.

* *Is Volume Backup Operation Complete*   

    Shows whether the last volume backup or restore operation is successfully completed.  `1` is successful. `0` is unsuccessful.

* *Is Volume Backup Suspended*   

    Shows whether the backup policy is suspended for the volume. A value of  `1` means it's not suspended. A value of `0` means it's suspended.

* *Volume Backup Bytes*   

    The total bytes backed up for this volume.

* *Volume Backup Operation Last Transferred Bytes*   

    Total bytes transferred for last backup operation.

* *Volume Backup Restore Operation Last Transferred Bytes*   

    Total bytes transferred for last backup restore operation.

## Cool access metrics

* *Volume cool tier size*   
    Volume footprint for the cool tier.

* *Volume cool tier data read size*   
    Data read in using `GET` per volume.

* *Volume cool tier data write size*   
    Data tiered out using `PUT` per volume. 

## Cache volume metrics

* *Cache volume miss blocks*      

    This metric counts missed blocks in the caching process. During steady-state, after warming of cache, if this value exceeds client requested blocks, this is indicative of a less than ideal workload type.

* *Client requested blocks*

    A data movement over time count to provide insights into latency. 

* *Constituents at capacity count*    

    A count of the constituents that are at least 90% full.

* *Cache volume connection status*  

    The metric displays 1 if all the cache volumes can connect to the origin volume. A value of 0 means the connection isn't working. 

* *Maximum file size*  
   
    The maximum file size in bytes.

## Next steps

* [Understand the storage hierarchy of Azure NetApp Files](azure-netapp-files-understand-storage-hierarchy.md)
* [Create a capacity pool](azure-netapp-files-set-up-capacity-pool.md)
* [Create a volume for Azure NetApp Files](azure-netapp-files-create-volumes.md)
