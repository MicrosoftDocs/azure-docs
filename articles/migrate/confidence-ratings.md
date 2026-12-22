---
title: Performance coverage
description: Describes how performance coverage is calculated in an assessment.
author: ankitsurkar06
ms.author: ankitsurkar
ms.service: azure-migrate
ms.topic: concept-article
ms.date: 12/22/2026
ai-usage: ai-assisted
ms.reviewer: v-gajeronika
ms.update-cycle: 1825-days
# Customer intent: As a cloud architect, I want to understand performance coverage, so that I can see how available performance data is used to size workloads during migration planning.
---

# Performance coverage

Performance-based assessments are supported for all workload types when performance data is available. Azure Catalyst uses workload-level performance data when available. When workload-level data isn't available, it uses performance data from the hosting VM as a proxy.

Performance coverage is shown as a percentage from 0% to 100%, based on the availability of the data used for sizing. Right-sizing uses the available performance data within the selected performance history.

- The performance coverage is assigned to an assessment. The coverage is based on the availability of data points that are needed to compute the assessment. 

- For performance-based Azure VM sizing, the assessment needs:

  - The utilization data for CPU and RAM. 
  - The disk IOPS and throughput data for every disk attached to the server. 
  - The network I/O to handle performance-based sizing for each network adapter attached to a server. 

If no workload-level or hosting VM performance data is available, recommendations fall back to as-is on-premises sizing, based on the discovered workload configuration.

For details about SQL performance data collection, see [Performance data collected for SQL instances and databases](concepts-azure-sql-assessment-calculation.md#how-does-the-appliance-calculate-performance-data-for-sql-instances-and-databases).

>[!Note]
>Performance coverage isn't assigned for servers assessed using an imported CSV file. Coverage also isn't applicable for as-is on-premises assessments.

## Low performance coverage

Here are a few reasons why an assessment could have low performance coverage:

- You didn't profile your environment for the duration for which you're creating the assessment. For example, if you create the assessment with performance duration set to one day, you must wait at least a day after you start discovery for all the data points to get collected. 

- Assessment isn't able to collect the performance data for some or all the servers in the assessment period. For high performance coverage, ensure that:

  - Servers are powered on for the duration of the assessment.
  - Outbound connections on ports 443 are allowed.
  - For Hyper-V servers, dynamic memory is enabled.

**Recalculate** the assessment to reflect the latest changes in performance coverage.

- Some servers were created during the time for which the assessment was calculated. For example, assume you created an assessment for the performance history of the last month, but some servers were created only a week ago. In this case, the performance data for the new servers won't be available for the entire duration and the performance coverage would be low.

>[!Note]
>If the performance coverage of any assessment is less than 80%, we recommend that you wait at least a day for the appliance to profile the environment and then recalculate the assessment. Otherwise, performance-based sizing might be unreliable. In that case, we recommend that you switch the assessment to on-premises sizing.

## Next steps 

- [Review](./best-practices-assessment.md) best practices for creating assessments. 
- Learn about discovering servers running in [VMware](./tutorial-discover-vmware.md) and [Hyper-V](./tutorial-discover-hyper-v.md) environment, and [physical servers](./tutorial-discover-physical.md).
