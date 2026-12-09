---
title: MANA support for Network Virtual Appliances (NVAs)
titleSuffix: Microsoft Azure Network Adapter
description: Learn about MANA support for Network Virtual Appliances (NVAs) using existing VM sizes, including how to apply the LegacyVMNVA tag directly to a VM or at scale with Azure Policy.
author: diberry
ms.author: diberry
ms.service: azure-virtual-network
ms.topic: faq
ms.date: 12/08/2026
# Customer intent: As a network administrator using Network Virtual Appliances, I want to understand how MANA affects my NVA deployments and how to apply the LegacyVMNVA tag directly or with Azure Policy to manage the transition.
---

# MANA support for Network Virtual Appliances (NVAs)

As Azure expands [Microsoft Azure Network Adapter (MANA)](./accelerated-networking-mana-overview.md) support to [existing VM series](./accelerated-networking-mana-existing-sizes.md#applicable-vm-series), Network Virtual Appliances (NVAs) running on those VM series may be placed on MANA-capable hardware. Existing VM series are supported on Microsoft Azure Network Adapter (MANA) capable hardware. However, since these VM series were introduced before MANA was released, they may not fully benefit from all performance, reliability, and resiliency improvements.

Newer VM series are built and optimized with MANA in mind and are designed to take full advantage of its performance, reliability, and resiliency improvements. For this reason, it is recommended to use newer VM sizes for the most optimal networking experience.

While most workloads transition to MANA-capable hardware without issue, NVA workloads are uniquely impacted due to their direct dependency on the underlying network hardware and drivers. 

## Compatibility
Your NVA VMs running on [existing VM series](./accelerated-networking-mana-existing-sizes.md#applicable-vm-series) must meet the one of following requirements. For DPDK-based workloads, see the [DPDK guidance](./setup-dpdk-mana.md) for more information.

1. **Use a compatible VM series and/or operating system**:
    <br>To check whether your configuration is supported, see [MANA support for existing VM series](./accelerated-networking-mana-existing-sizes.md).

2. **Confirm MANA support with your NVA vendor**
   <br>Ensure that your NVA solution explicitly supports MANA.

## Temporary MANA Exception with `LegacyVMNVA`
You can apply the `LegacyVMNVA` tag to temporarily avoid placement on MANA‑enabled hardware. This tag prevents NVA VMs and Virtual Machine Scale Sets from landing on MANA hardware while you complete your migration. You can apply the tag directly to an individual VM without Azure Policy, or use Azure Policy to automate tag application at scale.

> [!IMPORTANT]
> The `LegacyVMNVA` tag is only needed for workloads using Accelerated Networking that observe performance degredation on MANA-capable hardware. If the tag is applied and enabled before May 31, 2027, the VM will not be placed on MANA-capable hardware until that date.
> 
> To ensure expected behavior, it is recommended to apply and enable the tag before the following dates, which align with the earliest potential placement on MANA-capable hardware:
> - May 26, 2026
>     - Intel v5: Dv5, Dsv5, Ddv5, Ddsv5, Dlsv5, Dldsv5, Ev5, Esv5, Edv5, Edsv5
>     - Cobalt 100 v6: Dpsv6, Dpdsv6, Dplsv6, Dpldsv6, Epsv6, Epdsv6
> - Timeline under review: Dsv4, Dv4, Ddsv4, Ddv4, Esv4, Ev4, Edsv4, Edv4, Dsv3, Dv3, Esv3, Ev3, Bsv2, Dv2, Dsv2, Av2, Fsv2, Fs, F, G, GS, Ls
>   
> After May 31, 2027, the tag will no longer be honored, and all MANA-eligible VM series may be placed on MANA-capable hardware.

### Apply the tag directly to an individual VM

1. In the [Azure portal](https://portal.azure.com), open the VM and select **Tags**.
1. Add a tag with **Name** set to `LegacyVMNVA` and leave **Value** blank. Select **Apply** to save the tag on the VM resource itself.
1. [Run a reapply operation](#enable-the-tag-on-existing-resources) on the VM to enable the tag. Adding the tag alone isn't sufficient for an existing VM.
1. Optionally, if you're currently experiencing issues running the VM on MANA-capable hardware, redeploy the VM after enabling the tag so that Azure places it on non-MANA hardware. See the [redeployment steps and warnings](#enable-the-tag-on-existing-resources) before proceeding.

### Apply the tag at scale with Azure Policy

1. Open the `LegacyVMNVA` [Azure Policy](https://ms.portal.azure.com/#view/Microsoft_Azure_Policy/PolicyDetail.ReactView/id/%2Fproviders%2FMicrosoft.Authorization%2FpolicyDefinitions%2Fe87a87f5-e6dd-4919-be21-abb0a4ea4630/version/1.3.0/scopes~/%5B%22%2Fsubscriptions%2F52a442a2-31e9-42f9-8e3e-4b27dbf82673%22%2C%22%2Fsubscriptions%2Feb87f285-893a-4f0f-8c55-7b4f67b1d097%22%5D/contextRender~/false).
     - Using the existing [Compliance and Remediation process](/azure/governance/policy/how-to/remediate-resources?tabs=azure-portal), the tag can be applied across your environment at scale and cover individual VM workloads and Virtual Machine Scale Set scenarios.
     - It will scope tag application to specific NVA publishers and associated product IDs available in the Azure Marketplace.
     - Applying this policy has no cost implications for your subscription.

2. Choose the appropriate scope for the Azure Policy:
   
    | Scope level | Applies to |
    |---|---|
    | Root Management Group | Entire Azure Tenant (all subscriptions) |
    | Management Group | Multiple subscriptions |
    | Subscription | All resource groups and resources in the subscription |
    | Resource Group | Resources in that resource group |

   Microsoft recommends applying policy enforcement gradually, following your organization's safe rollout strategies. Azure Policy supports safe rollout primitives that let you incrementally roll out enforcement by region and resource type. For a detailed breakdown of available mechanisms, see [Azure Policy Safe Deployment Practices](../governance/policy/how-to/policy-safe-deployment-practices.md).

4. Enable **Automatically enroll in minor version changes** to ensure minor revisions are applied automatically. Alternatively, assign the policy using version `1.*.*`.

1. All new deployments within the Azure Policy’s assigned scope automatically have the tag enabled. For existing deployments, add the `LegacyVMNVA` tag through a remediation task and [run a reapply operation](#enable-the-tag-on-existing-resources) on the affected resources to enable the tag. The Accelerated Networking status of a VM doesn't impact whether the policy is applied.

### Enable the tag on existing resources

After you add the tag, either directly or through Azure Policy remediation, run a reapply operation to enable it. Plan these operations during a maintenance window.

For an individual VM in the Azure portal, select **Redeploy + reapply** under **Support + troubleshooting**, and then select **Reapply**. A separate VM restart isn't required just to enable the tag.

Alternatively, use Azure CLI based on your deployment type:

- **Standalone VM or VMSS Flex VM Instance:**

  ```azurecli
  az vm reapply --resource-group <resource-group-name> --name <vm-name>
  ```

- **VMSS Uniform:**

  ```azurecli
  az rest --method post --url "https://management.azure.com/subscriptions/<subscription-id>/resourceGroups/<resource-group-name>/providers/Microsoft.Compute/virtualMachineScaleSets/<vmss-name>/reapply?api-version=2025-11-01"
  ```

If an individual VM still fails to start on MANA-capable hardware after you add the tag and run **Reapply**, consider redeploying the VM to another Azure host. In the same **Redeploy + reapply** pane, select **Redeploy**, or run:

```azurecli
az vm redeploy --resource-group <resource-group-name> --name <vm-name>
```

> [!WARNING]
> Redeploying a VM causes downtime. Data on temporary and ephemeral disks is lost, and dynamic IP addresses associated with the network interface can change. Review the redeployment guidance for [Windows VMs](/troubleshoot/azure/virtual-machines/windows/redeploy-to-new-node-windows) or [Linux VMs](/troubleshoot/azure/virtual-machines/linux/redeploy-to-new-node-linux) before proceeding.

## Network performance for incompatible VMs
If a VM is placed on MANA-capable hardware but the OS doesn't support MANA, networking automatically falls back to the NetVSC network adapter. In this scenario:
- The MANA Virtual Function (VF) may be visible, but no interfaces are exposed by the MANA driver.
- Performance is expected to be comparable to SR‑IOV-based `ConnectX‑3`, `ConnectX‑4 Lx`, and `ConnectX‑5` devices.
- Workloads with a high number of concurrent connections may see reduced performance.

> [!NOTE] 
> While Azure performs extensive testing across a wide range of use cases, virtual machines may still experience rare intermittent connectivity or degraded performance. In such cases, it's highly recommended to migrate to the latest generation of VMs or at a minimum, utilize an operating system that's compatible with MANA.

## Special tag deployment scenarios

### NVAs with on-demand capacity reservation (ODCR)
If you use the `LegacyVMNVA` tag on VMs with an [on-demand capacity reservation (ODCR)](/azure/virtual-machines/capacity-reservation-overview) to temporarily avoid deployment on MANA-enabled hardware, the available capacity pool for placement is reduced, and [ODCR SLA guarantees](/azure/virtual-machines/capacity-reservation-overview#sla-for-capacity-reservation) do not apply to those VMs.

To restore ODCR SLA eligibility, remove the opt-out tag and ensure your NVA is compatible with MANA.

### NVAs acquired outside of Azure Marketplace

If your NVA was acquired directly from your NVA provider rather than through the Azure Marketplace, work with your provider directly to determine whether changes are required to your deployment templates or mechanisms to ensure the `LegacyVMNVA` tag is applied to both existing and new deployments.

### Managed service NVAs

This change also affects NVAs provided through a managed service. Work with your managed service provider to understand their plans and processes for applying the `LegacyVMNVA` tag to your resources.

## FAQ
### How can I verify that the `LegacyVMNVA` tag has been applied?
The `LegacyVMNVA` tag is visible in the Azure portal for both IaaS VMs and VM Scale Set scenarios. Azure Policy also collects and aggregates compliance data so you can track which resources are *compliant* (tag applied) versus *noncompliant* (tag not yet applied). This compliance report is available in the Azure portal under the **Policy** tab. You can also verify tag presence using Azure CLI.

### Can I edit the `LegacyVMNVA` policy?
The built-in policy can't be edited directly. Microsoft recommends assigning it as-is to minimize management overhead and ensure you receive all policy revisions and updates automatically. If further customization is needed, the policy can be duplicated and modified before assignment.

### How can I exclude specific resources or scopes from policy enforcement?
You can use Azure Policy exemption capabilities. For more information, [Azure Policy exemption structure](../governance/policy/concepts/exemption-structure.md).

### How can I roll back the `LegacyVMNVA` policy assignment?
To roll back the policy assignment, delete the policy assignment. For a more gradual rollback, update the policy resource selector to incrementally remove regions. If the `LegacyVMNVA` tag is present on applied to existing VMs, delete the tag using your Azure client of choice and redeploy the VMs.

## Is any action needed after the tag expires on May 31, 2027?
No action is required after May 31, 2027. However, we recommend removing the policy assignment from all associated subscriptions.

## Related content
- [Accelerated Networking Overview](https://aka.ms/accelnet)
- [How Accelerated Networking works in Linux and FreeBSD VMs](/azure/virtual-network/accelerated-networking-how-it-works)
- [Microsoft Azure Network Adapter (MANA) support for existing VM Sizes](./accelerated-networking-mana-existing-sizes.md)
