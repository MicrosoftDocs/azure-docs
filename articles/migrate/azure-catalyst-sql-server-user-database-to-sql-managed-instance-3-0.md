---
title: "SQL Server to Azure SQL Managed Instance (3.0) reference"
description: "Plan the offline migration, configure inputs, review each step and approval, and verify completion for method version 3.0."
author: snehithm
ms.author: snmuvva
ms.date: 12/10/2026
ms.service: azure-migrate
ms.topic: reference
---

# SQL Server to Azure SQL Managed Instance reference (version 3.0)

Use this method to migrate a SQL Server user database offline to Azure SQL Managed Instance from backups already staged in an existing Azure Storage container. The workflow creates or validates the managed instance and requires manual completion review, including source-readiness review before backup validation.

## Method at a glance

| Attribute | Value |
| --- | --- |
| Method | Azure Catalyst SQL Server Rehost - Azure SQL Managed Instance — `azuremigrate-sql-db-to-sql-mi` |
| Based on method version | 3.0 |
| Source workload type | Database |
| Source workload description | SQL Server user database |
| Source environments | SQL Server |
| Source versions supported | - |
| Target Azure service | Azure SQL Managed Instance |
| Approvals | [Validate Source Readiness](#validate-source-readiness) requires [Review source database readiness](#review-source-database-readiness) (required, per workload); [Update SQL Database migration status in Azure Catalyst](#update-sql-database-migration-status-in-azure-catalyst) requires [Sign off SQL database migration completion](#sign-off-sql-database-migration-completion) (required, per workload) |
| Outside the wave workflow | Yes. See [Work outside Azure Catalyst wave migrations](#work-outside-azure-catalyst-wave-migrations). |

## Prerequisites

You must configure all required inputs before wave execution. Azure Catalyst prefills some inputs based on discovery and assessments. Any optional inputs provided must also be valid. 

### Source

- Use a discovered SQL Server user database with a backup chain compatible with Azure SQL Managed Instance. Review [SQL Server migration preparation and limitations](/data-migration/sql-server/managed-instance/guide).
- Plan downtime and stop source writes before taking the final backup represented by `lastBackupFileName`. Keep the source from diverging from that backup while you validate and cut over.
- Stage the complete backup chain in the existing Azure Storage container, optionally in one subfolder, before wave execution. This version does not upload source backups.
- Review instance-level dependencies such as logins and SQL Server Agent jobs, and migrate or replace them separately. For encrypted databases, resolve certificate and key prerequisites before restore.

### Target

- Have an existing target resource group and backup storage account/container in the chosen region. The method creates neither storage nor networking.
- For `Create`, have an existing virtual network and dedicated managed-instance subnet in the target region, and select supported compute and storage capacity. The managed instance itself can be created by the workflow.
- For `Validate`, have a compatible existing managed instance in the target region with a system-assigned managed identity.
- Explicitly allow the exact effective managed-instance subnet in the backup storage account's virtual-network rules. The method does not modify storage networking. Storage and container existence checks do not prove data-plane backup connectivity; verify that access separately.
- Ensure that the project managed identity can read the storage account/container and manage the selected target resources, including the container-scoped backup-reader role assignment. For local authentication during creation, grant it read access to the selected Key Vault secrets.

### Azure Catalyst and migration tools

- Grant the project managed identity migration-service read/write access in the selected resource group and appropriate target managed-instance, database, and migration permissions. Creating a missing managed instance also requires join access to the selected existing subnet.
- Provide the project identity access needed to prepare the regional SQL migration service and to grant the managed instance identity read access to the existing backup container.

## Work outside Azure Catalyst wave migrations

- **Before wave execution:** Configure subscription, region, resource group, target creation/reuse, capacity, authentication references, backup location, database names, and final backup filename. Prepare the existing network and storage access rules.
- **Before wave execution:** Produce the final, complete backup chain and upload it to the selected existing container/folder. Verify backup completeness and the planned data-plane access path.
- **During execution, before Review source database readiness:** Review linked assessment issues, warnings, and recommended actions. Withhold approval if this database must not migrate.
- **After target preparation, before Start Migration:** Verify backup read access independently. A workflow-created managed instance need not exist before the wave starts; storage existence, subnet-rule, and role checks alone do not prove data-plane access.
- **During execution, before Sign off SQL database migration completion:** Verify restored data, required instance-level dependencies, application connectivity, and application behavior. Confirmation is not a substitute for these checks.
- **Before signing off the final database:** Ensure every execution sharing the backup-reader grants or migration service has finished and cannot resume or start more migrations. Shared-resource cleanup follows sign-off.
- **At cutover and afterward:** Change application endpoints as planned, verify production behavior, and decide source and backup retention separately. Database restore and sign-off do not migrate all application dependencies or establish application readiness.

## Steps

The reference below lists each step's scope, requirement, direct dependencies, and accepted user-facing inputs. Named approval steps are added automatically when the wave execution plan is generated. Each approval is per workload; no new configuration inputs are collected during approval.

:::image type="complex" source="media/azure-catalyst-sql-server-user-database-to-sql-managed-instance-3-0/azure-catalyst-sql-server-user-database-to-sql-managed-instance-3-0.svg" alt-text="Flow chart of SQL Managed Instance migration version 3.0, including actions and named approval steps." lightbox="media/azure-catalyst-sql-server-user-database-to-sql-managed-instance-3-0/azure-catalyst-sql-server-user-database-to-sql-managed-instance-3-0.svg":::
    1. SQL Migration Setup (`setup`): Per wave; required. Direct dependencies: none.
    2. Review source database readiness (`common.approval`): Per workload; required generated approval step. Direct dependencies: SQL Migration Setup (`setup`).
    3. Validate Source Readiness (`validateSourceReadiness`): Per workload; required. Direct dependencies: Review source database readiness (`common.approval`).
    4. Validate Source Backup Readiness (`prepareEntity`): Per workload; required. Direct dependencies: Validate Source Readiness (`validateSourceReadiness`).
    5. Create or Validate Target Azure SQL Managed Instance (`createResourceSqlMI`): Per workload; required. Direct dependencies: Validate Source Backup Readiness (`prepareEntity`).
    6. Start Migration (`restore`): Per workload; required. Direct dependencies: Create or Validate Target Azure SQL Managed Instance (`createResourceSqlMI`).
    7. Sign off SQL database migration completion (`common.approval`): Per workload; required generated approval step. Direct dependencies: Start Migration (`restore`).
    8. Update SQL Database migration status in Azure Catalyst (`signOff`): Per workload; required. Direct dependencies: Sign off SQL database migration completion (`common.approval`).
    9. Clean up shared SQL migration resources (`cleanup`): Per wave; required. Direct dependencies: Update SQL Database migration status in Azure Catalyst (`signOff`).
:::image-end:::

| Step name | Step reference | Required? | Scope | Depends on | Description |
| --- | --- | --- | --- | --- | --- |
| 1. [SQL Migration Setup](#sql-migration-setup) | `setup` | Required | Per wave | None | Validates Azure Catalyst project identity access and prepares SQL migration in the selected subscription, resource group, and region. |
| 2. [Review source database readiness](#review-source-database-readiness) | `common.approval` | Required | Per workload | [SQL Migration Setup](#sql-migration-setup) (`setup`) | If an assessment is linked, review its database readiness, issues, warnings, and recommended actions. Approving starts source backup validation for this database; do not approve if the database must not be migrated. |
| 3. [Validate Source Readiness](#validate-source-readiness) | `validateSourceReadiness` | Required | Per workload | [Review source database readiness](#review-source-database-readiness) (`common.approval`) | Review the source database assessment readiness, issues, warnings, and recommended actions when available, then approve to start backup validation for this database. |
| 4. [Validate Source Backup Readiness](#validate-source-backup-readiness) | `prepareEntity` | Required | Per workload | [Validate Source Readiness](#validate-source-readiness) (`validateSourceReadiness`) | Validates the existing backup storage account, its region, the container, and backup names. |
| 5. [Create or Validate Target Azure SQL Managed Instance](#create-or-validate-target-azure-sql-managed-instance) | `createResourceSqlMI` | Required | Per workload | [Validate Source Backup Readiness](#validate-source-backup-readiness) (`prepareEntity`) | Creates or validates the target SQL Managed Instance, checks its region and subnet access to backup storage, grants container read access, and validates the target database name. |
| 6. [Start Migration](#start-migration) | `restore` | Required | Per workload | [Create or Validate Target Azure SQL Managed Instance](#create-or-validate-target-azure-sql-managed-instance) (`createResourceSqlMI`) | Starts the offline database migration from Azure Storage backups to the target SQL Managed Instance and waits for migration to complete. |
| 7. [Sign off SQL database migration completion](#sign-off-sql-database-migration-completion) | `common.approval` | Required | Per workload | [Start Migration](#start-migration) (`restore`) | Validate the migrated database and application. Confirm when they are ready for use; confirmation records the database migration as complete in Azure Catalyst. Before confirming the final database in this Wave, ensure all other executions sharing its backup-reader grants or SQL migration service have finished and cannot resume or start new migrations. Once every database is signed off, cleanup automatically removes only grants and the SQL migration service created by this execution. Target databases, SQL managed instances, backups and storage are retained. |
| 8. [Update SQL Database migration status in Azure Catalyst](#update-sql-database-migration-status-in-azure-catalyst) | `signOff` | Required | Per workload | [Sign off SQL database migration completion](#sign-off-sql-database-migration-completion) (`common.approval`) | Manually validate the migrated database and application, then confirm migration completion to record the database as migrated in Azure Catalyst. |
| 9. [Clean up shared SQL migration resources](#clean-up-shared-sql-migration-resources) | `cleanup` | Required | Per wave | [Update SQL Database migration status in Azure Catalyst](#update-sql-database-migration-status-in-azure-catalyst) (`signOff`) | Removes this execution's backup-reader grants and SQL migration service after every database is signed off and shared consumers are drained. Retains all pre-existing resources, target databases, SQL managed instances and backups. |

### SQL migration setup

**Step reference:** `setup`. **Required.** **Scope:** Per wave. **Depends on:** None.

Validates Azure Catalyst project identity access and prepares SQL migration in the selected subscription, resource group, and region.

Setup prepares one regional SQL migration service in the selected existing resource group and waits for provisioning to succeed.

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| `targetSubscriptionId` | string | Required | Subscription for SQL migration preparation and newly created target resources. Supply a UUID in 8-4-4-4-12 hexadecimal form. Shared across the wave. |
| `targetRegionName` | string (enum) | Required | Target Azure public-cloud region, which must match the backup account, managed instance, and its virtual network. A listed value does not guarantee capacity or availability for the selected SKU. Shared across the wave. Allowed values: `australiacentral`, `australiacentral2`, `australiaeast`, `australiasoutheast`, `austriaeast`, `belgiumcentral`, `brazilsouth`, `brazilsoutheast`, `canadacentral`, `canadaeast`, `centralindia`, `centralus`, `chilecentral`, `denmarkeast`, `eastasia`, `eastus`, `eastus2`, `francecentral`, `francesouth`, `germanynorth`, `germanywestcentral`, `indiasouthcentral`, `indonesiacentral`, `israelcentral`, `italynorth`, `japaneast`, `japanwest`, `koreacentral`, `koreasouth`, `malaysiawest`, `mexicocentral`, `newzealandnorth`, `northcentralus`, `northeurope`, `norwayeast`, `norwaywest`, `polandcentral`, `qatarcentral`, `southafricanorth`, `southafricawest`, `southcentralus`, `southindia`, `southeastasia`, `spaincentral`, `swedencentral`, `swedensouth`, `switzerlandnorth`, `switzerlandwest`, `taiwannorth`, `uaecentral`, `uaenorth`, `uksouth`, `ukwest`, `westcentralus`, `westeurope`, `westindia`, `westus`, `westus2`, `westus3`. |
| `targetResourceGroupName` | string | Required | Existing resource group for the SQL migration service and newly created managed instance. Must contain at least one non-whitespace character. Shared across the wave. |

### Review source database readiness

**Step reference:** `common.approval`. **Required.** **Scope:** Per workload. **Depends on:** [SQL Migration Setup](#sql-migration-setup) (`setup`).

If an assessment is linked, review its database readiness, issues, warnings, and recommended actions. Approving starts source backup validation for this database; do not approve if the database must not be migrated.

This approval step is added when the wave execution plan is generated. It has no new user configuration parameters.

### Validate source readiness

**Step reference:** `validateSourceReadiness`. **Required.** **Scope:** Per workload. **Depends on:** [Review source database readiness](#review-source-database-readiness) (`common.approval`).

Review the source database assessment readiness, issues, warnings, and recommended actions when available, then approve to start backup validation for this database.

This is a manual readiness review; its named approval step is generated automatically. Azure Catalyst supplies linked assessment context when available. It has no new operator settings.

No new user-facing configuration inputs. Review the linked assessment context when available.

### Validate source backup readiness

**Step reference:** `prepareEntity`. **Required.** **Scope:** Per workload. **Depends on:** [Validate Source Readiness](#validate-source-readiness) (`validateSourceReadiness`).

Validates the existing backup storage account, its region, the container, and backup names.

The backup account and container must already exist, and the account must match the selected region. Validation does not create storage resources or prove data-plane access from the migration service to the backups.

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| `backupStorageAccountResourceId` | string | Required | Existing backup storage account in the target region; the method does not create it. Use a full storage account ARM ID ending in `/providers/Microsoft.Storage/storageAccounts/<account>` with nonempty subscription, resource group, and account segments (`resourceGroups` or `resourcegroups`). |
| `backupBlobContainerName` | string | Required | Existing backup container: 3–63 lowercase ASCII letters, digits, or hyphens; start and end with a letter or digit; no consecutive hyphens. The exact name `backup` is prohibited. Missing containers fail validation; the method never creates one. |
| `lastBackupFileName` | string | Required | Final backup filename including its extension; at least one character and no slash or backslash. Identify the final file of the backup chain before wave execution. |
| `sourceDatabaseName` | string | Required, discovery-populated; not editable | User-facing source SQL Server database name populated by discovery. Review it before wave execution; it is not editable in this method. Do not re-enter it as a new setting. |
| `stagedBackupSubfolder` | string or null | Optional | Optional single folder within the backup container. Accepts a string or null. A nonempty string starts with an ASCII letter or digit and otherwise contains only ASCII letters, digits, periods, underscores, or hyphens. Empty or omitted means the container root. No nested paths. |

### Create or validate target Azure SQL Managed Instance

**Step reference:** `createResourceSqlMI`. **Required.** **Scope:** Per workload. **Depends on:** [Validate Source Backup Readiness](#validate-source-backup-readiness) (`prepareEntity`).

Creates or validates the target SQL Managed Instance, checks its region and subnet access to backup storage, grants container read access, and validates the target database name.

For `Create`, supply capacity and administrator settings plus an existing virtual network/subnet; a compatible named instance can be reused. For `Validate`, provide the existing instance ID and omit prohibited creation fields. Both paths check region and backup-storage subnet rules, grant the instance identity container-scoped Storage Blob Data Reader access, and reject an existing Online destination database.

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| `targetResourceAction` | string (enum) | Required | Choose `Create` to create or reuse the named managed instance, or `Validate` to use an existing instance by ID. `Create` requires capacity, administrator, and existing-network settings; do not provide `sqlMIResourceId`. `Validate` requires `sqlMIResourceId`; omit all creation settings except the optional `sqlMIIsGeneralPurposeV2` flag, which is not used for validation. Allowed values: `Create`, `Validate`. Default: `Create`. |
| `sqlMIResourceId` | string | `Validate` only | Existing managed instance ARM ID ending in `/providers/Microsoft.Sql/managedInstances/<instance>`, with nonempty subscription, resource group, and instance segments (`resourceGroups` or `resourcegroups`). Required for `Validate`; prohibited for `Create`. |
| `sqlMIName` | string | `Create` only | Managed instance name: 1–63 ASCII letters, digits, or hyphens; start with a letter or digit. Required for `Create`; prohibited for `Validate`. |
| `sqlMISkuName` | string | `Create` only | Managed instance SKU, for example `GP_Gen5` or `BC_Gen5`. Select a supported SKU and capacity for the target region; these examples are not an exhaustive choice list. |
| `sqlMIIsGeneralPurposeV2` | boolean | Optional; used by `Create` | Assessment-prefilled Next-gen General Purpose choice. Use `true` only with a General Purpose (`GP_*`) SKU, not Business Critical. The method checks reuse capacity against 500 user databases for Next-gen General Purpose and 100 otherwise. `false` or omission selects the classic behavior; no preset boolean value. |
| `sqlMIVCores` | integer | `Create` only | Managed instance compute capacity in vCores. Supply an integer supported by the selected SKU and region; no default. |
| `sqlMIStorageSizeInGB` | integer | `Create` only | Managed instance storage capacity in GB. Supply an integer supported by the selected SKU; no default. |
| `administratorType` | string (enum) | `Create` only | New-instance administrator authentication. `LocalAuthentication` requires both Key Vault secret URI settings. `EntraID` requires all four Microsoft Entra administrator settings. The choice is required for `Create` even though a default is specified; prohibited for `Validate`. Allowed values: `LocalAuthentication`, `EntraID`. Default: `EntraID`. |
| `sqlMIAdminUsernameSecretUri` | string | `Create` with `LocalAuthentication`; prohibited for `Validate` | Key Vault secret URI for the SQL administrator username. Use HTTPS at `<vault>.vault.azure.net/secrets/<secret>`, optionally followed by a 32-character hexadecimal version. Vault name: 3–24 ASCII alphanumeric characters or hyphens, starting with a letter and ending with a letter or digit. Secret name: 1–127 ASCII alphanumeric characters or hyphens. No trailing whitespace. The project managed identity needs secret-read access; never enter a username or password directly. |
| `sqlMIAdminPasswordSecretUri` | string | `Create` with `LocalAuthentication`; prohibited for `Validate` | Key Vault secret URI for the SQL administrator password. Use HTTPS at `<vault>.vault.azure.net/secrets/<secret>`, optionally followed by a 32-character hexadecimal version. Vault name: 3–24 ASCII alphanumeric characters or hyphens, starting with a letter and ending with a letter or digit. Secret name: 1–127 ASCII alphanumeric characters or hyphens. No trailing whitespace. The project managed identity needs secret-read access; never enter the password directly. |
| `sqlMIEntraAdminObjectId` | string | `Create` with `EntraID`; prohibited for `Validate` | Microsoft Entra administrator principal object ID in UUID format. |
| `sqlMIEntraAdminLogin` | string | `Create` with `EntraID`; prohibited for `Validate` | Display name of the Microsoft Entra administrator principal identified by `sqlMIEntraAdminObjectId`. |
| `sqlMIEntraAdminPrincipalType` | string (enum) | `Create` with `EntraID`; prohibited for `Validate` | Microsoft Entra administrator principal type. Allowed values: `Group`, `User`, `Application`. Default: `Group`. |
| `sqlMIEntraAdminTenantId` | string | `Create` with `EntraID`; prohibited for `Validate` | Microsoft Entra administrator tenant ID in UUID format. |
| `targetDatabaseName` | string | Optional | Optional destination database name. If omitted, the method uses `sourceDatabaseName`. Target preparation rejects an existing Online database with the effective name. |
| `sqlMIVnetResourceId` | string | `Create` only | Full ARM ID of an existing virtual network, ending in `/providers/Microsoft.Network/virtualNetworks/<vnet>`. Subscription, resource group (`resourceGroups` or `resourcegroups`), and virtual network segments must be nonempty and contain no slash, backslash, whitespace, `?`, or `#`. The method does not create a virtual network. |
| `sqlMISubnetName` | string | `Create` only | Existing subnet within `sqlMIVnetResourceId`: 1–80 ASCII letters, digits, underscores, periods, or hyphens; start with a letter, digit, or underscore. The method does not create a subnet. |

**Reused user-facing inputs:** [`sourceDatabaseName`](#validate-source-backup-readiness). Use the values configured before wave execution.

### Start migration

**Step reference:** `restore`. **Required.** **Scope:** Per workload. **Depends on:** [Create or Validate Target Azure SQL Managed Instance](#create-or-validate-target-azure-sql-managed-instance) (`createResourceSqlMI`).

Starts the offline database migration from Azure Storage backups to the target SQL Managed Instance and waits for migration to complete.

Offline migration must reach `Succeeded` before completion review. It restores from the validated backup location into the selected managed instance; a successful restore does not validate the application. A retry after a failed or canceled migration can delete only that migration’s failed/restoring target database before restarting; do not treat retry as a general rollback.

**Reused user-facing inputs:** [`sourceDatabaseName`](#validate-source-backup-readiness). Use the values configured before wave execution.

### Sign off SQL database migration completion

**Step reference:** `common.approval`. **Required.** **Scope:** Per workload. **Depends on:** [Start Migration](#start-migration) (`restore`).

Validate the migrated database and application. Confirm when they are ready for use; confirmation records the database migration as complete in Azure Catalyst. Before confirming the final database in this Wave, ensure all other executions sharing its backup-reader grants or SQL migration service have finished and cannot resume or start new migrations. Once every database is signed off, cleanup automatically removes only grants and the SQL migration service created by this execution. Target databases, SQL managed instances, backups and storage are retained.

This approval step is added when the wave execution plan is generated. It has no new user configuration parameters.

### Update SQL Database migration status in Azure Catalyst

**Step reference:** `signOff`. **Required.** **Scope:** Per workload. **Depends on:** [Sign off SQL database migration completion](#sign-off-sql-database-migration-completion) (`common.approval`).

Manually validate the migrated database and application, then confirm migration completion to record the database as migrated in Azure Catalyst.

This manual step follows the named completion approval. Confirm only after validating the database and application. Final sign-off allows shared cleanup once all databases are signed off and other consumers have drained.

No new user-facing configuration inputs. Uses the completed migration and your validation of the database and application.

### Clean up shared SQL migration resources

**Step reference:** `cleanup`. **Required.** **Scope:** Per wave. **Depends on:** [Update SQL Database migration status in Azure Catalyst](#update-sql-database-migration-status-in-azure-catalyst) (`signOff`).

Removes this execution's backup-reader grants and SQL migration service after every database is signed off and shared consumers are drained. Retains all pre-existing resources, target databases, SQL managed instances and backups.

Cleanup waits for all databases to be signed off and shared consumers to finish. It removes only backup-reader grants and the SQL migration service created by this execution; reused resources, destination databases, managed instances, storage, and backups are retained. Cleanup is required, not optional.

No new user-facing configuration inputs. Uses the migration service and resource ownership results from earlier steps.

## Results and completion

The destination database is restored on the selected Azure SQL Managed Instance. The offline migration must reach `Succeeded`, followed by the named completion approval and manual sign-off. Verify data, instance-level dependencies, and application behavior separately; a successful restore is not application readiness.

Required shared cleanup follows final sign-off after shared consumers are drained. It removes only this execution’s backup-reader grants and migration service. Pre-existing resources, destination databases, managed instances, storage, and backups remain.

## Related content

- [SQL Server to Azure SQL Managed Instance migration guide](/data-migration/sql-server/managed-instance/guide)
