---
title: Deploy Virtual Machine from the service catalog into a workload
titleSuffix: Azure Enclave
description: Deploy a virtual machine from the service catalog into a workload with optional domain joining.
author: aserfass-msft
ms.author: aserfass
ms.topic: how-to
ms.service: azure-enclave
ai-usage: ai-assisted
ms.date: 12/16/2026
---

# Deploy Virtual Machine from the service catalog into a workload
The Virtual Machine (VM) template creates a virtual machine for workload scenarios.

In this article, you:

- Deploy a service catalog template for a Virtual Machine into an existing workload from the Azure portal.

> [!NOTE]
> 
> This sample deployment is just for demonstration purposes and doesn't represent all the best practices for network, systems, or applications administration.

## Deploy Options
The Virtual Machine template can be deployed in multiple configurations:
1. Virtual Machine (~10 min)
1. Virtual Machine domain-joined (~12 min)

## Before you begin
- This article assumes a basic understanding of networking and Azure Enclave concepts. For more information, see [Concepts and best practices of Azure Enclave](./best-practices.md).

- You need an Azure account with an active subscription. If you don't have one, [create an account for free](https://azure.microsoft.com/free/).
- You need a service catalog that includes the Virtual Machine template. For steps, see [Create a service catalog resource from the Azure portal](./create-service-catalog-portal.md).

- You need a [community](./what-community.md), [enclave](./what-enclave.md), [workload](./what-workload.md), and at least one [workload resource group](./what-workload.md#workload-resource-group) and permissions to create resources inside the workload resource group.

- Enable the required [maintenance mode](./maintenance-mode.md) (for example, `General` mode) for your enclave.

## Prerequisites
- If you don't already have one, create a service catalog resource before deploying service templates. You only need to create the catalog resource once, and then you can reuse it for subsequent service deployments. For setup steps, see [Create a service catalog resource](./create-service-catalog-portal.md).

- Subnet for private endpoints: Use subnets you created during enclave creation, or [create new subnets](./create-new-enclave-subnet.md). The private endpoint subnet must not have [subnet delegation](/azure/virtual-network/subnet-delegation-overview).

The form lets you select or create a disk encryption set. Assigning a user-assigned managed identity to the VM is a separate option. If the VM needs to resolve private endpoints for supporting resources such as Key Vault or Storage, make sure the required zones are linked to the VM's virtual network. You can create zones with the [Private DNS Zones template](./deploy-private-dns-zones-service-catalog.md).
- To join an existing Active Directory domain, you need a reachable domain and credentials with permission to join the VM.

## Deploy the template
1. Go to the workload for the intended deployment.
1. Select `+Add an Azure service`. In `Service catalog`, select your service catalog from the [service catalog list](./list-service-catalog-templates.md); in `Template spec`, select `Mission Platform V2 - Common - Virtual Machine`. The `Version` defaults to the most recently published version, displayed as its version number rather than `latest`.
1. After the policy check finishes, select **Next** if it's available.


1. If prompted, select `Yes, I trust the authors`.
1. Select the subscription, enclave, workload, and workload resource group. The enclave selection populates the workload and workload resource groups. Confirm that your account is allowed to make changes in the displayed maintenance mode.
1. Enter `VM Name`. Provide administrator credentials or, if available, select the existing Key Vault secrets containing them.
1. For the default Azure Marketplace image path, select `SKU family`. If you change the operating system or image source, provide the image details required by the form.
1. Configure `Domain Join` only if needed.
1. Select the VM `Size`.
1. Select an existing `Disk Encryption Set` or create a new one and provide its required settings. Confirm the virtual network and `Subnet` selected by the form.
1. Review the remaining parameters and customize them as needed. Keep the default values for a first deployment if no customization is required.
1. (Optional) [Join a domain](#join-a-domain-optional) on your virtual machine.
1. Select `Review + Create`. If validation passes, select `Create`.

## Join a domain (optional)
1. For a Windows VM, select `Join an Existing Active Directory Domain` or `Join Microsoft Entra ID` in `Domain Join`. Enter the additional information required for your selection.
1. For the `Active Directory` Domain join options, see the following examples

   > [!NOTE]
   > 
   > If the domain controller is inside an enclave, you need an enclave endpoint for the enclave with the domain controller to allow domain joining in the domain controller subnet, `TCP, UDP` protocols, and these ports `53,88,135,138,139,389,443,445,464,636,686,3268`.
   > You need a DNS Forwarder in your enclave forwarding DNS traffic to your Domain Controller.

   * The Domain name should be in the format of `contoso.com`
   * Organization Unit (OU) path should be in the format of `OU=Organizations,DC=contoso,DC=com` and can be left blank if the default `Computers` OU path is fine.
   * `Domain admin username` and `Domain admin password` should match the domain joining credentials for the domain controller

Joining Microsoft Entra ID doesn't require a Microsoft Entra Domain Services managed domain or an organizational unit.

## Validate the deployment
1. Go to the specified resource group, the workload resource group by default, and confirm the intended resources were created. Including: Virtual Machine and OS Disk.

## Connect to the Application Virtual Machine
Via the [Admin VM](./understand-admin-vm.md):
The Admin VM is used for administrator access the resources within the enclave boundary from outside the boundary. The Admin VM might also be called a "jumpbox."
1. Sign in to a desktop session on the [Admin VM](./understand-admin-vm.md) page for the enclave.
1. From the start menu, type `RDP`, and open the Remote Desktop Connection app.
1. Enter the Virtual Machine IP address as the destination IP address for the Remote Desktop Connection.
1. Enter Virtual Machine credentials and select `Accept/Yes` to warnings about a new connection.
1. From the Virtual Machine desktop, validate any Virtual Machine settings set during the deployment or complete any custom configuration.
## Delete the deployment
If you don't plan on keeping these resources, clean up unnecessary resources to avoid Azure charges. If no other deployments exist in the resource group, the whole resource group can be deleted.

## Recommendations
- Session host or Virtual Machine [Sizing](/windows-server/remote/remote-desktop-services/virtual-machine-recs)
- [Add tags](/azure/azure-resource-manager/management/tag-resources) to service catalog deployments to track important information for that resource such as:
  - Owner: `<main POC>`
  - Deployer: `<yourName>`
  - Purpose: `<user desktop>`
  - Service Catalog Name: `<Virtual Machine>`
  - Service Catalog Version: `<version you deployed>`
- Consider adding an [Azure Policy to enforce and inherit tags](/azure/azure-resource-manager/management/tag-policies)
- [Collect Custom Logs](/azure/azure-monitor/agents/data-sources-custom-logs) from applications
