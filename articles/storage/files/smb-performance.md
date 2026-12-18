---
title: Improve SMB Azure File Share Performance
description: Learn about ways to improve performance and throughput for SSD (premium) SMB Azure file shares, including SMB Multichannel and metadata caching.
author: normesta
ms.service: azure-file-storage
ms.topic: concept-article
ms.date: 12/15/2026
ms.author: normesta
ms.custom:
  - build-2025
  - sfi-image-nochange
# Customer intent: "As a storage administrator, I want to optimize the performance of SSD SMB Azure file shares using techniques like SMB Multichannel and metadata caching, so that I can enhance throughput and efficiency for demanding workloads."
---

# Improve performance for SMB Azure file shares

**Applies to:** :heavy_check_mark: SMB file shares on SSD media tier

This article explains how you can improve performance for SSD (premium) SMB Azure file shares, including using SMB Multichannel and metadata caching.

## Optimizing performance

The following tips might help you optimize performance:

- Make sure your storage account and your client are in the same Azure region to reduce network latency.
- Use multi-threaded applications and spread the load across multiple files.
- Run multiple performance tests and repeat. Don't draw conclusions based on one initial test.
- A new file share that uses a provisioned billing model starts with a full bucket of credits for credit-based bursting. A short test on a new share can measure burst IOPS instead of provisioned IOPS. A full bucket of credits lasts approximately one hour at the burst IOPS limit. For more information, see [Bursting](understand-performance.md#bursting).
- Performance benefits of SMB Multichannel increase with the number of files distributing the load.
- Provisioned file share performance is bound by the provisioned IOPS and throughput, and by single file limits. Credit-based bursting lets a provisioned file share use more IOPS than it has provisioned for a limited time. For details, see the [provisioned v2 model](understanding-billing.md#provisioned-v2-model), the [provisioned v1 model](understanding-billing.md#provisioned-v1-model), and [Bursting](understand-performance.md#bursting).
- Maximum performance of a single virtual machine (VM) client is still bound to VM limits. For example, [Standard_D32s_v3](/azure/virtual-machines/dv3-dsv3-series) supports a maximum bandwidth of approximately 1.86 GiB/sec. Ingress (writes to storage) is metered, but egress (reads from storage) isn't. File share performance is subject to machine network limits, CPUs, internal storage available network bandwidth, IO sizes, parallelism, and other factors.
- If performance is limited by a single client and workload is still below provisioned share limits, you can achieve higher performance by spreading the load over multiple clients.
- Use [zonal placement](zonal-placement.md) to select the specific availability zone in which your storage account resides. This allows you to place your VMs in the same availability zone as your storage, which can reduce latency by up to 30 percent. 

### The relationship between IOPS, throughput, and I/O sizes

**Throughput = IO size * IOPS**

Higher I/O sizes drive higher throughput and have higher latencies, resulting in a lower number of net IOPS. Smaller I/O sizes drive higher IOPS but result in lower net throughput and latencies. To learn more, see [Understand Azure Files performance](understand-performance.md).

## SMB Multichannel

SMB Multichannel enables an SMB client to establish multiple network connections to an SMB file share, improving throughput and resiliency. Azure Files supports SMB Multichannel on SSD file shares for both Windows and Linux SMB clients. For Windows clients, SMB Multichannel is enabled by default in all Azure regions. For supported Linux OS versions and detailed configuration, see [Linux SMB Multichannel](#linux-smb-multichannel-support).

### Benefits of SMB Multichannel

When you enable SMB Multichannel, clients can use multiple network connections. This setup boosts performance and lowers the cost of ownership. You get better performance through bandwidth aggregation over multiple NICs and by using Receive Side Scaling (RSS) support for NICs to spread the I/O load across multiple CPUs.

- **Increased throughput**:
    Multiple connections allow data to be transferred over multiple paths in parallel and thereby significantly benefits workloads that use larger file sizes with larger I/O sizes, and require high throughput from a single VM or a smaller set of VMs. Some of these workloads include media and entertainment for content creation or transcoding, genomics, and financial services risk analysis.
- **Higher IOPS**:
    NIC RSS capability allows effective load distribution across multiple CPUs with multiple connections. This helps achieve higher IOPS scale and effective utilization of VM CPUs. This is useful for workloads that have small I/O sizes, such as database applications.
- **Network fault tolerance**:
    Multiple connections mitigate the risk of disruption since clients no longer rely on an individual connection.
- **Automatic configuration**:
    When SMB Multichannel is enabled on clients and storage accounts, it allows for dynamic discovery of existing connections, and can create additional connection paths as necessary.
- **Cost optimization**:
    Workloads can achieve higher scale from a single VM, or a small set of VMs, while connecting to SSD file shares. This could reduce the total cost of ownership by reducing the number of VMs necessary to run and manage a workload.
- **Linux client performance scaling**:
    Linux SMB clients can now leverage multichannel to increase throughput and IOPS similar to Windows.
- **Cross-platform consistency**:
    Enables hybrid environments with both Windows and Linux clients achieving optimal performance.
- **Resiliency**:
    Multiple channels improve fault tolerance over heterogeneous networking.

For more information about SMB Multichannel, see the [Windows documentation](/azure-stack/hci/manage/manage-smb-multichannel).

This feature provides greater performance benefits to multi-threaded applications but typically doesn't help single-threaded applications. See the [Performance comparison](#performance-comparison) section for more details.

### Limitations

SMB Multichannel for Azure file shares currently has the following restrictions:

- Only available for SSD file shares. Not available for HDD file shares.
- Only supported on clients that are using SMB 3.1.1. Ensure SMB client operating systems are patched to recommended levels.
- The maximum number of channels is four. For details, see [Number of SMB channels exceeds four](/troubleshoot/azure/azure-storage/files/performance/files-troubleshoot-performance?toc=/azure/storage/files/toc.json#cause-4-number-of-smb-channels-exceeds-four).

### Verify SMB Multichannel is enabled on clients

SMB Multichannel only works when the feature is enabled on both client-side (your client) and service-side (your Azure storage account).

On Windows clients, SMB Multichannel is enabled by default. You can verify your configuration by running the following PowerShell command:

```PowerShell
Get-SmbClientConfiguration | Select-Object -Property EnableMultichannel
```

### Verify SMB Multichannel is enabled on your storage account

You can view the status of SMB Multichannel and enable or disable it on a storage account by using the Azure portal, Azure PowerShell, or Azure CLI.

# [Portal](#tab/azure-portal)
To view the status of SMB Multichannel, go to the storage account that contains your SSD file shares. From the service menu, under **Data storage**, select **Classic file shares**. You see the status of SMB Multichannel under the **File share settings** section. If you don't see it, make sure your storage account is of the FileStorage account kind.

:::image type="content" source="media/smb-performance/smb-multichannel-enabled.png" alt-text="A screenshot of the file shares section within the storage account highlighting the SMB Multichannel setting." lightbox="media/smb-performance/smb-multichannel-enabled.png":::

To enable or disable SMB Multichannel, select the current status (**Enabled** or **Disabled** depending on the status). The resulting dialog provides a toggle to enable or disable SMB Multichannel. Select the desired state and select **Save**.

:::image type="content" source="media/smb-performance/2-smb-multichannel-enable.png" alt-text="A screenshot of the dialog to enable or disable the SMB Multichannel feature.":::

# [PowerShell](#tab/azure-powershell)
To get the status of SMB Multichannel, use the `Get-AzStorageFileServiceProperty` cmdlet. Replace `<resource-group>` and `<storage-account>` with the appropriate values for your environment before running these PowerShell commands.

```PowerShell
$resourceGroupName = "<resource-group>"
$storageAccountName = "<storage-account>"

# Get reference to storage account
$storageAccount = Get-AzStorageAccount `
    -ResourceGroupName $resourceGroupName `
    -StorageAccountName $storageAccountName

# If you've never enabled or disabled SMB Multichannel and your file share was created before
# October 24, 2025, the value for the SMB Multichannel property returned by Azure Files will be 
# null. Null returned values should be interpreted as "default settings are in effect". 
# To make this more user-friendly, the following PowerShell commands replace null values with 
# the human-readable default values. 
$nullSmbMultichannelEnabled = $false

# Get the current value for SMB Multichannel
Get-AzStorageFileServiceProperty -StorageAccount $storageAccount | `
    Select-Object -Property `
        ResourceGroupName, `
        StorageAccountName, `
        @{ 
            Name = "SmbMultichannelEnabled"; 
            Expression = { 
                if ($null -eq $_.ProtocolSettings.Smb.Multichannel.Enabled) { 
                    $nullSmbMultichannelEnabled 
                } else { 
                    $_.ProtocolSettings.Smb.Multichannel.Enabled 
                } 
            } 
        }
```

To enable or disable SMB Multichannel, use the `Update-AzStorageFileServiceProperty` cmdlet.

```PowerShell
Update-AzStorageFileServiceProperty `
    -StorageAccount $storageAccount `
    -EnableSmbMultichannel $true
```

# [Azure CLI](#tab/azure-cli)
To get the status of SMB Multichannel, use the `az storage account file-service-properties show` command. Replace `<resource-group>` and `<storage-account>` with the appropriate values for your environment before running these commands.

```bash
RESOURCE_GROUP_NAME="<resource-group>"
STORAGE_ACCOUNT_NAME="<storage-account>"

# If you've never enabled or disabled SMB Multichannel and your file share was created before
# October 24, 2025, the value for the SMB Multichannel property returned by Azure Files will be 
# null. Null returned values should be interpreted as "default settings are in effect". 
# To make this more user-friendly, the following commands replace null values with 
# the human-readable default values. 

## Search strings
REPLACESMBMULTICHANNEL="\"smbMultichannelEnabled\": null"

# Replacement values for null parameters. 
NULLSMBMULTICHANNELENABLED="\"smbMultichannelEnabled\": false"

# Build JMESPath query string
QUERY="{" 
QUERY="${QUERY}smbMultichannelEnabled: protocolSettings.smb.multichannel.enabled"
QUERY="${QUERY}}"

# Get protocol settings from the Azure Files FileService object
protocolSettings=$(az storage account file-service-properties show \
    --resource-group $RESOURCE_GROUP_NAME \
    --account-name $STORAGE_ACCOUNT_NAME \
    --query "${QUERY}")

# Replace returned values if null with default values 
PROTOCOL_SETTINGS="${protocolSettings/$REPLACESMBMULTICHANNEL/$NULLSMBMULTICHANNELENABLED}"

# Print returned settings
echo $PROTOCOL_SETTINGS
```

To enable or disable SMB Multichannel, use the `az storage account file-service-properties update` command.

```azurecli
az storage account file-service-properties update \
    --resource-group $RESOURCE_GROUP_NAME \
    --account-name $STORAGE_ACCOUNT_NAME \
    --enable-smb-multichannel "true"
```
---

### Enable SMB Multichannel on older Windows operating systems

To support SMB Multichannel in Azure Files, make sure Windows has all the relevant patches. For several older Windows versions, including Windows Server 2016, Windows 10 version 1607, and Windows 10 version 1507, set extra registry keys to apply all relevant SMB Multichannel fixes on fully patched installations. If you're running a version of Windows that's newer than these three versions, no extra action is required.

#### Windows Server 2016 and Windows 10 version 1607

To enable all SMB Multichannel fixes for Windows Server 2016 and Windows 10 version 1607, run the following PowerShell command:

```PowerShell
Set-ItemProperty `
    -Path "HKLM:\SYSTEM\CurrentControlSet\Policies\Microsoft\FeatureManagement\Overrides" `
    -Name "2291605642" `
    -Value 1 `
    -Force
```

#### Windows 10 version 1507

To enable all SMB Multichannel fixes for Windows 10 version 1507, run the following PowerShell command:

```PowerShell
Set-ItemProperty `
    -Path "HKLM:\SYSTEM\CurrentControlSet\Services\MRxSmb\KBSwitch" `
    -Name "{FFC376AE-A5D2-47DC-A36F-FE9A46D53D75}" `
    -Value 1 `
    -Force
```

### Linux SMB Multichannel support

Azure Files supports SMB Multichannel with native Linux SMB clients on the following distributions:

| Distribution | Minimum kernel version |
|---|---|
| Ubuntu 24.04 AKS | 6.8.0-1042 |
| Ubuntu 24.04 VMs | 6.14.0-1017 |
| Ubuntu 22.04 VMs | 6.8.0-1044 |
| AzLinux 3.0 (VMs and AKS) | 6.6.106.1 |
| RHEL 9.7 | 5.14.0-611.5.1.el9_7 |
| RHEL 10.1 | 6.12.0-124.8.1.el10_1 |

These clients must be running the appropriate kernel stack and CIFS utilities that support multichannel. SMB Multichannel support on Linux enables performance scaling similar to Windows by establishing multiple parallel TCP connections to the same file share endpoint.

#### Prerequisites

The following are prerequisites to use SMB Multichannel with Linux.

- Kernel with SMB multichannel support enabled (see [Linux SMB Multichannel support](#linux-smb-multichannel-support))
- SMB 3.1.1
- Port 445/TCP open between client and Azure Files endpoint
- Make sure client-side receive-side scaling (RSS) is enabled for multiqueue support

#### Example mount command

The following is an example mount command for using SMB Multichannel with Linux.

```Bash
mount -t cifs //<storageaccount>.file.core.windows.net/<share> /mnt/azfiles \
   -o vers=3.1.1,username=<account>,password=<key>,dir_mode=0777,file_mode=0777, \
   multiuser,serverino,actimeo=30,max_channels=4
```

### Verify SMB Multichannel is configured correctly

To verify that SMB Multichannel is configured correctly, follow these steps:

1. Create a new SSD file share or use an existing SSD file share.
1. Make sure your client supports SMB Multichannel (one or more network adapters has receive-side scaling enabled). See the [Windows documentation](/azure-stack/hci/manage/manage-smb-multichannel) for more details.
1. Mount a file share to your client.
1. Generate load with your application.
    A copy tool such as robocopy /MT, or any performance tool such as Diskspd to read/write files can generate load.
1. Open PowerShell as an admin and run the following command:
`Get-SmbMultichannelConnection | fl`
1. Look for **MaxChannels** and **CurrentChannels** properties.

### Performance comparison

There are two categories of read/write workload patterns: single-threaded and multi-threaded. Most workloads use multiple files, but there could be specific use cases where the workload works with a single file in a share. This section covers different use cases and the performance impact for each of them. In general, most workloads are multi-threaded and distribute workload over multiple files so they should observe significant performance improvements with SMB Multichannel.

- **Multi-threaded/multiple files**:
    Depending on the workload pattern, you should see significant performance improvement in read and write I/Os over multiple channels. The performance gains vary from anywhere between 2x to 4x in terms of IOPS, throughput, and latency. For this category, SMB Multichannel should be enabled for the best performance.
- **Multi-threaded/single file**:
    For most use cases in this category, workloads benefit from having SMB Multichannel enabled, especially if the workload has an average I/O size (greater than 16 KiB). A few example scenarios that benefit from SMB Multichannel are backup or recovery of a single large file. An exception where you might want to disable SMB Multichannel is if your workload is heavy on small I/Os. In that case, you might observe a slight performance loss of about 10%. Depending on the use case, consider spreading load across multiple files, or disable the feature.
- **Single-threaded/multiple files or single file**:
    For most single-threaded workloads, there are minimum performance benefits due to lack of parallelism. Usually there's a slight performance degradation of 10% if SMB Multichannel is enabled. In this case, it's ideal to disable SMB Multichannel, with one exception. If the single-threaded workload can distribute load across multiple files and uses an average I/O size greater than 16 KiB, then there should be slight performance benefits from SMB Multichannel.

### Performance test configuration

For the charts in this article, the following configuration was used: A single Standard D32s v3 VM with a single RSS enabled NIC with four channels. Load was generated using diskspd.exe, multiple-threaded with IO depth of 10, and random I/Os with various I/O sizes.

### Multi-threaded/multiple files with SMB Multichannel

Load was generated against 10 files with various IO sizes. The scale up test results showed significant improvements in both IOPS and throughput test results with SMB Multichannel enabled. The following diagrams depict the results:

:::image type="content" source="media/smb-performance/diagram-smb-multi-channel-multiple-files-compared-to-single-channel-iops-performance.png" alt-text="Diagram of performance." lightbox="media/smb-performance/diagram-smb-multi-channel-multiple-files-compared-to-single-channel-iops-performance.png":::

:::image type="content" source="media/smb-performance/diagram-smb-multi-channel-multiple-files-compared-to-single-channel-throughput-performance.png" alt-text="Diagram of throughput performance." lightbox="media/smb-performance/diagram-smb-multi-channel-multiple-files-compared-to-single-channel-throughput-performance.png":::

- On a single NIC, for reads, performance increase of 2x-3x was observed and for writes, gains of 3x-4x in terms of both IOPS and throughput.
- SMB Multichannel allowed IOPS and throughput to reach VM limits even with a single NIC and the four channel limit.
- Because egress (reads from storage) isn't metered, read throughput was able to exceed the VM's published limit of approximately 1.86 GiB/sec, achieving greater than 2.7 GiB/sec. Ingress (writes to storage) remains subject to VM throughput limits.
- Spreading load over multiple files allowed for substantial improvements.

An example command used in this testing is: 

`diskspd.exe -W300 -C5 -r -w100 -b4k -t8 -o8 -Sh -d60 -L -c2G -Z1G z:\write0.dat z:\write1.dat z:\write2.dat z:\write3.dat z:\write4.dat z:\write5.dat z:\write6.dat z:\write7.dat z:\write8.dat z:\write9.dat `.

### Multi-threaded/single file workloads with SMB Multichannel

The load was generated against a single 128 GiB file. With SMB Multichannel enabled, the scale up test with multi-threaded/single files showed improvements in most cases. The following diagrams depict the results:

:::image type="content" source="media/smb-performance/diagram-smb-multi-channel-single-file-compared-to-single-channel-iops-performance.png" alt-text="Diagram of IOPS performance." lightbox="media/smb-performance/diagram-smb-multi-channel-single-file-compared-to-single-channel-iops-performance.png":::

:::image type="content" source="media/smb-performance/diagram-smb-multi-channel-single-file-compared-to-single-channel-throughput-performance.png" alt-text="Diagram of single file throughput performance." lightbox="media/smb-performance/diagram-smb-multi-channel-single-file-compared-to-single-channel-throughput-performance.png":::

- On a single NIC with larger average I/O size (greater than 16 KiB), there were significant improvements in both reads and writes.
- For smaller I/O sizes, there's a slight impact of approximately 10% on performance with SMB Multichannel enabled. You can mitigate this impact by spreading the load over multiple files or disabling the feature.
- Performance is still bound by [single file limits](storage-files-scale-targets.md).

## Metadata caching for SSD file shares

Metadata caching enhances the performance and scalability of SSD Azure file shares by reducing metadata operation latency, improving latency consistency, and increasing achievable IOPS and throughput. The feature supports both Windows and Linux SMB clients.

Metadata caching improves the performance of the following metadata operations:

- Create
- Open
- Close
- Delete

Metadata caching is available exclusively for SSD file shares at no additional cost. To further increase metadata scalability, you can also [register for increased file handle limits for SSD file shares (preview)](#register-for-increased-file-handle-limits-preview).

### Region support

Azure Files is transitioning from subscription-level opt-in registration to enabling metadata caching by default through a phased regional rollout.

In the following Azure regions, Azure Files automatically enables metadata caching for all new and existing SSD storage accounts. You don't need to register or take any action.

- Australia Central
- Australia Central 2
- Brazil Southeast
- Germany North
- Korea South
- Mexico Central
- North Central US
- Norway East
- Norway West
- South Africa West
- West Central US

Microsoft will add more regions as the rollout progresses.

### Register for metadata caching

For regions where Azure Files doesn't yet enable metadata caching by default, you can register your subscription to enable the feature ahead of the regional rollout.

You can register by using either the Azure portal or Azure PowerShell.

# [Azure portal](#tab/portal)

1. Sign in to the [Azure portal](https://portal.azure.com?azure-portal=true).
2. Search for and select **Preview features**.
3. Select the **Type** filter and select **Microsoft.Storage**.
4. Select **Azure Premium Files Metadata Cache** and then select **Register**.

# [Azure PowerShell](#tab/powershell)

To register your subscription by using Azure PowerShell, run the following commands. Replace `<your-subscription-id>` and `<your-tenant-id>` with your own values. 

```azurepowershell-interactive
Connect-AzAccount -SubscriptionId <your-subscription-id> -TenantId <your-tenant-id> 
Register-AzProviderFeature -FeatureName AzurePremiumFilesMetadataCacheFeature -ProviderNamespace Microsoft.Storage 
```

---

> [!IMPORTANT]
> Although listed under Preview Features, the feature follows GA SLAs. Contact the [Azure Files team](mailto:azfilespreview@microsoft.com) for further questions.

### Performance improvements with metadata caching

Most workloads or usage patterns that contain metadata can benefit from metadata caching. To determine if your workload contains metadata, you can [use Azure Monitor](analyze-files-metrics.md#monitor-utilization) to split the transactions by API dimension.

Typical metadata-heavy workloads and usage patterns include:

- Web/app services
- DevOps tasks
- Indexing/batch jobs
- Virtual desktops with home directories or other workloads that are primarily interacting with many small files, directories, or handles

The following diagrams depict potential results.

#### Reduce metadata latency

By caching file and directory paths for future lookups, metadata caching can reduce latency on frequently accessed files and directories by 30% or more for metadata-heavy workloads at scale.

:::image type="content" source="media/smb-performance/metadata-caching-latency.jpg" alt-text="Chart showing latency in milliseconds with and without metadata caching." border="false":::

#### Increase available IOPS

Metadata caching can increase available IOPS by more than 60% for metadata-heavy workloads at scale.

:::image type="content" source="media/smb-performance/metadata-caching-iops.jpg" alt-text="Chart showing available IOPS with and without metadata caching." border="false":::

#### Increase network throughput

Metadata caching can increase network throughput by more than 60% for metadata-heavy workloads at scale.

:::image type="content" source="media/smb-performance/metadata-caching-throughput.jpg" alt-text="Chart showing network throughput with and without metadata caching." border="false":::

## Register for increased file handle limits (preview)

To increase the maximum number of concurrent handles per file and directory for SSD SMB file shares from 2,000 to 10,000, register for the preview feature using the Azure portal or Azure PowerShell. If you have questions, contact the [Azure Files team](mailto:azfilespreview@microsoft.com).

# [Azure portal](#tab/portal)

1. Sign in to the [Azure portal](https://portal.azure.com?azure-portal=true).
1. Search for and select **Preview features**.
1. Select the **Type** filter and select **Microsoft.Storage**.
1. Select **Azure Premium Files Increased Maximum Opened Handles Count** and then select **Register**.

# [Azure PowerShell](#tab/powershell)

To register your subscription using Azure PowerShell, run the following commands. Replace `<your-subscription-id>` and `<your-tenant-id>` with your own values. 

```azurepowershell-interactive
Connect-AzAccount -SubscriptionId <your-subscription-id> -TenantId <your-tenant-id> 
Register-AzProviderFeature -FeatureName HigherHandlesCountOnSmb -ProviderNamespace Microsoft.Storage 
```
---

## Next steps

- [Understand Azure Files performance](understand-performance.md)
- [Check SMB Multichannel status](files-smb-protocol.md#smb-multichannel)
- See the [Windows documentation](/azure-stack/hci/manage/manage-smb-multichannel) for SMB Multichannel
