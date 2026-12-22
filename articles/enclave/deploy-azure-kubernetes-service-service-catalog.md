---
title: Deploy Azure Kubernetes Service (AKS) from the service catalog into a workload
titleSuffix: Azure Enclave
description: Deploy Azure Kubernetes Service from the service catalog into a workload.
author: aserfass-msft
ms.author: aserfass
ms.service: azure-enclave
ms.topic: how-to
ms.date: 12/16/2026
ai-usage: ai-assisted
---

# Deploy Azure Kubernetes Service (AKS) from the service catalog into a workload

Azure Enclave is a cloud networking service that helps organizations with highly sensitive data quickly deploy and manage workloads across Commercial and air-gapped Azure clouds at scale. In this article, you:

- Deploy a service catalog template for Azure Kubernetes Service (AKS) into an existing workload from the Portal.

> [!NOTE]
> 
> This sample deployment is just for demo purposes and doesn't represent all the best practices for network, systems, or applications administration.

## Before you begin
- This article assumes a basic understanding of networking and Azure Enclave concepts. For more information, see [Best practices of Azure Enclave](./best-practices.md).

- You need an Azure account with an active subscription. If you don't have one, [create an account for free](https://azure.microsoft.com/free/).
- You need a service catalog that includes the Azure Kubernetes Service (AKS) template. For steps, see [Create a service catalog resource from the Azure portal](./create-service-catalog-portal.md).

