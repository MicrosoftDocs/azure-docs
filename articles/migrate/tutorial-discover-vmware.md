---
title: Discover servers running in a VMware environment with Azure Catalyst Discovery and assessment
description: Learn how to discover on-premises servers, applications, and dependencies in a VMware environment by using the Azure Catalyst Discovery and assessment tool.
author: Vikram1988
ms.author: vibansa
ms.manager: abhemraj
ms.reviewer: v-gajeronika
ms.topic: tutorial
ms.update-cycle: 365-days
ms.date: 12/28/2026
ai-usage: ai-assisted
ms.service: azure-migrate
ms.custom: vmware-scenario-422, mvc, subject-rbac-steps, engagement-fy24
# Customer intent: "As a VMware administrator, I want to utilize the discovery and assessment tool to identify on-premises servers and their dependencies in my VMware environment, so that I can facilitate a seamless migration to the cloud."
---

# Tutorial: Discover servers running in a VMware environment with Azure Catalyst

As part of your migration journey to Azure, you discover your on-premises or Azure VMware Solution (AVS) inventory and workloads.

This tutorial shows you how to discover the servers that are running in your on-premises or AVS environments by using the **Azure Catalyst: Discovery and assessment** tool, a lightweight Azure Catalyst appliance. You deploy the appliance as a server running in your vCenter Server instance, to continuously discover servers and their performance metadata, applications that are running on servers, server dependencies, web apps, and SQL Server instances and databases.

In this tutorial, you learn how to:

> [!div class="checklist"]
> * Set up an Azure account.
> * Prepare the VMware environment for discovery.
> * Create a project.
> * Set up the Azure Catalyst appliance.
> * Start continuous discovery.

If you don't have an Azure subscription, create a [free account](https://azure.microsoft.com/pricing/free-trial/) before you begin.

Watch the following video to learn how to discover on-premises servers running in a VMware environment as part of your migration to Azure. 

