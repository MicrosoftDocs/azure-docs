---
title: Known issues for Microsoft Discovery
description: Learn about current known issues in Microsoft Discovery and the recommended workarounds.
author: yousefi
ms.author: yousefi
ms.service: azure
ms.topic: troubleshooting-known-issue
ms.date: 12/17/2026

#customer intent: As a Microsoft Discovery user or administrator, I want to identify known issues and apply available workarounds.

---

# Known issues for Microsoft Discovery

This article lists current known issues that you might encounter when you use Microsoft Discovery and provides workarounds where available. For general diagnostic guidance, see [Troubleshoot Microsoft Discovery](troubleshoot-microsoft-discovery.md). For a specific error code or message, see [Microsoft Discovery error codes](troubleshooting-error-code.md).

## Workspace creation fails with "Subnet is already in use"

Creating a workspace with a subnet that you attached to a deleted workspace can fail with an error similar to the following:

```output
Code: SubnetInUse
Message: Validation failed for Properties.AgentSubnetId with message Subnet '<subnet-resource-id>' is already in use by a 'Microsoft.App/environments' resource and cannot be shared. Please provide a dedicated, unused subnet. If the resource previously using this subnet was recently deleted, retry after its cleanup completes.
```

Deleting a Microsoft Discovery workspace soft-deletes its associated Microsoft Foundry account. The soft-deleted account retains its subnet association, which prevents a new workspace from using the same subnet. Deleting the workspace alone doesn't release this association. The error message suggests retrying after cleanup completes, but the association remains until the soft-deleted account is purged.

**Workaround:**

If you don't need to reuse the subnet, create the workspace with a different, unused subnet instead. To reuse the same subnet, purge the soft-deleted Foundry account:

1. Sign in to Azure CLI and list soft-deleted accounts in the workspace's subscription. Replace `<subscription-id>` with your subscription ID.

   ```azurecli
   az login
   az cognitiveservices account list-deleted --subscription "<subscription-id>" --query "[].{Name:name,Location:location,ResourceId:id,DeletedAt:properties.deletionDate}" --output json
   ```

1. Identify the account whose `ResourceId` contains the deleted workspace's managed resource group, rather than the resource group that contained the workspace. Workspace managed resource groups follow the [naming pattern](reference-resource-naming.md#managed-resource-group-naming-conventions) `mrg-dwsp-<workspace-name>-<6-character-suffix>`.

   Confirm the full managed resource group name against your deployment records, especially if you created multiple workspaces with the same name. Use `DeletedAt` to cross-check when you deleted the workspace. Record the account's `Name`, `Location`, and original resource group from `ResourceId` for the purge.

   If you can't confirm which account belongs to the deleted workspace, contact Azure support before purging any account.

