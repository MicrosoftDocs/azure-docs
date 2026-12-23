---
title: Azure Catalyst appliance 
description: Provides a summary of support for the Azure Catalyst appliance.
author: molishv
ms.author: molir
ms.manager: ronai
ms.topic: concept-article
ms.service: azure-migrate
ms.reviewer: v-gajeronika
ms.date: 02/06/2025
ms.custom: engagement-fy24
ms.update-cycle: 365-days
# Customer intent: "As a system administrator, I want to deploy the Azure Catalyst appliance for server discovery and assessment, so that I can evaluate the infrastructure and plan for migration to the cloud."
---

 
# Azure Catalyst appliance

This article summarizes the prerequisites and support requirements for the Azure Catalyst appliance.

## Deployment scenarios

The Azure Catalyst appliance is used in the following scenarios.

**Scenario** | **Tool** | **Used to**
--- | --- | ---
**Discovery and assessment of servers running in VMware environment** | Azure Catalyst: Discovery and assessment | Discover servers running in your VMware environment<br/><br/> Perform discovery of installed software inventory, ASP.NET web apps, SQL Server instances and databases, and agentless dependency analysis.<br/><br/> Collect server configuration and performance metadata for assessments.
**Agentless migration of servers running in VMware environment** | Migration and modernization | Discover servers running in your VMware environment. <br/><br/> Replicate servers without installing any agents on them.
**Discovery and assessment of servers running in Hyper-V environment** | Azure Catalyst: Discovery and assessment | Discover servers running in your Hyper-V environment.<br/><br/> Perform discovery of installed software inventory, SQL Server instances and databases, and agentless dependency analysis.<br/><br/> Collect server configuration and performance metadata for assessments.
**Discovery and assessment of physical or virtualized servers on-premises** |  Azure Catalyst: Discovery and assessment |  Discover physical or virtualized servers on-premises.<br/><br/> Perform discovery of installed software inventory, ASP.NET web apps, SQL Server instances and databases, and agentless dependency analysis.<br/><br/> Collect server configuration and performance metadata for assessments.

>[!IMPORTANT]
> Before deploying the appliance using any method, ensure your Azure account and subscription meet the required role-based access control (RBAC) and permission prerequisites. For more information, see [Prepare Azure accounts for Azure Catalyst](prepare-azure-accounts.md).

## Deployment methods

The appliance can be deployed using a couple of methods:

