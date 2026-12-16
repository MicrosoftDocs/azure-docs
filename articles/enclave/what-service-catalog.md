---
title: What is the service catalog?
description: Learn how Azure Enclave service catalogs manage template specs and versioned service deployments for workloads.
author: aserfass-msft
ms.author: aserfass
ms.service: azure-enclave
ms.topic: overview
ms.date: 12/04/2026
ai-usage: ai-assisted
---

# What is the service catalog?

The Azure Enclave service catalog helps you manage your curated, policy-aligned Azure service templates. Instead of downloading and deploying raw template files directly, you create and manage a service catalog resource that creates and helps you maintain [template specs](/azure/azure-resource-manager/templates/template-specs?tabs=azure-powershell) for your admins.

:::image type="content" source="./media/service-catalog-process-overview.png" alt-text="Diagram showing the service catalog user workflow to selects a template, customizes resource creation, and then deploy into a workload resource group." border="false" lightbox="./media/service-catalog-process-overview.png":::

<!--
This is the mermaid definition for the above diagram. Use this definition to edit and regenerate the image.

```mermaid
---
title: Service Catalog
config:
  theme: base
---
flowchart TB
  User["👤 User/Admin"]
  Portal["Azure portal"]
  subgraph SC["Service Catalog of Template Specs"]
    TS["📄 Templates"]
  end
  subgraph CMT1["Community"]
    subgraph VE1["Enclave"]
      subgraph WL1["Workload"]
        subgraph WRG1["Workload Resource Group 2"]
          direction LR
          VMs["🖥️ Virtual Machines"]
          SA1["🗄️ Storage Accounts"]
        end
        subgraph WRG2["Workload Resource Group 1"]
          direction LR
          VMs["🖥️ Virtual Machines"]
          SA2["🗄️ Storage Accounts"]
        end
      end
    end
  end
  User -.-> Portal
  Portal -.-> SC
  TS -.-> WRG1
  TS -.-> WRG2

%% Styling
  linkStyle default stroke-width:4px,stroke:Black;
  
  classDef communities fill:#00A4EF,stroke:#004578,color:#fff;
  classDef enclaves fill:#8ddbff,stroke:#0078D4,color:#000;
  classDef workloads fill:#dbf4ff,stroke:#000000,color:#000;
  classDef sc fill:#F3F2F1,stroke:orange,color:#000;
  classDef wrgs fill:#CFCFCF,stroke:#0078D4,color:#000;
  %%   classDef subscription fill:#9F9F9F,stroke:#004578,color:#000;
  %%   classDef virtualWAN fill:#CFCFCF,stroke:#0078D4,color:#000;
  %%   classDef VWANhub fill:#F3F2F1,stroke:#0078D4,color:#000;
  %%   classDef vnet fill:#CFCFCF,stroke:#0078D4,color:#000;
  %%   classDef endpoint fill:#F3F2F1,stroke:#605E5C,color:#000;
    classDef services fill:#F3F2F1,stroke:#0078D4,color:#000;
  %%   classDef external fill:orange,stroke:#8A8886,color:#000;

  class CMT1 communities;
  class VE1 enclaves;
  class WL1 workloads;
  class WRG1,WRG2 wrgs;
  class SC sc;
  class VMs,SA1,SA2,TS services;
```
-->

## Service catalog benefits

The service catalog helps you quickly deploy Azure services that are already aligned to Azure Enclave policy guardrails. Instead of building each deployment pattern from scratch, use curated templates to provision services in your enclave workloads faster and stay productive.

The template specs you can deploy into your service catalog are templates created for Azure Enclave to streamline the deployment experience for your admins or users.

## Service catalog resource model

Service catalog operations are built around a catalog resource:

- `Microsoft.Mission/serviceCatalogs`: A catalog resource that creates and manages selected service template specs.

You create and manage `serviceCatalogs`, then deploy from the catalog experience in your workload or the native template spec experience.

## How service version selection works

For API version `2026-11-01-preview` and later:

- On create, if you omit `properties.services`, Azure Enclave selects all offered services at their newest active versions.
- On create, `properties.services: []` creates an empty catalog.
- On update, omitting `properties.services` or sending an empty list leaves installed services unchanged.
- For each service entry, omit `version` to use the newest active version, or set `version` to pin a specific active version.

## Create a service catalog

To create and configure a service catalog resource in Azure portal, see [Create a service catalog resource from the Azure portal](./create-service-catalog-portal.md).

For CLI-based catalog operations and read-only service discovery, see [Deploy a service catalog template by using Azure CLI](./deploy-template-service-catalog-azure-cli.md).

:::image type="content" source="./media/service-catalog-resource-overview.png" alt-text="Screenshot showing the service catalog overview page." border="True" lightbox="./media/service-catalog-resource-overview.png":::

## Review services

You can review the list of service templates in your catalog by selecting **Manage** and then **Services**.

:::image type="content" source="./media/service-catalog-resource-services-list.png" alt-text="Screenshot showing the service catalog list of service templates." border="True" lightbox="./media/service-catalog-resource-services-list.png":::

## Update templates in your service catalog

When newer template versions are available, you can update templates directly from the service catalog experience in Azure portal:

1. Navigate to your service catalog resource.
1. Review templates that show available updates.
1. Update templates by using either:
   - **Update all to latest** to update all eligible templates.
   - **Update to latest** on an individual template row to update only that template.

   :::image type="content" source="./media/service-catalog-resource-service-update.png" alt-text="Screenshot showing the messages you see when a template update is available but not yet deployed in your service catalog." border="True" lightbox="./media/service-catalog-resource-service-update.png":::
   
1. Select **Apply** to commit the selected template updates.

After you apply updates, new deployments from that catalog use the updated template versions.

## Create a new resource from the service catalog

You can create a resource (for example, a virtual machine) from the service catalog from the workload or from the service catalog view.

### Select a virtual machine template from the service catalog
1. Search for and select **service catalog** in the search bar at the top of the Azure portal.
1. Select your service catalog (for example, `sc-fabrikam`).
1. Select **Manage** and then **Services** to see the list of templates in your service catalog.

   :::image type="content" source="./media/service-catalog-resource-services-list.png" alt-text="Screenshot that shows the service catalog list of service templates." border="True" lightbox="./media/service-catalog-resource-services-list.png":::

1. Select `Go to template spec` next to the resource you want to create (for example, virtual machine).

   :::image type="content" source="./media/service-catalog-resource-services-list.png" alt-text="Screenshot showing the chosen resource from the list of service templates." border="True" lightbox="./media/service-catalog-resource-services-list.png":::

1. Select **Deploy**.
1. Enter the required information and customize the resource to your requirements. Then select **Review + Create** and **Create**. For more guidance, see the [Virtual Machine deployment guide](./deploy-virtual-machine-service-catalog.md).

## Request new service catalog templates

If you need a service that's not currently offered in your service catalog experience, submit a request through your Azure Enclave support channel.

## Next steps

- [Service catalog services and deployment guides](./list-service-catalog-templates.md)
- [Create a service catalog resource from the Azure portal](./create-service-catalog-portal.md)
- [Deploy a service catalog template by using Azure CLI](./deploy-template-service-catalog-azure-cli.md)
- [What is Azure Enclave?](./what-azure-enclave.md)
- [Tutorial: Create resources from the service catalog](./1-4-use-service-catalog-create-azure-resources-workloads.md)
