---
title: Insights In Azure Catalyst - Assess, risks, and plan Cloud migration
description: Discover how Azure Catalyst's Insights (preview) feature helps identify vulnerabilities, end-of-support software, and missing security tools in your datacenter. Plan secure and efficient cloud migrations with early risk visibility and actionable insights.
author: ankitsurkar06
ms.author: ankitsurkar
ms.service: azure-migrate 
ms.topic: how-to 
ms.date: 09/19/2025
ms.custom: engagement-fy24 
ms.update-cycle: 180-days
monikerRange: migrate
# Customer intent: IT administrators and cloud architects use the Insights (preview) feature in Azure Catalyst to identify and mitigate security risks in their datacenter during cloud migration planning. This helps them assess vulnerabilities, outdated software, and missing security tools to ensure a secure and efficient migration to Azure
---

# Insights in Azure Catalyst (preview)

This article describes the **Insights** (preview) feature in Azure Catalyst, which provides security assessment of the infrastructure and software inventory discovered in your datacenter.

## Key benefits of Insights: What users gain 

- Review security risks in your datacenter early during migration planning.
- Plan mitigation to fix security issues and make your migration to Azure smooth and secure.
- Identify and plan upgrade of Windows and Linux servers with end of support operating system, end of support software and pending updates. 
- Detect vulnerabilities in servers, databases, web apps and discovered software and take action to remediate risks.
- Identify servers without security or patch management software, and plan to configure [Microsoft Defender for Cloud](/azure/defender-for-cloud/) and [Azure Update Manager](../update-manager/overview.md).
- Review and plan upgrade of databases running on end of support database platform and web apps with end of support runtime.

## Security Insights data

Azure Catalyst currently focuses on a core set of security risk areas. Each area corresponds to a specific security insight. The following table summarizes the available insights data: 

| Resource | Security Insight | Details | 
| --- | --- | --- | 
| Servers | With security risks | Servers are flagged if they have at least one of the following security risks: End-of-support operating system, End-of-support software, Known vulnerabilities (CVEs), Missing security or patch management software, Pending critical or security updates | 
|  | OS end of support | Servers with end of support Operating system. | 
|  | Software end of support | Servers with end of support Software discovered in Azure Catalyst. | 
|  | With vulnerabilities | Servers with known vulnerability (CVE) in OS and discovered Software. | 
|  | Missing security software | Servers without any discovered software belonging to Security software category. | 
|  | Missing patch management software | Servers without any discovered patch management software. | 
|  | Pending updates | Servers with pending updates or patches. | 
| Software | With security risks | Software with at least one of the security risks – end of support, vulnerabilities. | 
|  | End of support | Software declared end of support by vendor. | 
|  | With vulnerabilities| Software with known vulnerability (CVE). | 
| Databases | With security risks | Database with at least one of the security risks in database platform – end of support, vulnerabilities. | 
|  | End of support | Databases with end of support database platform. | 
|  | With vulnerabilities| Databases with known vulnerability (CVE) in database platform. | 
| Web apps | With security risks | Web apps with at least one of the security risks in framework/runtime – end of support, vulnerabilities. | 
|  | End of support | Web apps with end of support framework/runtime. | 
|  | With vulnerabilities| Web apps with known vulnerability (CVE) in framework/runtime. | 

## How are Insights derived

