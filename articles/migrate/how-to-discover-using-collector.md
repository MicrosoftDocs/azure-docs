---
title: Discovery using Azure Catalyst Collector
description: Learn how to use Azure Catalyst Collector to discover VMware servers and workloads, upload inventory and performance data to Azure Catalyst, and generate business case and assessment reports.
author: molishv
ms.author: molir
ms.manager: ronai
ms.service: azure-migrate
ms.topic: how-to
ms.reviewer: v-gajeronika
ms.date: 12/28/2026
ai-usage: ai-assisted
ms.custom: engagement-fy26
ms.update-cycle: 1095-days
# Customer intent: As an IT professional, I want to use Azure Catalyst Collector to discover my IT estate and generate assessment and business case reports, so that I can plan migration and modernization effectively.
---

# Discover servers and workloads by using Azure Catalyst Collector

This article explains how to use Azure Catalyst Collector to quickly discover servers and workloads across your IT estate without direct Azure connectivity. You can deploy the collector on a Windows Server to scan VMware environments and physical or virtual servers. Use the collected inventory data to generate business case and performance-based assessment reports that support lift-and-shift migration and modernization of your IT estate.

Azure Catalyst Collector can discover your VMware estate or individual Windows and Linux servers running on any hypervisor or public cloud. You can collect server configurations, performance metrics, installed software, SQL Server and PostgreSQL database instances, and web apps (.NET on IIS and Java on Tomcat). With no Azure connectivity required, you can scan the estate locally and upload data securely, saving time and avoiding complex networking or access approval requirements.

## Collect data from VMware estate

> [!NOTE]
> To use agentless continuous discovery by using an appliance, see [Discover servers in VMware environment](tutorial-discover-vmware.md).

### Prerequisites

Before you set up the collector, [create a new Azure Catalyst project](quickstart-create-project.md). If you plan to collect data from an Azure VMware Solution (AVS) private cloud, ensure that the machine where you install the collector has network line-of-sight to the AVS vCenter.

| Requirement | Details |
|---|---|
| Operating System | A server running Windows Server 2019, 2022, or 2025 operating system. Ensure the server has IIS role installed. |
| Compute and storage | A server with 16 GB of RAM, 8 vCPUs, and approximately 80 GB of disk storage. |
| Supported vCenter versions | [!INCLUDE [vmware-discovery-supported-versions](includes/vmware-discovery-supported-versions.md)] |
| Networking - vCenter | Network line of sight from collector to vCenter with inbound access allowed on TCP port 443. <br><br> If the server running vCenter server listens on a different port, you can modify the port when you provide the vCenter server details in the collector configuration manager. |
| Networking – ESXi hosts | Network line of sight from collector to all ESXi hosts with inbound access allowed on TCP port 443. |
| Networking – Windows/Linux | To collect data about installed software, web apps, and database (SQL, MySQL, PostgreSQL) inventory, network line of sight isn't required from collector to guest machines. Collector captures guest data by using the following ports via VMware pipe. <br><br> Windows - WinRM https (5986) or http (5985) <br> Linux - SSH over port 22 |
| SQL | For deeper discovery of SQL readiness data, network line of sight is required from collector to SQL instances. Collector collects SQL metadata by using a TCP connection to SQL instances over a custom port. |
| vCenter statistical level | Verify Performance Statistics Level in vCenter is set to Level 1 or above: <br> Level 1: CPU and memory metrics only. (recommended) <br> Level 2: CPU, memory, disk, and network metrics. <br> <br> If the level is disabled, no historical data is collected. Change it to level 1 or above and wait for 24 hours before starting data collection by using collector. |

### Prepare vCenter, guest and database accounts 

| Account | Permissions | Purpose |
|---|---|---|
| vCenter account | Read-only and guest operations | To collect server configurations and performance data of VMware machines. |
| Windows | Domain account or administrator* account | To collect installed software, SQL and PostgreSQL database instance, and web apps data. |
| Linux | Root account* | To collect installed software, SQL and PostgreSQL database instance, and web apps data. |
| Domain | Domain account with SQL permissions | To collect SQL readiness data. |

