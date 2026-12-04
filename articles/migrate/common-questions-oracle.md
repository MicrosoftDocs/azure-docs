---
title: Common questions about Oracle in Azure Migrate (preview)
description: Get answers to common questions about discovering, assessing, and building a business case for Oracle databases with Azure Migrate.
author: jyothisuri
ms.author: ajaypar
ms.service: azure-migrate
ms.topic: faq
ms.date: 10/30/2026
ms.custom: engagement-fy27
# Customer intent: As a migration planner, I want answers to common questions about Oracle support in Azure Migrate, so that I can plan my Oracle migration with confidence.
---

# Oracle in Azure Migrate (preview): Common questions

This article answers common questions about Oracle support in Azure Migrate. If you have other questions, check these resources:

- [General questions](resources-faq.md) about Azure Migrate.
- Questions about the [Azure Migrate appliance](common-questions-appliance.md).
- Questions about [Business case](common-questions-business-case.md).

> [!IMPORTANT]
> Oracle support in Azure Migrate is currently in preview. For legal terms that apply to Azure features that are in beta, in preview, or otherwise not yet released into general availability, see the [Supplemental Terms of Use for Microsoft Azure Previews](https://azure.microsoft.com/support/legal/preview-supplemental-terms/).

## General

### What can I do with Oracle in Azure Migrate?

You can discover standalone Oracle databases, assess them for Azure Database for PostgreSQL - Flexible Server and Oracle on Azure Virtual Machines, include them in a business case with their Oracle license cost, and add them to migration waves. For more information, see [Oracle migration with Azure Migrate](concepts-oracle-migration.md).

### What isn't supported in the preview?

- Oracle Real Application Clusters (RAC), RAC One Node, and Oracle Exadata.
- Oracle Database@Azure as an assessment target.
- Import of Automatic Workload Repository (AWR) reports.
- Code scanning and schema conversion.
- Oracle middleware and Oracle business applications in the business case.

### Does Azure Migrate migrate my Oracle databases?

It depends on the target:

- **Oracle on Azure Virtual Machines (rehost)**: Use Azure Migrate server migration to replicate the server that hosts Oracle to an Azure VM. For VMware VMs, see [Migrate VMware VMs to Azure (agentless)](tutorial-migrate-vmware.md). For physical servers and other environments, see [Migrate machines as physical servers to Azure](tutorial-migrate-physical-virtual-machines.md).
- **Azure Database for PostgreSQL - Flexible Server (modernize)**: Azure Migrate doesn't convert or migrate the database. Use the schema conversion and migration tools for Azure Database for PostgreSQL. For more information, see [Oracle to Azure Database for PostgreSQL migration](/azure/postgresql/migrate/concepts-oracle-migration).

## Discovery

### Do I need to install anything on my Oracle servers?

No. Discovery is agentless. The Azure Migrate appliance or collector connects to the servers and Oracle listeners remotely.

### Which accounts do I need?

- A read-only Oracle database account on each database or a common user in each container database. See [Create a least-privileged Oracle account](how-to-discover-oracle.md#create-a-least-privileged-oracle-account).
- An operating system account on each Oracle host.
- For VMware, a vCenter Server read-only account with **Guest operations** privileges.

### Does Azure Migrate read my data?

No. Azure Migrate collects configuration and performance metadata only. It never collects database contents or application data. The discovery account has no privileges to read, change, or delete application data.

### What happens if I don't provide Oracle database credentials?

Azure Migrate still discovers the server and detects Oracle through software inventory. The assessment sizes the target from the host server's configuration, and database-level readiness rules, such as stored code, character set, authentication, and TLS, can't be evaluated. For accurate sizing and complete readiness, provide Oracle credentials.

### Do I need the Oracle Diagnostics Pack?

Database discovery reads performance data from the Automatic Workload Repository (`DBA_HIST_*` views), which is part of the Oracle Diagnostics Pack. Check with your Oracle licensing team that it's licensed on the databases in scope before you start database discovery.

### How long should I run discovery before I assess?

We recommend at least 7 days, and ideally 30, of appliance discovery so that performance data captures real peaks. The collector takes a one-time snapshot, so assessments based on collector data might be sized from the host server's configuration.

### Why don't my Oracle databases appear after discovery?

Check that software inventory is turned on, that Oracle database credentials are added and validated, and that the appliance or collector can reach the Oracle listener port (usually TCP 1521). For specific errors, see [Troubleshoot Oracle discovery](how-to-discover-oracle.md#troubleshoot-oracle-discovery).

## Assessment

### How does Azure Migrate choose between Azure Database for PostgreSQL and Azure Virtual Machines?

The assessment calculates readiness, size, and cost for both targets. If your migration preference is **Modernize** and the database is ready for Azure Database for PostgreSQL, it recommends Azure Database for PostgreSQL. Otherwise, it recommends Oracle on Azure Virtual Machines. You can review both targets in the report. See [How the recommended target is chosen](tutorial-assess-oracle.md#how-the-recommended-target-is-chosen).

### Why is my database "Ready with conditions" for Azure Database for PostgreSQL?

The assessment found warnings, such as PL/SQL code to convert, synonyms, or materialized views, that you need to resolve or test. Select the readiness status to see the warnings and recommended actions. See [Oracle assessment rules](assessment-rules-for-oracle.md).

### Why is my RAC database not assessed?

Only standalone (single-instance) Oracle databases are assessed in the preview. RAC databases are discovered, but readiness and sizing aren't evaluated.

### Does the assessment estimate conversion effort?

The assessment classifies schema complexity based on the number and type of schema objects and flags databases with large amounts of PL/SQL. It doesn't convert code or estimate effort in hours. Run a trial schema conversion to estimate effort accurately.

### Does the Azure VM cost include Oracle licenses?

Yes. For Oracle on Azure Virtual Machines, the monthly cost includes Azure compute and storage and the Oracle Database license cost for the recommended VM size. Where they meet the workload's needs, the assessment prefers constrained-vCPU VM sizes, which reduce the number of licensable cores.

## Business case

### Does the business case include my Oracle license cost?

Yes. The on-premises cost includes Oracle Database license and annual support for discovered Oracle databases, calculated per physical core for Enterprise Edition and per server for Standard Edition 2. For details, see [Business case in Azure Migrate](concepts-business-case-calculation.md).

### Can I use my negotiated Oracle pricing?

Yes. Default rates are based on Oracle's public license pricing. In **Cost assumptions** > **Compute** > **Software - Oracle Database licensing**, replace the **Enterprise license cost per core**, **Standard Edition 2 license cost per server**, and **Annual support cost (%)** with your negotiated values.

### Does the business case determine my Oracle license compliance?

No. The business case estimates the cost of running your estate. It doesn't determine your license entitlement or compliance position.

## Next steps

- [Discover Oracle databases](how-to-discover-oracle.md)
- [Assess Oracle databases](tutorial-assess-oracle.md)
- [Build a business case](how-to-build-a-business-case.md)
