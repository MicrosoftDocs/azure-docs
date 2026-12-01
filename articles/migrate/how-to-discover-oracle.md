---
title: Discover Oracle databases with Azure Migrate (preview)
description: Learn how to discover on-premises Oracle databases by using the Azure Migrate appliance or the Azure Migrate collector, and how to set up least-privileged Oracle and operating system accounts.
author: jyothisuri
ms.author: ajaypar
ms.service: azure-migrate
ms.topic: how-to
ms.date: 10/30/2026
ms.custom: engagement-fy27
# Customer intent: As a database or infrastructure admin, I want to discover my on-premises Oracle databases with Azure Migrate, so that I can assess them for migration to Azure.
---

# Discover Oracle databases with Azure Migrate (preview)

This article describes how to discover on-premises Oracle databases by using the Azure Migrate appliance or the Azure Migrate collector. You can assess discovered Oracle databases for Azure and include them in a business case.

> [!IMPORTANT]
> Oracle support in Azure Migrate is currently in preview. For legal terms that apply to Azure features that are in beta, in preview, or otherwise not yet released into general availability, see the [Supplemental Terms of Use for Microsoft Azure Previews](https://azure.microsoft.com/support/legal/preview-supplemental-terms/).

## Choose a discovery method

You can combine methods in one project. For example, use the appliance for VMware for virtualized Oracle servers and the appliance for physical servers for bare-metal Oracle servers.

| | Appliance for VMware | Appliance for physical servers | Azure Migrate collector |
| --- | --- | --- | --- |
| **Best for** | Oracle on VMware VMs | Oracle on bare-metal servers, other hypervisors, or other clouds | A quick snapshot, or sites where outbound connectivity to Azure is hard to approve |
| **How it runs** | VM deployed from an OVA template in vCenter Server | PowerShell installer on Windows Server | PowerShell installer on Windows Server |
| **Discovery mode** | Continuous | Continuous | One-time snapshot |
| **Azure connectivity** | Required from the appliance | Required from the appliance | Not required during collection. You upload a ZIP file afterward. |
| **Dependency analysis** | Yes | Yes | Yes |
| **Leads to migration** | Yes | Yes, with a replication appliance | No. Assessment and business case only. |

For more information, see [Discovery methods in Azure Migrate](discovery-methods-modes.md).

## Prerequisites

| Item | Needed for |
| --- | --- |
| An Azure account with the Azure Migrate built-in roles on the subscription or resource group. See [Prepare Azure accounts](prepare-azure-accounts.md). | All methods |
| An Azure Migrate project. See [Create a project](create-manage-projects.md). If you use the collector, create a new project, because collector data can be imported only into a newly created project. | All methods |
| A read-only Oracle database account on each database in scope. See [Create a least-privileged Oracle account](#create-a-least-privileged-oracle-account). | All methods |
| Operating system credentials for the servers that host Oracle. See [Prepare operating system accounts](#prepare-operating-system-accounts). | All methods |
| A vCenter Server read-only account with **Guest operations** privileges. | Appliance for VMware, collector for VMware |
| A server or VM to host the appliance or collector. | All methods |
| Outbound access to the [Azure Migrate URLs](migrate-appliance.md#public-cloud-urls), directly or through an HTTP proxy. | Appliance |
| Network access from the appliance or collector to vCenter Server, ESXi hosts, Oracle hosts, and Oracle listeners. See [Port requirements](#port-requirements). | All methods |

## Create a least-privileged Oracle account

Every discovery method uses the same database account. Create a dedicated, read-only user on each database, or a common user in each container database (CDB). Using the same user name everywhere simplifies credential management.

Run the following SQL commands as a database administrator:

```sql
-- For multitenant databases, create a common user (C##) in the CDB root.
CREATE USER azmigrate_ro IDENTIFIED BY "<strong-password>";
GRANT CREATE SESSION TO azmigrate_ro;
GRANT SELECT_CATALOG_ROLE TO azmigrate_ro;
GRANT SELECT ANY DICTIONARY TO azmigrate_ro;

-- Multitenant only: let the common user see all pluggable databases (PDBs).
-- ALTER USER C##azmigrate_ro SET CONTAINER_DATA=ALL CONTAINER=CURRENT;
```

- The account can't read, change, or delete application data.
- Don't grant `SYSDBA` or the `DBA` role to the discovery account.
- Ensure the account's password uses a password verifier that the appliance's Oracle client supports.

> [!NOTE]
> Performance data held in the Automatic Workload Repository (`DBA_HIST_*` views) is part of the Oracle Diagnostics Pack. Check with your Oracle licensing team that the Diagnostics Pack is licensed on the databases in scope.

## Prepare operating system accounts

The appliance or collector signs in to each Oracle host to find the Oracle instances that run there.

**Linux**

- Use a dedicated account with `sudo` rights for the discovery commands, configured with `NOPASSWD` and with `requiretty` turned off. The root account also works, but isn't required.
- Password and SSH key authentication are both supported. SSH keys must be in OpenSSH format (RSA, DSA, ECDSA, or ed25519) and must not have a passphrase. Keys generated by PuTTY aren't supported.
- Give the account read access to the Oracle Net configuration files, such as `sqlnet.ora`, so that Azure Migrate can read the TLS configuration.

Here's a sample `/etc/sudoers` entry for a least-privileged account:

```
AzMigrateLeastprivuser ALL=(ALL) NOPASSWD: /usr/sbin/dmidecode, /usr/sbin/fdisk -l, /usr/sbin/fdisk -l *, /usr/bin/ls -l /proc/*/exe, /usr/bin/netstat -atnp, /usr/sbin/lvdisplay ""
Defaults:AzMigrateLeastprivuser !requiretty
```

**Windows**

- Use a domain account for domain-joined servers, or a local account otherwise.
- A least-privileged account must belong to the **Remote Management Users**, **Performance Monitor Users**, and **Performance Log Users** groups.
- Enter domain credentials in `DOMAIN\username` format. User principal name (UPN) format isn't supported.

For more information, see [Set up least-privileged accounts](best-practices-least-privileged-account.md).

## Port requirements

| From | To | Port |
| --- | --- | --- |
| Appliance or collector | vCenter Server and ESXi hosts | TCP 443 |
| Appliance or collector | Linux Oracle hosts (physical discovery) | TCP 22 (SSH) |
| Appliance or collector | Windows Oracle hosts (physical discovery) | TCP 5986 (WinRM HTTPS) or 5985 (WinRM HTTP) |
| Appliance or collector | Oracle listeners | TCP 1521, or your custom listener port |
| Appliance | Azure Migrate URLs | TCP 443 |

On VMware, the appliance and collector read guest information through VMware Tools, so they don't need direct network access to each VM for software inventory. They do need direct access to the Oracle listeners to collect database data.

## Discover Oracle on VMware by using the appliance

1. Set up the appliance for VMware. Follow [Tutorial: Discover servers running in a VMware environment](tutorial-discover-vmware.md) to:
    1. Create a vCenter Server account. On vCenter Server 7.x and later, clone the **Read-only** role, add the **Guest operations** privileges, and assign the role under **Global Permissions** with **Propagate to children**.
    1. Generate a project key and deploy the appliance from the OVA template. The appliance VM needs 8 vCPUs, 32 GB of RAM, and about 80 GB of disk.
    1. Register the appliance with your project.
1. In the appliance configuration manager, add credentials:
    1. **vCenter Server**: The IP address or FQDN, port 443, and the vCenter Server account.
    1. **Server credentials**: The Linux and Windows accounts from [Prepare operating system accounts](#prepare-operating-system-accounts).
    1. **Oracle database credentials**: The database account from [Create a least-privileged Oracle account](#create-a-least-privileged-oracle-account).
1. Make sure **software inventory and agentless dependency analysis** is turned on. Oracle discovery depends on software inventory.
1. Select **Start discovery**.

The Oracle VMs need VMware Tools 10.2.1 or later. Server inventory appears in about 15 minutes. Oracle instances appear after software inventory finishes.

<!-- TODO(PM): capture screenshot of the Oracle database credentials section in the appliance configuration manager. -->
## Discover Oracle on physical servers by using the appliance

1. Set up the appliance for physical servers. Follow [Tutorial: Discover physical servers](tutorial-discover-physical.md) to:
    1. Generate a project key and select **Physical or other (AWS, GCP, Xen, etc.)**.
    1. Download the installer, verify its SHA256 hash, and run `AzureMigrateInstaller.ps1` as administrator on a dedicated Windows Server 2022 or 2025 machine with 8 vCPUs, 32 GB of RAM, and about 80 GB of disk.
    1. Register the appliance with your project.
1. In the appliance configuration manager, add credentials:
    1. **Server credentials**: Add each account as **Windows Server**, **Linux Server (password-based)**, or **Linux Server (SSH key-based)**.
    1. **Oracle database credentials**: The database account from [Create a least-privileged Oracle account](#create-a-least-privileged-oracle-account).
1. Add the Oracle hosts by IP address or FQDN by using **Add single item**, **Add multiple items**, or **Import CSV**, and map each server to a credential.
1. Check the validation status of each server, fix any failures, and select **Revalidate**.
1. Make sure **software inventory** is turned on, and select **Start discovery**.

An appliance can discover up to 1,000 servers. For larger estates, add more appliances to the same project.

## Discover Oracle by using the Azure Migrate collector

Use the collector for a one-time snapshot, or when outbound connectivity from your datacenter is hard to approve. The collector scans locally and saves the results to a ZIP file that you upload to Azure Migrate. A single collector can discover both VMware and physical servers.

1. Prepare a Windows Server 2019, 2022, or 2025 machine with the IIS role, 8 vCPUs, 16 GB of RAM, and about 80 GB of disk.
1. In your new project, select **Discover** > **Using collector** > **Download**. Verify the ZIP file's SHA256 hash, extract it, and run `AzureMigratecollector.ps1` as administrator.
1. In the collector configuration manager, add sources and credentials:
    - **VMware**: Add the vCenter Server credential and each vCenter Server, and then add the Windows and Linux guest credentials. A collector supports up to 10 vCenter Servers. vCenter Server performance statistics must be at **Level 1** or higher. If they're turned off, turn them on and wait 24 hours before you collect.
    - **Physical servers**: Switch the fabric type to **Physical**, add credentials, and add the servers by IP address or FQDN.
    - **Oracle**: Add the database account from [Create a least-privileged Oracle account](#create-a-least-privileged-oracle-account).
1. Select **Start Data Collection**. Collection usually takes 2 to 4 hours, depending on the size of the estate.
1. Review the summary. Download the CSV file for per-server errors, fix the issues, and turn on **Incremental data** to retry only the servers that failed.
1. Select **Export**. The ZIP file is saved to `C:\ProgramData\Microsoft Azure\OfflineData\`.
1. In the project, select **Start discovery using collector**, browse to the ZIP file, and select **Import**. Import can take up to 30 minutes. Wait about 45 minutes after a successful import before you create an assessment.

For more information, see [Discover servers by using the Azure Migrate collector](how-to-discover-using-collector.md).

> [!NOTE]
> Because the collector takes a one-time snapshot, it collects less performance history than the appliance. Assessments based on collector data might be sized from the host server's configuration. For more accurate sizing, use the appliance and let it run for longer.

## Verify Oracle discovery

1. In the Azure portal, open your project and go to **All inventory**.
1. Confirm that the Oracle hosts are listed.
1. Open the software inventory of an Oracle host and check that Oracle is detected.
1. Open the **Database** view and check that the Oracle instances and databases are listed with their metadata.
1. For appliance discovery, review the credential validation status in the configuration manager and revalidate any failures. For the collector, review the collection summary CSV file.

We recommend that you let the appliance run for at least 7 days, and ideally 30, before you create an assessment, so that performance data captures real peaks.

## Troubleshoot Oracle discovery

| Error | Possible cause | Recommended action |
| --- | --- | --- |
| The appliance couldn't connect to this Oracle instance. | The host name, listener port, or service name might be wrong, the listener might be down, or a firewall might be blocking the connection. | Check the host name, port, and service name or SID. Test connectivity to the listener port from the appliance. Ask your database administrator to check that the listener and database are running. |
| The connection to this Oracle instance timed out. | The listener didn't respond in time. The server might be unreachable or overloaded, or the database might be at its session limit. | Test connectivity to the listener port, and ask your database administrator to check the listener log and session limits. |
| Azure Migrate couldn't sign in to this Oracle instance. | The user name or password might be wrong or changed, or the account might not be allowed to connect to this service. | Verify the discovery account and password, and update the credentials on the appliance. Avoid repeated retries, which can lock the account. |
| The Oracle discovery account is locked or its password has expired. | The account was locked after failed sign-ins, or its password expired. | Unlock the account or reset its password, and update the credentials on the appliance and in any other tools that use the account. |
| No credentials are configured for discovering this Oracle instance. | Discovery ran without Oracle database credentials for this server. | Add and validate Oracle database credentials in the appliance configuration manager. |
| The discovery account can't read some data dictionary views. | The account doesn't have `SELECT` permission on one or more views that discovery needs. | Grant the permissions in [Create a least-privileged Oracle account](#create-a-least-privileged-oracle-account). Don't grant `SYSDBA` or `DBA` as a workaround. For container databases, make sure the account can access all PDBs. |
| The appliance couldn't connect because the version or authentication protocol isn't supported. | The Oracle version, or its password verifier and logon protocol settings, aren't compatible with the appliance's Oracle client. | Check that the Oracle version is supported, update the appliance, and make sure the account's password uses a supported verifier. |
| Azure Migrate couldn't read the TLS configuration of this Oracle instance. | The operating system account couldn't read the Oracle Net configuration files, or they're in a nonstandard location. | Give the account read access to the Oracle Net configuration files. |
| Azure Migrate couldn't collect CPU, memory, or storage details for the server. | The appliance couldn't run guest operations on the server, usually because of connectivity or credential issues. | Check the server's guest credentials and that the appliance can reach the server. |

After you fix an issue, wait for the next discovery cycle and check that the error clears. If it persists, contact Microsoft Support. For general discovery issues, see [Troubleshoot discovery](troubleshoot-discovery.md).

## Next steps

- [Assess Oracle databases](tutorial-assess-oracle.md)
- [Oracle migration with Azure Migrate](concepts-oracle-migration.md)
- [Common questions about Oracle in Azure Migrate](common-questions-oracle.md)