> [!NOTE]
> You can set up custom least privileged Windows, Linux, and SQL accounts. For more information, see [Least privileged accounts](best-practices-least-privileged-account.md). 

<a name="download-the-azure-migrate-collector"></a>

### Download the Azure Catalyst Collector

1.	In the Azure Catalyst project, select **Discover** > **Using Collector** and then select **Download**.  
2.	Alternatively, download the Azure Catalyst Collector installer script from: [here](https://aka.ms/Migrate/DownloadCollector). 
3.	Extract the installer ZIP file to a folder on the server that hosts the Azure Catalyst Collector.

### Run the installer script

1. Launch PowerShell with administrative privileges on the host server.
2. Change the directory to the extracted folder.
3. Run the following installer script:
   
   ```pwsh
   .\AzureMigratecollector.ps1
   ```
4. For the first installation, select **fresh (f)**.
5. To upgrade the collector to a newer version, select **update (u)**.  
6. The installer script performs the following actions:
   - Installs agents and web applications.
   - Enables Windows features: Windows Activation Service, Web-Server, Web-Mgmt-Service.
   - Updates a registry key (HKLM) with persistent setting details for Azure Catalyst.
   - Creates the following files:
     - Config: `%ProgramData%\Microsoft Azure\Config`
     - Logs: `%ProgramData%\Microsoft Azure\OfflineData`

7.  After successful execution, the installer script automatically launches the appliance configuration manager and creates a desktop shortcut.

### Verify security

To verify that the downloaded collector installer ZIP file is secure, check its hash value:

1. On the server where you downloaded the file, open a Command Prompt window by using the **Run as administrator** option.
1. Run this command to create the hash for the ZIP file:

   ```
   C:\>CertUtil -HashFile <file_location> SHA256
   ```

   For example:

   ```
   C:\>CertUtil -HashFile C:\Users\Administrator\Desktop\AzureMigratecollector.zip SHA256
   ```

1. Verify the latest collector version and hash value:

   | Algorithm | Version | Download | SHA256 |
   | --- | --- | --- | --- |
   | Collector zip file (936 MB) | 20261112.1 | [Latest version](https://aka.ms/Migrate/DownloadCollector) | 5DBE4AEE6B308979E33B4FEEC37DE14477F511F0D582C21D281A81D69281EBA0 |

### Provide vCenter credentials

1.	Select **Add credentials**, and then enter a name for the credentials.
Provide the username and password for the vCenter Server account that the collector uses to discover servers.
2. To add multiple credentials, select **Add more** to save the current credentials and add more.
You can add multiple credentials to discover servers across multiple vCenter servers by using a single collector.
3. Provide **vCenter server details**, select **Add discovery source**, and then enter the IP address or FQDN of the vCenter Server.
Use the default port (**443**) for discovery or specify a custom port. Select the credential name to map to the vCenter server, and then select **Save**.
4. Select **Add more** to save the details and add more vCenter servers.
You can add up to 10 vCenter servers per collector.

### Provide guest and database credentials

1.	Provide Windows and Linux guest accounts to collect data about installed software, database instances, and web apps. Provide SQL credentials (Windows or SQL server authentication) to collect SQL suitability data.
2.	Test the guest credentials against a few target servers to verify if they're valid.
3.	Enable the checkbox to validate credentials. 
4.	Select the vCenter and select up to five virtual machines from the drop-down.
5.	Select **Validate**.   
6.	If the credentials aren't valid, fix the errors by following the recommended step before triggering data collection. 
7.	If the credentials are successfully validated, guest discovery of installed software and inventory of database instances on the machines is successful.
> [!NOTE]
> - For the collection of data about installed software, web apps, and for identifying SQL/PostgreSQL server instances, the collector doesn't need network line of sight to guest machines. The guest data collection is done via the ESXi hosts using the installed VMware tools. However, for collecting readiness data directly from database instances, the collector must have network line of sight to the target SQL server instances.
> - Identifying server dependencies and in-depth discovery of MySQL and PostgreSQL instances isn't supported in this version of Collector.

## Collect data from physical servers

You can use the same Azure Catalyst Collector to discover both VMware machines and physical servers that’s hypervisor agnostic. To collect data about physical servers, switch the fabric type to physical.

To discover physical servers by using an appliance-based approach, see [Discover physical servers](tutorial-discover-physical.md).

### Provide credentials for Windows and Linux servers

1. Provide credentials to discover Windows and Linux physical or virtual servers, and then select **Add credentials**.
2. For a Windows server:
    - Select the source type as **Windows Server**.
    - Enter a friendly name for the credentials.
    - Sign in by using your credentials.
    - Select **Save**.
3. For Linus server:
    - If you use password-based authentication. Select the source type as Linux Server (Password-based).
    - Enter a friendly name for the credentials.
    - Sign in by using your credentials.
    - Select **Save**.
    - If you use SSH key-based authentication, select the source type as Linux Server (SSH key-based).
    - Enter a friendly name for the credentials.
    - Sign in by using your credentials.
    - Browse and select the SSH private key file.
    - Select **Save**.

> [!NOTE]
> - Azure Catalyst supports SSH private keys created by using the ssh-keygen command with RSA, DSA, ECDSA, and ed25519 algorithms.
> - It doesn't support SSH keys with a passphrase. Use a key without a passphrase.
> - It doesn't support SSH private key files created by using PuTTY.
> - It supports SSH private key files in OpenSSH format.
> - To add multiple credentials at once, select **Add more** to save and enter more credentials.

### Provide Windows and Linux server details

1. Provide physical or virtual server details by adding discovery sources using **Add single item**, **Add multiple items**, or **Import CSV** (default). Enter the server IP address or FQDN along with a friendly name for the credentials used to connect.
1. For **Add single item**, select the OS type, enter the server IP address or FQDN, provide a friendly credential name, and select **Save**. For **Add multiple items**, enter multiple server records at once, specify the credential name, verify the records, and then save.
1. For **Import CSV**, download the CSV template, fill in the server IP address or FQDN and credential friendly name, import the file into the appliance, verify the records, and select **Save**.
1. The collector communicates with Windows servers using WinRM port 5986 (HTTPS) and Linux servers by using port 22 (TCP). If HTTPS prerequisites aren't configured on Hyper‑V servers, it automatically switches to WinRM port 5985 (HTTP). 
1. When you save, the collector validates connectivity to each server and shows the validation status in the table. If validation fails, select **Validation failed** to review the error, fix the issue, and validate again. You can revalidate connectivity at any time before starting data collection or remove servers by selecting **Delete**.
1. Before starting data collection, you can optionally turn off the workload discovery slider for the added servers. You can change this setting at any time. 
1. Add additional credentials (Windows domain, Windows non‑domain, or SQL authentication) to discover SQL Server instances and databases. The appliance automatically maps these credentials to SQL servers. 
1. Provide domain credentials in Down‑Level format (domain\username). UPN format isn't supported. Domain credentials are authenticated against Active Directory to prevent account lockouts. 
1. The credentials table shows the domain credential validation status. If validation fails, select the failed status to view details, fix the issue, and select **Revalidate credentials**.

### Add container credentials

Choose the discovery method for your container orchestrator. Grant read-only access where possible. Missing optional permissions can reduce inventory detail.

#### Choose a discovery method

| Discovery method | Credentials and prerequisites |
|---|---|
| **Direct kubeconfig discovery** | An uploaded kubeconfig with supported embedded credentials. The Collector running `kubectl` must reach the API server endpoint specified in that kubeconfig over HTTPS. |
| **Linux guest discovery** | Linux guest credentials. For Kubernetes and OpenShift API discovery, the guest needs `kubectl` or `oc`, a usable kubeconfig, and connectivity to the API server endpoint specified in that guest's kubeconfig. Runtime access supports Docker Swarm and standalone discovery. Guest-based Tanzu/TKG discovery follows the standalone workflow, not TKG workload-cluster inventory discovery. |
| **vCenter-assisted TKG discovery** | Separate access to vCenter, the Supervisor, and the target TKG workload cluster. Use this workflow or direct kubeconfig discovery for TKG cluster inventory. |

#### Add kubeconfig credentials for direct discovery

1. Under **Manage Credentials** in **Config Manager**, go to **Step 1: Provide infra credentials**.
1. Select **Add credentials**.
1. Set **Source type** to **Kubernetes Cluster**.
1. Enter a **Friendly name** for the credentials.
1. Under **Kubeconfig file**, select **Browse** and choose the kubeconfig YAML file.
1. Select **Save**, or select **Add more** to add another credential.

Install `kubectl` on the Collector machine and ensure it's available on the default system `PATH` used by the discovery process. Discovery checks for a bundled executable before falling back to `PATH`.

The uploaded kubeconfig must specify an API server endpoint that the Collector can reach over HTTPS. Direct discovery requires supported embedded credentials: an inline token or an embedded client certificate and key.

Direct discovery doesn't support kubeconfigs that depend on:

- `exec` authentication plugins.
- `auth-provider` authentication plugins.
- `cmd-path` or `cmd-args` command-based authentication settings.

Kubeconfigs for AKS with Microsoft Entra ID, EKS, GKE, and OpenShift SSO can depend on these authentication mechanisms. Such kubeconfigs aren't supported for direct discovery in that form.

> [!NOTE]
> The save-time validation checks node access only. Confirm that the discovery identity can also list workloads and run `kubectl cluster-info`. Successful credential validation doesn't confirm access to every resource needed for inventory collection.

#### Add Linux guest credentials

1. Under **Manage Credentials** in **Config Manager**, go to **Step 3: Provide server credentials to perform guest discovery of installed software, file shares, dependencies and workloads.**
1. Select **Add credentials**.
1. Set **Credentials type** to **Container cluster or Standalone Container (Password based)**.
1. Enter a **Friendly name**, **Username**, and **Password**.
1. Select **Save**, or select **Add more** to add another credential.

For Kubernetes and OpenShift cluster API discovery, make `kubectl`, or `oc` for OpenShift, and a usable kubeconfig available on the Linux guest. Ensure that the guest can reach the API server endpoint specified in that kubeconfig.

Kubernetes API discovery through a guest uses **the kubeconfig on that guest**, not a kubeconfig separately uploaded for direct discovery.

> [!NOTE]
> In Tanzu/TKG environments, the current Linux guest discovery workflow treats discovery as standalone discovery. It doesn't collect TKG workload-cluster inventory. For TKG cluster inventory, use direct kubeconfig discovery or the vCenter/Supervisor workflow.

Local container-runtime discovery might also require access to the Docker, containerd, or CRI-O socket. Use root or non-interactive `sudo` only where required for protected files or runtime access.

#### Kubernetes, OpenShift, and TKG permissions

##### Direct kubeconfig discovery

The discovery identity needs the following Kubernetes API permissions.

| Permission level | Kubernetes and TKG | OpenShift |
|---|---|---|
| **Required for core discovery** | List nodes, namespaces, deployments, statefulsets, daemonsets, jobs, and cronjobs across the cluster. Read API discovery and version endpoints. List services in `kube-system`, as used by `kubectl cluster-info`. | The same workload, node, API discovery/version, and `kube-system` service permissions. For project inventory, allow `list` access to `projects.project.openshift.io`. Verify access with `oc get projects` or `kubectl get projects`. |
| **Recommended for fuller inventory** | List pods, services, ingresses, network policies, storage classes, persistent volumes and claims, custom resource definitions, autoscalers, disruption budgets, CSI drivers, admission webhooks, and Gateway API routes, where available. | The same permissions, plus list deployment configs, routes, build configs, cluster operators, and security context constraints. Read cluster version and infrastructure objects. |
| **Optional** | Read the `kube-system` namespace, the `kubeadm-config` ConfigMap in `kube-system`, and `/metrics`. For performance data, list pods, ReplicaSets, and `metrics.k8s.io` nodes and pods; the Metrics API must be available. **TKG only:** list `clusterclasses.cluster.x-k8s.io` and `packageinstalls.packaging.carvel.dev` across namespaces, where available. | The same shared reads, without the TKG-only permissions. |

Use a cluster-wide read-only role for inventory collection across all namespaces. Don't grant `cluster-admin` for discovery.

> [!NOTE]
> Secret access isn't required for core discovery and shouldn't be granted by default. If explicitly approved, it enables Helm and Secret-type metadata collection. Kubernetes returns Secret data with the object, so this permission can expose sensitive values—not just metadata.

##### Linux guest discovery permissions

These permissions apply to Kubernetes and OpenShift API discovery through a Linux guest. They don't describe TKG workload-cluster inventory discovery.

For detailed cluster enrichment, grant `get` access to the `kube-system` namespace.

Other Kubernetes API reads, such as listing nodes and workloads, are best-effort. If access is denied, the corresponding inventory details might be missing.

For OpenShift, optionally grant permission to:

- Read `networks.config.openshift.io/cluster`.
- List `apirequestcounts.apiserver.openshift.io`.

> [!NOTE]
> Linux guest login, Kubernetes API permissions, and container-runtime access are separate permission layers. Logging in to the guest doesn't grant Kubernetes API access; that access depends on the identity in the guest's kubeconfig and its Kubernetes RBAC permissions. Corresponding API inventory details might be incomplete or unavailable if requests are denied or the API server is unreachable.

#### TKG: vCenter and Supervisor access

The vCenter-assisted TKG workflow has three separate permission layers.

| Permission layer | Required access and considerations |
|---|---|
| **vCenter** | Use the documented read-only discovery account. Broadcom specifies `System.Read` for listing Supervisor-enabled clusters and reading their cluster details. Scope access to the target vCenter clusters. |
| **Supervisor** | The account must sign in, list workload clusters across namespaces, and get each target `<cluster>-kubeconfig` Secret in its vSphere Namespace. Validate these operations against the Supervisor APIs. |
| **Workload cluster** | The generated kubeconfig is administrative and must be protected accordingly. Alternatively, supply a separately provisioned read-only workload-cluster kubeconfig for container discovery. |

> [!NOTE]
> The minimum built-in vSphere Namespace role required for the Supervisor operations isn't confirmed. Don't assume that **Namespaces View**, **Namespaces Query Operator**, or **Namespaces Edit** is sufficient based on the role name alone.

Broadcom documents that **Can Edit** can grant `cluster-admin` on TKG clusters in that namespace. This access is broader than discovery requires. Don't grant Edit or Owner solely for discovery without validating the required Supervisor access on the supported vSphere versions.

#### Docker Swarm and standalone containers

Use Linux guest discovery and provide access to the relevant container runtime. Linux login alone might not provide runtime access. Depending on the runtime and host configuration, discovery might require root, non-interactive `sudo`, or access to the runtime socket.

For Docker Swarm:

- Include at least one reachable **manager** for cluster-wide node, service, and stack inventory.
- A worker alone provides only local data.
- The discovery account must be able to run Docker commands through root, non-interactive `sudo`, or Docker socket access, commonly through the `docker` group.
- No kubeconfig or Swarm-specific vCenter role is needed.

For standalone container instances:

- Provide Linux guest credentials for the machine hosting the containers.
- Provide access to the local container runtime where required.
- No container cluster orchestration layer is required.

> [!NOTE]
> Docker socket access on a rootful host is effectively root access. Treat it as privileged access and grant it only to an approved discovery identity.

### Start data collection

> [!IMPORTANT]
> Ensure you're using the latest version of Collector before you start data collection.

1. After adding all credentials, select **Start Data Collection**.
2. After validating vCenter credentials, if you skip adding any guest or DB credentials, **Start Data Collection** is disabled. To proceed, disable the **Guest discovery** toggle.
3. After starting data collection, it might take 2–4 hours depending on environment scale and number of credentials.
4. Track progress in the collection progress bar.
5. After completion, a summary of data collection is displayed.

### Review collected data

1. Review the summary to understand the status and proportion of machines or workloads that failed.
2. Download the CSV file to review detailed error messages per server.
3. Diagnose errors by fixing network access issues, modifying user privileges, or adding new credentials.
4. After resolving issues, select **Start Data Collection** to run again.

### Collect incremental data

1. After addressing the issues, turn on **Incremental data** to collect data only on workloads where previous attempts failed.
2. When enabled, the process skips VMware configuration and performance data collection. It attempts software inventory, databases, and web apps collections on previously failed workloads.
3. If disabled, full data collection runs.

### Export collected data

1. After successful data collection, export the collected data by generating a ZIP file.
2. Select **Export**. A ZIP file is created at: `C:\ProgramData\Microsoft Azure\OfflineData\Azure-Migrate-Discovery-YYYY-MM-DD-HH-MM-SS.zip`.

<a name="upload-the-collected-data-to-an-azure-migrate-project"></a>

## Upload the collected data to an Azure Catalyst project

1.	[Create a new Azure Catalyst project](quickstart-create-project.md) as Inventory Import from collector is supported only for newly created projects. 
2.	After creating the project, select **Start discovery using collector**.

### Import the ZIP file generated using collector

1.	Select Browse and select the ZIP file exported from your collector.
2.	After you select the right file, select **Import**.
3.	You can see the import status as it proceeds. 

> [!NOTE]
> Discovery can take up to 30 minutes. 

### Create business cases and assessments

1. After the upload is successful, create business cases and assessments.
2. After a successful upload, wait 45 minutes before you create a business case or assessment to ensure all discovery data is updated.

### Import more inventory

1.	To discover more inventory with the Azure Catalyst Collector after your initial import, follow these steps to add the new data to your Azure Catalyst project:
2.	Go to **All inventory** view. You can see your existing discovery data.
3.	Select **Discover** > **Using collector** and go to import page.
4.	Select **Azure Catalyst Collector (ZIP)** in the file type dropdown.
5.	Select **Browse** and select the **ZIP** file exported from your collector.
6.	After you select the right file, select **Import** to ingest the file. 

> [!NOTE]
> You can import multiple ZIP files of different hypervisor types (VMware, physical) to the same project. 

<a name="upgrade-the-collector-to-an-azure-migrate-appliance"></a>

## Upgrade the collector to an Azure Catalyst appliance

After you finish planning your migration by using collector discovery, you can upgrade the collector to an Azure Catalyst appliance to execute migrations in the same project. After the upgrade, you can use your existing assessment reports and wave plans to execute migrations.

You can set up the appliance on the machine that hosts the collector or on a different machine. If you use the same machine, you can reuse the credentials that you added during collector discovery.

### Download the installer and copy the project key

1. In your Azure Catalyst project, go to **Manage** > **Appliances**.
1. For the collector that you want to upgrade, select **Upgrade to appliance**.
1. In the **Upgrade the collector to appliance** pane, copy the **Project key**. You use this key to register the appliance with the same project.
1. Under **Download and run the appliance installer script**, select **Download** to download the ZIP file that contains the PowerShell installer script.
1. Before you set up and register the appliance, review [Set up prerequisites and register the appliance](tutorial-discover-vmware.md#set-up-prerequisites-and-register-the-appliance).

### Set up the appliance on the collector machine

1. Extract the downloaded ZIP file on the machine that hosts the collector.
1. Run the appliance installer script, and select the option to keep the existing server configurations and credentials.
1. Register the appliance by using the project key that you copied.

### Set up the appliance on a different machine

1. Extract the downloaded ZIP file on the new machine, and run the appliance installer script.
1. Register the appliance by using the project key that you copied.
1. Manually add all source server configurations and credentials. Use the same friendly names that you used in the collector.

## Next steps

- Review the [discovered inventory](how-to-review-discovered-inventory.md).
- Generate a [business case](migrate-appliance.md).
- Create an [assessment](tutorial-discover-import.md).
- Compare [discovery approaches](discovery-methods-modes.md).
