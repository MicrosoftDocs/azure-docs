---
title: What's new in the Azure Backup service
description: Learn about the new features in the Azure Backup service.
ms.topic: release-notes
ms.date: 11/24/2026
ms.service: azure-backup
ms.custom:
  - ignite-2023
  - build-2026
author: AbhishekMallick-MS
ms.author: v-mallicka
# Customer intent: "As a cloud administrator, I want to stay informed about new features and enhancements in Azure Backup, so that I can effectively manage data protection and ensure compliance within my organization's cloud infrastructure."
---

# What's new in Azure Backup

Azure Backup is constantly improving and releasing new features that enhance the protection of your data in Azure. These new features expand your data protection to new workload types, enhance security, and improve the availability of your backup data. They also add new management, monitoring, and automation capabilities.

You can learn more about the new releases by bookmarking this page or by [subscribing to updates here](https://azure.microsoft.com/updates/?query=backup).

## Updates summary

- November 2026
  - [Vaulted backup support for Azure Data Lake Storage is now available in sovereign clouds](#vaulted-backup-support-for-azure-data-lake-storage-is-now-available-in-sovereign-clouds)
  - [Cross-subscription backup for Azure VMs is now generally available](#cross-subscription-backup-for-azure-vms-is-now-generally-available)
  - [Snapshot backup for SQL instances in Azure VMs is now generally available](#snapshot-backup-for-sql-instances-in-azure-vms-is-now-generally-available)
  - [Vaulted backup support for Azure Cosmos DB is now generally available](#vaulted-backup-support-for-azure-cosmos-db-is-now-generally-available)
  - [Secure by default with vault soft delete for Backup vaults is now generally available](#secure-by-default-with-vault-soft-delete-for-backup-vaults-is-now-generally-available)
- October 2026
  - [Selective disk restore for Azure VMs (preview)](#selective-disk-restore-for-azure-vms-preview)
  - [Cross-tenant restore for Azure Backup (preview)](#cross-tenant-restore-for-azure-backup-preview)
  - [Granular billing for Azure Backup is now generally available](#granular-billing-for-azure-backup-is-now-generally-available)
  - [Item-level recovery support for Premium SSD v2 and Ultra disks](#item-level-recovery-support-for-premium-ssd-v2-and-ultra-disks)
  - [Vaulted backup support for Azure PostgreSQL flexible server and elastic cluster (v2) (preview)](#vaulted-backup-support-for-azure-postgresql-flexible-server-and-elastic-cluster-v2-preview)
- September 2026
  - [Operational backup support for Azure Elastic SAN volume is now generally available](#operational-backup-support-for-azure-elastic-san-volume-is-now-generally-available)
  - [Time-based immutability for Recovery Services vaults and Backup vaults](#time-based-immutability-for-recovery-services-vaults-and-backup-vaults)
- August 2026
  - [Auto-protection support for Azure Blob backup for up to 1,000 containers](#auto-protection-support-for-azure-blob-backup-for-up-to-1000-containers)
  - [Auto-protection support for Azure Data Lake Storage backup for up to 1,000 containers](#auto-protection-support-for-azure-data-lake-storage-backup-for-up-to-1000-containers)
- July 2026
  - [Streaming backup support for SAP HANA Scale-out systems (preview)](#streaming-backup-support-for-sap-hana-scale-out-systems-preview)
  - [HSR support for SAP HANA instance snapshot backups (preview)](#hsr-support-for-sap-hana-instance-snapshot-backups-preview)
- June 2026
  - [Container limit for ADLS backup has been increased from 100 to 1000](/azure/backup/azure-data-lake-storage-backup-overview)
- May 2026
  - [Snapshot backup for SQL Instances in Azure VM available in preview](#snapshot-backup-for-sql-instances-in-azure-vm-preview)
  - [Vaulted backup support for Azure Cosmos DB (preview)](#vaulted-backup-support-for-azure-cosmos-db-preview)
  - [Bulk restore for Azure Virtual Machines using Azure Backup (preview)](#bulk-restore-for-azure-virtual-machines-using-azure-backup-preview)
- April 2026
  - [Cross-subscription backup for Azure VMs (preview)](#cross-subscription-backup-for-azure-vms-preview)
  - [Simplified CLI experience to enable backup for AKS clusters](#simplified-cli-experience-to-enable-backup-for-aks-clusters)
- February 2026
  - [Backup support for Confidential VMs (preview)](#backup-support-for-confidential-vms-preview)
- November 2025
  - [Threat detection in Azure Backup with Microsoft Defender for Cloud integration (preview)](#threat-detection-in-azure-backup-with-microsoft-defender-for-cloud-integration-preview)
  - [Vaulted backup support for Azure Data Lake Storage is now generally available](#vaulted-backup-support-for-azure-data-lake-storage-is-now-generally-available)
- September 2025
  - [Vaulted backup support for Azure Files (Premium) is now generally available](#vaulted-backup-support-for-azure-files-premium-is-now-generally-available)
- July 2025
  - [Agentless multi-disk crash-consistent backups for Azure VMs is now generally available](#agentless-multi-disk-crash-consistent-backups-for-azure-vms-is-now-generally-available)
- June 2025
  - [Migration of Azure VM backups from Standard to Enhanced policy is now generally available](#migration-of-azure-vm-backups-from-standard-to-enhanced-policy-is-now-generally-available)
- May 2025
  - [Operational backup support for Azure Elastic SAN (preview)](#operational-backup-support-for-azure-elastic-san-preview)
  - [Vaulted Backups for Azure Database for PostgreSQL – flexible server is now generally available](#vaulted-backups-for-azure-database-for-postgresql--flexible-server-is-now-generally-available)
  - [Back up SAP ASE (Sybase) database is now generally available](#back-up-sap-ase-sybase-database-is-now-generally-available)

- April 2025
  - [Vaulted backup support for  Azure Data Lake Storage (preview)](#vaulted-backup-support-for-azure-data-lake-storage-preview)
- March 2025
  - [Vaulted backup support for Azure Files is now generally available](#vaulted-backup-support-for-azure-files-is-now-generally-available)

- February 2025
  - [Azure Backup for Azure Database for PostgreSQL – Flexible Server is now generally available](#azure-backup-for-azure-database-for-postgresql--flexible-server-is-now-generally-available)
- November 2024
  - [Secure by default with vault soft delete (preview)](#secure-by-default-with-vault-soft-delete-preview)
  - [WORM enabled Immutable Storage for Recovery Services vaults is now generally available](#worm-enabled-immutable-storage-for-recovery-services-vaults-is-now-generally-available)
  - [Cross Subscription Backup support for Azure File Share (preview)](#cross-subscription-backup-support-for-azure-file-share-preview)
  - [Back up SAP ASE (Sybase) database (preview)](#back-up-sap-ase-sybase-database-preview)   
  - [Vaulted backup and Cross Region Restore support for AKS is now generally available](#vaulted-backup-and-cross-region-restore-support-for-aks-is-now-generally-available) 
- October 2024
    - [GRS and CRR support for Azure VMs using Premium SSD v2 and Ultra Disk is now generally available.](#grs-and-crr-support-for-azure-vms-using-premium-ssd-v2-and-ultra-disk-is-now-generally-available)
    - [Back up Azure VMs with Extended Zones](#back-up-azure-vms-with-extended-zones-preview)
- July 2024
  - [Azure Blob vaulted backup is now generally available](#azure-blob-vaulted-backup-is-now-generally-available)
  - [Backup and restore of virtual machines with private endpoint enabled disks is now Generally Available](#backup-and-restore-of-virtual-machines-with-private-endpoint-enabled-disks-is-now-generally-available)
- May 2024
  - [Migration of Azure VM backups from standard to enhanced policy (preview)](#migration-of-azure-vm-backups-from-standard-to-enhanced-policy-preview)
- March 2024
  - [Agentless multi-disk crash-consistent backups for Azure VMs (preview)](#agentless-multi-disk-crash-consistent-backups-for-azure-vms-preview)
  - [Azure Files vaulted backup (preview)](#azure-files-vaulted-backup-preview)
  - [Support for long-term Retention for Azure Database for MySQL - Flexible Server (preview)](#support-for-long-term-retention-for-azure-database-for-mysql---flexible-server-preview)
- January 2024
  - [Cross Region Restore support for PostgreSQL by using Azure Backup is now generally available](#cross-region-restore-support-for-postgresql-by-using-azure-backup-is-now-generally-available)

## Vaulted backup support for Azure Data Lake Storage is now available in sovereign clouds

Vaulted backup for Azure Data Lake Storage is now available in the Azure China and Azure Government sovereign clouds, in addition to all public cloud regions. You can use vaulted backup to protect Azure Data Lake Storage in China East 2, China East 3, China North 2, China North 3, US Gov Arizona, US Gov Texas, US Gov Virginia, US DoD East, and US DoD Central.

For more information, see [Supported regions for Azure Data Lake Storage vaulted backup](azure-data-lake-storage-backup-support-matrix.md#supported-regions).

## Cross-subscription backup for Azure VMs is now generally available

Cross-subscription backup for Azure VMs is now generally available in all Azure regions. You can back up Azure VMs to a Recovery Services vault in a different subscription, provided the VM and vault are in the same tenant and region. This capability lets you centralize VM backup management across subscriptions.

For more information, see [Back up Azure VMs in a Recovery Services vault](backup-azure-arm-vms-prepare.md) and [Supported backup actions](backup-support-matrix-iaas.md#supported-backup-actions).

## Snapshot backup for SQL instances in Azure VMs is now generally available

Azure Backup now provides snapshot-based backups for SQL Server instances in Azure VMs. Disk-based snapshots and frequent log backups help improve restore times and reduce data loss for large SQL databases.

Key features include:

- **Instance-level snapshots**: Back up multiple databases together and restore the entire instance or individual databases.
- **Minimal impact on the source server**: Capture application-consistent snapshots with only a few seconds of database quiesce time.
- **Incremental snapshots**: Optimize snapshot storage costs.
- **Faster restores and point-in-time recovery**: Restore from snapshots and apply frequent log backups.

For more information, see the [Azure backup for SQL Server on VMs overview](backup-azure-sql-database.md#snapshot-based-backup-for-sql-instances-in-azure-vms).

## Vaulted backup support for Azure Cosmos DB is now generally available

Azure Backup allows you to use policy-based vaulted backups to protect your Azure Cosmos DB accounts in a Backup vault.

Key features include: 

- Data resiliency: Store backups in isolated, off-site storage account with geo-redundant storage (GRS) and encryption.
- Cyber resiliency: Protect backup data against ransomware and accidental deletion with [role-based access control (RBAC)](backup-rbac-rs-vault.md), [soft delete](secure-by-default.md), and [WORM immutability](backup-azure-immutable-vault-concept.md).
- Compliance: Retain backup data for up to 10 years to meet compliance requirements.
- Recovery: Use incremental backups with a 1-day recovery point objective (RPO), Cross Region Restore (CRR), and item-level restore (ILR).

For more information, see [About Azure Cosmos DB vaulted backup](backup-azure-cosmos-db-overview.md).

## Secure by default with vault soft delete for Backup vaults is now generally available

Secure by default with vault soft delete is now generally available for Backup vaults in all Azure public regions.

Soft delete is enforced by default for vaults, recovery points, and backup items. You can recover deleted Backup vaults and backup data after accidental or malicious deletion, without having to opt in. By default, vaulted backup data stays recoverable for 14 days at no additional retention cost.

For more information, see [Secure by default with soft delete for Azure Backup](secure-by-default.md).

## Selective disk restore for Azure VMs (preview)

Azure Backup now supports selective disk restore for Azure virtual machines (preview). You can choose which disks to restore from a recovery point without enabling selective disk backup. This capability lets you recover only the disks you need instead of restoring all the backed-up disks.

Selective disk restore supports creating a new VM (alternate-location restore), replacing selected disks on an existing VM (original-location restore), and restoring selected disks without creating a VM. The OS disk is required when you create a new VM, but you can exclude it when replacing existing disks or restoring as disks. Use **Restore VM (Preview)** in the Azure portal to select disks and track the restore through **Backup jobs**.

For more information, see [Selective disk restore](selective-disk-backup-restore.md#selective-disk-restore).

## Cross-tenant restore for Azure Backup (preview)

Azure Backup now supports cross-tenant restore, which you can use to restore vaulted backup data from a source tenant to a target tenant after you map the source and target vaults. Use it to recover from scenarios such as tenant lockout, ransomware attacks, tenant consolidation, and cross-tenant disaster recovery. A Resource Guard in the target tenant protects the mapping operation.

Cross-tenant restore supports Recovery Services vault workloads (Azure VMs, Azure Files, SQL Server in Azure VM, SAP HANA in Azure VM, and SAP ASE in Azure VM) in all Azure public regions. It also supports Backup vault workloads (Azure Database for PostgreSQL - Flexible Server, Azure Blobs, Azure Cosmos DB, Azure Data Lake Storage, and AKS) in select regions. Cross-tenant restore supports alternate location restore only.

For more information, see [Cross-tenant restore for Azure Backup](cross-tenant-restore-overview.md).
## Granular billing for Azure Backup is now generally available

Granular billing now supports both [Recovery Services vaults](backup-azure-recovery-services-vault-overview.md) and [Backup vaults](backup-vault-overview.md). You can view backup costs at a custom granularity level to simplify chargeback and cost reporting across teams, applications, and cost centers.

You can configure granular billing by using the Azure portal, Azure PowerShell, or Azure CLI.

For more information, see [Configure granular billing in Azure Backup](backup-azure-granular-billing.md).

## Item-level recovery support for Premium SSD v2 and Ultra disks

Azure Backup now supports item-level recovery (ILR) for Azure virtual machines using Premium SSD v2 and Ultra disks with 512-byte or 4-KB logical sector sizes. You can recover individual files and folders without restoring an entire disk or virtual machine. ILR supports Azure VMs on Windows and Linux running Ubuntu, RHEL, Debian, Oracle Linux, SLES, or openSUSE, including VMs with mixed disk types.

You can generate a file-recovery executable or script through the Azure portal, CLI, or PowerShell, then run it on a compatible machine to access the recovery point, selectively browse, and copy individual files or folders. The generated script can be run only by an administrator in elevated mode and doesn't need any input from an external source except a password, with a 12-hour auto-disconnection and session timeout policy by default. This experience is in parity with the existing ILR workflow for Standard HDD, Standard SSD, and Premium SSD v1 disks, bringing parity across all Azure managed disk SKUs. This functionality improves the recovery time when only specific files or folders need to be restored from Premium SSD v2 or Ultra disks.

Learn more about [recovering files and folders from Azure VM backup](backup-azure-restore-files-from-vm.md).

## Vaulted backup support for Azure PostgreSQL flexible server and elastic cluster (v2) (preview)

Azure Backup now provides vaulted backup support for Azure PostgreSQL flexible server or elastic cluster v2 through an enterprise-grade long-term retention capability, available in preview. Azure Backup creates physical backups from managed disk snapshots and stores them in an Azure Backup vault. With the v2 experience, you can protect larger servers, configure more frequent vaulted backups, and use incremental backups after the first full backup. You can restore directly to a precreated target server without manual file import. You can also protect elastic clusters alongside flexible servers.

Key features include:

- Protects both Azure PostgreSQL flexible server and elastic cluster.
- Supports servers up to 32 TB on Premium SSD v1 and up to 64 TB on Premium SSD v2.
- Supports daily and weekly backup schedules, with a recovery point objective (RPO) of one day.
- Creates incremental backups after the first full backup, which allows daily protection at multiterabyte scale.
- Supports Restore as Server, which restores a recovery point directly to a precreated target server with no intermediate storage account.
- Supports retention from 7 days up to 10 years, with independent retention rules for daily, weekly, monthly, and yearly recovery points.
- Supports WORM immutable backups, to prevent modification or deletion of recovery points before their retention period expires.

For more information, see [About Azure PostgreSQL flexible server and elastic cluster vaulted backup (v2) (preview)](backup-azure-postgresql-flex-server-elastic-cluster-v2-overview.md). 

## Operational backup support for Azure Elastic SAN volume is now generally available

Azure Backup now allows you to securely configure operational backup and restore for Azure Elastic SAN volumes through an Azure Backup vault, ensuring seamless data protection. This fully managed operational backup solution allows you to schedule backups, set expiration timelines for restore points, and restore data to a new volume.

Key features include:

- Protects against accidental deletions, ransomware attacks, and application updates.
- Protects Azure Elastic SAN volumes (as per the schedules - daily or weekly) by creating managed disk incremental snapshots that use locally redundant storage (LRS) for resiliency. [Learn more](azure-elastic-san-backup-support-matrix.md#supported-and-unsupported-scenarios-for-azure-elastic-san-volume-operational-backup).
- Stores up to **450** recovery points, which allows you to customize daily or weekly schedules to align your backup strategy with business continuity and compliance needs.
- Supports Elastic SAN volumes size of up to 16 TB.

For more information, see [Azure Elastic SAN volume operational backup](azure-elastic-san-backup-overview.md).

## Time-based immutability for Recovery Services vaults and Backup vaults

Azure Backup supports time-based immutability for both Recovery Services vaults and Backup vaults in all Azure regions. This feature lets you configure an immutability duration independently of the backup policy's retention period. The policy continues to define how long recovery points are retained, while the immutability setting defines the period for immutability. Keeping these settings independent lets you align protection and retention with your needs without requiring every recovery point to remain immutable for its full policy retention. The way policy retention changes interact with this duration differs by vault type. For details, see [time-based immutability](backup-azure-immutable-vault-concept.md#immutability-enablement-options).

## Auto-protection support for Azure Blob backup for up to 1,000 containers

Azure Backup now supports auto-protection for Azure Blob backup for up to 1,000 containers in a storage account. By using auto-protection, you can configure backup for all present and future containers in a storage account without selecting each container individually.

For more information, see [Configure Azure Blob backup](blob-backup-configure-manage.md#configure-backups).

## Auto-protection support for Azure Data Lake Storage backup for up to 1,000 containers

Azure Backup now supports auto-protection for Azure Data Lake Storage backup for up to 1,000 containers in a storage account. By using auto-protection, you can configure backup for all present and future containers in a storage account without selecting each container individually.

For more information, see [Configure vaulted backup for Azure Data Lake Storage](azure-data-lake-storage-configure-backup.md#configure-vaulted-backup-for-the-azure-data-lake-storage).

## Streaming backup support for SAP HANA Scale-out systems (preview)

Azure Backup now supports streaming backups for SAP HANA Scale-out systems (preview), where a single HANA system is distributed across multiple nodes. This support includes Full, Differential, Incremental, and Log backups with a unified backup chain across nodes.

For more information, see [Back up SAP HANA Scale-out databases on Azure VMs](sap-hana-database-scale-out-backup.md) and [SAP HANA Backup support matrix](sap-hana-backup-support-matrix.md).

## HSR support for SAP HANA instance snapshot backups (preview)

Azure Backup now supports SAP HANA instance snapshot backups for HANA System Replication (HSR) environments (preview). This capability lets you protect HSR-enabled SAP HANA systems with HANA-consistent instance snapshots while continuing to use Backint-based full and log backups for long-term retention and point-in-time recovery.

For more information, see:

- [Back up SAP HANA System Replication databases on Azure VMs using Azure portal](sap-hana-database-with-hana-system-replication-backup.md#sap-hana-hsr-snapshot-backup-behavior-and-configuration)
- [Back up SAP HANA database instance snapshots on Azure VMs](sap-hana-database-instances-backup.md)
- [Support matrix for backup of SAP HANA databases on Azure VMs](sap-hana-backup-support-matrix.md)

## Snapshot backup for SQL Instances in Azure VM (preview)

Azure Backup now supports snapshot-based backups for SQL Server instances in Azure virtual machines (preview). This capability combines fast, disk-based snapshots with frequent log backups to deliver faster restores (improved [Recovery Time Objective](azure-backup-glossary.md#recovery-time-objective-rto)) and minimal data loss (low [Recovery Point Objective](azure-backup-glossary.md#recovery-point-objective-rpo)) for large SQL databases. 

This feature includes:

- **Instance level snapshots**: Backs up multiple databases together at the SQL Server instance level and restores the entire instance or individual databases as required.
- **Minimal impact on the source server**: Captures application consistent snapshots with minimal database quiesce time that lasts only a few seconds, unlike resource intensive streaming backups.
- **Cost efficient protection**: Optimizes storage cost with incremental snapshots.
- **Improved Recovery Time Objective (RTO)**: Performs faster restores from snapshots retained within the user subscription. This capability also provides secure, long‑term retention in the Recovery Services vault.
- **Low Recovery Point Objective (RPO)**: Applies frequent log backups (every 15 minutes) to snapshots during restore for point in time recovery.

For more information, see [Back up SQL Server instance snapshots](backup-azure-sql-database.md#snapshot-based-backup-for-sql-instances-in-azure-vms).

## Vaulted backup support for Azure Cosmos DB (preview)

Azure Backup now supports vaulted backups for Azure Cosmos DB (preview). You can protect Azure Cosmos DB accounts by using a Backup vault. Azure Backup stores backups in an isolated, off-site vault that strengthens cyber resilience and supports compliance. This approach protects backups from accidental deletion, malicious activity, and ransomware.

Key benefits include:
- **Policy-based scheduled backups:** Defines and manages backup schedules and long-term retention (up to 10 years) for Azure Cosmos DB by using Azure Backup policies.
- **Built-in security protections:** Protects backups with encryption, soft delete, immutability, and role-based access control.

   >[!Note]
   >Pricing is effective from 1 July 2026. Learn about the [Azure Backup pricing](https://azure.microsoft.com/pricing/details/backup/) and [pricing calculator](https://azure.microsoft.com/pricing/calculator/) to understand the Azure Cosmos DB backup pricing.

For more information, see [About Azure Cosmos DB vaulted backup (preview)](backup-azure-cosmos-db-overview.md).

## Bulk restore for Azure Virtual Machines using Azure Backup (preview)

Azure Backup now supports bulk restore of Azure Virtual Machines (preview). You can restore up to 100 VMs together from a Recovery Services vault in a single operation by selecting multiple protected VMs, defining a restore point time range, and specifying a common restore configuration.

During large-scale outages or ransomware incidents, you can use bulk VM restore to orchestrate restore of multiple VMs as one coordinated operation that simplifies recovery at-scale. Each VM restore runs separately, and you can track its progress independently while retaining full VM-level flexibility and control.

For more information, see [Restore VMs in bulk (preview)](backup-azure-arm-restore-vms.md#restore-vms-in-bulk-preview).

## Cross-subscription backup for Azure VMs (preview)

Azure Backup now supports protecting Azure VMs using a Recovery Services vault in a **different subscription**, within the same Azure AD tenant and region. This capability lets central backup or security teams maintain a single vault to govern VM protection across multiple team or project subscriptions, without requiring the vault and the VM to share the same subscription.

Key capabilities:

- **Centralized governance**: One vault can protect VMs spread across many subscriptions in the same tenant, simplifying policy management and compliance reporting.
- **Flexible restore**: Vault-tier recovery points can be restored to the protected VM subscription, the vault subscription, or any other subscription when **Cross Subscription Restore** is enabled on the vault. Snapshot-tier recovery points restore only within the protected VM subscription.

For more information, see:
- [Back up Azure VMs in a Recovery Services vault](backup-azure-arm-vms-prepare.md)
- [Support matrix for Azure VM backups](backup-support-matrix-iaas.md#supported-backup-actions)
- [Restore Azure VMs](backup-azure-arm-restore-vms.md#cross-subscription-restore-for-azure-vm)

## Simplified CLI experience to enable backup for AKS clusters

Azure Backup now supports configuring backups for Azure Kubernetes Service (AKS) clusters using a single Azure CLI command. This simplified experience eliminates the need for multiple manual setup steps such as installing the Backup extension, preparing storage, creating a backup vault and policy, configuring Trusted Access, and creating the backup instance.
 
The single command automatically completes all required configuration, including extension deployment, storage preparation, vault and policy provisioning or reuse, Trusted Access setup, and backup instance creation. Optional configuration files let you reference existing resources and apply tags, making this capability well‑suited for automation, infrastructure‑as‑code, and CI/CD pipelines.
 
For more information, see [Configure AKS backup using a single CLI command](azure-kubernetes-service-cluster-backup-using-cli.md#configure-backup-using-a-single-azure-cli-command).

## Backup support for Confidential VMs (preview)

Azure Backup now enables secure backup and restore for sensitive workloads running on Confidential VMs, which provide strong security and confidentiality by creating a [hardware-enforced boundary between your application and the virtualization stack](/azure/confidential-computing/confidential-vm-overview). With this capability, you protect your data throughout the backup lifecycle using Azure Disk Encryption Sets (DES) and either Platform Managed Keys (PMKs) or Customer Managed Keys (CMKs).

For more information, see [Back up Confidential VMs (preview)](confidential-vm-backup.md).

## Threat detection in Azure Backup with Microsoft Defender for Cloud integration (preview)

Azure Backup now integrates with Microsoft Defender for Cloud to deliver advanced threat detection for Azure Virtual Machine backups. This feature proactively identifies compromised restore points, validates snapshot health using Defender scans, and helps you recover faster by locating clean restore points during a ransomware attack. The feature works seamlessly with [Microsoft Defender for Servers Plan 1 and Plan 2](/azure/defender-for-cloud/defender-for-servers-overview). You can manage threat detection for Azure VM backups using Vault properties or [Resiliency](../resiliency/resiliency-overview.md).

For more information, see [About Threat Detection for Azure VM Backups (preview)](threat-detection-overview.md).

## Vaulted backup support for Azure Data Lake Storage is now generally available

Azure Backup allows you to create vaulted backups for [hierarchical namespace](../storage/blobs/data-lake-storage-namespace.md)-enabled storage accounts, which protect your data from ransomware attacks and malicious or accidental deletions. You can define backup schedules to generate recovery points and set retention policies to keep backups in the vault for up to **10 years**.

The backup data is stored in the [Backup vault](backup-vault-overview.md) that gives you an offsite copy for long-term protection. If the source account loses data, you can restore it to an alternate account and regain access quickly. You can also manage backups at scale using [Resiliency](../business-continuity-center/business-continuity-center-overview.md) and monitor them using Azure Backup’s advanced alerting and reporting capabilities.

For more information, see [About Azure Data Lake Storage vaulted backup](azure-data-lake-storage-backup-overview.md).

## Vaulted backup support for Azure Files (Premium) is now generally available

Azure Backup now supports vaulted backup File Shares in standard storage accounts to protect against ransomware and data loss. You can define backup schedules and retention settings to store data in the Backup vault for up to **10 years**.

For more information, see [Overview of Azure Files backup](azure-file-share-backup-overview.md).

## Agentless multi-disk crash-consistent backups for Azure VMs is now generally available

Azure Backup now supports agentless VM backups by using multi-disk crash-consistent restore points. Crash consistent backups are OS agnostic, do not require any agent, and quiesce VM I/O for a shorter period compared to application or file-system consistent backups for performance sensitive workloads.

For more information, see [About agentless multi-disk crash-consistent backup for Azure VMs](backup-azure-vms-agentless-multi-disk-crash-consistent-overview.md).

## Migration of Azure VM backups from Standard to Enhanced policy is now generally available

Azure Backup now supports migrating VM backups (protected with Standard policy) to the Enhanced policy, offering greater flexibility and resilience.

This feature includes:

- Scheduling multiple backups per day (up to every 4 hours).
- Retaining snapshots for extended durations.
- Ensuring multi-disk crash consistency for VM backups.
- Providing zone-resilient snapshot-tier recovery points.
- Enabling seamless migration of VMs to Trusted Launch, and using Premium SSD v2 and Ultra Disks for the VMs without disrupting existing backups.
- Migrating protected VMs from Standard policy to Enhanced policy in bulk.

For more information, see [Migrate Azure VM backups from Standard to Enhanced policy](backup-azure-vm-migrate-enhanced-policy.md).

## Operational backup support for Azure Elastic SAN (preview)

Azure Backup now allows secure backup and restoration for Azure Elastic SAN volumes through Azure Backup vault, ensuring seamless data protection. This fully managed solution seamlessly allows you to schedule backups, set expiration timelines for restore points, and restore data to a new volume.

Key features include:

- Protects against accidental deletions, ransomware attacks, and application updates.
- Captures Elastic SAN volumes at specific points in time as independent managed disk incremental snapshots with Locally redundant storage (LRS) resiliency.
- Stores up to **450** recovery points, which allows you to customize **daily** or **weekly** schedules to align your backup strategy with business continuity and compliance needs.

>[!Note]
>This feature is in preview and [available in specific Azure regions](azure-elastic-storage-area-network-backup-support-matrix.md#supported-regions).

For more information, see [About Azure Elastic SAN backup (preview)](azure-elastic-san-backup-overview.md).

## Vaulted Backups for Azure Database for PostgreSQL – flexible server is now generally available

Azure Backup now supports vaulted backup for PostgreSQL Flexible Server across all Azure regions, offering a robust and scalable backup solution designed to meet the resiliency and compliance needs of enterprises.

**Key Features include**:

- **Policy-based scheduled backups**: Eliminates manual intervention and increases efficiency.
- **Long-term retention**: Ensures long-term retention of backups up to 10 years for regulatory and compliance requirements.
- **Cyber resiliency**: Protects from ransomware threats with immutability and role-based access control.
 
You can  also use Azure [Business Continuity Center](https://ms.portal.azure.com/#view/Microsoft_Azure_BCDRCenter/AbcCenterMenuBlade/~/overview) to manage the vaulted backup operations.

For more information, see [Azure Backup for PostgreSQL Flexible Server overview](backup-azure-database-postgresql-flex-overview.md). 

## Back up SAP ASE (Sybase) database is now generally available

Azure Backup now supports SAP ASE (Sybase) database backups on Azure VMs. Backups stream directly to managed Recovery Services vault of Azure Backup, ensuring security with [Immutability](backup-azure-immutable-vault-concept.md?tabs=recovery-services-vault), [Soft Delete](backup-azure-security-feature-cloud.md?tabs=azure-portal), [Multiuser Authorization](multi-user-authorization-concept.md?tabs=recovery-services-vault), and [Customer Managed Key (CMK)](encryption-at-rest-with-cmk.md?tabs=portal). Data is stored in a Microsoft-managed subscription, isolating it from user environments for enhanced protection.

With stream-based backup, log backups can occur every **15 minutes**, enabling **Point-In-Time recovery**. Restore options include Alternate Location Restore, Original Location Restore, and Restore as Files.

Azure Backup also offers cost-effective policies (weekly full + daily differential) to reduce storage costs, alongside [Multi-SID](sap-hana-backup-support-matrix.md#support-for-azure-backup-multiple-components-on-one-system-mcos) and [Cross Subscription Restore (CSR)](sap-ase-database-about.md#cross-subscription-restore-for-sap-ase-sybase-database) support. [Azure Business Continuity Center](../business-continuity-center/business-continuity-center-overview.md) enables protection, monitoring, and alert configuration for SAP ASE backups.

For more information, see [Back up SAP ASE (Sybase) database](sap-ase-database-about.md).

## Vaulted backup support for Azure Data Lake Storage (preview)

Azure Backup now supports vaulted backups for block blob data in Azure Data Lake Storage ([hierarchical namespace](/azure/storage/blobs/data-lake-storage-namespace) enabled storage account), enhancing data protection against ransomware and accidental loss. You can schedule backups, set retention policies, and store recovery points securely in the Backup vault for up to **10 years**. If there is data loss in the source storage account, you can  restore to an alternate account. Security features such as [Immutable vault](backup-azure-immutable-vault-concept.md?tabs=backup-vault) and [Soft delete](backup-azure-security-feature-cloud.md) protect your backup data.

>[!Note]
>- This feature is currently in limited preview and is available in specific regions only. See the [supported regions](azure-data-lake-storage-backup-support-matrix.md#supported-regions).
>- To enroll in this preview feature, fill [this signup form](https://forms.office.com/r/sixidTkYb4)  and write to [AskAzureBackupTeam@microsoft.com](mailto:AskAzureBackupTeam@microsoft.com).

For more information, see [Overview of Azure Data Lake Storage backup (preview)](azure-data-lake-storage-backup-overview.md).

## Vaulted backup support for Azure Files is now generally available

Azure Backup now supports vaulted backup File Shares in standard storage accounts to protect against ransomware and data loss. You can define backup schedules and retention settings to store data in the Backup vault for up to 10 years.

Vaulted backups provide an offsite copy of your data. If there is data loss on the source account, you can restore it to an alternate account. You can manage vaulted backups at scale via Azure Business Continuity Center and monitor them using Azure Backup's alerting and reporting features.

We recommend switching from snapshot backups to vaulted backups for comprehensive protection against data loss.

For more information, see [Overview of Azure Files backup](azure-file-share-backup-overview.md?tabs=vault-standard).
## Azure Backup for Azure Database for PostgreSQL – Flexible Server is now generally available

Azure Backup now provides improved backup and restore processes, reduced downtime, and increased efficiency for Azure Database for PostgreSQL - Flexible Server. This feature is generally available in the following regions: East Asia, Central India, Southeast Asia, UK South, and UK West. However, this feature is currently in preview for other regions. You can manage the protection of the database by using the [Azure Business Continuity Center](../business-continuity-center/business-continuity-center-overview.md) in the Azure portal.

The robust, scalable backup solution for Azure Database for PostgreSQL – Flexible Server allows you to meet  the needs of enterprises and developers alike, emphasizing comprehensive data protection and management.

This release includes the following key features:

- **Managed Service**: Ensures safety and integrity of PostgreSQL servers.
- **Automated Backups**: Policy-based management eliminates manual intervention.
- **Long-term Retention**: Meets regulatory and compliance requirements.
- **Cyber Resiliency**: Features immutability for enhanced protection.
- **High Performance**: Built on Azure's scalable infrastructure.
- **Strong Security**: Encryption at rest and in transit.

For more information, see [Azure Backup for PostgreSQL Flexible Server overview](backup-azure-database-postgresql-flex-overview.md).

## Secure by default with vault soft delete (preview)

Azure Backup now provides the **Secure by default with vault soft delete (preview)** feature that applies soft delete by default at all granularities - vaults, recovery points, containers, and backup items. Azure Backup now ensures that all the backup data is recoverable against ransomware attacks by default and has no cost for *14 days*. You don't need to opt in to get *fair* security level for your backup data. You can update the soft delete retention period as per your preference up to *180 days*.

Soft delete provides data recoverability from malicious or accidental deletions and is enabled by default for all vaults. To make soft delete irreversible, you can use **always-on** soft delete.

For more information, see [Secure by Default with Azure Backup (Preview)](secure-by-default.md).

## WORM enabled Immutable Storage for Recovery Services vaults is now generally available

Azure Backup now provides immutable WORM storage for your backups when immutability is enabled and locked on a Recovery Services vault. When immutability is enabled, Azure Backup ensures that a Recovery Point, once created, can't be deleted or have  its retention period reduced before its intended expiry. 

When you lock immutability, Azure Backup also uses WORM-enabled immutable storage to meet any compliance requirements. This feature applies to both existing and new vaults with locked immutability. WORM immutability is available in [these regions](backup-azure-immutable-vault-concept.md#worm-storage-support). 

For more information, see [About Immutable vault for Azure Backup](backup-azure-immutable-vault-concept.md).

## Cross Subscription Backup support for Azure File Share (preview)

Azure Backup now supports Cross Subscription Backup (CSB) for Azure File Shares (preview), allowing you to back up data across different subscriptions within the same tenant or Microsoft Entra ID. This capability offers greater flexibility and control, essentially for enterprises managing multiple subscriptions with varying purposes and security policies.

For more information, see [About Azure File share backup](azure-file-share-backup-overview.md#how-cross-subscription-backup-for-azure-files-works).

## Back up SAP ASE (Sybase) database (preview)

Azure Backup now allows you backing up SAP Adaptive Server Enterprise (ASE) (Sybase) databases running on Azure VMs. All backups are streamed directly to the Azure Backup managed recovery services vault that provides security capabilities like Immutability, Soft Delete and Multiuser Authorization. The vaulted backup data is stored in Microsoft-managed Azure subscription, thus isolating the backups from user's environment. These features ensure that the SAP ASE backup data is always secure and can be recovered safely even if the source machines are compromised.

For stream-based backup, Azure Backup can stream log backups in every **15 minutes**. You can enable this feature in addition to the database backup, which provides **Point-In-Time recovery** capability. Azure Backup also offers **Multiple Database Restore** capabilities such as **Alternate Location Restore** (System refresh), **Original Location Restore**, and **Restore as Files**.
 
Azure Backup also offers cost-effective Backup policies (Weekly full + daily differential backups), which result in lower storage cost.

For more information, see [Back up SAP ASE (Sybase) database (preview)](sap-ase-database-about.md).

## Vaulted backup and Cross Region Restore support for AKS is now generally available
 
Azure Backup supports storing AKS backups offsite, which is protected against tenant compromise, malicious attacks and ransomware threats. Along with backup stored in a vault, you can also use the backups in a regional disaster scenario and recover backups.

Once the feature is enabled, your snapshot-based AKS backups stored in Operational Tier are converted into blobs and moved to a Vault-standard tier outside of your tenant. You can enable/disable this feature by updating the retention rules of your backup policy. This feature also allows you to back up data for long term storage as per the compliance and regulatory requirements. With this feature, you can also enable a Backup vault to be *Globally redundant* with *Cross Region Restore*, and then your vaulted backups will be available in an Azure Paired region for restore. In case of primary region outage, you can use these backups to restore your AKS clusters in a secondary region.

For more information, see [Overview of AKS backup](azure-kubernetes-service-backup-overview.md).

## GRS and CRR support for Azure VMs using Premium SSD v2 and Ultra Disk is now generally available.

Azure Backup now supports backup of Azure VMs using Premium SSD v2 and Ultra Disk on GRS vaults and performs Cross-Region Restore (CRR). With Geo-redundant storage (GRS) and cross-region restore support, you can protect your virtual machines from data loss during a disaster and perform periodic audits by restoring data on demand in the secondary region.

>[!Note]
>Premium SSD v2 offering provides the most advanced block storage solution designed for a broad range of IO-intensive enterprise production workloads that require sub-millisecond disk latencies as well as high IOPS and throughput — at a low cost.

For more information, see the [VM backup support matrix for the supported features and region availability](backup-support-matrix-iaas.md#vm-storage-support).


## Back up Azure VMs with Extended Zones (preview)

Azure Backup now enables you to back up your Azure virtual machines in the [Azure Extended Zones](../extended-zones/overview.md). Azure Extended Zones offer enhanced resiliency by distributing resources across multiple physical locations within an Azure region. You can back up multiple Azure virtual machines in Azure Extended Zones.

For more information, see [Back up an Azure Virtual Machine in Azure Extended Zones](./backup-azure-vms-enhanced-policy.md).

## Azure Blob vaulted backup is now generally available

Azure Backup now enables you to perform a vaulted backup of block blob data in *general-purpose v2 storage accounts* to protect data against ransomware attacks or source data loss due to malicious or rogue admin. You can define the backup schedule to create recovery points and the retention settings that determine how long backups will be retained in the vault. You can configure and manage the vaulted and operational backups using a single backup policy. 

Under vaulted backups, the data is copied and stored in the Backup vault. So, you get an offsite copy of data that can be retained for up to *10 years*. If any data loss happens on the source account, you can trigger a restore to an alternate account and get access to your data. The vaulted backups can be managed at scale via the Backup center, and monitored via the rich alerting and reporting capabilities offered by the Azure Backup service.

If you're currently using operational backups, we recommend you to switch to vaulted backups for complete protection against different data loss scenarios.

For more information, see [Azure Blob backup overview](blob-backup-overview.md?tabs=vaulted-backup).

## Backup and restore of virtual machines with private endpoint enabled disks is now Generally Available

Azure Backup now allows you to back up the Azure Virtual Machines that use disks with private endpoints (disk access). This support is extended for Virtual Machines that are backed up using Enhanced backup policies, along with the existing support for those that were backed up using Standard backup policies. While initiating the restore operation, you can specify the network access settings required for the restored disks. You can choose to keep the network configuration of the restored disks the same as that of the source disks, specify the access from specific networks only, or allow public access from all networks.
 
For more information, see [Assign network access settings during restore](backup-azure-arm-restore-vms.md#assign-network-access-settings-during-restore).

## Migration of Azure VM backups from standard to enhanced policy (preview)

Azure Backup now supports migration to the enhanced policy for Azure VM backups using standard policy. The migration of VM backups to enhanced policy enables you to schedule multiple backups per day (up to every 4 hours), retain snapshots for longer duration, and use multi-disk crash consistency for Virtual Machine (VM) backups. Snapshot-tier recovery points (created using enhanced policy) are zone-resilient. The migration of VM backups to enhanced policy also allows you to migrate your VMs to Trusted Launch and use Premium SSD v2 and Ultra Disks for the VMs without disrupting the existing backups.

For more information, see [Migrate Azure VM backups from standard  to enhanced policy (preview)](backup-azure-vm-migrate-enhanced-policy.md).

## Agentless multi-disk crash-consistent backups for Azure VMs (preview)

Azure Backup now supports agentless VM backups by using multi-disk crash-consistent restore points (preview). Crash consistent backups are OS agnostic, do not require any agent, and quiesce VM I/O for a shorter period compared to application or file-system consistent backups for performance sensitive workloads.

For more information, see [About agentless multi-disk crash-consistent backup for Azure VMs (preview)](backup-azure-vms-agentless-multi-disk-crash-consistent-overview.md).

## Azure Files vaulted backup (preview)

Azure Backup now enables you to perform a vaulted backup of Azure Files to protect data from ransomware attacks or source data loss due to a malicious actor or rogue admin. You can define the schedule and retention of backups by using a backup policy. Azure Backup creates and manages the recovery points as per the schedule and retention defined in the backup policy.

By using vaulted backups, Azure Backup copies and stores data in the Recovery Services vault. This creates an offsite copy of data that you can retain for up to *99 years*. If any data loss occurs on the source account, you can trigger a restore operation to an alternate account and access your data. Additionally, you can use Backup center to manage the vaulted backups at scale and monitor the backup operations by using the rich *Alerting* and *Reporting* capabilities of Azure Backup.

If you're currently using snapshot-based backups, we recommend that you try vaulted backups (preview) for complete protection from different data loss scenarios.

>[!Note]
>Switching to vaulted backups (preview) doesn't lead to loss of the existing snapshots, and they're retained as per the expiry date set in the current backup policy. All future backups will be transferred to the vault as per the schedule and retention set in the modified policy.

For more information, see [Azure Files backup overview](azure-file-share-backup-overview.md?tabs=vault-standard).

## Support for long-term Retention for Azure Database for MySQL - Flexible Server (preview)

[!INCLUDE [Azure Database for MySQL - Flexible Server backup advisory](../../includes/backup-mysql-flexible-server-advisory.md)]

Azure Backup and Azure Database Services provide a new backup solution for the MySQL - Flexible Servers that support retaining backups for up to **10 years**. This feature provides you with access to:

- Comprehensive data protection for different levels of data loss due to  accidental deletions or ransomware attacks.
- Customer controlled scheduled and on-demand backups.
- Isolated backups stored in a separate security and fault domain.
- Long-term retention of backups.
- Centralized monitoring of all backup operations and jobs.

Azure Backup and Azure Database services together help you build an enterprise-class backup solution for Azure MySQL - Flexible Server. You can meet your data protection and compliance needs with a customer-controlled backup policy that enables retention of backups for up to 10 years. This feature allows you to back up the entire MySQL - Flexible Server to long-term Azure Backup vault storage. You  can also restore the backups to your storage account and use the native MySQL tools to re-create the MySQL Server. Currently, you can use the Azure portal to perform the MySQL - Flexible Server database protection operations.

For more information, see [About Azure Database for MySQL - Flexible Server retention for long term (preview)](backup-azure-mysql-flexible-server-about.md).

## Cross Region Restore support for PostgreSQL by using Azure Backup is now generally available

Azure Backup allows you to replicate your backups to an additional Azure paired region by using Geo-redundant Storage (GRS) to protect your backups from regional outages. When you enable the backups with GRS, the backups in the secondary region become accessible only when Microsoft declares an outage in the primary region. However, Cross Region Restore enables you to access and perform restores from the secondary region recovery points even when no outage occurs in the primary region; thus, enables you to perform drills to assess regional resiliency.

For more information, see [Cross Region Restore support for PostgreSQL using Azure Backup](backup-vault-overview.md#cross-region-restore-support-for-postgresql-using-azure-backup).

## Next steps

- [Azure Backup guidance and best practices](guidance-best-practices.md)
- [Archived release notes](backup-release-notes-archived.md)