- Use a template for servers running in VMware or Hyper-V environments. For example, use the [OVA template for VMware](tutorial-discover-vmware.md#set-up-the-appliance)or [VHD for Hyper-V](tutorial-discover-hyper-v.md#set-up-the-appliance).
- If you don't want to use a template, you can deploy the appliance for VMware or Hyper-V environment using a [PowerShell installer script](deploy-appliance-script.md).
- In Azure Government, you should deploy the appliance using a PowerShell installer script. Refer to the steps of deployment [here](deploy-appliance-script-government.md).
- For physical or virtualized servers on-premises or any other cloud, you always deploy the appliance using a PowerShell installer script. Refer to the steps of deployment [here](how-to-set-up-appliance-physical.md).


    > [!Note]
    > - Don't install any other components, such as **Replication appliance**, on the same server that hosts the Azure Catalyst appliance.  
    > - Federal Information Processing Standards (FIPS) mode isn't supported for appliance deployment. 

## Verify security

Before you use the OVA/VHD/Zip file to deploy appliance, verify that the file is secure:

1. On the server where you downloaded the file, open Command Prompt window by using **Run as administrator** option.
1. Run this command to create the hash for the OVA/VHD/Zip file:

```
C:\>CertUtil -HashFile <file_location> <hashing_algorithm>
```

For example: 

 ```
C:\>CertUtil -HashFile C:\Users\Administrator\Desktop\MicrosoftAzureMigration.ova SHA256 

C:\>CertUtil -HashFile C:\Users\Administrator\Desktop\AzureMigrateAppliance.zip SHA256 

C:\>CertUtil -HashFile C:\Users\administrator\Desktop\AzureMigrateInstaller.zip SHA256 
   
 ```
1. Verify the latest appliance versions and hash values: 

    - Use the OVA file to set up the VMware appliance in Azure public cloud.       

    | Algorithm  | Download  | SHA256  | 
    | --- | --- | --- |
    | VMware- OVA file (12.8 GB)  | [Latest version](https://go.microsoft.com/fwlink/?linkid=2191954)  | 746FC17683D97943D322BECF468FDFF125E9C8204A378EB4BFEB46C2FC5D04A4   |

    - Use the VHD file to set up the Hyper-V appliance in Azure public cloud.

    | Algorithm  | Download  | SHA256  | 
    | --- | --- | --- |
    | Hyper-V -  VHD (Zip file) (7.5 GB)   | [Latest version](https://go.microsoft.com/fwlink/?linkid=2191848)  | 16FF6D77A1FBAB3CC12C1E3CB3A3DB182E50C63BCA81618A30C123AB30F870C7      |

    - Use the Zip file to set up the VMware, Hyper-V, or Physical appliance stack in Azure public cloud and Azure Government.

    | Algorithm  | Download  | SHA256  | 
    | --- | --- | --- |
    | ZIP file (746 MB)   | [Latest version](https://go.microsoft.com/fwlink/?linkid=2191847)  |  D7CC59E5C16A34155C53CDDFF9710D9F07EC1CE51EA802E9354641A602484C7C  |


## Appliance services

The appliance has the following services:

- **Appliance configuration manager**: This is a web application, which can be configured with source details to start the discovery and assessment of servers.
- **Discovery agent**: The agent collects server configuration metadata, which can be used to create as on-premises assessments.
- **Assessment agent**: The agent collects server performance metadata, which can be used to create performance-based assessments.
- **Auto update service**: The service keeps all the agents running on the appliance up-to-date. It automatically runs once every 24 hours.
- **SQL discovery and assessment agent**: Sends the configuration and performance metadata of SQL Server instances and databases to Azure.
- **DRA agent**: Orchestrates server replication, and coordinates communication between replicated servers and Azure. Used only when replicating servers to Azure using agentless migration.
- **Gateway**: Sends replicated data to Azure. Used only when replicating servers to Azure using agentless migration.
- **Web apps discovery and assessment agent**: sends the web apps configuration data to Azure.

> [!Note]
> - The last 3 services are available in the appliance used for discovery and assessment of servers running in your VMware VMs, Hyper-V VMs, bare-metal servers, and servers running on other public clouds like AWS, GCP etc.
> - The Azure Catalyst appliance stores data from the on-premises environment in the regional Cosmos DB during discovery.

## Appliance - VMware

The following table summarizes the Azure Catalyst appliance requirements for VMware.

**Requirement** | **VMware**
--- | ---
**Permissions** | To access the appliance configuration manager locally or remotely, you need to have a local or domain user account with administrative privileges on the appliance server.
**Appliance services** | The appliance has the following services:<br><br> - **Appliance configuration manager**: This is a web application that can be configured with source details to start the discovery and assessment of servers.<br> - **VMware discovery agent**: The agent collects server configuration metadata that can be used to create as on-premises assessments.<br>- **VMware assessment agent**: The agent collects server performance metadata that can be used to create performance-based assessments.<br>- **Auto update service**: The service keeps all the agents running on the appliance up to date. It automatically runs once every 24 hours.<br>- **DRA agent**: Orchestrates server replication, and coordinates communication between replicated servers and Azure. Used only when replicating servers to Azure using agentless migration.<br>- **Gateway**: Sends replicated data to Azure. Used only when replicating servers to Azure using agentless migration.<br>- **SQL discovery and assessment agent**: sends the configuration and performance metadata of SQL Server instances and databases to Azure.<br>- **Web apps discovery and assessment agent**: Sends the web apps configuration data to Azure.
**Project limits** |  An appliance can only be registered with a single project.<br> A single project can have multiple registered appliances.
**Discovery limits** | An appliance can discover up to 10,000 severs running across multiple vCenter Servers.<br>A single appliance can connect to up to 10 vCenter Servers.
**Supported deployment** | Deploy as new server running on vCenter Server using OVA template. <br><br> Deploy on an existing server that runs Windows Server 2022 or Windows Server 2025 using PowerShell.
**OVA template** | Download from project or from [here](https://go.microsoft.com/fwlink/?linkid=2191954).<br><br> The downloaded appliance template comes with a Windows Server 2022 evaluation license, which is valid for 180 days.<br>If the evaluation period is close to expiry, download and deploy a new appliance by using the OVA template, or activate the operating system license of the appliance server.
**OVA verification** | The OVA template downloaded from project by checking the hash values.
**PowerShell script** | Refer to this [article](./deploy-appliance-script.md#set-up-the-appliance-for-vmware) on how to deploy an appliance using the PowerShell installer script.<br/><br/> 
**Hardware and network requirements** |  The appliance should run on server with Windows Server 2022 or Windows Server 2025, 32-GB RAM, 8 vCPUs, around 80 GB of disk storage, and an external virtual switch.<br/><br/> The onboarding script checks for Windows Server 2016 or earlier versions and blocks the appliance deployment on those systems.<br/><br/> The appliance requires internet access, either directly or through a proxy.<br/><br/> If you deploy the appliance using OVA template, you need enough resources on the vCenter Server to create a server that meets the hardware requirements.
**Operating system locale** | English (en-US)
**VMware requirements** | If you deploy the appliance as a server on vCenter Server, you  must deploy it on a vCenter Server running [!INCLUDE [vmware-discovery-supported-versions](includes/vmware-discovery-supported-versions.md)] and an ESXi host running version 5.5 or later.<br/><br/> 
**VDDK (agentless migration)** | To use the appliance for agentless migration of servers, the VMware vSphere VDDK must be installed on the appliance server.

## Appliance - Hyper-V

|**Requirement** | **Hyper-V** |
|--- | --- |
|**Permissions** | To access the appliance configuration manager locally or remotely, you need to have a local or domain user account with administrative privileges on the appliance server.|
|**Appliance services** | The appliance has the following services:<br><br> - **Appliance configuration manager**: This is a web application that can be configured with source details to start the discovery and assessment of servers.<br> - **Discovery agent**: The agent collects server configuration metadata that can be used to create as on-premises assessments.<br>- **Assessment agent**: The agent collects server performance metadata that can be used to create performance-based assessments.<br>- **Auto update service**: The service keeps all the agents running on the appliance up to date. It automatically runs once every 24 hours.<br>- **SQL discovery and assessment agent**: Sends the configuration and performance metadata of SQL Server instances and databases to Azure.|
|**Project limits** |  An appliance can only be registered with a single project.<br> A single project can have multiple registered appliances.|
|**Discovery limits** | An appliance can discover up to 5000 servers running in Hyper-V environment.<br/><br/> An appliance can connect to up to 300 Hyper-V hosts.|
|**Supported deployment** | Deploy as server running on a Hyper-V host using a VHD template. <br/><br/>  Deploy on an existing server that runs Windows Server 2022 or Windows Server 2025 using PowerShell.|
|**VHD template** | Zip file that includes a VHD. Download from project or from [here](https://go.microsoft.com/fwlink/?linkid=2191848).<br><br> The downloaded appliance template comes with a Windows Server 2022 evaluation license, which is valid for 180 days. If the evaluation period is close to expiry, we recommend that you download and deploy a new appliance, or that you activate the operating system license of the appliance server.|
|**VHD verification** | Verify the VHD template downloaded from project by checking the hash values.|
|**PowerShell script** | Refer to this [article](./deploy-appliance-script.md#set-up-the-appliance-for-hyper-v) on how to deploy an appliance using the PowerShell installer script.|
|**Hardware and network requirements**  |  The appliance should run on server with Windows Server 2022 or Windows Server 2025, 16-GB RAM, 8 vCPUs, around 80 GB of disk storage, and an external virtual switch.<br/> The appliance needs a static or dynamic IP address, and requires internet access, either directly or through a proxy.
<br/><br/> If you run the appliance as a server running on a Hyper-V host, you need enough resources on the host to create a server that meets the hardware requirements.<br/><br/> The appliance runs on a server with Windows Server 2022 or Windows Server 2025. It needs 32 GB RAM, 8 vCPUs, around 80 GB of disk storage, and an external virtual switch.|
|**Hyper-V requirements** | If you deploy the appliance with the VHD template, the appliance provided by Azure Catalyst is Hyper-V VM version 5.0.<br/><br/> The Hyper-V host must be running Windows Server 2019 or Windows Server 2022.|
|**Operating system locale** | English (en-US)|

## Appliance - Physical

**Requirement** | **Physical**
--- | ---
**Permissions** | To access the appliance configuration manager locally or remotely, you need to have a local or domain user account with administrative privileges on the appliance server.
**Appliance services** | The appliance has the following services:<br><br> - **Appliance configuration manager**: This is a web application that can be configured with source details to start the discovery and assessment of servers.<br> - **Discovery agent**: The agent collects server configuration metadata that can be used to create as on-premises assessments.<br>- **Assessment agent**: The agent collects server performance metadata that can be used to create performance-based assessments.<br>- **Auto update service**: The service keeps all the agents running on the appliance up to date. It automatically runs once every 24 hours.<br>- **SQL discovery and assessment agent**: Sends the configuration and performance metadata of SQL Server instances and databases to Azure.
**Project limits** |  An appliance can only be registered with a single project.<br> A single project can have multiple registered appliances.<br>
**Discovery limits** | An appliance can discover up to 1000 physical servers.
**Supported deployment** | Deploy on an existing server that runs Windows Server 2022 or Windows Server 2025 using PowerShell.
**PowerShell script** | Download the script (AzureMigrateInstaller.ps1) in a zip file from the project or from [here](https://go.microsoft.com/fwlink/?linkid=2140334). <br> <br> [Learn more](tutorial-discover-physical.md).
**Script verification** | Verify the PowerShell installer script downloaded from project by checking the hash values.
**Hardware and network requirements** |  The appliance runs on a server with Windows Server 2022 or Windows Server 2025. It needs 32 GB RAM, 8 vCPUs, about 80 GB of disk storage, and an external virtual switch.<br/><br/> The appliance uses a static or dynamic IP address and needs internet access, either directly or through a proxy.
**Operating system locale** | English (en-US)

## URL access

The Azure Catalyst appliance needs connectivity to the internet.

- When you deploy the appliance, Azure Catalyst does a connectivity check to the required URLs.
- You need to allow access to all URLs in the list. If you're doing assessment only, you can skip the URLs that are marked as required for VMware agentless migration.
- If you're using a URL-based proxy to connect to the internet, make sure that the proxy resolves any CNAME records received while looking up the URLs.

### Public cloud URLs

**URL** | **Details**  
--- | --- |
*.portal.azure.com  | Navigate to the Azure portal.
*.windows.net <br> *.msftauth.net <br> *.msauth.net <br> *.microsoft.com <br> *.live.com <br> *.office.com <br> *.microsoftonline.com <br> *.microsoftonline-p.com  <br> *.microsoftazuread-sso.com <br> *.cloud.microsoft | Used for access control and identity management by Microsoft Entra ID
management.azure.com | Used for resource deployments and management operations
*.services.visualstudio.com | Upload appliance logs used for internal monitoring.
*.vault.azure.net | Manage secrets in the Azure Key Vault.<br> Note: Ensure servers to replicate have access to this.
aka.ms/* | Allow access to these links; used to download and install the latest updates for appliance services.
download.microsoft.com/download | Allow downloads from Microsoft download center.
*.servicebus.windows.net | Communication between the appliance and the Azure Catalyst service.
*.discoverysrv.windowsazure.com <br> *.migration.windowsazure.com | Connect to Azure Catalyst service URLs.
*.hypervrecoverymanager.windowsazure.com | **Used for VMware agentless migration**<br><br> Connect to Azure Catalyst service URLs.
*.blob.core.windows.net |  **Used for VMware agentless migration**<br><br>Upload data to storage for migration.

### Government cloud URLs

**URL** | **Details**  
--- | --- |
*.portal.azure.us  | Navigate to the Azure portal.
graph.windows.net <br> graph.microsoftazure.us | Sign in to your Azure subscription.
login.microsoftonline.us  | Used for access control and identity management by Microsoft Entra ID.
management.usgovcloudapi.net |  Used for resource deployments and management operations.
*.services.visualstudio.com | Upload appliance logs used for internal monitoring.
*.vault.usgovcloudapi.net | Manage secrets in the Azure Key Vault.
aka.ms/* | Allow access to these links; used to download and install the latest updates for appliance services.
download.microsoft.com/download | Allow downloads from Microsoft download center.
*.servicebus.usgovcloudapi.net  | Communication between the appliance and the Azure Catalyst service.
*.discoverysrv.windowsazure.us <br> *.migration.windowsazure.us | Connect to Azure Catalyst service URLs.
*.hypervrecoverymanager.windowsazure.us | **Used for VMware agentless migration**<br><br> Connect to Azure Catalyst service URLs.
*.blob.core.usgovcloudapi.net  |  **Used for VMware agentless migration**<br><br>Upload data to storage for migration.
*.applicationinsights.us | Upload appliance logs used for internal monitoring.  


### Public cloud URLs for private link connectivity

The appliance needs access to the following URLs (directly or via proxy) over and above private link access.

**URL (Mandatory)** | **Details**  
--- | --- |
portal.azure.com  | Required for Azure portal access. The appliance Configuration Manager UI uses the portal URL for time sync checks with internet time server.
*.msftauth.net <br> *.msauth.net <br> login.windows.net <br> login.microsoftonline.com <br> *.microsoftonline-p.com <br> *.microsoftazuread-sso.com <br> developer.microsoft.com <br> graph.microsoft.com | Used for access control and identity management by Microsoft Entra ID.
*.live.com <br> *.office.com  |  Required for authentication to Azure (redirection). Used for user login and subscription access. 

You can configure Private Links for the following required URLs using the referenced guidance and update the DNS configuration on your local network to resolve the corresponding private endpoint addresses.

**URL** | **How to configure private link**  
--- | --- |
management.azure.com (Used for resource deployments and management operations) | [Create private link for managing resources](/azure/azure-resource-manager/management/create-private-link-access-portal).
*.blob.core.windows.net (used to upload migration-related data to Azure Storage accounts) | [Connect to a storage account using an Azure Private Endpoint - Azure Private Link](/azure/private-link/tutorial-private-endpoint-storage-portal?tabs=dynamic-ip#create-storage-account-with-a-private-endpoint).

The following URLs are optional. You can choose to skip allowlisting these based on your security requirements but be aware of the impact listed below.  

**URL (Optional)** | **Details**  | **Impact**|
--- | --- | --- |
download.microsoft.com/* <br> aka.ms/latestapplianceservices | Download the latest versions of the appliance components (auto-updater). | The appliance cannot automatically check for or update agents to the latest versions. In this scenario [agents must be manually updated](migrate-appliance.md#manually-update-an-older-version) and [auto update must be disabled](migrate-appliance.md#turn-off-auto-update).
*.services.visualstudio.com <br> *.events.data.microsoft.com | Upload diagnostics logs for appliance components. | Appliance diagnostic logs will not be sent to Microsoft. This may affect Microsoft Support's ability to troubleshoot issues.

### Government cloud URLs for private link connectivity

**URL** | **Details**  
--- | --- |
*.portal.azure.us  | Navigate to the Azure portal.
graph.windows.net | Sign in to your Azure subscription.
login.microsoftonline.us  | Used for access control and identity management by Microsoft Entra ID.
management.usgovcloudapi.net |  Used for resource deployments and management operations.
*.services.visualstudio.com (optional)| Upload appliance logs used for internal monitoring.
aka.ms/* (optional)| Allow access to these links; used to download and install the latest updates for appliance services.
download.microsoft.com/download | Allow downloads from Microsoft download center.
*.blob.core.usgovcloudapi.net (optional)|  This is optional and is not required if the storage account has a private endpoint attached.
*.applicationinsights.us (optional)| Upload appliance logs used for internal monitoring.  

### Microsoft Azure operated by 21Vianet (Microsoft Azure operated by 21Vianet) URLs

**URL** | **Details**  
--- | --- |
*.portal.azure.cn  | Navigate to the Azure portal.
graph.chinacloudapi.cn | Sign in to your Azure subscription.
login.microsoftonline.cn  | Used for access control and identity management by Microsoft Entra ID.
management.chinacloudapi.cn |  Used for resource deployments and management operations
*.services.visualstudio.com | Upload appliance logs used for internal monitoring.
*.vault.chinacloudapi.cn | Manage secrets in the Azure Key Vault.
aka.ms/* | Allow access to these links; used to download and install the latest updates for appliance services.
download.microsoft.com/download | Allow downloads from Microsoft download center.
*.servicebus.chinacloudapi.cn  | Communication between the appliance and the Azure Catalyst service.
*.discoverysrv.cn2.windowsazure.cn  *.cn2.prod.migration.windowsazure.cn | Connect to Azure Catalyst service URLs.
*.cn2.hypervrecoverymanager.windowsazure.cn | **Used for VMware agentless migration.** <br><br> Connect to Azure Catalyst service URLs.
*.blob.core.chinacloudapi.cn  |  **Used for VMware agentless migration.**<br><br>Upload data to storage for migration.
*.applicationinsights.azure.cn | Upload appliance logs used for internal monitoring.

### Microsoft Azure operated by 21Vianet URLs

**URL** | **Details**  
--- | --- |
*.portal.azure.cn  | Navigate to the Azure portal.
graph.chinacloudapi.cn | Sign in to your Azure subscription.
login.microsoftonline.cn  | Used for access control and identity management by Microsoft Entra ID.
management.chinacloudapi.cn |  Used for resource deployments and management operations
*.services.visualstudio.com | Upload appliance logs used for internal monitoring.
*.vault.chinacloudapi.cn | Manage secrets in the Azure Key Vault.
aka.ms/* | Allow access to these links; used to download and install the latest updates for appliance services.
download.microsoft.com/download | Allow downloads from Microsoft download center.
*.servicebus.chinacloudapi.cn  | Communication between the appliance and the Azure Catalyst service.
*.discoverysrv.cn2.windowsazure.cn <br/> *.cn2.prod.migration.windowsazure.cn | Connect to Azure Catalyst service URLs.
*.cn2.hypervrecoverymanager.windowsazure.cn | **Used for VMware agentless migration.**<br/><br/> Connect to Azure Catalyst service URLs.
*.blob.core.chinacloudapi.cn  |  **Used for VMware agentless migration.**<br/><br/>Upload data to storage for migration.
*.applicationinsights.azure.cn | Upload appliance logs used for internal monitoring.

## Discovery and collection process

:::image type="content" source="./media/migrate-appliance/architecture.png" alt-text="Diagram of Appliance architecture.":::

The appliance communicates with the discovery sources using the following process.

**Process** | **VMware appliance** | **Hyper-V appliance** | **Physical appliance**
---|---|---|---
**Start discovery** | The appliance communicates with the vCenter server on TCP port 443 by default. If the vCenter server listens on a different port, you can configure it in the appliance configuration manager. | The appliance communicates with the Hyper-V hosts on WinRM port 5986 (HTTPS) by default. <br/> If the https prerequisites aren't configured on the target Hyper-V servers, the communication would fall back to WinRM port 5985 (HTTP). <br/> To enforce https communication without fallback, enable the https protocol toggle in Appliance Config Manager. <br/> <br/> **Prerequisites** <br/> After enabling the checkbox, ensure that the prerequisites are configured on the target servers. <br/> - If certificates aren't configured on the target servers, discovery would fail on the current discovered servers and on the newly added servers. <br/>  - WinRM HTTPS requires a local computer Server Authentication certificate with a CN matching the hostname to be installed. The certificate mustn't be expired, revoked, or self-signed. Refer to this [article](/troubleshoot/windows-client/system-management-components/configure-winrm-for-https) for configuring WINRM for HTTPS. |The appliance communicates with Windows servers over WinRM port 5986 (HTTPS) by default and with Linux servers over port 22 (TCP). <br/> If the https prerequisites aren't configured on the target Hyper-V servers, appliance communication would fall back to WinRM port 5985 (HTTP). <br/> To enforce https communication without fallback, enable the https protocol toggle in Appliance Config Manager. <br/> <br/> **Prerequisites** <br/> After enabling the checkbox, ensure that the pre-requisites are configured on the target servers. <br/> -If certificates aren't configured on the target servers, discovery would fail on the current discovered servers and on the newly added servers. <br/> - WinRM HTTPS requires a local computer Server Authentication certificate with a CN matching the hostname to be installed. The certificate mustn't be expired, revoked, or self-signed. Refer to this [article](/troubleshoot/windows-client/system-management-components/configure-winrm-for-https) for configuring WINRM for HTTPS.
**Gather configuration and performance metadata** | The appliance collects the metadata of servers running on vCenter Server(s) using vSphere APIs by connecting on port 443 (default port) or any other port each vCenter Server listens on. | The appliance collects the metadata of servers running on Hyper-V hosts using a Common Information Model (CIM) session with hosts on port 5986.| The appliance collects metadata from Windows servers using Common Information Model (CIM) session with servers on port 5986 and from Linux servers using SSH connectivity on port 22.
**Send discovery data** | The appliance sends the collected data to Azure Catalyst: Discovery and assessment and Migration and modernization over SSL port 443.<br/><br/>  The appliance can connect to Azure over the internet or via ExpressRoute private peering or Microsoft peering circuits. | The appliance sends the collected data to Azure Catalyst: Discovery and assessment over SSL port 443.<br/><br/> The appliance can connect to Azure over the internet or via ExpressRoute private peering or Microsoft peering circuits. | The appliance sends the collected data to Azure Catalyst: Discovery and assessment over SSL port 443.<br/><br/> The appliance can connect to Azure over the internet or via ExpressRoute private peering or Microsoft peering circuits. 
**Data collection frequency** | Configuration metadata is collected and sent every 15 minutes. <br/><br/> Performance metadata is collected every 50 minutes to send a data point to Azure. <br/><br/> Software inventory data is sent to Azure once every 24 hours. <br/><br/> Agentless dependency data is collected every 5 minutes, aggregated on appliance and sent to Azure every 6 hours. <br/><br/> The SQL Server configuration data is updated once every 24 hours and the performance data is captured every 30 seconds. <br/><br/> The web apps configuration data is updated once every 24 hours. Performance data is not captured for web apps.| Configuration metadata is collected and sent every 30 minutes. <br/><br/> Performance metadata is collected every 30 seconds and is aggregated to send a data point to Azure every 15 minutes.<br/><br/> Software inventory data is sent to Azure once every 24 hours. <br/><br/> Agentless dependency data is collected every 5 minutes, aggregated on appliance and sent to Azure every 6 hours.<br/><br/> The SQL Server configuration data is updated once every 24 hours and the performance data is captured every 30 seconds.|  Configuration metadata is collected and sent every 3 hours. <br/><br/> Performance metadata is collected every 5 minutes to send a data point to Azure.<br/><br/> Software inventory data is sent to Azure once every 24 hours. <br/><br/> Agentless dependency data is collected every 5 minutes, aggregated on appliance and sent to Azure every 6 hours.<br/><br/> The SQL Server configuration data is updated once every 24 hours and the performance data is captured every 30 seconds.
**Assess and migrate** | You can create assessments from the metadata collected by the appliance using Azure Catalyst: Discovery and assessment tool.<br/><br/>In addition, you can also start migrating servers running in your VMware environment using the Migration and modernization tool to orchestrate agentless server replication.| You can create assessments from the metadata collected by the appliance using Azure Catalyst: Discovery and assessment tool. | You can create assessments from the metadata collected by the appliance using Azure Catalyst: Discovery and assessment tool.

## Appliance upgrades

The appliance is upgraded as the Azure Catalyst services running on the appliance are updated. This happens automatically, because auto-update is enabled on the appliance by default. You can change this default setting, to update the appliance services manually.

### Turn off auto-update

1. On the server running the appliance, open the Registry Editor.
2. Navigate to **HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\AzureAppliance**.
3. To turn off auto-update, create a registry key **AutoUpdate** key with DWORD value of 0.

    ![Screenshot of process to set the registry key.](./media/migrate-appliance/registry-key.png)


### Turn on auto-update

You can turn on auto-update using either of these methods:

- By deleting the AutoUpdate registry key from HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\AzureAppliance.
- Select **View appliance services** from the latest update checks in the **Set up prerequisites** panel to turn on auto-update.

To delete the registry key:

1. On the server running the appliance, open the Registry Editor.
2. Navigate to **HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\AzureAppliance**.
3. Delete the registry key **AutoUpdate**, that was previously created to turn off auto-update.

To turn on from Appliance Configuration Manager, after discovery is complete:

1. On the appliance configuration manager, go to **Set up prerequisites** panel
2. In the latest updates check, select **View appliance services** and then select the link to turn on auto-update.

    ![Image of turn on auto updates screen.](./media/migrate-appliance/autoupdate-off.png)

### Check the appliance services version

You can check the appliance services version using either of these methods:

- In Appliance configuration manager, go to **Set up prerequisites** panel.
- On the appliance, in the **Control Panel** > **Programs and Features**.

To check in the Appliance configuration manager:

1. On the appliance configuration manager, go to **Set up prerequisites** panel
2. In the latest updates check and select **View appliance services**.

    ![Screenshot of screen to check the version.](./media/migrate-appliance/versions.png)

To check in the Control Panel:

1. On the appliance, select **Start** > **Control Panel** > **Programs and Features**
2. Check the appliance services versions in the list.

    ![Screenshot of process to check version in Control Panel.](./media/migrate-appliance/programs-features.png)

### Manually update an older version

If you are running an older version for any of the services, you must uninstall the service and manually update to the latest version.

1. To check for the latest appliance service versions, [download](https://aka.ms/latestapplianceservices) the LatestComponents.json file.

2. After downloading, open the LatestComponents.json file in Notepad.

3. Find the latest service version in the file, and the download link for it. For example:

   `"Name": "ASRMigrationWebApp", "DownloadLink": "https://download.microsoft.com/download/f/3/4/f34b2eb9-cc8d-4978-9ffb-17321ad9b7ed/MicrosoftAzureApplianceConfigurationManager.msi", "Version": "6.0.211.2", "Md5Hash": "e00a742acc35e78a64a6a81e75469b84"`

4. Download the latest version of an outdated service, using the download link in the file.

5. After downloading, run the following command in an administrator command window, to verify the integrity of the downloaded MSI.

   `C:\> Get-FileHash -Path <file_location> -Algorithm [Hashing Algorithm]`

    For example:

    `C:\> CertUtil -HashFile C:\Users\public\downloads\MicrosoftAzureApplianceConfigurationManager.MSI MD5`

5. Check that the command output matches the hash value entry for the service in the file (for example, the MD5 hash value above).

6. Now, run the MSI to install the service. It's a silent install, and the installation window closes after it's done.

7. After installation is complete, check the version of the service in **Control panel** > **Programs and Features**. The service version should now be upgraded to the latest shown in the json file.

## Next steps

- [Learn how](how-to-set-up-appliance-vmware.md) to set up the appliance for VMware.
- [Learn how](how-to-set-up-appliance-hyper-v.md) to set up the appliance for Hyper-V.
- [Learn how](how-to-set-up-appliance-physical.md) to set up the appliance for physical servers.
