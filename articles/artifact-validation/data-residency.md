---
title: Data residency in Azure Artifact Validation Service
description: Learn where Azure Artifact Validation Service processes and stores data, how region selection works, and how retention and deletion apply.
ms.date: 11/23/2026
ms.service: azure-resource-manager
ms.topic: concept-article
ms.custom: references_regions
author: vishalvms06
ms.author: vvarshney
---

# Data residency in Azure Artifact Validation Service

Azure Artifact Validation Service lets you validate VM images and related artifacts against Azure security and quality tests before publishing them. This article explains where the service processes and stores data and which settings and deletion operations you control.

## How region selection works

Azure Artifact Validation Service is a regional Azure Resource Manager service:

- You choose an Azure region (`location`) when creating a validation resource.
- The service endpoint in that region orchestrates validation runs for the resource.
- If you choose a service region that isn't supported, Azure Resource Manager rejects the request with an unsupported-location error. The service doesn't substitute another region for that resource.

To keep validation within a specific geography, choose a service region in that geography and align the source image location and test-resource region with your requirements. The service-resource `location` and the region you select for test resources are separate settings.

<a id="supported-regions-in-public-preview"></a>

## Supported regions in preview

| Region | Azure geography |
| ------ | --------------- |
| Central US | United States |
| North Central US | United States |
| South Central US | United States |
| Sweden Central | Europe |
| Japan East | Japan |
| Australia East | Australia |

Preview isn't available in Azure Government, Azure operated by 21Vianet, or other sovereign clouds. Confirm subscription availability as described in [Prerequisites](setup.md#1-check-availability).

## Where validation tests run

When you start a run, the service orchestrates the selected test suites against your artifact:

- **Subscription:** a Microsoft first-party application uses the permissions you grant to create temporary VMs, networking, storage, and other required test resources in your Azure subscription. These resources consume your quota and are billed to your subscription.
- **Test-resource region:** test resources are created in the region you specify for those resources. Check the selected test version's declared inputs and guidance for the applicable setting; don't assume the Azure Resource Manager resource `location` sets every provider's test-resource region.
- **Defender-backed scanning:** vulnerability and malware tests that use Microsoft Defender for Cloud require it to be enabled in your subscription and follow Defender's data residency commitments. See [Defender setup](setup.md#enable-microsoft-defender-for-malware-and-vulnerability-scanning) for the applicable tests and plans.
- **Image copies:** temporary image copies made for a validation run are deleted after the run completes. Your source VHD remains under your control; service cleanup doesn't delete it.

## EU Data Boundary

For validation resources created in Sweden Central, the service stores and processes customer content, validation configuration, and results in the EU. To keep test execution and source images within the EU, choose an EU test-resource region and an EU location for the source image, and review the residency commitments of the selected validation providers.

Service diagnostic logs use region-scoped Geneva storage. Audit logs can contain personal data; they aren't assumed to be anonymized. Diagnostic logs follow the retention period in [Data retention and deletion](#data-retention-and-deletion).

## Data retention and deletion

| Data or resource | Retention and deletion |
| ---------------- | ---------------------- |
| Validation results | Kept until you delete the corresponding validation resource. Save any required result evidence before deletion. |
| Temporary test resources created for a run | Removed after the run completes. |
| Temporary image copies created for a run | Deleted after the run completes. |
| Service diagnostic logs, including audit logs | Retained for up to one year in region-scoped Geneva storage. |
| Your source VHD and copies of results you export | Remain under your control; manage their storage and deletion separately. |

Automatic cleanup of temporary run resources doesn't delete the reusable validation-resource hierarchy or its service-managed resource group. Follow [Deletion and cleanup](concepts.md#deletion-and-cleanup) to delete runs, plans, and the CloudValidation in order; CloudValidation deletion initiates managed-group cleanup. Verify completion rather than treating an accepted request or client timeout as successful cleanup.

Validation-result deletion and diagnostic-log retention are separate lifecycles. Keep image access available until all dependent runs finish, and restrict access to results and diagnostics that can contain sensitive data.

## Related content

- [Security and data handling](concepts.md#security-and-data-handling)
- [Data residency in Azure](https://azure.microsoft.com/explore/global-infrastructure/data-residency/)
- [Azure products by region](https://azure.microsoft.com/explore/global-infrastructure/products-by-region/)