Azure Catalyst identifies potential security risks in your datacenter using software inventory data collected through the [Azure Catalyst appliance discovery process](how-to-review-discovered-inventory.md#deploy-and-configure-the-azure-migrate-appliance). When you run a discovery of your on-premises environment, you usually provide guest credentials for your Windows and Linux servers. This allows the tool to collect information about installed software, operating system configuration, and pending updates. Azure Catalyst processes this data to generate key security insights without needing additional credentials or permissions.

>[!Note]
> Azure Catalyst does not install additional agents or runs a deep scan of your environment. Security insights are limited to software and operating system data discovered through the Azure Catalyst appliance quick discovery. It analyzes the collected software inventory data and cross-references it with publicly available vulnerability and support lifecycle databases to highlight security risks in your datacenter.

Security risks are derived through a series of following analyses:

- **End-of-support**: Azure Catalyst checks the versions of discovered Operating system, software, database platform and web app runtime against the publicly available [endoflife.date](https://endoflife.date/) repository. All end of life data is refreshed every 7 days. If software is found to be end of support (meaning the vendor no longer provides security updates), it flags it as a security risk. Similarly, a database instance is flagged as security risk if the database platform is end of support. Likewise, a web app is marked with security risk when it is built on a framework/runtime that is no longer supported. Identifying unsupported resources early helps you plan upgrade or mitigation as part of your cloud migration.

- **Vulnerabilities**: Azure Catalyst identifies installed software and operating system (OS) for each server. It maps the discovered software, OS, database platform and web app runtime to CPE nomenclature (Common Platform Enumeration) using AI model, which provides a unique identification for each  version. Azure Catalyst stores only software metadata (name, publisher, version) and doesn't capture any organization-specific information. It correlates the CPE names with known CVE IDs (Common Vulnerabilities and Exposures). CVE IDs are unique identifiers assigned to publicly disclosed cybersecurity vulnerabilities and help organizations identify and track vulnerabilities in a standard way. Refer to [CVE](https://www.cve.org/) for more details. Information about CVE IDs and related software comes from the publicly available [National Vulnerability Database](https://nvd.nist.gov/) (NVD), managed by NIST. This helps identify vulnerabilities in the software, operating system, database instance and web app. Each vulnerability is categorized by risk level (Critical, High, Medium, Low) based on the [CVSS](https://nvd.nist.gov/vuln-metrics/cvss) score provided by NVD. This feature uses the NVD API but is not endorsed or certified by the NVD. All CVE data from NVD is refreshed every 7 days. 

- **Pending updates for servers**: Azure Catalyst identifies machines that are not fully patched or updated based on [Windows Update](/windows/deployment/update/windows-update-overview) metadata for Windows servers and Linux package manager metadata for Linux servers. It also retrieves the classification of these updates (Critical, Security, Other updates) and shows them for further consideration. Azure Catalyst refreshes data from Windows Updates and Linux package managers every 24 hours. This insight appears as Servers with pending security and critical updates, indicating that the server is not fully patched and should be updated.

- **Missing security and patch management software**: Azure Catalyst classifies software by processing its name and publisher into predefined categories and sub categories. [Learn more](/previous-versions/azure/migrate/how-to-discover-applications#software-classification--potential-targets). It identifies unprotected servers that lack *Security & Compliance* software identified through software inventory. For example, if the software inventory indicates a server without software in categories such as, antivirus, threat detection, SIEM, IAM, or patch management, Azure Catalyst flags the server as a potential security risk.

Azure Catalyst updates security insights whenever it refreshes discovered software inventory data. The platform updates insights when you run a new discovery or when the Azure Catalyst appliance sends inventory updates. You usually run a full discovery at the start of a project and may do periodic re-scans before finalizing an assessment. Any system changes, such as, new patches or software reached end-of-life, will reflect in the updated security insights.

### Calculate number of security risks

Use the following formula to calculate number of security risks for a server: 

OS end-of-support flag + Software end-of-support flag + Number of vulnerabilities + Number of pending critical and security updates + Security software flag + Patch management software flag

   - **OS end-of-support flag** = 1 if the server operating system is at end of support; otherwise, 0.
   - **Software end-of-support flag** = 1 if the software is end of support; otherwise, 0.
   - **Number of vulnerabilities** = Count of CVEs identified for the server.
   - **Number of pending critical and security updates** = Pending updates for Windows and Linux servers that are classified as Critical or Security.
   - **Security software flag** = 1 if no software belonging to the Security category was discovered on the server; otherwise, 0.
   - **Patch management software flag** = 1 if no software belonging to the Patch Management sub-category was discovered on the server; otherwise, 0. 

On similar lines, number of security risks for a database instance is calculated as:
Database platform end-of-support flag + Number of vulnerabilities

- **Database platform end-of-support flag** = 1 if the database platform is end of support; otherwise, 0.
- **Number of vulnerabilities** = Count of CVEs identified for the Database platform.

In the same way, number of security risks for a web app is calculated as:
Runtime end-of-support flag + Number of vulnerabilities

- **Runtime end-of-support flag** = 1 if the web app runtime version is end of support; otherwise, 0.
- **Number of vulnerabilities** = Count of CVEs identified for the runtime version.

>[!Note]
> Security insights in Azure Catalyst help guide and highlight potential security risks in the datacenter. They are not meant to be compared with specialized security tools. We recommend to adopt Azure services such as, [Microsoft Defender for Cloud](/azure/defender-for-cloud/) and [Azure Update Manager](../update-manager/overview.md) for comprehensive protection of your hybrid environment.

## Prerequisites for reviewing Insights 

Ensure the following prerequisites are met for generating complete Insights:

- Use [appliance-based discovery in Azure Catalyst](how-to-review-discovered-inventory.md) to review Insights. It might take up to 24 hours after discovery to generate Insights.[Import-based discovery](discovery-methods-modes.md) isn't supported.
- Use an existing project or create an [Azure Catalyst project using portal](quickstart-create-project.md) in any of the public regions supported by Azure Catalyst. This capability is currently not supported in Government clouds.
- Ensure guest discovery features are enabled on the appliance(s).
- Ensure there are no software discovery issues. Go to [Action Center](centralized-issue-tracking.md) in Azure Catalyst project to filter issues for software inventory. 
- Ensure Software inventory is gathered actively for all servers at least once in last 30 days.

## Review Insights 

To review insights in Azure Catalyst:

1. Go to the **[Azure Catalyst](https://portal.azure.com)** portal.
1. Select your project from **All Projects**.
1. In the left menu, select **Explore inventory** > **Insights (preview)** to review security insights for the selected project. This page provides a summary of security risks across discovered servers and software. 

    :::image type="content" source="./media/security-insights-overview/insights-preview.png" alt-text="Screenshot shows the security risks across discovered servers and software." lightbox="./media/security-insights-overview/insights-preview.png":::

1. Select any insight to review detailed information. The **Summary card** highlights critical security risks in your datacenter that need immediate attention. It identifies:
    - Servers with critical vulnerabilities that benefit from enabling Microsoft Defender for Cloud after migration. 
    - Servers running end-of-support operating systems, recommending upgrades during migration.
    - The number of servers with pending critical and security updates, suggesting remediation using Azure Update Manager post-migration. 
    You can tag servers with critical risks to support effective planning and mitigation during modernization to Azure.

    :::image type="content" source="./media/security-insights-overview/summary-card.png" alt-text="Screenshot shows the summary of critical security risks in the datacenter that needs attention." lightbox="./media/security-insights-overview/summary-card.png":::

### Review Server risk assessment

The **Servers card** shows a summary of all discovered servers with security risks. A server is considered at risk if it has at least one of the following issues:

  - End-of-support operating system
  - End-of-support software
  - Known vulnerabilities (CVEs) in installed software or OS
  - Missing security or patch management software
  - Pending critical or security updates

    :::image type="content" source="./media/security-insights-overview/servers-card.png" alt-text="Screenshot shows the summarized view of all servers with security risks out of total discovered servers." lightbox="./media/security-insights-overview/servers-card.png":::

### Review Software risk assessment 

The **Software card** shows a summary of all discovered software with security risks. Software is flagged to be at risk if it is either end-of-support or has known vulnerabilities (CVEs). The card displays the number of end-of-support software and software with vulnerabilities as fractions of the total software with security risks.

:::image type="content" source="./media/security-insights-overview/software-card.png" alt-text="Screenshot provides aggregated view of all software with security risks out of total discovered software." lightbox="./media/security-insights-overview/software-card.png":::

### Review Database risk assessment 

The **Database instances card** shows a summary of all database instances with security risks. Database instance is flagged to be at risk if its database platform is either end-of-support or has known vulnerabilities (CVEs). The card displays the number of database instances on end-of-support platform and database instances with vulnerabilities as fractions of total database instances with security risks.

:::image type="content" source="./media/security-insights-overview/database-risk-assessment.png" alt-text="Screenshot shows database instances with security risks." lightbox="./media/security-insights-overview/database-risk-assessment.png":::

### Review Web apps risk assessment 

The **Web apps card** shows a summary of all web apps with security risks. Web app is flagged to be at risk if its runtime is either end-of-support or has known vulnerabilities (CVEs). The card displays the number of web apps with end-of-support runtime and web apps with vulnerabilities as fractions of total web apps with security risks.

:::image type="content" source="./media/security-insights-overview/review-web-app-risk-assessment.png" alt-text="Screenshot shows web app risk with security risks." lightbox="./media/security-insights-overview/review-web-app-risk-assessment.png":::

## Review detailed Security Insights 

To review detailed security risks for Servers, Software, Database instances and Web apps, perform the following actions:

### Review Servers with security risks

To review detailed security risks for servers, follow these steps:

1. Go to the **Insights** (preview) pane.
1. In the **Servers card**, select the link that shows the number of servers with security risks.

    :::image type="content" source="./media/security-insights-overview/servers-risk-type.png" alt-text="Screenshot shows the servers with security risks." lightbox="./media/security-insights-overview/servers-risk-type.png":::

1. You can view the detailed list of discovered servers, apply tags to support migration planning, and export the server data as a .csv file.

    :::image type="content" source="./media/security-insights-overview/servers-with-security-risks.png" alt-text="Screenshot shows the detailed list of discovered servers." lightbox="./media/security-insights-overview/servers-with-security-risks.png":::

### View Servers by security risk

To view servers with specific security risks, go to the **Insights (preview)** pane. On the **Servers card**, you see and select a detailed list of servers affected by the following issues:

 - End-of-support operating systems
 - End-of-support software
 - Known vulnerabilities (CVEs) in installed software or operating systems
 - Missing security or patch management tools

:::image type="content" source="./media/security-insights-overview/servers-impacted.png" alt-text="Screenshot shows the detailed list of servers impacted by each security risk." lightbox="./media/security-insights-overview/servers-impacted.png":::

Alternatively, you can filter servers with security risks from the **Explore inventory** > **All inventory** and **Explore inventory** > **Infrastructure** pane.

:::image type="content" source="./media/security-insights-overview/server-filters-with-security-risks.png" alt-text="Screenshot shows how to filter servers with security risks." lightbox="./media/security-insights-overview/server-filters-with-security-risks.png":::

### Review Software with security risks 

To review software with identified security risks, follow these steps:

1. Go to the **Insights** (preview) pane.
1. In the **Software** card, select the link that shows the number of software items with security risks.

    :::image type="content" source="./media/security-insights-overview/software-with-security-risks.png" alt-text="Screenshot shows the number of software security risks." lightbox="./media/security-insights-overview/software-with-security-risks.png":::

1. You can view the detailed list of discovered software, examine associated metadata, and export the data as a .csv file.

    :::image type="content" source="./media/security-insights-overview/metadata-export-view.png" alt-text="Screenshot shows detailed list of discovered software and its metadata." lightbox="./media/security-insights-overview/metadata-export-view.png":::

1. To view software with specific security risks, go to the **Insights** (preview) pane. Here, you see a detailed list of software affected due to the following issues:

    - End-of-support status
    - Known vulnerabilities (CVEs)

    :::image type="content" source="./media/security-insights-overview/software-impacted.png" alt-text="Screenshot shows detailed list of software impacted by each security risk." lightbox="./media/security-insights-overview/software-impacted.png":::

    Alternatively, you can filter end-of-support software and software with known vulnerabilities from the **Explore inventory** > **Software** pane.

    :::image type="content" source="./media/security-insights-overview/software-with-vulnerabilities.png" alt-text="Screenshot shows how to filter end of support software with vulnerabilities." lightbox="./media/security-insights-overview/software-with-vulnerabilities.png":::

### Review detailed Security Insights for a server 

To view detailed security insights for a specific server:

1. Go to the **Infrastructure** pane from the left menu and select the server you want to review.
1. Select the **Insights** (preview) tab.
    The tab displays security insights for the selected server, including: 
    - Operating system support status
    - Presence of security and patch management software
    - Pending critical and security updates
    - End-of-support software
    - Software with known vulnerabilities (CVEs)
    - The summary of the top five pending updates and top five vulnerabilities is provided to help prioritize remediation.

    :::image type="content" source="./media/security-insights-overview/pending-updates.png" alt-text="Screenshot shows the pending updates and vulnerabilities." lightbox="./media/security-insights-overview/pending-updates.png":::

### Review Database instances with security risks 

To review Database instances with identified security risks, follow these steps:

1. Go to the **Insights** (preview) pane.
1. In the **Database instances** card, select the link that shows the number of Database instances with security risks.

      :::image type="content" source="./media/security-insights-overview/database-instances.png" alt-text="Screenshot shows the database instances with security risks." lightbox="./media/security-insights-overview/database-instances.png":::

1. You can view the detailed list of database instances, examine associated metadata, and export the data as a .csv file.

   :::image type="content" source="./media/security-insights-overview/database-instances-across-workloads.png" alt-text="Screenshot shows the database instances across workloads." lightbox="./media/security-insights-overview/database-instances-across-workloads.png":::

1. To view database instances with specific security risks, go to the **Insights** (preview) pane. Here, you see a detailed list of database instances affected due to the following issues:

    - End-of-support database platform
    - Known vulnerabilities (CVEs) in database platform

    :::image type="content" source="./media/security-insights-overview/end-of-support-with-vulnerabilities.png" alt-text="Screenshot shows the database instances with security risks and vulnerabilities." lightbox="./media/security-insights-overview/end-of-support-with-vulnerabilities.png":::

### Review detailed Security Insights for a Database instance 

To view detailed security insights for a specific Database instance:

1. Go to the **Databases** pane from the left menu and select the database instance you want to review.
1. Select the **Insights** (preview) tab.
    The tab displays security insights for the selected database instance, including: 
    - Database platform support status
    - Known vulnerabilities (CVEs) in database platform

      
### Review Web apps with security risks 

To review web apps with identified security risks, follow these steps:

1. Go to the **Insights** (preview) pane.
1. In the **Web apps** card, select the link that shows the number of Web apps with security risks.

    :::image type="content" source="./media/security-insights-overview/web-apps-security-risks.png" alt-text="Screenshot shows the web apps with security risks along with vulnerabilities." lightbox="./media/security-insights-overview/web-apps-security-risks.png":::
  

1. You can view the detailed list of Web apps, examine associated metadata, and export the data as a .csv file.

   :::image type="content" source="./media/security-insights-overview/web-apps-across-workloads.png" alt-text="Screenshot shows the web apps with security risks across workloads." lightbox="./media/security-insights-overview/web-apps-across-workloads.png":::

1. To view Web apps with specific security risks, go to the **Insights** (preview) pane. Here, you see a detailed list of Web apps affected due to the following issues:

    - End-of-support runtime/framework
    - Known vulnerabilities (CVEs) in runtime/framework

    :::image type="content" source="./media/security-insights-overview/web-apps-end-of-support-vulnerabilities.png" alt-text="Screenshot shows the web apps with security risks along with end of support and vulnerabilities." lightbox="./media/security-insights-overview/web-apps-end-of-support-vulnerabilities.png":::

### Review detailed Security Insights for a Web app

To view detailed security insights for a specific Web app:

1. Go to the **Web apps** pane from the left menu and select the web app you want to review.
1. Select the **Insights** (preview) tab.
    The tab displays security insights for the selected web app, including: 
    - Runtime support status
    - Known vulnerabilities (CVEs) in runtime


## Manage permissions for Security Insights 

Security insights are enabled by default for all users. To manage access, create [custom roles](/azure/role-based-access-control/custom-roles-portal#step-3-basics) and remove the following permissions:

| Resource | Permissions | Description | 
| --- | --- | --- | 
| Pending updates | `Microsoft.OffAzure/hypervSites/machines/inventoryinsights/pendingupdates/*` | Read pending updates of Hyper-V site |
|  | `Microsoft.OffAzure/serverSites/machines/inventoryinsights/pendingupdates/*`| Read pending updates of physical server site |
|  | `Microsoft.OffAzure/vmwareSites/machines/inventoryinsights/pendingupdates/*` | Read pending updates of VMware machine |
| Vulnerabilities | `Microsoft.OffAzure/hypervSites/machines/inventoryinsights/vulnerabilities/*` | Read vulnerabilities of Hyper-V site |
|  | `Microsoft.OffAzure/serverSites/machines/inventoryinsights/vulnerabilities/*` | Read vulnerabilities of physical server site |
|  | `Microsoft.OffAzure/vmwareSites/machines/inventoryinsights/vulnerabilities/*` | Read vulnerabilities of VMware machine |


You can also implement built-in roles for Azure Catalyst to manage access to view Insights. [Learn more](/azure/migrate/prepare-azure-accounts)

Below error message is displayed when a user does not have permissions to view Insights:

:::image type="content" source="./media/security-insights-overview/permissions.png" alt-text="Screenshot shows that you don't have permissions to view." lightbox="./media/security-insights-overview/permissions.png":::

>[!Note]
> Support status for operating systems and software is a machine-level property. User access to this information is determined by the permissions assigned at the machine level.

## Explore Azure services to mitigate security risks

Azure offers integrated solutions to identify and mitigate security risks and strengthen cloud security posture:

- [Microsoft Defender for Cloud](/azure/defender-for-cloud/defender-for-cloud-introduction) delivers unified security management and advanced threat protection. It continuously evaluates resources for misconfigurations and vulnerabilities, providing actionable recommendations to harden your infrastructure. By aligning with industry compliance standards, it ensures your resources remain secure and compliant.
- [Azure Update Manager](/azure/update-manager/overview) streamlines operating system patching without additional infrastructure. It automates update schedules to minimize security risks from unpatched systems and offers detailed compliance reporting. With granular control over deployments, it helps maintain system integrity and resilience against evolving threats.

## Next steps

- Learn more about [permissions in Azure Catalyst](/azure/role-based-access-control/permissions/migration#microsoftmigrate).
- Learn more about [Security cost in Business case](concepts-business-case-calculation.md).
- Learn more about [Assessments](concepts-overview.md).
