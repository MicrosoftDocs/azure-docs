---
title: Oracle assessment rules for Azure Database for PostgreSQL (preview)
description: Learn about the readiness rules that Azure Migrate uses to find migration blockers and compatibility issues when you assess Oracle databases for Azure Database for PostgreSQL - Flexible Server.
author: jyothisuri
ms.author: ajaypar
ms.service: azure-migrate
ms.topic: concept-article
ms.date: 10/30/2026
ms.custom: engagement-fy27
# Customer intent: As a database administrator, I want to understand the blockers and compatibility issues that an Oracle assessment reports, so that I can plan remediation before I migrate to Azure Database for PostgreSQL.
---

# Oracle assessment rules for Azure Database for PostgreSQL (preview)

When you assess Oracle databases for Azure Database for PostgreSQL - Flexible Server, Azure Migrate checks each database against the rules in this article to find migration blockers and compatibility issues. Each finding includes a description, the possible cause, and recommended actions.

> [!IMPORTANT]
> Oracle support in Azure Migrate is currently in preview. For legal terms that apply to Azure features that are in beta, in preview, or otherwise not yet released into general availability, see the [Supplemental Terms of Use for Microsoft Azure Previews](https://azure.microsoft.com/support/legal/preview-supplemental-terms/).

Findings are shown in the **Migration issues/warnings** pane for each Oracle instance, at the instance level and the user database level, and are categorized as:

- **Issue**: A critical change that you need to make to unblock the migration to Azure Database for PostgreSQL, such as converting stored code or replacing an Oracle-only feature.
- **Warning**: A non-critical change that might be needed to run the applications that depend on the instance.

An instance with issues or warnings is marked **Ready with conditions**. An instance is marked **Not ready** when no Azure Database for PostgreSQL configuration meets its requirements, for example when it exceeds the compute, memory, or storage limits, or when its platform or version isn't supported. In that case, consider the Oracle on Azure VM target. After you resolve issues and warnings, recalculate the assessment to review the impact.

Most rules need database-level data. If Oracle credentials weren't provided during discovery, or the appliance couldn't connect to the database, these rules can't be evaluated and the assessment reports a data collection warning instead.

## Migration assessment rules summary

| Rule | Area | Category | Details |
| --- | --- | --- | --- |
| [Platform type (RAC and other non-standalone)](#platform-type-rac-and-other-non-standalone) | Platform | Issue | This Oracle database runs on a platform type, such as Real Application Clusters (RAC), that this assessment doesn't evaluate. Only standalone (single-instance) databases are assessed. |
| [Oracle version earlier than 9i](#oracle-version-earlier-than-9i) | Platform | Issue | This Oracle database's version is older than Oracle 9i, the earliest version this assessment supports. |
| [Region availability](#region-availability) | Platform | Issue | Azure Database for PostgreSQL Flexible Server, or the size this database needs, isn't available in the target region selected in assessment settings. |
| [Compute (vCores) limit](#compute-vcores-limit) | Sizing | Issue | This Oracle database needs more than 192 vCores, the largest compute size available in Azure Database for PostgreSQL Flexible Server. |
| [Memory limit](#memory-limit) | Sizing | Issue | This Oracle database needs more than 1,832 GiB of memory, the largest memory size available in Azure Database for PostgreSQL Flexible Server. |
| [Storage limit](#storage-limit) | Sizing | Issue | The storage used by this Oracle database exceeds 64 TiB, the maximum storage for Azure Database for PostgreSQL Flexible Server. |
| [Connection limit](#connection-limit) | Sizing | Warning | The number of connections to this Oracle database exceeds 5,000, the maximum number of connections supported by Azure Database for PostgreSQL Flexible Server. |
| [PL/SQL and Java stored code](#plsql-and-java-stored-code) | Code and schema | Issue | This Oracle database contains PL/SQL or Java stored code that must be converted before it can run on Azure Database for PostgreSQL. |
| [Large amount of PL/SQL](#large-amount-of-plsql) | Code and schema | Warning | This Oracle database has a large amount of PL/SQL code that must be converted and reviewed before migration. |
| [Large schema complexity](#large-schema-complexity) | Code and schema | Warning | This Oracle database's schema is classified as Large, so migration will need significant conversion effort. |
| [Invalid schema objects](#invalid-schema-objects) | Code and schema | Warning | This Oracle database contains schema objects in an INVALID state. |
| [Oracle-specific features](#oracle-specific-features) | Code and schema | Issue | This Oracle database uses Oracle-specific features that have no direct equivalent in Azure Database for PostgreSQL Flexible Server. |
| [Synonyms](#synonyms) | Code and schema | Warning | This Oracle database uses synonyms, which PostgreSQL doesn't support. |
| [Materialized views](#materialized-views) | Code and schema | Warning | This Oracle database uses materialized views. On PostgreSQL, materialized views must be refreshed manually or on a schedule. |
| [Bitmap indexes](#bitmap-indexes) | Code and schema | Warning | This Oracle database uses bitmap indexes, which PostgreSQL doesn't support. |
| [Oracle Spatial columns](#oracle-spatial-columns) | Code and schema | Warning | This Oracle database has Oracle Spatial (SDO_GEOMETRY) columns, which must be converted to PostGIS types. |
| [JSON columns](#json-columns) | Code and schema | Warning | This Oracle database has JSON columns with IS JSON constraints, which must be converted. |
| [Custom tablespaces](#custom-tablespaces) | Code and schema | Warning | This Oracle database uses custom tablespaces, which Azure Database for PostgreSQL Flexible Server doesn't support. |
| [Character set](#character-set) | Data | Warning | The character set of this Oracle database has no equivalent encoding in Azure Database for PostgreSQL Flexible Server. |
| [Collation (NLS_SORT)](#collation-nls_sort) | Data | Warning | The sort order (NLS_SORT) of this Oracle database has no equivalent collation in Azure Database for PostgreSQL Flexible Server. |
| [TLS and SSL versions](#tls-and-ssl-versions) | Security and connectivity | Warning | This Oracle database allows TLS or SSL versions older than TLS 1.2. Azure Database for PostgreSQL Flexible Server supports only TLS 1.2 and TLS 1.3. |
| [Unencrypted connections](#unencrypted-connections) | Security and connectivity | Warning | This Oracle database accepts unencrypted connections. Azure Database for PostgreSQL Flexible Server requires encrypted (TLS) connections by default. |
| [Authentication method](#authentication-method) | Security and connectivity | Warning | This Oracle database uses an authentication method that isn't available in Azure Database for PostgreSQL Flexible Server. |
| [Administrative privileges](#administrative-privileges) | Security and connectivity | Warning | Accounts on this Oracle database have SYSDBA or other administrative privileges. Azure Database for PostgreSQL Flexible Server doesn't provide superuser access. |
| [IPv6 addresses](#ipv6-addresses) | Security and connectivity | Warning | This Oracle database is configured with IPv6 addresses, which may not be supported in the network mode you plan to use for Azure Database for PostgreSQL Flexible Server. |
| [Non-default listener port](#non-default-listener-port) | Security and connectivity | Warning | This Oracle listener uses a port other than the default (1521). This doesn't block migration. |
| [Readiness without database-level data](#readiness-without-database-level-data) | Data collection | Warning | Readiness for this Oracle database is incomplete, because database-level discovery didn't finish. |
| [Sizing without database-level data](#sizing-without-database-level-data) | Data collection | Warning | The recommended size for this Oracle database is based on its host server's configuration, because database-level data couldn't be collected. |
| [Performance data unavailable (appliance)](#performance-data-unavailable-appliance) | Data collection | Warning | Performance data isn't available for this Oracle database, so it was sized based on its host server's configuration. |
| [Performance data unavailable (collector)](#performance-data-unavailable-collector) | Data collection | Warning | Performance data couldn't be collected for this Oracle database during collector-based discovery, so it was sized based on its host server's configuration. |
| [Incomplete schema discovery](#incomplete-schema-discovery) | Data collection | Warning | Azure Migrate couldn't discover all the schemas and objects in this Oracle database. |
| [Checks that couldn't run](#checks-that-couldnt-run) | Data collection | Warning | Some readiness checks couldn't be run for this Oracle database, because Azure Migrate couldn't fully access it during discovery. |
| [Resource data unavailable](#resource-data-unavailable) | Data collection | Warning | Azure Migrate doesn't have the CPU, memory, storage or connection data it needs to size this Oracle database. |

## Detailed rule descriptions

### Platform type (RAC and other non-standalone)

- **Category**: Issue
- **Description**: This Oracle database runs on a platform type, such as Real Application Clusters (RAC), that this assessment doesn't evaluate. Only standalone (single-instance) databases are assessed.
- **Possible cause**: Azure Migrate detected a platform type other than standalone, so it didn't evaluate readiness and sizing for Azure Database for PostgreSQL Flexible Server.

**Recommended actions**:

1. Confirm the platform type with your database administrator.
1. Check whether your schema conversion and migration tools support the platform type.
1. If they don't, plan the migration from a standalone copy of the database and assess it manually.

Learn more: [Oracle to Azure Database for PostgreSQL schema conversion](/azure/postgresql/migrate/concepts-oracle-migration)

### Oracle version earlier than 9i

- **Category**: Issue
- **Description**: This Oracle database's version is older than Oracle 9i, the earliest version this assessment supports.
- **Possible cause**: Schema conversion and migration tools might not be able to read schemas or data from this version.

**Recommended actions**:

1. Confirm the exact Oracle version.
1. Check the source versions supported by your schema conversion tool.
1. If the version isn't supported, upgrade the database to a supported version or export the schema and data by using another method before migration.

### Region availability

- **Category**: Issue
- **Description**: Azure Database for PostgreSQL Flexible Server, or the size this database needs, isn't available in the target region selected in assessment settings.
- **Possible cause**: The service, or the compute size recommended for this database, isn't offered in the selected region.

**Recommended actions**:

1. Check service availability in the Azure regions list.
1. In assessment settings, choose a supported region that meets your data residency and latency needs.
1. Recalculate the assessment.

### Compute (vCores) limit

- **Category**: Issue
- **Description**: This Oracle database needs more than 192 vCores, the largest compute size available in Azure Database for PostgreSQL Flexible Server.
- **Possible cause**: The vCores required, based on the sizing criteria in assessment settings, exceed the largest available compute size. With as-on-premises sizing, this number reflects the CPUs allocated to the host, which can be more than the database uses.

**Recommended actions**:

1. If the assessment uses as-on-premises sizing, switch to performance-based sizing and recalculate.
1. Review the CPU utilization collected for this database, excluding CPU used by other workloads on the host.
1. If you still need more than 192 vCores, split the workload across multiple servers or choose another target.

Learn more: [Compute options in Azure Database for PostgreSQL Flexible Server](/azure/postgresql/flexible-server/concepts-compute)

### Memory limit

- **Category**: Issue
- **Description**: This Oracle database needs more than 1,832 GiB of memory, the largest memory size available in Azure Database for PostgreSQL Flexible Server.
- **Possible cause**: The memory required, based on the sizing criteria in assessment settings, exceeds the largest available compute size. With as-on-premises sizing, this memory requirement reflects memory allocated to the host, which can be more than the Oracle SGA and PGA need.

**Recommended actions**:

1. If the assessment uses as-on-premises sizing, switch to performance-based sizing and recalculate.
1. Review the memory utilization collected for this database, excluding memory used by other workloads on the host.
1. If you still need more than 1,832 GiB, split the workload across multiple servers or choose another target.

Learn more: [Compute options in Azure Database for PostgreSQL Flexible Server](/azure/postgresql/flexible-server/concepts-compute)

### Storage limit

- **Category**: Issue
- **Description**: The storage used by this Oracle database exceeds 64 TiB, the maximum storage for Azure Database for PostgreSQL Flexible Server.
- **Possible cause**: The assessed database storage is larger than the largest storage size that the target supports. The value might include allocated but unused space, or data that you don't need to migrate.

**Recommended actions**:

1. Confirm the used (not allocated) size of the database, and exclude data that you don't need to migrate, such as archive or audit tables.
1. If the data still exceeds 64 TiB, plan to split it across multiple servers or choose another target.
1. Recalculate the assessment.

Learn more: [Storage options in Azure Database for PostgreSQL Flexible Server](/azure/postgresql/flexible-server/concepts-storage)

### Connection limit

- **Category**: Warning
- **Description**: The number of connections to this Oracle database exceeds 5,000, the maximum number of connections supported by Azure Database for PostgreSQL Flexible Server.
- **Possible cause**: The discovered connection count (Oracle sessions or processes) is higher than the target's maximum. Oracle session limits are often set well above the number of connections actually in use.

**Recommended actions**:

1. Check peak concurrent sessions on the source database, rather than the configured limit.
1. Plan to use connection pooling, such as the built-in PgBouncer, to reduce direct connections to the target.
1. Test the application at peak load against the target before migration.

Learn more: [Limits in Azure Database for PostgreSQL Flexible Server](/azure/postgresql/flexible-server/concepts-limits)

### PL/SQL and Java stored code

- **Category**: Issue
- **Description**: This Oracle database contains PL/SQL or Java stored code that must be converted before it can run on Azure Database for PostgreSQL.
- **Possible cause**: Oracle PL/SQL and Java stored procedures don't run on PostgreSQL. They must be converted to PL/pgSQL or rewritten.

**Recommended actions**:

1. Run a schema conversion, for example with the PostgreSQL extension for Visual Studio Code, to convert packages, procedures, functions, and triggers.
1. Rewrite the objects that couldn't be converted automatically.
1. Test the converted code with the application before migration.

### Large amount of PL/SQL

- **Category**: Warning
- **Description**: This Oracle database has a large amount of PL/SQL code that must be converted and reviewed before migration.
- **Possible cause**: The number of PL/SQL objects exceeds the threshold that Azure Migrate uses to flag significant conversion effort. You likely need to manually change some objects.

**Recommended actions**:

1. Run a trial schema conversion on representative packages, procedures, functions, and triggers.
1. Use the conversion report to estimate manual effort.
1. Test the converted code with the application before migration.

Learn more: [Oracle to Azure Database for PostgreSQL schema conversion](/azure/postgresql/migrate/concepts-oracle-migration)

### Large schema complexity

- **Category**: Warning
- **Description**: This Oracle database's schema is classified as Large, so migration will need significant conversion effort.
- **Possible cause**: The number of schema objects exceeds the thresholds that Azure Migrate uses to classify schema complexity.

**Recommended actions**:

1. Run a trial schema conversion.
1. Use the conversion report to estimate manual work, and plan the migration in waves.
1. Recalculate the assessment once discovery is complete.

Learn more: [Oracle to Azure Database for PostgreSQL schema conversion](/azure/postgresql/migrate/concepts-oracle-migration)

### Invalid schema objects

- **Category**: Warning
- **Description**: This Oracle database contains schema objects in an INVALID state.
- **Possible cause**: Invalid objects usually have compilation errors or missing dependencies. They can't be converted reliably and might fail on the target.

**Recommended actions**:

1. Ask your database administrator to recompile the invalid objects and fix their errors.
1. Remove objects that you no longer use, after checking their dependencies.
1. Wait for discovery to refresh, then recalculate the assessment.

Learn more: [Oracle to Azure Database for PostgreSQL schema conversion](/azure/postgresql/migrate/concepts-oracle-migration)

### Oracle-specific features

- **Category**: Issue
- **Description**: This Oracle database uses Oracle-specific features that have no direct equivalent in Azure Database for PostgreSQL Flexible Server.
- **Possible cause**: Replace features such as Advanced Queuing, database links, DBMS_SCHEDULER jobs, or Oracle Text with PostgreSQL extensions, application changes, or other Azure services.

**Recommended actions**:

1. Review the Oracle features used by this database.
1. Choose a replacement for each feature, such as a supported PostgreSQL extension or an application change.
1. Prototype and test the replacements before migration.

Learn more: [Oracle to Azure Database for PostgreSQL schema conversion](/azure/postgresql/migrate/concepts-oracle-migration)

### Synonyms

- **Category**: Warning
- **Description**: This Oracle database uses synonyms, which PostgreSQL doesn't support.
- **Possible cause**: Code that refers to objects through public or private synonyms won't resolve on the target until the synonyms are replaced.

**Recommended actions**:

1. List the synonyms and the code that uses them.
1. Replace them with schema-qualified names, views, or the `search_path` setting.
1. Test the application to check that all object references resolve correctly.

Learn more: [Oracle to Azure Database for PostgreSQL schema conversion](/azure/postgresql/migrate/concepts-oracle-migration)

### Materialized views

- **Category**: Warning
- **Description**: This Oracle database uses materialized views. On PostgreSQL, materialized views must be refreshed manually or on a schedule.
- **Possible cause**: PostgreSQL doesn't support Oracle fast refresh, refresh on commit, or query rewrite.

**Recommended actions**:

1. List the materialized views and how current their data must be.
1. Schedule refreshes on the target, for example by using the `pg_cron` extension.
1. Test refresh duration and locking under load.

Learn more: [Oracle to Azure Database for PostgreSQL schema conversion](/azure/postgresql/migrate/concepts-oracle-migration)

### Bitmap indexes

- **Category**: Warning
- **Description**: This Oracle database uses bitmap indexes, which PostgreSQL doesn't support.
- **Possible cause**: You can't recreate bitmap indexes on the target, so queries that rely on them might run more slowly.

**Recommended actions**:

1. List the bitmap indexes and the queries that use them.
1. Replace them with B-tree, BRIN, or other supported index types.
1. Compare query performance on the target before cutover.

Learn more: [Oracle to Azure Database for PostgreSQL schema conversion](/azure/postgresql/migrate/concepts-oracle-migration)

### Oracle Spatial columns

- **Category**: Warning
- **Description**: This Oracle database has Oracle Spatial (SDO_GEOMETRY) columns, which must be converted to PostGIS types.
- **Possible cause**: PostgreSQL doesn't support Oracle Spatial types. They need the PostGIS extension, and you must convert the spatial data, functions, and indexes.

**Recommended actions**:

1. Allow and create the PostGIS extension on the target.
1. Convert the spatial columns, functions, and indexes, and check SRIDs and geometry validity.
1. Compare row counts and spatial query results with the source before cutover.

Learn more: [Extensions in Azure Database for PostgreSQL Flexible Server](/azure/postgresql/extensions/concepts-extensions)

### JSON columns

- **Category**: Warning
- **Description**: This Oracle database has JSON columns with IS JSON constraints, which must be converted.
- **Possible cause**: PostgreSQL stores JSON in `json` or `jsonb` columns, and Oracle JSON constraints and SQL/JSON functions behave differently.

**Recommended actions**:

1. Choose `json` or `jsonb` for each column.
1. Convert `IS JSON` constraints and SQL/JSON queries.
1. Test the queries with representative data, including numbers, nulls, and duplicate keys.

Learn more: [Oracle to Azure Database for PostgreSQL schema conversion](/azure/postgresql/migrate/concepts-oracle-migration)

### Custom tablespaces

- **Category**: Warning
- **Description**: This Oracle database uses custom tablespaces, which Azure Database for PostgreSQL Flexible Server doesn't support.
- **Possible cause**: You can't recreate tablespace definitions and storage clauses in the Oracle schema on the target, so remove them during schema conversion.

**Recommended actions**:

1. Configure schema conversion to place all objects in the default tablespace.
1. Remove leftover `TABLESPACE` and storage clauses from the generated DDL.
1. Deploy the schema to the target and check that all tables and indexes are created.

Learn more: [Known issues and limitations of the migration service in Azure Database for PostgreSQL Flexible Server](/azure/postgresql/migrate/migration-service/concepts-known-issues-migration-service)

### Character set

- **Category**: Warning
- **Description**: The character set of this Oracle database has no equivalent encoding in Azure Database for PostgreSQL Flexible Server.
- **Possible cause**: Azure Migrate couldn't map the database or national character set to a supported PostgreSQL encoding. Text could be corrupted or rejected during migration.

**Recommended actions**:

1. Plan to convert the data to UTF8 during migration.
1. Test the conversion with representative data, including NCHAR and NVARCHAR2 columns, and find characters that can't be converted.
1. Fix those characters before cutover.

Learn more: [Oracle to Azure Database for PostgreSQL schema conversion](/azure/postgresql/migrate/concepts-oracle-migration)

### Collation (NLS_SORT)

- **Category**: Warning
- **Description**: The sort order (NLS_SORT) of this Oracle database has no equivalent collation in Azure Database for PostgreSQL Flexible Server.
- **Possible cause**: Azure Migrate couldn't map the database's NLS_SORT and character set to a supported PostgreSQL collation. Sorting and text comparison might behave differently after migration.

**Recommended actions**:

1. Choose the closest supported collation for the target PostgreSQL version.
1. Test queries that sort or compare text, and unique indexes on text columns, using representative data.
1. Fix any differences in the application or schema before cutover.

### TLS and SSL versions

- **Category**: Warning
- **Description**: This Oracle database allows TLS or SSL versions older than TLS 1.2. Azure Database for PostgreSQL Flexible Server supports only TLS 1.2 and TLS 1.3.
- **Possible cause**: The Oracle network configuration allows older protocol versions. Applications or drivers that rely on them won't be able to connect to the target.

**Recommended actions**:

1. Identify applications, drivers and tools that connect using SSL, TLS 1.0 or TLS 1.
1. Update them to support TLS 1.2 or later.
1. Test their connections to the target with certificate validation turned on.

Learn more: [TLS in Azure Database for PostgreSQL Flexible Server](/azure/postgresql/flexible-server/concepts-networking-ssl-tls)

### Unencrypted connections

- **Category**: Warning
- **Description**: This Oracle database accepts unencrypted connections. Azure Database for PostgreSQL Flexible Server requires encrypted (TLS) connections by default.
- **Possible cause**: Applications that connect to the source without encryption must be configured to use TLS before they can connect to the target.

**Recommended actions**:

1. Identify applications and tools that connect without TLS.
1. Configure their drivers to use TLS 1.2 or later with certificate validation.
1. Test their connections to the target before cutover.

Learn more: [TLS in Azure Database for PostgreSQL Flexible Server](/azure/postgresql/flexible-server/concepts-networking-ssl-tls)

### Authentication method

- **Category**: Warning
- **Description**: This Oracle database uses an authentication method that isn't available in Azure Database for PostgreSQL Flexible Server.
- **Possible cause**: Oracle authentication methods such as OS authentication, Kerberos, or directory users don't carry over. The target supports PostgreSQL password (SCRAM-SHA-256) and Microsoft Entra authentication.

**Recommended actions**:

1. List the database users and how each application authenticates.
1. Map each one to PostgreSQL password or Microsoft Entra authentication.
1. Create the roles on the target and test application and administrator sign-in before cutover.

Learn more: [Microsoft Entra authentication in Azure Database for PostgreSQL Flexible Server](/azure/postgresql/security/security-entra-concepts)

### Administrative privileges

- **Category**: Warning
- **Description**: Accounts on this Oracle database have SYSDBA or other administrative privileges. Azure Database for PostgreSQL Flexible Server doesn't provide superuser access.
- **Possible cause**: Applications or jobs that rely on administrative privileges, for example to change system settings or run maintenance, won't work unchanged on the managed target.

**Recommended actions**:

1. Identify which applications and scheduled jobs actually use administrative privileges.
1. Replace those operations with the azure_pg_admin role, server parameters, or Azure management features.
1. Test the applications with least-privileged accounts before migration.

Learn more: [Servers in Azure Database for PostgreSQL Flexible Server](/azure/postgresql/flexible-server/concepts-servers)

### IPv6 addresses

- **Category**: Warning
- **Description**: This Oracle database is configured with IPv6 addresses, which may not be supported in the network mode you plan to use for Azure Database for PostgreSQL Flexible Server.
- **Possible cause**: Azure Migrate can't confirm that clients using IPv6 will be able to reach the target.

**Recommended actions**:

1. Check whether applications connect to the database over IPv
1. Check IPv6 support for your planned network mode (public or private access).
1. Plan IPv4 connectivity for clients where IPv6 isn't supported, and test it before cutover.

Learn more: [Networking in Azure Database for PostgreSQL Flexible Server](/azure/postgresql/flexible-server/concepts-networking)

### Non-default listener port

- **Category**: Warning
- **Description**: This Oracle listener uses a port other than the default (1521). This doesn't block migration.
- **Possible cause**: Discovery and migration tools must use the actual listener port to connect to the source. Applications will connect to the target on port 5432, or 6432 if PgBouncer is enabled.

**Recommended actions**:

1. Use the actual listener port when you set up discovery and migration tools.
1. Update application connection strings to the target port during cutover.

### Readiness without database-level data

- **Category**: Warning
- **Description**: Readiness for this Oracle database is incomplete, because database-level discovery didn't finish.
- **Possible cause**: Without database-level data, Azure Migrate can't check languages, collation, character set, authentication, TLS, tablespaces, or Oracle-specific features.

**Recommended actions**:

1. Review the Oracle discovery errors for this server in Azure Migrate.
1. Fix the connection or permission issues they report.
1. Wait for discovery to refresh, then recalculate the assessment. Until then, don't treat the database as ready to migrate.

### Sizing without database-level data

- **Category**: Warning
- **Description**: The recommended size for this Oracle database is based on its host server's configuration, because database-level data couldn't be collected.
- **Possible cause**: Azure Migrate couldn't access the database, so it sized the target from the server's CPU, memory, and storage. If the server runs other workloads, the recommendation might be oversized.

**Recommended actions**:

1. Review the Oracle discovery errors for this server and fix the connection or permission issues they report.
1. Wait for discovery to refresh, then recalculate the assessment. The new recommendation will be based on database-level data.

### Performance data unavailable (appliance)

- **Category**: Warning
- **Description**: Performance data isn't available for this Oracle database, so it was sized based on its host server's configuration.
- **Possible cause**: Azure Migrate didn't collect enough CPU and memory utilization data for the performance history period in assessment settings. Discovery might have started recently or failed to collect data.

**Recommended actions**:

1. Check that discovery ran for at least the performance history period, with no discovery errors for this server.
1. Recalculate the assessment once enough data is collected.
1. Until then, treat the recommendation as an upper bound.

Learn more: [Assessment best practices in Azure Migrate](best-practices-assessment.md)

### Performance data unavailable (collector)

- **Category**: Warning
- **Description**: Performance data couldn't be collected for this Oracle database during collector-based discovery, so it was sized based on its host server's configuration.
- **Possible cause**: The imported collector package doesn't contain enough CPU and memory utilization history. Collection might have failed or run for too short a time.

**Recommended actions**:

1. Review the collector diagnostics for errors.
1. For VMware servers, check that vCenter performance statistics are available.
1. Run collection for longer, import a new package, and recalculate the assessment.

### Incomplete schema discovery

- **Category**: Warning
- **Description**: Azure Migrate couldn't discover all the schemas and objects in this Oracle database.
- **Possible cause**: The discovery account might not have permission to read every schema, or some metadata queries failed.

**Recommended actions**:

1. Review the Oracle discovery errors for this server.
1. Grant the discovery account read access to the data dictionary views listed in the Oracle discovery prerequisites.
1. Wait for discovery to refresh, then recalculate the assessment. Don't estimate conversion effort until the inventory is complete.

### Checks that couldn't run

- **Category**: Warning
- **Description**: Some readiness checks couldn't be run for this Oracle database, because Azure Migrate couldn't fully access it during discovery.
- **Possible cause**: The discovery account couldn't connect, lacked permissions, or couldn't read some metadata, so the data for those checks is missing.

**Recommended actions**:

1. Review the Oracle discovery errors for this server in Azure Migrate.
1. Fix the connection or permission issues they report.
1. Wait for discovery to refresh, then recalculate the assessment. Until then, treat the unevaluated checks as unknown, not as passed.

### Resource data unavailable

- **Category**: Warning
- **Description**: Azure Migrate doesn't have the CPU, memory, storage or connection data it needs to size this Oracle database.
- **Possible cause**: Discovery couldn't collect these values from the database or its host server.

**Recommended actions**:

1. Review the Oracle and server discovery errors for this server in Azure Migrate.
1. Fix the connection or permission issues they report.
1. Wait for discovery to refresh, then recalculate the assessment.

## Related content

- [Assess Oracle databases](tutorial-assess-oracle.md)
- [Review an Oracle assessment](tutorial-review-oracle-report.md)
- [Oracle to Azure Database for PostgreSQL migration](/azure/postgresql/migrate/concepts-oracle-migration)
