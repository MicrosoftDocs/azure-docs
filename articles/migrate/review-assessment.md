---
title: Review Azure VM assessment
description: Describes the properties of an Azure VM assessment in Azure Catalyst
author: ankitsurkar06
ms.author: ankitsurkar
ms.service: azure-migrate
ms.topic: concept-article
ms.reviewer: v-gajeronika
ms.date: 12/24/2026
ai-usage: ai-assisted
ms.update-cycle: 365-days
# Customer intent: "As a cloud architect, I want to review the assessment of on-premises VMs for Azure migration, so that I can ensure readiness, optimize sizing, and estimate costs effectively before proceeding with migration."
---

# Review Azure VM assessment 

This article describes the various components of an Azure VM assessment and how you can review the assessment after it's created.

## Overview

Once you create the Azure VM assessment, you can review it at **Plan** > **Assessments** > **Workloads**.

If it's a performance-based assessment with servers discovered using appliance, you can review the confidence rating of the assessment before you look at the report. The confidence rating is an indicator of the quality of the data that was available for creating assessments. [Learn more](confidence-ratings.md).

On the **Overview** page, you can review the overall readiness and estimated monthly cost of hosting the VMs on Azure after migration using the lift and shift method. 

To review the assessment report for each on-premises VM, select **Servers to Azure VM (Lift and shift)**. Search for the desired on-premises server and select it to review the assessment result. For each on-premises server, you can review the readiness, source properties that were used to identify the desired targets, and Target recommendations.  
 
## Azure Readiness 
For each source server, you can review the Azure readiness. Azure readiness is defined as the compatibility of the on-premises server with the Azure target. The readiness for Azure VM depends on the operating system, boot type, OS disk size, storage, compute, and security requirements. Each on-premises server is divided in the following categories: 

- **Ready for Azure**: The workloads can be migrated as-is to Azure without any changes. It will start in Azure with full Azure support. 

- **Conditionally ready for Azure**: The workloads might start in Azure but might not have full Azure support. For example, Azure doesn't support a server that's running an old version of Windows Server. You must be careful before you migrate these servers to Azure. To fix any readiness issues, follow the remediation guidance the assessment suggests. 

- **Not ready for Azure**: The server won't start in Azure. For example, if an on-premises server's disk stores more than 64 TB, Azure can't host the server. Follow the remediation guidance to fix the issues before migration. 

- **Readiness unknown**: Azure Catalyst can't determine the readiness of the server because of insufficient metadata. 

## Right-sized recommendations 

After the server is marked as ready for Azure, the assessment makes sizing recommendations in the assessment. These recommendations identify the target for the on-premises workloads being assessed. Sizing calculations depend on whether you're using as-is on-premises sizing or performance-based sizing. 

| **Assessment type**  | **Data**|
|------------------|----|
| **Performance-based** | The compute recommendation is based on CPU and memory utilization data. <br> The storage recommendation is based on the input/output operations per second (IOPS) and throughput of the on-premises disks. Available disk types are Azure Standard HDD, Azure Standard SSD, Azure Premium disks, and Azure Ultra Disks.  |
| **As-is on-premises** | The compute recommendation is based on the on-premises server size. <br> The recommended storage is based on the selected storage type for the assessment.|

You can review the source properties that were used for right-sizing the targets. For each on-premises workload, the configuration properties and the aggregated performance data are available. Review the allocated cores, allocated memory, CPU utilization, and memory utilization for compute right-sizing and disk size, read IO/s, and throughput for storage recommendations.  

On the **Target recommendations** page, you can review the target configuration and the recommendation reasoning for each target component like compute, storage, network etc.  


## Calculate sizing (as-is on-premises) 

If you use as-is on-premises sizing, the assessment doesn't consider the performance history of the VMs and disks in the Azure VM assessment. 

- **Compute sizing**: The assessment allocates an Azure VM SKU based on the size allocated on-premises. 
- **Storage and disk sizing**: The assessment recommends the appropriate disk type based on the storage type specified in the assessment properties. Available storage types are Standard HDD, Standard SSD, Premium, and Ultra Disk.  
- **Network sizing**: The assessment considers the network adapter on the on-premises server. 

## Calculate sizing for performance-based assessment

If you use performance-based sizing in an Azure VM assessment, the assessment makes sizing recommendations as follows: 