1. Follow [Purge a deleted resource](/azure/ai-services/recover-purge-resources?tabs=azure-portal#purge-a-deleted-resource) to permanently delete that account. Purging requires the `Microsoft.CognitiveServices/locations/resourceGroups/deletedAccounts/delete` permission. If you use the **Contributor** role, assign it at the subscription level; an assignment on the resource group isn't sufficient.
1. After the purge completes, retry workspace creation with the same subnet.

> [!WARNING]
> Purging permanently deletes the Foundry account and its associated data and keys. You can't restore a purged account. Confirm that you no longer need the account before you purge it.

## Discovery Studio sign-in fails because of stale browser data

When you open Microsoft Discovery Studio, sign-in might fail with the following message:

```output
Login failed. Please try again or contact support if the issue persists.
```

This issue can occur when the browser has stale authentication cookies or cached site data for Discovery Studio.

**Workaround:**

1. In the browser address bar, select the site information icon for `studio.discovery.microsoft.com`.
1. Open the browser's cookies and site data settings.
1. Delete the cookies and site data for `studio.discovery.microsoft.com`.
1. Reload the page, and then sign in again.

If sign-in still fails, [create an Azure support request](/azure/azure-portal/supportability/how-to-create-azure-support-request).

## Azure Policy blocks public IP creation during supercomputer deployment

A supercomputer deployment can fail when its network configuration requires a public IP address but an Azure Policy assignment denies public IP creation. The deployment operation includes an error similar to the following message:

```output
Create or update public IP failed. Resource was disallowed by policy.
Error code: RequestDisallowedByPolicy
```

**Workaround:**

- To deploy without a managed public IP for egress, configure the supercomputer to use `UserDefinedRouting` and provide the required management subnet, route table, and egress appliance. For instructions, see [Configure secure networking for a Microsoft Discovery supercomputer](how-to-configure-supercomputer-network-security.md).
- If the policy also prohibits a public management-plane IP, configure a [private supercomputer](how-to-configure-supercomputer-network-security.md#private-supercomputer) at creation and meet its prerequisites. `UserDefinedRouting` alone doesn't remove the management-plane public IP.
- If your deployment configuration requires a public IP address, ask your Azure Policy administrator whether an exemption is permitted at the deployment scope. Don't remove or bypass an organizational policy without approval.

## An unsupported region appears as a deployment option

A region that isn't currently supported for Microsoft Discovery might appear in a portal, template, or older version of the Discovery Toolbox. Deployment can then fail because of regional service availability, capacity, quota, or policy restrictions.

**Workaround:**

1. Use the current Discovery Toolbox or infrastructure template.
1. Create Discovery control-plane resources in a supported production home region: **East US**, **Sweden Central**, or **UK South**.
1. Confirm that the selected workload region supports the required services, model deployments, and compute capacity. For a same-region deployment, keep workloads in the home region. For a different workload region, follow [Deploy Microsoft Discovery across Azure regions](how-to-deploy-across-regions.md).

For current prerequisites and region guidance, see [Quickstart: Deploy Microsoft Discovery infrastructure](quickstart-infrastructure.md#prerequisites). A supported region doesn't guarantee available quota or capacity.

## An agent run reports that it couldn't confirm whether the run completed

An agent run in a session or task can intermittently end with the following message:

```output
Couldn't confirm whether this run completed. Check its current status and output before starting another run to avoid duplicate work. If the outcome remains unclear, contact Discovery support with the correlation ID.
```

This issue can occur when the connection to the underlying Microsoft Foundry agent response is interrupted before Microsoft Discovery receives the final result. Microsoft is investigating the issue.

**Workaround:**

1. Before you start another run, check the current status and output of the affected run.
1. If the run completed, use its output. If it didn't complete, start the run again.
1. If the outcome remains unclear, [create an Azure support request](/azure/azure-portal/supportability/how-to-create-azure-support-request) and include the correlation ID from the message.

## Session chat history doesn't appear after you run a task in the same session

In Microsoft Discovery Studio, if you chat in a session and then run a task from the **Tasks** tab of the same session, the earlier conversation might not appear when you return to the chat. Refreshing the browser doesn't restore it.

This issue occurs when Studio doesn't correctly load shared-session chat history that spans more than one page of results. A fix is being deployed. No workaround is currently available.

## Studio doesn't list all data assets when a session produces more than 100

In Microsoft Discovery Studio, the data assets view lists up to 100 storage assets for a session. This limit is by design. When a session or task produces more than 100 assets, **Download All** might not download the expected files.

A fix for **Download All** is being deployed.

**Workaround:**

- Download the listed assets individually.
- If you need assets that Studio doesn't list, [create an Azure support request](/azure/azure-portal/supportability/how-to-create-azure-support-request).

## A tool run fails with a generic error when the tool needs more memory than its node provides

A tool run in a session or task can fail with the following message, or the agent might report an earlier error that it recovered from instead of the final failure:

```output
An unexpected error occurred. Please retry in a few seconds. If the issue persists, contact support. (Correlation ID: <correlation-id>)
```

This issue can occur when the tool's container needs more memory than the VM size of its supercomputer node pool provides, and the container is stopped. Microsoft Discovery doesn't always report the memory failure as the cause.

**Workaround:**

1. Compare the `max_resources` memory (`ram`) in the [tool definition](how-to-create-tool-definition.md#step-2-define-the-infrastructure) with the memory of the node pool's VM size.
1. Run the tool on a node pool whose VM size provides enough memory for the tool's peak workload. If no such node pool exists, [create one](how-to-manage-supercomputers.md) with a larger VM size.
1. Run the session or task again.
