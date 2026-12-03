---
title: Azure Confidential Computing Products
description: Compare Azure confidential computing offerings across virtual machines, containers, services, and related security features.
author: sgallagher
ms.service: azure-confidential-computing
ms.topic: overview
ms.date: 12/03/2026
ms.author: sgallagher
# Customer intent: As an IT security professional, I want to evaluate Azure's confidential computing offerings, so that I can ensure robust data protection and compliance for sensitive workloads in the cloud.
---

# Azure offerings

Azure confidential computing helps protect data while it's being processed, from infrastructure you manage to fully managed services. Choose the approach that fits your workload and the level of control you need:

- **Virtual machines and containers**: Run your applications in hardware-backed trusted execution environments, including workloads that need GPU acceleration.
- **Confidential services**: Use data, AI, and messaging services that integrate confidential computing to protect data in use.
- **Supplementary offerings**: Support your workloads with key protection, attestation, and integrations for desktop, batch, migration, and backup scenarios.

The Azure confidential computing portfolio was updated at [Ignite 2026](https://news.microsoft.com/events/ignite/2026/book-of-news/). The portfolio groups offerings into services, containers, and infrastructure. In the diagram, **New** identifies offerings introduced at Ignite 2026, and **Updated** identifies offerings updated at Ignite 2026. Availability varies by region. Tech showcases aren't generally available services.

:::image type="content" source="media/overview-azure-products/confidential-computing-product-line.png" alt-text="Diagram of the Azure confidential computing portfolio, updated at Ignite 2026, grouped into services, containers, and infrastructure, with availability and new or updated offerings. The following sections describe the products and their status." lightbox="media/overview-azure-products/confidential-computing-product-line.png":::

## Virtual machines and containers

Azure supports confidential workloads with [AMD SEV-SNP](https://www.amd.com/en/developer/sev.html) and [Intel Trust Domain Extensions (TDX)](https://www.intel.com/content/www/us/en/developer/tools/trust-domain-extensions/overview.html). These technologies help protect code and data while they're in use. Both AMD SEV-SNP and Intel TDX confidential VMs support lift-and-shift migration scenarios.

### CPU infrastructure

- **AMD SEV-SNP confidential VMs (generally available)**: [DCasv5](/azure/virtual-machines/dcasv5-dcadsv5-series) and [ECasv5](/azure/virtual-machines/ecasv5-ecadsv5-series) provide memory protection against privileged access. [DCasv6](/azure/virtual-machines/sizes/general-purpose/dcasv6-series) and [ECasv6](/azure/virtual-machines/sizes/memory-optimized/ecasv6-series) are also generally available and provide higher performance.
- **New: AMD EPYC "Turin" processor v7 confidential VMs (gated preview)**: These v7 confidential VMs are based on AMD EPYC "Turin" processors.
- **Updated: Intel TDX confidential VMs (generally available)**: [DCesv6](/azure/virtual-machines/sizes/general-purpose/dcesv6-series) and [ECesv6](/azure/virtual-machines/ecesv6-series) provide VM-level confidentiality for general-purpose and memory-optimized workloads.
- **New: Intel TDX v7 confidential VMs with TDX Connect (tech showcase)**: Intel TDX v7 confidential VMs with TDX Connect are being showcased.
- **New: Azure Local AMD SEV-SNP confidential VMs (public preview)**: AMD SEV-SNP confidential VMs are available on Azure Local in public preview. For Azure Local confidential computing updates, see [What's new in Azure confidential computing at Ignite 2026](https://techcommunity.microsoft.com/blog/AzureConfidentialComputingBlog/what%E2%80%99s-new-in-azure-confidential-computing-%E2%80%94-ignite-2026/4573909).
- **New: Azure Confidential Enclaves (preview)**: Azure Confidential Enclaves creates a smaller trusted execution environment within a broader VM, helping narrow the components that must be trusted and verified.

### GPU infrastructure

- **Confidential GPU VMs (generally available)**: [NCCadsH100v5](/azure/virtual-machines/sizes/gpu-accelerated/nccadsh100v5-series) combine GPU acceleration with linked CPU and GPU TEEs for sensitive AI and machine learning workloads.
- **New: NVIDIA Vera Rubin NVL72 confidential bare metal (tech showcase)**: Confidential bare metal with NVIDIA Vera Rubin NVL72 is being showcased.

**VR72 multi-GPU confidential computing is in preview**, opening a path to protect large AI models that extend beyond a single GPU. See the [Ignite 2026 confidential computing announcement](https://aka.ms/acc-ignite2026).

### Kubernetes containers

- **Updated: Confidential AKS worker nodes (generally available)**: [Confidential VM Azure Kubernetes Service (AKS) worker nodes](/azure/confidential-computing/confidential-node-pool-aks) run Kubernetes worker nodes on confidential VMs.
- **Updated: Confidential containers on AKS (Kata CoCo) (preview)**: AKS Kata Confidential Containers (CoCo) creates a smaller trusted execution environment within a broader VM. This helps narrow what you must trust and verify rather than trusting the entire surrounding system. For background on confidential container isolation and security policies, see [confidential containers](confidential-containers.md).
- **Confidential containers on Azure Red Hat OpenShift (generally available)**: [Deploy confidential containers on Azure Red Hat OpenShift](https://docs.redhat.com/en/documentation/openshift_sandboxed_containers/1.12/html/deploying_confidential_containers_on_microsoft_azure_red_hat_openshift/index) to protect containerized workloads with confidential computing.

### Serverless containers

- **Confidential containers on Azure Container Instances (generally available)**: [Confidential containers on Azure Container Instances](/azure/container-instances/container-instances-confidential-overview) provide container-level integrity and attestation with [confidential computing enforcement (CCE) policies](/azure/container-instances/container-instances-confidential-overview#confidential-computing-enforcement-policies).
- **Azure Container Apps, including Azure Functions (generally available)**: [Confidential compute in Azure Container Apps](/azure/container-apps/confidential-compute) uses DC-series dedicated workload profiles to protect containerized workloads. [Azure Functions on Azure Container Apps](/azure/container-apps/functions-overview) can use these profiles to run event-driven function apps on confidential compute infrastructure.

## Confidential services

Azure also provides first-party platform and software services built on confidential computing. These offerings span data, collaboration and trust, AI, and foundational services.

### Data services

- **Azure Database for PostgreSQL (generally available)**: [Confidential computing for Azure Database for PostgreSQL](/azure/postgresql/security/security-confidential-computing) protects database workloads by running on confidential compute infrastructure. AMD v6 confidential compute for Azure Database for PostgreSQL is generally available, helping protect data in use for sensitive database workloads.
- **Updated: SQL Server on Azure confidential VMs (generally available)**: [Deploy SQL Server to an Azure confidential VM](/azure/azure-sql/virtual-machines/windows/sql-vm-create-confidential-vm-how-to) to protect SQL Server workloads while data is in use.
- **SQL Always Encrypted with secure enclaves (generally available)**: [Always Encrypted with secure enclaves](/sql/relational-databases/security/encryption/always-encrypted-enclaves) enables protected query processing inside a TEE.
- **Azure Databricks on confidential VMs (generally available)**: [Configure Azure Databricks compute](/azure/databricks/compute/configure) with confidential VM types to protect lakehouse workloads.
- **Azure Data Explorer on confidential VMs (public preview)**: The [confidential VM option for Azure Data Explorer](https://techcommunity.microsoft.com/blog/azuredataexplorer/confidential-vm-option-for-azure-data-explorer--public-preview-release/3827343) helps protect analytics workloads during processing.
- **Azure confidential ledger (generally available)**: [Azure confidential ledger](/azure/confidential-ledger/overview) is a tamper-evident, write-once store for sensitive records and audit scenarios.

### Collaboration and trust

- **Azure Confidential Clean Rooms (gated preview)**: [Azure Confidential Clean Rooms](confidential-clean-rooms.md) enables multiparty collaboration and analysis of sensitive data in a protected environment, helping protect each participant's sensitive raw data from other collaborators and cloud operators.
- **New: Project Nova zero-knowledge proofs (tech showcase)**: Project Nova showcases zero-knowledge proofs.

### AI services

- **Azure AI Search (generally available)**: [Enable confidential computing for Azure AI Search](/azure/search/search-security-best-practices#optional-enable-confidential-computing) to protect search workloads during processing.
- **Confidential inferencing with Azure OpenAI Whisper (private preview)**: [Confidential inferencing with the Azure OpenAI Whisper model](https://techcommunity.microsoft.com/blog/azureconfidentialcomputingblog/azure-ai-confidential-inferencing-technical-deep-dive/4253150) supports protected inferencing with TEEs, encrypted prompts, user anonymity, and OHTTP.

### Foundational services

- **Azure Service Bus Premium (generally available)**: [Confidential computing for Azure Service Bus](/azure/service-bus-messaging/confidential-computing) protects messaging data in use for queues, topics, and subscriptions. Enable it when creating a Premium namespace without changing application code. For more information, see the [Service Bus Premium general availability announcement](https://techcommunity.microsoft.com/blog/messagingonazureblog/announcing-general-availability-of-confidential-computing-for-azure-service-bus-/4517931).
- **Azure Event Hubs Dedicated (generally available)**: [Confidential computing for Azure Event Hubs](/azure/event-hubs/confidential-computing) protects event data in use with hardware-based isolation. Enable it when creating a Dedicated namespace without changing application code. For more information, see the [Event Hubs Dedicated announcement](https://techcommunity.microsoft.com/blog/messagingonazureblog/protect-your-streaming-data-in-use-confidential-computing-for-azure-event-hubs-d/4515219).
- **Updated: Azure Event Grid (public preview)**: Confidential computing support for [Azure Event Grid](/azure/event-grid/overview) brings data-in-use protection to event distribution. The linked product overview describes Event Grid; confidential computing support is in public preview.
- **Azure Application Gateway Confidential Compute (public preview)**: [Confidential computing for Azure Application Gateway](/azure/application-gateway/confidential-compute-overview) extends confidential computing protection to the application delivery layer, helping protect sensitive data while the gateway processes traffic. It retains key Application Gateway capabilities, including TLS termination, Web Application Firewall (WAF) inspection, and request routing.

Availability varies by service, tier, and region. Check the linked product documentation for supported configurations and limitations.

## How Microsoft uses Azure confidential computing

Microsoft uses Azure confidential computing in first-party services and operations. These patterns align with the [Secure Future Initiative (SFI)](https://www.microsoft.com/en-us/trust-center/security/secure-future-initiative) principles: secure by design, secure by default, and secure in operations.

The [July 2026 SFI progress report](https://www.microsoft.com/en-us/trust-center/security/secure-future-initiative/sfi-progress-report-july-2026), Microsoft's fourth report, describes progress across the initiative: three objectives reached their target state, three objectives are nearing completion, and twelve objectives made significant progress. For Azure, the report highlights Azure Integrated HSM as strengthening hardware-rooted trust for cloud and AI workloads through hardware-backed cryptographic key protection and greater transparency across published firmware, drivers, and software components.

Examples of Microsoft use include:

- **Microsoft Entra ID**: Protect key material and identity infrastructure workloads to reduce unauthorized access risk.
- **Microsoft cryptographic and code-signing services**: Isolate sensitive signing and cryptographic operations in TEEs to support high-volume service transactions.
- **Data and analytics workflows (including Azure Databricks)**: Run analytics pipelines on confidential VMs to help protect data during processing.
- **Privacy Sandbox workloads**: Apply hardware-backed isolation to improve user privacy while preserving platform functionality.
- **Payment processing workloads (including Microsoft Pay)**: Protect payment data while it is being processed.
- **End-user computing scenarios (including Azure Virtual Desktop)**: Cryptographically isolate guest workloads in high-risk and highly regulated access scenarios.

Common benefits from these deployments include:

- Reduced exposure of sensitive data in memory by processing data inside hardware-backed TEEs.
- Lower insider and operator-access risk through attestation, policy enforcement, and workload isolation.
- Stronger compliance posture for identity, payments, and privacy-sensitive scenarios.
- Broader "encrypt data in use" patterns across platform and application services.

For the published status and customer guidance, see the [July 2026 SFI progress report](https://www.microsoft.com/en-us/trust-center/security/secure-future-initiative/sfi-progress-report-july-2026) and [full report (PDF)](https://go.microsoft.com/fwlink/?LinkId=2371118). Check the [SFI hub](https://www.microsoft.com/en-us/trust-center/security/secure-future-initiative) for subsequent updates.

## Supplementary offerings

Azure provides security infrastructure and workload integrations alongside confidential VMs and GPUs.

### Security infrastructure

- **Azure Integrated HSM (generally available)**: [Azure Integrated HSM](https://techcommunity.microsoft.com/blog/azurecompute/announcing-the-general-availability-of-azure-integrated-hardware-security-module/4517103) provides dedicated, low-latency, FIPS 140-3 Level 3 key protection in Azure infrastructure.
- **Azure Key Vault Managed HSM (generally available)**: [Azure Key Vault Managed HSM](/azure/key-vault/managed-hsm/) provides a single-tenant, standards-compliant HSM service for key protection.
- **Microsoft Azure Attestation (generally available)**: [Azure Attestation](/azure/attestation/overview) provides remote attestation for TEEs and verifies workload integrity.
- **New: Large OS Disk Encryption for confidential VM migration (generally available)**: Large OS disk encryption support is available for confidential VM migration.
- **New: Confidential Data Disk Encryption (private preview)**: Confidential data disk encryption is a new security infrastructure capability in private preview.
- **New: Azure Boost Confidential Device (ABCD) (private preview)**: Azure Boost Confidential Device is a new security infrastructure offering in private preview.

### Workloads and operations

- **Azure Virtual Desktop on confidential VMs (generally available)**: [Deploy Azure Virtual Desktop](/azure/virtual-desktop/deploy-azure-virtual-desktop?tabs=portal) on confidential VMs to help protect desktop sessions with encryption in memory and hardware-backed trust.
- **Azure Batch on confidential VMs (generally available)**: Run batch workloads on confidential VMs. Use the [Batch pool VM size guidance](/azure/batch/batch-pool-vm-sizes) to check supported VM sizes in your region.
- **Azure Catalyst support for confidential VMs (generally available)**: [Migrate on-premises Windows and Linux VMs to Azure confidential VMs](/azure/migrate/migrate-to-trusted-launch-virtual-machines-with-azure-migrate) by using Azure Catalyst.
- **Azure Backup support for confidential VMs (public preview)**: [Back up confidential VMs by using Azure Backup](/azure/backup/confidential-vm-backup) to protect supported OS-disk encrypted confidential VMs with platform-managed or customer-managed keys. Review the product support matrix for supported VM series, regions, and backup and restore capabilities.

### Related security capabilities

Related security capabilities include:

- [Trusted Launch](/azure/virtual-machines/trusted-launch) adds secure boot, virtual trusted platform module, and boot integrity monitoring to Generation 2 VMs.
- [Trusted Hardware Identity Management](../security/fundamentals/trusted-hardware-identity-management.md) manages TEE certificate caches in Azure and provides trusted computing base information for attestation baselines.

## What's new in Azure confidential computing

### Microsoft Ignite 2026 highlights

The latest [Ignite 2026 updates](https://news.microsoft.com/events/ignite/2026/book-of-news/) include the following confidential computing capabilities:

- **Protect larger AI models**: VR72 multi-GPU confidential computing, in preview, extends the confidential computing AI roadmap to models that span multiple GPUs.
- **Reduce the trusted computing base**: Azure Confidential Enclaves and AKS Kata CoCo confidential containers, in preview, create smaller trusted execution environments within a broader VM. This reduction makes it easier for customers to trust and verify the surrounding system.
- **Collaborate without exposing raw data**: Azure Confidential Clean Room, in preview, enables multiparty analytics while helping protect participants' sensitive raw data from other collaborators and cloud operators.
- **Protect PostgreSQL data in use**: AMD v6 confidential compute for Azure Database for PostgreSQL is generally available.

For details, see the [confidential computing announcement](https://aka.ms/acc-ignite2026) and the [PostgreSQL on Azure announcement](https://aka.ms/Ignite26/Postgres_on_Azure). Regional availability and supported configurations vary; use the product documentation to confirm deployment requirements.

<!-- Replace with an Ignite 2026 video when it is available on YouTube.
> [!VIDEO https://medius.microsoft.com/video/asset/HIGHMP4/e959dc6a-bb39-46a9-84c5-b2620675b658?referrer=Microsoft+Build-%2Fen-US%2Fsessions%2FBRK226&mhid=build&loc=en-us#t=1741,2285]
-->

## Related content

- [Start with Azure confidential computing code samples on GitHub](https://aka.ms/accsamples)
- [Learn common confidential computing scenarios](use-cases-scenarios.md)
