---
title: Choose an Azure Artifact Validation Service SDK
description: Released Azure Artifact Validation Service management SDK packages, versions, and generated API references.
ms.date: 12/16/2026
ms.service: azure-resource-manager
ms.topic: overview
author: vishalvms06
ms.author: vvarshney
---

# Choose an Azure Artifact Validation Service SDK

Azure Artifact Validation Service management SDKs are generated from the approved `Microsoft.PlatformValidation@2026-08-01-preview` specification.

## Package status

| Language | Package | Version | Distribution |
| -------- | ------- | ------- | ------------ |
| JavaScript/TypeScript | `@azure/arm-platformvalidation` | `1.0.0-beta.1` | [npm](https://www.npmjs.com/package/%40azure%2Farm-platformvalidation/v/1.0.0-beta.1) |
| Python | `azure-mgmt-platformvalidation` | `1.0.0b1` | [PyPI](https://pypi.org/project/azure-mgmt-platformvalidation/1.0.0b1) |
| Java | `azure-resourcemanager-platformvalidation` | `1.0.0-beta.1` | [Maven Central](https://central.sonatype.com/artifact/com.azure.resourcemanager/azure-resourcemanager-platformvalidation/1.0.0-beta.1) |
| Go | `armplatformvalidation` | `v0.1.0` | [Source and module](https://github.com/Azure/azure-sdk-for-go/tree/sdk%2Fresourcemanager%2Fplatformvalidation%2Farmplatformvalidation%2Fv0.1.0/sdk%2Fresourcemanager%2Fplatformvalidation%2Farmplatformvalidation) |
| .NET | `Azure.ResourceManager.PlatformValidation` | `1.0.0-beta.1` | [NuGet](https://www.nuget.org/packages/Azure.ResourceManager.PlatformValidation/1.0.0-beta.1) |

API version: `2026-08-01-preview`.

> [!IMPORTANT]
> These packages are in preview. Pin the exact version shown in the table, review release notes before upgrading, and expect changes before GA.

## SDK documentation and API reference

Use the language-specific documentation for generated client types, models, and package guidance. Use the [inline REST workflow](end-to-end-rest.md) for the service lifecycle and result requirements. Generated method names don't expand the service contract.

| Language | Documentation |
| -------- | ------------- |
| JavaScript/TypeScript | [Generated API reference](/javascript/api/@azure/arm-platformvalidation/?view=azure-node-preview&preserve-view=true) |
| Python | [Generated client API reference](/python/api/azure-mgmt-platformvalidation/azure.mgmt.platformvalidation.platformvalidationmgmtclient?view=azure-python-preview&preserve-view=true) |
| Java | [Generated package API reference](/java/api/com.azure.resourcemanager.platformvalidation?view=azure-java-preview&preserve-view=true) |
| Go | [Package API reference for v0.1.0](https://pkg.go.dev/github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/platformvalidation/armplatformvalidation@v0.1.0) |
| .NET | [Azure SDK package guidance and API reference](/dotnet/api/overview/azure/resourcemanager.platformvalidation-readme?view=azure-dotnet-preview&preserve-view=true) |

For deployment resource schemas, see the [Microsoft.PlatformValidation Azure Resource Manager and Bicep reference](/azure/templates/microsoft.platformvalidation/allversions). For HTTP operations and the versioned Swagger contract, see the [REST operation reference](rest-api-examples.md).

## Generated client names

| Language | Primary entry point |
| -------- | ------------------- |
| JavaScript/TypeScript | `PlatformValidationClient` |
| Python | `PlatformValidationMgmtClient` |
| Java | `PlatformValidationManager` |
| Go | `armplatformvalidation.ClientFactory` |
| .NET | `ArmClient` with Azure Artifact Validation Service resource/collection extensions |

## Service contract

ExecutionPlanRun has no PATCH; ValidationTestRun and catalog resources are read-only for customers. See the [REST operation reference](rest-api-examples.md#complete-operation-map) for public methods and paths, and the [resource field reference](api-fields-reference.md) for writable and returned fields.

Creating a run is asynchronous. Poll its resource separately while the create operation is pending. A successful HTTP request or provisioning state isn't a passing validation: verify terminal execution, the summary and expected nonzero counts, and every child result. See [Confirm the outcome](quickstart.md#confirm-the-outcome). After an uncertain submission, reconcile the same run ID rather than creating a duplicate. A client timeout doesn't cancel execution.

Treat provider messages and recommended actions as potentially sensitive, untrusted guidance. Review them before applying changes or invoking automation.

## Authentication and data safety

Use managed identity for Azure-hosted automation and `DefaultAzureCredential` for code that runs locally and in Azure. Grant only the approved Azure Artifact Validation Service Azure Resource Manager actions at the smallest practical scope.

For local development, sign in with `az login`; Azure CLI supplies Microsoft Entra access tokens for Azure Resource Manager unless an earlier configured credential takes precedence. The subscription ID and resource-name settings are configuration, not credentials.

Configure [VHD storage access](setup.md#9-prepare-the-vhd) separately before running validation. The service application is `platformvalidation-rp-prod-app`, with application (client) ID `5194fa9f-2200-4c6f-915d-9503d9668942`. Follow [Grant the application access to the VHD](end-to-end-rest.md#grant-the-application-access-to-the-vhd) to verify this ID and resolve its tenant-local service-principal object ID for role assignments; don't use the application ID as the assignee or select it solely by display name. The storage account and validation subscription must belong to the same Microsoft Entra tenant. Supply a plain HTTPS VHD URL without a SAS or credentials. Your SDK caller's credentials don't replace the service application's storage grants.

Don't log access tokens, VHD query strings, plan configuration, plan snapshots, inputs, or raw provider diagnostics.