- You need a [community](./what-community.md), [enclave](./what-enclave.md), [workload](./what-workload.md), and at least one [workload resource group](./what-workload.md#workload-resource-group) and permissions to create resources inside the workload resource group.

- Enable `Advanced` [maintenance mode](./maintenance-mode.md) for your enclave.

## Prerequisites
- If you don't already have one, create a service catalog resource before deploying service templates. You only need to create the catalog resource once, and then you can reuse it for subsequent service deployments. For setup steps, see [Create a service catalog resource](./create-service-catalog-portal.md).

- Use the enclave virtual network. An existing node subnet must have no [subnet delegation](/azure/virtual-network/subnet-delegation-overview), have an associated route table, and have enough available IP addresses. When offered, the form can instead create a node subnet and prepare its connections. Plan subnet capacity for the node pools and expected scale; you can't resize a subnet after resources are deployed in it.
- Plan a `Service CIDR` that doesn't overlap your network address plan and a `DNS Service IP` within that CIDR.
- Decide how to handle AKS API server private DNS. The form can register with a zone linked to the virtual network, use a manually selected zone, or leave DNS registration disabled. An `Existing linked AKS DNS zone` must already be linked to the virtual network; manual selection uses an existing regional AKS zone. This setting is separate from PLx DNS forwarding; configure forwarding separately when your clients need it.
- The form can create a Key Vault, encryption key, and disk encryption set, or use an existing disk encryption set. It can also create or use an existing AKS managed identity, so you don't need to pre-create these dependencies when you choose the create options.
- Ensure the deployment identity can create role assignments on the node subnet and disk encryption set, for example through the Owner or User Access Administrator role at the appropriate scope.
- If you enable private DNS registration, make sure the deployment identity can update the enclave's maintenance-mode principals, unless the selected AKS identity is already listed. An enclave supports up to five principals.

The template's network preparation options and selected resources determine which additional fields are displayed.
- To deploy AKS, you must deploy to a subscription that allows `EncryptionAtHost`. To set this setting, first set your azContext to ensure you're using the correct subscription, and then execute:
`Register-AzProviderFeature -FeatureName "EncryptionAtHost" -ProviderNamespace "Microsoft.Compute"`.

> [!NOTE]
> 
> This command might take several minutes, to check on the status of this registration run:
`Get-AzProviderFeature -FeatureName "EncryptionAtHost" -ProviderNamespace "Microsoft.Compute"`

- To deploy AKS within an Azure Enclave, you must deploy to a subscription that allows `EnableAPIServerVnetIntegrationPreview`. First set your azContext to ensure you're using the correct subscription, and then execute: `Register-AzProviderFeature -FeatureName EnableAPIServerVnetIntegrationPreview -ProviderNamespace Microsoft.ContainerService`.

> [!NOTE]
> 
> This command might take several minutes, to check on the status of this registration run: `Get-AzProviderFeature -FeatureName EnableAPIServerVnetIntegrationPreview -ProviderNamespace Microsoft.ContainerService`

- Ensure your egress configuration allows the AKS endpoints required for your Azure cloud and region. When configuring rules manually, use the actual node subnet address range as the source. See [Control egress traffic for cluster nodes in Azure Kubernetes Service](/azure/aks/outbound-rules-control-egress) for endpoint requirements.

  When available, `Enclave network preparation` can prepare enclave connections and, if you choose to create missing community endpoints, create baseline endpoint rules. Existing endpoint definitions aren't replaced; review their rules and add any required connectivity separately. Network preparation isn't offered for PLx or MSISR deployments.

- Add the following outbound rule to your enclave NSG:
    - source: any
    - sourcePortRanges: *
    - Destination: Service Tag
    - Destination service tag: internet
    - Service: custom
    - Destination port ranges: 443
    - protocol: any
    - action: allow
    - priority: 1000

More information about these rules can be found in this [documentation](/azure/aks/outbound-rules-control-egress)

## Deploy the template

> [!NOTE]
>
> Make sure the AKS cluster version is supported in the location where the AKS resource is being deployed. Run `az aks get-versions --location <location-name>` to get a list of supported versions for a given location.

1. Navigate to the workload for the intended deployment.
1. Select **+Add an Azure service**. In **Service catalog**, select your service catalog from the [service catalog list](./list-service-catalog-templates.md); in **Template spec**, select **Mission Platform V2 - Common - Azure Kubernetes Service**. The **Version** defaults to the most recently published version, displayed as its version number rather than `latest`.
1. After the policy check finishes, select **Next** if it's available.


1. If prompted, select `Yes, I trust the authors`.
1. Select the subscription, enclave, workload, and workload resource group. The enclave selection populates the workload and workload resource groups. Confirm that the displayed maintenance mode is `Advanced`.
1. If you choose **Entra ID authentication with Kubernetes RBAC**, select one to ten **Entra ID admin security groups** or enter their object IDs.
1. Enter **AKS Cluster Name**.
1. For **Disk Encryption Set**, choose **Use Existing** or **Create New**. The create option asks for **New Disk Encryption Set Name**, **New Key Vault Name**, and **New Encryption Key Name**.
1. Select **Node VM Size**.
1. For **AKS Managed Identity**, choose **Use Existing** or **Create New**.
1. If **Enclave network preparation** is displayed, choose whether to use existing networking, prepare connections for an existing subnet, or create a node subnet and prepare its connections. Select the **Node Subnet** when using an existing subnet.
1. If you customize the network settings, choose a **Service CIDR** that doesn't overlap your network address plan and a **DNS Service IP** within that CIDR.
1. For **Private DNS registration**, select **Register with DNS zone linked to Virtual Network**, **Register with manually selected DNS zone**, or **Do not register (current behavior)**. For linked-zone registration, choose **Use existing linked zone** or **Create new in workload resource group**. For manual registration, select **Select an existing AKS private DNS zone**.
1. Review the remaining parameters and customize them as needed. Keep the default values for a first deployment if no customization is required.
1. Select `Review + Create`. If validation passes, select `Create`.

It can take up to 30 minutes to finish all resource creation. Wait for the deployment to be successfully completed before you take any actions within your deployed resources.

> [!IMPORTANT]
>
> When **Private DNS registration** is enabled, the template adds the selected AKS identity to the enclave's [maintenance-mode](./maintenance-mode.md) principals if it isn't already listed. The deployment identity needs write access to the enclave for this update. The enclave must also have an available principal slot.

### (Optional) Associating AKS resource groups to workload

The Azure Enclave workload resource supports multiple linked resource groups. By using this feature, an Azure Enclave workload can apply Azure Enclave policies to multiple resource groups.

Once the AKS deployment succeeds, the AKS deployment's User RG and MRG can be brought to a workload by running an API PUT request for the workload resource. An example of a request body for an API PUT request for a workload resource:

```json
{
    "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
    "contentVersion": "1.0.0.0",
    "parameters": {},
    "resources": [
        {
            "type": "Microsoft.Mission/virtualEnclaves/workloads",
            "apiVersion": "<api-version>",
            "name": "<virtual-enclave-name>/<workload-name>",
            "location": "<some-location>",
            "tags": {
                "department": "MIP",
                "company": "MIP"
            },
            "properties": {
                "resourceGroupCollection": [
                    "<resource-id-of-the-user-rg-where-aks-cluster-is-deployed>",
                    "<resource-id-of-the-aks-cluster-mrg>"
                ]
            }
        }
    ]
}
```

Use a currently supported `Microsoft.Mission` API version for the workload resource from the [Azure Enclave API reference](https://aka.ms/ae/api) (for example, `2026-04-01`).

## Validate the deployment
Go to the specified resource group to confirm the intended resources were created.

### Connect

Connect to an [administrative VM](./deploy-virtual-machine-service-catalog.md) with network and DNS access to the private AKS API server. Install Azure CLI, `kubectl`, and `kubelogin` on the VM. Sign in to Azure CLI with an identity authorized to retrieve cluster credentials and list nodes.

1. Get the cluster credentials and configure authentication:

   ```azurecli
   az aks get-credentials --subscription <subscription-id> --resource-group <workload-resource-group> --name <aks-cluster-name>
   kubelogin convert-kubeconfig -l azurecli
   ```

1. Run `kubectl get nodes` and confirm that the nodes report `Ready`.

## Delete the deployment
If you don't plan on keeping these resources, clean up unnecessary resources to avoid Azure charges. If no other deployments exist in the resource group, the whole resource group can be deleted.

## Recommendations
- [Add tags](/azure/azure-resource-manager/management/tag-resources) to service catalog deployments to track important information for that resource such as:
  - Owner: `<main POC>`
  - Deployer: `<yourName>`
  - Purpose: `<devsecops containers>`
  - Service Catalog Name: `<AKS>`
  - Service Catalog Version: `<version you deployed>`
- Consider adding an [Azure Policy to enforce and inherit tags](/azure/azure-resource-manager/management/tag-policies)