> [!VIDEO https://learn-video.azurefd.net/vod/player?id=edbc7f22-2ba1-44cd-a534-465dfd426a14]

> [!NOTE]
> Tutorials show you the quickest path for trying out a scenario. They use default options where possible. This scenario is also applicable for discovery of VM servers from AVS.

## Prerequisites

Before you begin this tutorial, check that you have these prerequisites:

Requirement | Details
--- | ---
**vCenter Server/ESXi host** | You need a server running vCenter Server version [!INCLUDE [vmware-discovery-supported-versions](includes/vmware-discovery-supported-versions.md)].<br /><br /> Servers must be hosted on an ESXi host running version 5.5 or later.<br /><br /> On the vCenter Server, allow inbound connections on TCP port 443 so that the appliance can collect configuration and performance metadata.<br /><br /> The appliance connects to vCenter Server on port 443 by default. If the server running vCenter Server listens on a different port, you can modify the port when you provide the vCenter Server details in the appliance configuration manager.<br /><br /> On the ESXi hosts, ensure that inbound access is allowed on TCP port 443 for discovery of installed applications and for agentless dependency analysis on servers.
**Azure Catalyst appliance** | vCenter Server must have these resources to allocate to a server that hosts the Azure Catalyst appliance:<br /><br /> - 32 GB of RAM, 8 vCPUs, and approximately 80 GB of disk storage.<br /><br /> - An external virtual switch and internet access on the appliance server, directly or via a proxy.
**Servers** | All Windows and Linux OS versions are supported for discovery of configuration and performance metadata. <br /><br /> For application discovery on servers, all Windows and Linux OS versions are supported. Check the [OS versions supported for agentless dependency analysis](migrate-support-matrix-vmware.md) <br /><br /> For discovery of installed applications and for agentless dependency analysis, VMware Tools (version 10.2.1 or later) must be installed and running on servers. Windows servers must have PowerShell version 2.0 or later installed.<br /><br /> For Linux servers, SSH key-based authentication supports discovery of configuration and performance data, installed applications, agentless dependency analysis, and workload discovery. <br /><br > To discover Linux servers using SSH key-based authentication, the appliance needs a direct connection to the target servers. <br /><br /> To discover SQL Server instances and databases, check [supported SQL Server and Windows OS versions and editions](migrate-support-matrix-vmware.md#sql-server-instance-and-database-discovery-requirements) and Windows authentication mechanisms.<br /><br /> To discover ASP.NET web apps running on IIS web server, check [supported Windows OS and IIS versions](migrate-support-matrix-vmware.md).<br /><br />  To discover Java web apps running on Apache Tomcat web server, check [supported Linux OS and Tomcat versions](migrate-support-matrix-vmware.md#web-apps-discovery-requirements). 
**SQL Server access** | To discover SQL Server instances and databases, the Windows account, or SQL Server account [requires these permissions](migrate-support-matrix-vmware.md#sql-server-instance-and-database-discovery-requirements) for each SQL Server instance. You can use the [account provisioning utility](least-privilege-credentials.md) to create custom accounts or use any existing account that is a member of the sysadmin server role for simplicity.
**Supported NSX version** | You need VMware NSX-T version 3.2, 4.0, 4.1, or 4.2 to discover NSX networking constructs.
**NSX Manager permissions** | The NSX Manager account used for discovery must have read-only permissions to access the networking constructs required for discovery.
**Connectivity to NSX Manager** | Ensure that the Azure Catalyst appliance can communicate with the NSX Manager endpoint. The NSX Manager endpoint must be reachable from the appliance.

## Prepare an Azure user account

Refer to [this article](prepare-azure-accounts.md) to prepare Azure accounts.

>[!IMPORTANT]
> Ensure the Azure user account has the required Azure Migrate built-in roles to create projects, register appliances, and access discovery results. To understand the minimum role requirements, see [Azure Migrate built‑in roles](prepare-azure-accounts.md).

## Prepare VMware
You can skip this step if you are discovering VMs from your Azure VMware Solution environment. You should be able to use your [AVS CloudAdmin account](/azure/azure-vmware/architecture-identity#vcenter-server-access-and-identity) to discover and assess servers.

On your on-premises vCenter Server, check that your account has [permissions](migrate-support-matrix-vmware-migration.md#vmware-vsphere-requirements-agentless) to create a VM by using a VMware Open Virtualization Appliance (OVA) virtual machine (VM) installation file. You must have these [permissions](migrate-support-matrix-vmware-migration.md#vmware-vsphere-requirements-agentless) when you deploy the Azure Catalyst appliance as a VMware VM by using an OVA file.

Azure Catalyst must have a vCenter Server read-only account to discover and assess servers running in your VMware environment. If you also want to run discovery of installed applications and agentless dependency analysis, the account must have [permissions](migrate-support-matrix-vmware-migration.md#vmware-vsphere-requirements-agentless) enabled in VMware for VM guest operations.

### Create an account to access vCenter Server

In VMware vSphere Web Client, set up a read-only account to use for vCenter Server:

1. From an account that has admin privileges, in vSphere Web Client, on the **Home** menu, select **Administration**.
1. Under **Single Sign-On**, select **Users and Groups**.
1. In **Users**, select **New User**.
1. Enter the account details, and then select **OK**.
1. In the menu under **Administration**, under **Access Control**, select **Global Permissions**.
1. Select the user account, and then select **Read-only** to assign the role to the account. Select **OK**.
1. To be able to start discovery of installed applications and agentless dependency analysis, in the menu under **Access Control**, select **Roles**. In the **Roles** pane, under **Roles**, select **Read-only**. Under **Privileges**, select **Guest operations**. To propagate the privileges to all objects in the vCenter Server instance, select the **Propagate to children** checkbox.

    :::image type="content" source="./media/tutorial-discover-vmware/guest-operations.png" alt-text="Screenshot that shows the vSphere web client and how to create a new account and select user roles and privileges.":::

> [!NOTE]
> - For vCenter Server 7.x and above you must clone the Read Only system role and add the Guest Operations Privileges to the cloned role.  Assign the cloned role to the vCenter Account. Learn how to [create a custom role in VMware vCenter](https://docs.vmware.com/en/VMware-vSphere/7.0/com.vmware.vsphere.security.doc/GUID-41E5E52E-A95B-4E81-9724-6AD6800BEF78.html). 
> - You can scope the vCenter Server account to limit discovery to specific vCenter Server datacenters, clusters, hosts, folders of clusters or hosts, or individual servers. Learn how to [scope the vCenter Server user account](set-discovery-scope.md).
> - vCenter assets connected via Linked-Mode to the vCenter server specified for discovery won't be discovered by Azure Catalyst.

### Create an account to access servers

> [!NOTE]
> Lightweight Directory Access Protocol (LDAP) accounts aren't supported for discovery.

Refer to security best practices to set up user accounts. 

> [!NOTE]
> You can add multiple server credentials in the Azure Catalyst appliance configuration manager to initiate discovery of installed applications, agentless dependency analysis, and discovery of web apps, and SQL Server instances and databases. You can add multiple domains, Windows (non-domain), Linux (non-domain), Linux (SSH-key), or SQL Server authentication credentials. Learn how to [add server credentials](add-server-credentials.md).

## Set up a project

To set up a new project:

1. In the Azure portal, select **All services**, and then search for **Catalyst**.
1. Under **Services**, select **Catalyst**.
1. In **Get started**,  select one of the following options, depending on your migration goals: **Servers, databases and web apps**, **Databases (only)**, or **Explore more scenarios**.
1. Select **Create project**.
1. In **Create project**, select your Azure subscription and resource group. Create a resource group if you don't have one.
1. In **Project Details**, specify the project name and the geography where you want to create the project. Review [supported geographies for public clouds](supported-geographies.md#public-cloud) and [supported geographies for government clouds](supported-geographies.md#azure-government).

> [!NOTE]
> Network assessments are supported only in the geographies listed in [supported geographies](supported-geographies.md#network-assessment). Ensure that your Azure Catalyst project is created in one of the supported metadata locations before creating a network assessment.
 
> [!NOTE]
> Use the **Advanced** configuration section to create an Azure Catalyst project with private endpoint connectivity. [Learn more](discover-and-assess-using-private-endpoints.md#create-a-project-with-private-endpoint-connectivity).

1. Select **Create**.
1. Wait a few minutes for the project to deploy. The **Azure Catalyst: Discovery and assessment** tool is added by default to the new project.

> [!NOTE]
> If you've already created a project, you can use that project to register more appliances to discover and to assess more servers. Learn how to [manage projects](create-manage-projects.md#find-a-project).

## Set up the appliance

The **Azure Catalyst: Discovery and assessment** tool uses a lightweight Azure Catalyst appliance. The appliance completes server discovery and sends server configuration and performance metadata to Azure Catalyst. Set up the appliance by deploying an OVA template that can be downloaded from the project.

> [!NOTE]
> If you can't set up the appliance by using the OVA template, you can set it up by running a PowerShell script on an existing server running Windows Server 2019 or Windows Server 2022. Learn how to [use PowerShell to set up an Azure Catalyst appliance](deploy-appliance-script.md#set-up-the-appliance-for-vmware). <br/>
> The option to deploy an appliance using an OVA template isn't supported in Azure Government cloud. [Learn more](deploy-appliance-script-government.md) on how to deploy an appliance for Azure Government cloud.

### Deploy by using an OVA template

To set up the appliance by using an OVA template, complete these steps, which are described in more detail in this section:

1. Provide an appliance name and generate a project key in the portal.
1. Download an OVA template file and then import it to vCenter Server. Verify that the OVA is secure.
1. Create the appliance from the OVA file. Verify that the appliance can connect to Azure Catalyst.
1. Configure the appliance for the first time. 
1. Register the appliance with the project by using the project key.

#### Generate the project key

1. In **Migration goals**, select **Servers, databases and web apps** > **Azure Catalyst: Discovery and assessment** > **Discover**.
1. In **Discover servers**, select **Are your servers virtualized?** > **Yes, with VMware vSphere hypervisor**.
1. In **1:Generate project key**, provide a name for the Azure Catalyst appliance that you'll set up to discover servers in your VMware environment. The name should be alphanumeric and 14 characters or fewer.
1. To start creating the required Azure resources, select **Generate key**. Don't close the **Discover** pane while the resources are being created.
1. After the Azure resources are successfully created, a *project key* is generated.
1. Copy the key. You'll use the key to complete registration of the appliance when you configure the appliance.

#### Download the OVA template

> [!NOTE]
> To ensure you get the latest version of the OVA template refer to the [Azure Catalyst appliance requirements](migrate-appliance.md) under the **Appliance - VMware** section.

In **2: Download Azure Catalyst appliance**, select the OVA file, and then select **Download**.

#### Create the appliance server

Import the downloaded file, and then create a server in the VMware environment:

1. In the vSphere Client console, select **File** > **Deploy OVF Template**.
1. In the Deploy OVF Template Wizard, select **Source**, and then enter the location of the OVA file.
1. In **Name**, enter a name for the server. In **Location**, select the inventory object in which the server will be hosted.
1. In **Host/Cluster**, select the host or cluster on which the server will run.
1. In **Storage**, select the storage destination for the server.
1. In **Disk Format**, select the disk type and size.
1. In **Network Mapping**, select the network the server connects to. The network requires internet connectivity to send metadata to Azure Catalyst.
1. Review and confirm the settings, and then select **Finish**.

#### Verify appliance access to Azure

Ensure that the appliance server can connect to Azure URLs for [public clouds](migrate-appliance.md#public-cloud-urls) and [government clouds](migrate-appliance.md#government-cloud-urls).

### Configure the appliance

To set up the appliance for the first time:

> [!NOTE]
> If you set up the appliance by using a [PowerShell script](deploy-appliance-script.md) instead of a downloaded OVA template, you can skip the first two steps.

1. In vSphere Client, right-click the server, and then select **Open Console**.
1. Select or enter the language, time zone, and password for the appliance.
1. Open a browser on any computer that can connect to the appliance. Then, open the URL of the appliance configuration manager: `https://appliance name or IP address: 44368`.

     Or you can go to the configuration manager from the appliance server desktop by selecting the shortcut for the configuration manager.
1. Accept the license terms and read the third-party information.

#### Set up prerequisites and register the appliance

In the configuration manager, select **Set up prerequisites**, and then complete these steps:
1. **Connectivity**: The appliance checks that the server has internet access. If the server uses a proxy:
    - Select **Setup proxy** to specify the proxy address (in the form `http://ProxyIPAddress` or `http://ProxyFQDN`, where *FQDN* refers to a *fully qualified domain name*) and listening port.
    - Enter credentials if the proxy needs authentication.
    - If you have added proxy details or disabled the proxy or authentication, select **Save** to trigger connectivity and check connectivity again.
    
        Only HTTP proxy is supported.
1. **Time sync**: Check that the time on the appliance is in sync with internet time for discovery to work properly.
1. **Install updates and register appliance**: To run auto-update and register the appliance, follow these steps:

    :::image type="content" source="./media/tutorial-discover-vmware/prerequisites.png" alt-text="Screenshot that shows setting up the prerequisites in the appliance configuration manager.":::
1. For the appliance to run auto-update, paste the project key that you copied from the portal. If you don't have the key, go to **Azure Catalyst: Discovery and assessment** > **Overview** > **Manage existing appliances**. Select the appliance name you provided when you generated the project key and then copy the key that's shown.
1. The appliance verifies the key and start the auto-update service, which updates all the services on the appliance to their latest versions. When the auto-update has run, you can select **View appliance services** to see the status and versions of the services running on the appliance server.
1. To register the appliance, you need to select **Login**. In **Continue with Azure Login**, select **Copy code & Login** to copy the device code (you must have a device code to authenticate with Azure) and go to an Azure sign in prompt in a new browser tab. Ensure you've disabled the pop-up blocker in the browser to see the prompt.

    :::image type="content" source="./media/tutorial-discover-vmware/device-code.png" alt-text="Screenshot that shows where to copy the device code and sign in."::: 

1. In a new tab in your browser, paste the device code and sign in by using your Azure username and password. Signing in with a PIN isn't supported.
	
    > [!Note]
    > If you close the sign in tab accidentally without logging in, refresh the browser tab of the appliance configuration manager to display the device code and Copy code & Login button.

1. After you successfully sign in, return to the browser tab that displays the appliance configuration manager. If the Azure user account that you used to sign in has the required permissions for the Azure resources that were created during key generation, appliance registration starts.

    After the appliance is successfully registered, to see the registration details, select **View details**. 

1. [!INCLUDE [vmware-vddk-download](includes/vmware-vddk-download.md)]

The Migration and modernization tool uses the VDDK to replicate servers during migration to Azure.

You can *rerun prerequisites* at any time during appliance configuration to check whether the appliance meets all the prerequisites.

## Start continuous discovery

Complete the setup steps in the appliance configuration manager to prepare for and start discovery.

### Provide vCenter Server details

The appliance must connect to vCenter Server to discover the configuration and performance data of the servers:

1. In **Step 1: Provide vCenter Server credentials**, select **Add credentials** to enter a name for the credentials. Add the username and password for the vCenter Server account that the appliance uses to discover servers running on vCenter Server.

   - Set up an account with the required permissions as described earlier in this article. If you're discovering your AVS environment, use the CloudAdmin account in this step.
   - To scope discovery to specific VMware objects (vCenter Server datacenters, clusters, hosts, folders of clusters or hosts, or individual servers), review the instructions to [set discovery scope](set-discovery-scope.md) to restrict the account that Azure Catalyst uses.
   - To add multiple credentials at once, select **Add more** to save and add more credentials. The appliance supports multiple credentials for discovery of servers across multiple vCenter Servers. 
   - Complete this step only if your environment uses VMware NSX. Otherwise, skip to the next step.

1. To add the **NSX credentials**, follow these steps:

    To discover networking resources from VMware environments that use NSX, the appliance must connect to the NSX Manager.  

    :::image type="content" source="./media/tutorial-discover-vmware/add-credentials.png" alt-text="Screenshot that shows to add the credentials." lightbox="./media/tutorial-discover-vmware/add-credentials.png":::

1. Select **Add credentials**.
1. In **Source type**, select **NSX Manager**.
1. Enter a **Friendly name** for the credentials.
1. Enter the **NSX Manager** username and password.
1. Select **Save**.

    >[!NOTE]
    > NSX credentials are used for network discovery and are different from server credentials. Server credentials are used for software inventory and dependency analysis, whereas NSX credentials are used to discover networking resources from VMware environments that use NSX.

1. In **Step 2: Provide vCenter Server details**, select **Add discovery source** to add the IP address or FQDN of a vCenter Server. You can leave the port as the default (443) or specify a custom port on which vCenter Server listens. Select the friendly name for credentials you want to map to the vCenter Server and select **Save**.
1. Select **Add more** to save the previous details and add more vCenter Server details. **You can add up to 10 vCenter Servers per appliance.**

    :::image type="content" source="./media/tutorial-discover-vmware/add-discovery-source.png" alt-text="Screenshot that allows to add more vCenter Server details.":::

**Validate connectivity**:

- The appliance attempts to validate the connection to the vCenter Servers you added by using the credentials you mapped to each vCenter Server. It displays the validation status with the vCenter Servers IP address or FQDN in the sources table. 
- You can *revalidate* the connectivity to the vCenter Servers anytime before starting discovery.

    :::image type="content" source="./media/tutorial-discover-vmware/appliance-manage-sources.png" alt-text="Screenshot that shows managing credentials and discovery sources for vCenter Server in the appliance configuration manager.":::

To add the **NSX Manager**, details, enter the information for the NSX Manager that Azure Catalyst uses to discover networking resources.

  :::image type="content" source="./media/tutorial-discover-vmware/add-manager-discovery-source.png" alt-text="Screenshot that shows to add NSX Manager details that is used to discover networking resources." lightbox="./media/tutorial-discover-vmware/add-manager-discovery-source.png":::

To configure an NSX Manager discovery source, follow these steps:

1. In **Discovery source**, select **NSX Manager**.
1. Enter the **IP Address/FQDN** of the NSX Manager.
1. Enter the **HTTPS port**. Use the default port (443) unless the NSX Manager is configured to use a different port.
1. In **Map credentials** select the NSX credentials that you want to associate with the NSX Manager.
1. Select **Save**.
1. To add another NSX Manager, select **Add more**.

**Validate connectivity**:  After you add the NSX Manager details, Azure Catalyst validates the connection to each NSX Manager by using the associated credentials.

1. Azure Catalyst validates connectivity to each NSX Manager and displays the validation status in the Sources table.
1. You can **Revalidate** connectivity at any time before starting discovery.
1. Add vCenter Server and NSX Manager as discovery sources and verify that discovery is initiated.

    :::image type="content" source="./media/tutorial-discover-vmware/manager.png" alt-text="Screenshot that shows to add NSX Manager details." lightbox="./media/tutorial-discover-vmware/manager.png":::

After you enable NSX discovery, Azure Catalyst can discover networking resources including: 

- NSX segments 
- VMware port groups 
- Tier-0 gateways 
- Tier-1 gateways 
- Load balancers and backend pools 
- Firewall policies and firewall rules 
- NAT policies 
- NS groups 
- Port groups 

Use these networking constructs to enrich inventory and dependency views.

### Provide server credentials

In **Step 3: Provide server credentials to perform software inventory, agentless dependency analysis, discovery of SQL Server instances and databases and discovery of web apps in your VMware environment.**, you can provide multiple server credentials. If you don't want to use any of these appliance features, you can skip this step and proceed with vCenter Server discovery. You can change this option at any time.

:::image type="content" source="./media/tutorial-discover-vmware/appliance-server-credentials-mapping.png" alt-text="Screenshot that shows providing credentials for software inventory, dependency analysis, and sql server discovery.":::

If you want to use these features, provide server credentials by completing the following steps. The appliance attempts to automatically map the credentials to the servers to perform the discovery features.

To add server credentials:

1. Select **Add Credentials**.
1. In the dropdown menu, select **Credentials type**.
    
    You can provide domain, Windows(non-domain), Linux(non-domain), Linux (SSH-key), and SQL Server authentication credentials. Learn how to [provide credentials](./add-server-credentials.md) and how we handle them.

1. For a Windows server: 
    1. Select the source type as **Windows Server**. 
    1. Enter a friendly name for the credentials. 
    1. Add the username and password. 
    1. Select **Save**. 
1. If you use password-based authentication for a Linux server, select the source type as **Linux Server (Password-based)**. 
    1. Enter a friendly name for the credentials. 
    1. Add the username and password, and then select Save. 
1. If you use SSH key-based authentication for a Linux server: 
    1. Select the source type as **Linux Server (SSH key-based)**. 
    1. Enter a friendly name for the credentials. 
    1. Add the username. 
    1. Browse and select the SSH private key file. 
    1. Select **Save**. 

    >[!Note]
    > - Azure Catalyst supports SSH private keys created using the ssh-keygen command with RSA, ECDSA, and ed25519 algorithms.
    > - It supports SSH private key files in OpenSSH format.
    > - It doesn't support SSH keys with a passphrase. We recommend using a key without a passphrase
    > - It also doesn't support SSH private key files created by PuTTY.

>[!Note]
> - To discover servers using passwords, the Azure Catalyst appliance uses VMware tools and vSphere APIs to collect software inventory and dependency analysis data.
> - To discover Linux servers using SSH key-based authentication, the appliance needs a direct connection to the target servers. It connects through SSH to gather software inventory and agentless dependency analysis information.

If you choose to use domain credentials, you also must enter the FQDN for the domain. The FQDN is required to validate the authenticity of the credentials with the Active Directory instance in that domain.
1. Review the [required permissions](add-server-credentials.md#required-permissions) on the account for discovery of installed applications, agentless dependency analysis, and discovery of web apps and SQL Server instances and databases.
1. To add multiple credentials at once, select **Add more** to save credentials, and then add more credentials.
    When you select **Save** or **Add more**, the appliance validates the domain credentials with the domain's Active Directory instance for authentication. Validation is made after each addition to avoid account lockouts as the appliance iterates to map credentials to respective servers.

To check validation of the domain credentials:

In the configuration manager, in the credentials table, see the **Validation status** for domain credentials. Only domain credentials are validated.

If validation fails, you can select a **Failed** status to see the validation error. Fix the issue, and then select **Revalidate credentials** to reattempt validation of the credentials.


:::image type="content" source="./media/tutorial-discover-vmware/add-server-credentials-multiple.png" alt-text="Screenshot that shows providing and validating multiple credentials.":::

### Add container credentials

Choose the discovery method for your container orchestrator. Grant read-only access where possible. Missing optional permissions can reduce inventory detail.

#### Choose a discovery method

| Discovery method | Credentials and prerequisites |
|---|---|
| **Direct kubeconfig discovery** | An uploaded kubeconfig with supported embedded credentials. The appliance running `kubectl` must reach the API server endpoint specified in that kubeconfig over HTTPS. |
| **Linux guest discovery** | Linux guest credentials. For Kubernetes and OpenShift API discovery, the guest needs `kubectl` or `oc`, a usable kubeconfig, and connectivity to the API server endpoint specified in that guest's kubeconfig. Runtime access supports Docker Swarm and standalone discovery. Guest-based Tanzu/TKG discovery follows the standalone workflow, not TKG workload-cluster inventory discovery. |
| **vCenter-assisted TKG discovery** | Separate access to vCenter, the Supervisor, and the target TKG workload cluster. Use this workflow or direct kubeconfig discovery for TKG cluster inventory. |

#### Add kubeconfig credentials for direct discovery

1. Under **Manage Credentials** in **Config Manager**, go to **Step 1: Provide infra credentials**.
1. Select **Add credentials**.
1. Set **Source type** to **Kubernetes Cluster**.
1. Enter a **Friendly name** for the credentials.
1. Under **Kubeconfig file**, select **Browse** and choose the kubeconfig YAML file.
1. Select **Save**, or select **Add more** to add another credential.

Install `kubectl` on the appliance machine and ensure it's available on the default system `PATH` used by the discovery process. Discovery checks for a bundled executable before falling back to `PATH`.

The uploaded kubeconfig must specify an API server endpoint that the appliance can reach over HTTPS. Direct discovery requires supported embedded credentials: an inline token or an embedded client certificate and key.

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

### Start discovery

To start vCenter Server discovery, select **Start discovery**. After the discovery is successfully initiated, you can check the discovery status by looking at the vCenter Server IP address or FQDN in the sources table.

## How discovery works

* It takes approximately 20-25 minutes for the discovery of servers across 10 vCenter Servers added to a single appliance.
* If you have provided server credentials, software inventory (discovery of installed applications) is automatically initiated when the discovery of servers running on vCenter Server(s) is finished. Software inventory occurs once every 12 hours.
* [Software inventory](how-to-discover-applications.md) identifies the SQL Server instances that are running on the servers. Using the information it collects, the appliance attempts to connect to the SQL Server instances through the Windows authentication credentials or the SQL Server authentication credentials that are provided on the appliance. Then, it gathers data on SQL Server databases and their properties. The SQL Server discovery is performed once every 24 hours.
* Appliance can connect to only those SQL Server instances to which it has network line of sight, whereas software inventory by itself might not need network line of sight.
* Discovery of installed applications might take longer than 15 minutes. The duration depends on the number of discovered servers. For 500 servers, it takes approximately one hour for the discovered inventory to appear in the Azure Catalyst project in the portal.
* [Software inventory](how-to-discover-applications.md) identifies web server role existing on discovered servers. If a server is found to have web server role enabled, Azure Catalyst will perform web apps discovery on the server. Web apps configuration data is updated once every 24 hours.
* During software inventory, the added server credentials are iterated against servers and validated for agentless dependency analysis. When the discovery of servers is finished, in the portal, you can enable agentless dependency analysis on the servers. Only the servers on which validation succeeds can be selected to enable [agentless dependency analysis](how-to-create-group-machine-dependencies-agentless.md).
* Along with software inventory, pending updates for Windows and Linux servers are gathered. No additional permissions are required for identifying pending updates. Software and pending updates metadata is processed further to generate [Insights](/azure/migrate/insights-overview) that provides security risks in the datacenter.
* Web apps and SQL Server instances and databases data begin to appear in the portal within 24 hours after you start discovery.
* By default, Azure Catalyst uses the most secure way of connecting to SQL instances that is, Azure Catalyst encrypts communication between the Azure Catalyst appliance and the source SQL Server instances by setting the TrustServerCertificate property to `true`. Additionally, the transport layer uses TLS to encrypt the channel and bypass the certificate chain to validate trust. Hence, the appliance server must be set up to trust the certificate's root authority. However, you can modify the connection settings, by selecting **Edit SQL Server connection properties** on the appliance. [Learn more](/sql/database-engine/configure-windows/enable-encrypted-connections-to-the-database-engine) to understand what to choose.

    :::image type="content" source="./media/tutorial-discover-vmware/sql-connection-properties.png" alt-text="Screenshot that shows how to edit SQL Server connection properties.":::

To start vCenter Server discovery, select **Start discovery**. After the discovery is successfully initiated, you can check the discovery status by looking at the vCenter Server IP address or FQDN in the sources table.

### View discovered data

1. Return to Azure Catalyst in the Azure portal.
1. Select **Refresh** to view discovered data.
1. Select the discovered servers count to review the discovered inventory. You can filter the inventory by selecting the appliance name and selecting one or more vCenter Servers from the **Source** filter.

   :::image type="content" source="./media/tutorial-discover-vmware/discovery-assessment-tile.png" alt-text="Screenshot that shows how to refresh data in discovery and assessment tile.":::

Details such as OS license support status, inventory, database instances, etc. are displayed. 

#### View support status

You can gain deeper insights into the support posture of your environment from the **Discovered servers** and **Discovered database instances** sections.

The **Operating system license support status** column displays the support status of the Operating system, whether it is in mainstream support, extended support, or out of support. Selecting the support status opens a pane on the right, which provides clear guidance regarding actionable steps that can be taken to secure servers and databases in extended support or out of support.

To view the remaining duration until end of support, that is, the number of months for which the license is valid, select **Columns** > **Support ends in** > **Submit**. The **Support ends in** column displays the duration in months.

The **Database instances** displays the number of instances discovered by Azure Catalyst. Select the number of instances to view the database instance details. The **Database instance license support status** displays the support status of the database instance. Selecting the support status opens a pane on the right, which provides clear guidance regarding actionable steps that can be taken to secure servers and databases in extended support or out of support.

To view the remaining duration until end of support, that is, the number of months for which the license is valid, select **Columns** > **Support ends in** > **Submit**. The **Support ends in** column displays the duration in months.

## Onboard to Azure Local (optional)

> [!Note]
> Perform this step only if you're migrating to [Azure Local](/azure-stack/hci/overview).
Provide the Azure Stack cluster information and the credentials to connect to the cluster. For more information, see [Download the Azure Local software](/azure-stack/hci/deploy/download-azure-stack-hci-software).


:::image type="content" source="./media/tutorial-discover-hyper-v/onboard-hci.png" alt-text="Screenshot that shows the Onboard to Azure Local section."::: 

## Next steps

- Learn how to [assess servers to migrate to Azure VMs](tutorial-assess-vmware-azure-vm.md).
- Learn how to [assess servers running SQL Server to migrate to Azure SQL](tutorial-assess-sql.md).
- Learn how to [assess web apps to migrate to Azure App Service](tutorial-assess-webapps.md).
- Review [data the Azure Catalyst appliance collects](discovered-metadata.md#collected-metadata-for-vmware-servers) during discovery.
