---
title: Oracle migration with Azure Migrate (preview)
description: Learn how Azure Migrate discovers and assesses on-premises Oracle databases, which Azure targets it recommends, and what's supported in the preview.
author: jyothisuri
ms.author: ajaypar
ms.service: azure-migrate
ms.topic: concept-article
ms.date: 10/30/2026
ms.custom: engagement-fy27
# Customer intent: As a migration planner, I want to understand what Azure Migrate supports for Oracle databases, so that I can plan discovery, assessment, and a business case for my Oracle estate.
---

# Oracle migration with Azure Migrate (preview)

Azure Migrate helps you discover your on-premises Oracle databases, assess their readiness for Azure, estimate their cost on Azure, and include them in a business case and migration waves. You can use the same project, appliance, and experience that you use for the rest of your servers, databases, and web apps.

> [!IMPORTANT]
> Oracle support in Azure Migrate is currently in preview. For legal terms that apply to Azure features that are in beta, in preview, or otherwise not yet released into general availability, see the [Supplemental Terms of Use for Microsoft Azure Previews](https://azure.microsoft.com/support/legal/preview-supplemental-terms/).

## How it works

1. **Discover**: The Azure Migrate appliance or the Azure Migrate collector finds the servers that host Oracle and the Oracle instances and databases that run on them. By using Oracle database credentials, it also collects database-level configuration and performance data.
1. **Assess**: An Oracle assessment evaluates each database against two Azure targets, checks readiness, recommends a size, and estimates the monthly cost.
1. **Build a business case**: The business case includes the on-premises cost of your Oracle estate, including Oracle Database license and support, and compares it with the Azure cost for each migration path.
1. **Plan waves**: You can add Oracle databases and the applications that use them to migration waves.

## Azure targets

| Target | Migration strategy | When it's recommended |
| --- | --- | --- |
| Azure Database for PostgreSQL - Flexible Server | Modernize (replatform) | You choose to modernize, and the database is ready for Azure Database for PostgreSQL or can be made ready with remediation. |
| Oracle on Azure Virtual Machines | Migrate (rehost) | You choose to migrate with the least change, or the database isn't ready to modernize. |

The assessment calculates readiness, size, and cost for both targets, and recommends one based on the migration preference you choose and the readiness of the database. For more information, see [Assess Oracle databases](tutorial-assess-oracle.md).

## Discovery methods

| | Appliance for VMware | Appliance for physical servers | Azure Migrate collector |
| --- | --- | --- | --- |
| **Best for** | Oracle on VMware VMs | Oracle on bare-metal servers, other hypervisors, or other clouds | A quick snapshot, or sites where outbound connectivity to Azure is hard to approve |
| **Discovery mode** | Continuous | Continuous | One-time snapshot |
| **Azure connectivity** | Required from the appliance | Required from the appliance | Not required during collection. You upload the results afterward. |
| **Servers found by** | vCenter Server | IP address or FQDN list (CSV import supported) | vCenter Server or IP address or FQDN list |

Both appliance and collector discovery support:

- **Server discovery**: The host server's configuration and performance, used to size targets when database-level data isn't available.
- **Database discovery**: With Oracle database credentials, the Oracle instance's edition, version, configuration, performance, and schema metadata. Database discovery gives more accurate sizing and a complete readiness evaluation.

For steps, see [Discover Oracle databases](how-to-discover-oracle.md).

## Support matrix

| Area | Supported in the preview |
| --- | --- |
| **Deployment type** | Standalone (single-instance) Oracle Database. |
| **Oracle versions (assessment)** | Oracle 9i and later. Schema conversion tools might support a narrower range. |
| **Oracle editions** | Edition is detected from the instance when you provide Oracle database credentials. |
| **Multitenant** | Container databases (CDB) and pluggable databases (PDB). Use a common user in the CDB root for discovery. |
| **Host operating systems** | Linux, including Oracle Linux, Red Hat Enterprise Linux, and SUSE Linux Enterprise Server, and Windows Server. |
| **Source environments** | VMware vSphere, physical or bare-metal servers, other hypervisors, and other public clouds. |
| **Discovery** | Agentless, through the Azure Migrate appliance or the Azure Migrate collector. Nothing is installed on Oracle servers. |
| **Assessment targets** | Azure Database for PostgreSQL - Flexible Server and Oracle on Azure Virtual Machines. |
| **Business case** | Oracle Database license and support cost in the on-premises total cost of ownership (TCO). For more information, see [Business case in Azure Migrate](concepts-business-case-calculation.md). |

### Not supported in the preview

- Oracle Real Application Clusters (RAC) and RAC One Node. Azure Migrate discovers RAC databases but doesn't assess them.
- Oracle Exadata and other engineered systems.
- Oracle Database@Azure as an assessment target.
- Import of Automatic Workload Repository (AWR) reports.
- Code scanning and schema conversion. Use the schema conversion tools for Azure Database for PostgreSQL to convert your schema and code. For more information, see [Oracle to Azure Database for PostgreSQL migration](/azure/postgresql/migrate/concepts-oracle-migration).
- Oracle middleware and Oracle business applications, such as E-Business Suite, in the business case.

## Data collection and security

- **Agentless**: Nothing is installed on Oracle servers.
- **Read-only**: The vCenter Server, operating system, and database accounts need read access only.
- **Metadata only**: Azure Migrate collects configuration and performance metadata. It never collects database contents or application data.
- **Credentials stay on-premises**: Credentials are encrypted on the appliance or collector and aren't sent to Azure.
- **Encrypted in transit**: All communication with Azure uses HTTPS.

> [!NOTE]
> Database discovery reads performance data from the Automatic Workload Repository (`DBA_HIST_*` views), which is part of the Oracle Diagnostics Pack. Check with your Oracle licensing team that the Diagnostics Pack is licensed on the databases in scope before you start database discovery.

## Next steps

- [Discover Oracle databases](how-to-discover-oracle.md)
- [Assess Oracle databases](tutorial-assess-oracle.md)
- [Oracle assessment rules](assessment-rules-for-oracle.md)
- [Common questions about Oracle in Azure Migrate](common-questions-oracle.md)