The assessment considers the performance (resource utilization) history of the server along with the [processor benchmark](common-questions-discovery-assessment.md#i-see-a-banner-on-my-assessment-that-the-assessment-now-also-considers-processor-parameters-what-will-be-the-impact-of-recalculating-the-assessment) to identify the VM size and disk type in Azure. 

> [!Note]
> If you import servers using a CSV file, the performance values you specify (CPU utilization, Memory utilization, Disk IOPS and throughput) are used if you choose performance-based sizing. You will not be able to provide performance history and percentile information. 

This method is especially helpful if you overallocated the on-premises server, utilization is low, and you want to right size the Azure VM to save costs. 

If you don't want to use the performance data, reset the sizing criteria to as-is on-premises, as described in the previous section. 

### Storage sizing calculations 

For storage sizing in an Azure VM assessment, Azure Catalyst tries to map each disk that is attached to the server to an Azure disk. Sizing works as follows: 

1. The assessment adds the read and write IOPS of a disk to get the total IOPS required. Similarly, it adds the read and write throughput values to get the total throughput of each disk. For import-based assessments, you can provide the total IOPS, total throughput, and total number of disks in the imported file without specifying individual disk settings. If you do this, individual disk sizing is skipped and the supplied data is used directly to compute sizing, and select an appropriate VM SKU.
   
2. The disk size for the target disks are identified based on the actual utilization of storage allocated to the server on-premises. In case the machine has only one disk, the assessment provides two probable disk targets. One target disk  is of the size of allocated disk and the other is of the size calculated based on actual utilization. In case there are multiple disks attached to the server on-premises and the utilization is not available for each disk the recommended disk is identified by using total utilization at VM level and considering normal distribution across all the disks. For ease of migration three probables are provided sized at allocated size, at 50% of allocated size and at 25% of allocated size and you can choose the correct disk based on exact utilization. Migration using Azure Catalyst server migration tool supports migration only to disks that of size equal to or greater than on-premises disks 
> [!Note]
> Migration using Azure Catalyst server migration tool supports migration only to disks that are of size equal to or greater than on-premises disks. To migrate to the disk of recommended size that is smaller than the allocated disk, migration has to be done in two steps. First migrate to the disk equal to allocated size disk (target disk always available in the list of probables). Create a disk of recommended size, use _azcopy_ or _robocopy_ to move the data. Deallocate the disk and connect the new disk to Azure VM. 

3. Disks are selected as follows: 
   - If assessment can't find a disk with the required IOPS and throughput, it marks the server as unsuitable for Azure. 
   - If assessment finds a set of suitable disks, it selects the disks that support the location specified in the assessment settings. 
   - If there are multiple eligible disks, assessment selects the disk with the lowest cost. 
   - If performance data for any disk is unavailable, the configuration disk size is used to find a Standard SSD in Azure. 
   - For Ultra Disks, there's a range of IOPS and throughput that is allowed for a particular disk size, and thus the logic used in sizing is different from Standard and Premium disks. Three Ultra Disk sizes are calculated: 
      - One disk (Disk 1) is found that can satisfy the disk size requirement.
      - One disk (Disk 2) is found that can satisfy total IOPS requirement. IOPS to be provisioned = (source disk throughput) * 1024/256 
      - One disk (Disk 3) is found that can satisfy total throughput requirement 
    - Out of the three disks, one with the max disk size is found and is rounded up to the next available [Ultra Disk offering](/azure/virtual-machines/disks-types#ultra-disks). This is the provisioned Ultra Disk size. 
    - Provisioned IOPS is calculated using the following logic: 
      - If source throughput discovered is in the allowable range for the Ultra Disk size, provisioned IOPS is equal to source disk IOPS.
      - Else, provisioned IOPS is calculated using IOPS to be provisioned = (source disk throughput) *1024/256 
      - Provisioned throughput range is dependent on provisioned IOPS. [Learn more](assessment-report.md#coverage)
      
### Network sizing 

For an Azure VM assessment, the assessment tries to find an Azure VM that supports the number and required performance of network adapters attached to the on-premises server. 

- To get the effective network performance of the on-premises server, the assessment aggregates the data transmission rate out of the server (network out) across all network adapters. It then applies the comfort factor. It uses the resulting value to find an Azure VM that can support the required network performance. 
- Along with network performance, the assessment also considers whether the Azure VM can support the required number of network adapters. 
- If network performance data is unavailable, the assessment considers only the network adapter count for VM sizing. 

### Compute sizing 

After it calculates storage and network requirements, the assessment considers CPU and RAM requirements to find a suitable VM size in Azure. 

- Azure Catalyst considers the effective utilized cores (including [processor benchmark](common-questions-discovery-assessment.md#i-see-a-banner-on-my-assessment-that-the-assessment-now-also-considers-processor-parameters-what-will-be-the-impact-of-recalculating-the-assessment)) and RAM to find a suitable Azure VM size. 
- If no suitable size is found, the server is marked as unsuitable for Azure. 
- If a suitable size is found, Azure Catalyst applies storage and networking calculations. It then applies location and pricing-tier settings for the final VM size recommendation. 
- If there are multiple eligible Azure VM sizes, the one with the lowest cost is recommended. 

After sizing recommendations are completed, an Azure VM assessment in Azure Catalyst calculates compute and storage costs for migration. 

To right-size on-premises servers for B-Series VM targets, a minimum of seven days of performance data is required to establish the workload pattern. B-Series VMs are ideal for workloads that remain idle most of the time but occasionally require high CPU performance, such as development/test environments, small web servers, and batch jobs. These VMs use a CPU credit system that allows you to pay for baseline performance and burst when needed. When the workload runs below the base CPU level, credits accumulate and are stored up to a maximum limit; these credits are then consumed during spikes to enable higher performance. The assessment service analyzes seven days of performance data to ensure that the credits required during bursts are always less than the accumulated credits. If the on-premises VM passes this check, it is considered suitable for a B-Series target without risking performance degradation.
Example:
If a VM has a baseline CPU of 20% and runs at 10% for most of the day, it earns credits for the unused 10%. Over seven days, these credits accumulate and can be used during short spikes where CPU usage jumps to 80% for 15 minutes. If the accumulated credits are sufficient to cover these bursts, the VM qualifies for a B-Series recommendation.

## Compute cost 

Azure Catalyst uses the recommended Azure VM size and the Azure Billing API to calculate the monthly cost for the server. 

The calculation considers the following: 

- Operating system 
- Software assurance 
- Reserved instances or Azure Savings Plan
- Program or offer: Pay-as-you-go, Enterprise Agreement (EA), or Microsoft Customer Agreement (MCA)
- Environment type: Production or Dev/Test
- Discount (%), when enabled
- VM uptime 
- Location 
- Currency settings 

Dev/Test is a separate **Environment type**, not an offer. Savings options other than **None** require **Pay-as-you-go** and are available with **Environment type** set to either **Production** or **Dev/Test**. **Discount (%)** is available only with **Pay-as-you-go** and savings options set to **None**; it's disabled for **EA** and **MCA**.

The assessment aggregates the cost across all servers to calculate the total monthly Compute cost.

## Storage cost 

The monthly storage cost for a server is calculated by aggregating the monthly cost of all disks that are attached to the server. 

### Standard and Premium disk 

The cost for Standard or Premium disks is calculated based on the selected/recommended disk size. 

### Ultra Disk 

The cost for Ultra Disk is calculated based on the provisioned size, provisioned IOPS, and provisioned throughput. [Learn more](https://azure.microsoft.com/pricing/details/managed-disks/).

The cost is calculated using the following logic: 

- Cost of disk size is calculated by multiplying provisioned disk size by hourly price of disk capacity.
- Cost of provisioned IOPS is calculated by multiplying provisioned IOPS by hourly provisioned IOPS price.
- Cost of provisioned throughput is calculated by multiplying provisioned throughput by hourly provisioned throughput price.

The Ultra Disk VM reservation fee isn't added in the total cost. [Learn more](https://azure.microsoft.com/pricing/details/managed-disks/). 

The assessment calculates the total monthly storage costs by adding together the storage costs of all servers. Disk pricing uses the selected **Program/offer**, including negotiated EA disk prices, and any applicable **Discount (%)**. For the conditions that enable discounts, see [Pricing settings](cost-estimation.md#pricing-settings).

## Security cost 

For servers recommended for Azure VM, if they're ready to run Defender for Server, the Defender for Server cost (Plan 2) per server for that region is added. The assessment aggregates the cost across all servers to calculate the total monthly security cost. 

Costs are displayed in the currency specified in the assessment settings. 

For each on-premises server, you can review if there are any data collection issues that might result in a low confidence score of the overall assessment.  

## VM Security type

Azure Catalyst determines each VM’s compatibility with **Trusted Launch Virtual Machine (TVM)** requirements and recommends a VM security type, Trusted Launch or Standard. It verifies the supported operating systems, generation type (Gen 2), boot and disk configuration, and other prerequisites defined by Azure for Trusted Launch. 
 - If a VM meets the requirements, Azure Catalyst recommends **Trusted Launch** by default to provide enhanced security features, such as **secure boot, vTPM**, and integrity monitoring at no extra cost. If the VM doesn't meet the criteria, it is assigned a **Standard security type**, ensuring compatibility while maintaining migration readiness.
 - VMs that don't meet Trusted Launch requirements are assigned **Standard** security type to ensure migration compatibility.

For VMs requiring stronger security and compliance, you can also choose **Azure Confidential Virtual Machine (CVM)**, which provide hardware-backed memory encryption and trusted execution environments to help protect data in use. 
 - VMs that don't meet **Confidential Virtual Machine** requirements are assigned **Standard** or **Trusted Launch** security type accordingly to ensure migration compatibility.

For more information on these security types, see [Trusted Launch Virtual Machines](/azure/virtual-machines/trusted-launch) and [Confidential Virtual Machines](/azure/confidential-computing/confidential-vm-overview).
