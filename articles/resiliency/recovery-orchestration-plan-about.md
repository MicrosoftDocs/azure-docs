---
title: About Azure Recovery Orchestration Plan
description: Learn about Azure Recovery Orchestration Plan and how it can help you orchestrate recovery across multiple resources within an application for zone resilience in Azure.
ms.topic: overview
ms.service: resiliency
ms.date: 10/26/2026
author: AbhishekMallick-MS
ms.author: v-mallicka
# Customer intent: "As a cloud administrator, I want to understand how Azure Recovery Orchestration Plan can help me orchestrate recovery across multiple resources within an application for zone resilience."
---


# About Azure Recovery Orchestration Plan

Azure Recovery Orchestration Plan performs efficient and seamless recovery by orchestrating recovery across multiple resources within an application for zone resilience. The capability integrates with Azure Service Groups to provide application-level recovery orchestration.

Recovery Orchestration Plans are a paid advanced capability and require the service group to be [enrolled in a usage plan](infrastructure-resiliency-manager-pricing.md#enroll-a-service-group-in-a-usage-plan). The usage plan identifies the Azure subscription to charge for the service group's usage. Usage plans don't have tiers. For charge eligibility and hourly proration, see [Billing and pricing](infrastructure-resiliency-manager-pricing.md#when-a-service-group-is-billed).

## Key benefits of Azure Recovery Orchestration Plan

With Recovery Orchestration Plan, you can:

- Define the order of recovery for resources within your application using customizable groups.
- Perform automated readiness checks to detect drift in your applications, increasing the chances of successful recovery.
- Execute zone failover operations across multiple resource types.
- Automate group-level actions using Azure Automation runbooks.
- Reprotect resources after failover to maintain ongoing protection.

>[!NOTE]
>The Recovery Orchestration Plan orchestrates recovery and doesn't protect individual resources. To protect resources, configure Azure Site Recovery for Virtual Machines (VMs) or use Highly Available (HA) solutions for other resources. This capability supports only zone recovery and doesn't support regional recovery.

## Understand recovery plan components and actions

This section defines how recovery plans organize resources, track states, and execute operations for coordinated recovery.

### Recovery plan and service groups

Create a Recovery Orchestration Plan within a service group. A service group represents your application and contains the Azure resources that make up your application. The recovery plan orchestrates the failover of these resources in a defined order.

### Plan status

The following plan statuses indicate the readiness for failover:

- **Ready**: The plan meets all requirements for failover. No resources have **Needs Attention** status.
- **Warning**: Some resources require attention, but you can still initiate failover if at least one included resource doesn’t have a **Needs Attention** status.

### Groups and recovery order

Groups define the order of resource recovery. By default, a Default Group is created. You can create other groups and move resources between them.

Resources within the same group fail over in parallel. Resources in different groups fail over sequentially - Group 2 starts only after all Group 1 resources complete failover.

### Resource protection and inclusion status

Each resource has a protection status and an inclusion status:

- **Protection status**: Azure Site Recovery, Highly Available (HA) solutions, or Not protected.
- **Included**: Resources actively part of the plan, orchestrated during failover.
- **Excluded**: Resources not included. HA resources are automatically excluded.
- **State not selected**: Default state for unprotected or non-HA resources. You must explicitly include or exclude the resources.

### Resources with Needs Attention status

Resources with issues preventing failover orchestration are marked **Needs Attention** with an appropriate reason. Resolve all **Needs Attention** items to move the plan to **Ready** state.

### Readiness checks

Automated readiness checks run every 24 hours. The readiness checks are categorized as:

- **Application Modification check**: Detects resources added to or removed from a Service Group.
- **Protection health check**: Validates protection solution and health for each resource.

You can also run readiness checks on demand from the **Execute** menu.

### Execution operations

The execution operations for plan orchestration are categorized as:

- **Failover**: Orchestrates failover from the active zone to the recovery zone.
- **Reprotect**: Reprotects resources after failover for continued replication.
- **Readiness check**: Runs on-demand readiness assessments.

### Group actions

Add Azure Automation runbooks as prescripts and postscripts. You can also add manual steps.

- **Pre-scripts**: Runs before group resources begin failover.
- **Post-scripts**: Runs after group resources complete failover.
- **Manual actions**: Allows resuming the failover job when it’s paused.

## Role-based access control

Recovery Orchestration Plans use two separate sets of permissions:

- **User permissions** control who can create, manage, and run operations such as failover and reprotect on a recovery plan.
- **Managed identity permissions** control what the plan's managed identity can do on the service group and on the resources in the plan. The managed identity performs the recovery operations on those resources.

### User roles

The following built-in roles provide different levels of access to Recovery Orchestration Plans for users:

| **Role** | **Description** |
|---|---|
| Azure Resilience Management Recovery Administrator | Create, update, and delete recovery plans and run recovery operations. Can also create role assignments allowed by the role's conditions. |
| Azure Resilience Management Recovery Contributor | Create, update, and delete recovery plans; run plan readiness check and recovery operations such as failover and re-protect; and manage recovery jobs. |
| Azure Resilience Management Recovery Operator | View recovery plans and run recovery plan actions, such as readiness checks, failover, and reprotect. Doesn't allow creating, updating, or deleting recovery plans. |
| Azure Resilience Management Recovery Reader | Read-only role to view recovery plans, resources in the plan, and recovery jobs and their status. |

### Managed identity permissions

The recovery orchestration service automatically assigns any missing roles that the recovery plan's managed identity needs on the service group and on the Azure resources included in the recovery plan. The service makes these role assignments when:

- You create or update a recovery plan.
- You run an on-demand readiness check on a recovery plan.

The service makes these role assignments by using the signed-in user's permissions. For the automatic role assignments to succeed, the signed-in user must have [Owner](/azure/role-based-access-control/built-in-roles/privileged#owner), [User Access Administrator](/azure/role-based-access-control/built-in-roles/privileged#user-access-administrator), or equivalent permissions to grant the required roles at the relevant scopes.

You can also assign the roles to the managed identity directly.

The service assigns the following roles to the plan's managed identity:

| **Scope** | **Roles** |
|---|---|
| Each Subscription that has a configured recovery resource | Reader, Service Group Member Relationship Contributor |
| Recovery plan's service group | Service Group Contributor, Service Group Reader |

The service also assigns the following roles, based on the protection solution for each resource in the plan:

| **Protection solution** | **Scope** | **Roles** |
|---|---|---|
| Azure Site Recovery | Recovery Services vault that contains the protected VM | Site Recovery Operator, Reader |
| Azure Site Recovery | On the Subscription in which Recovery Services Vault exists | Cost Management Contributor |
| Zone-resilient VM | The individual VM | Virtual Machine Contributor |
| Zone-resilient VM | The VM's subscription | Reader |
| Custom runbook (used as Protection solution or in a Group action) | Automation account that contains the runbook | Automation Job Operator |

> [!IMPORTANT]
> When different users perform update or readiness check operations on the recovery plan, the service adds the roles to the managed identity for any new resources in the service group that the user has access to. This auto-assignment is possible only when the user performing the operation has Owner, User Access Administrator, or equivalent permissions to grant the required roles at the relevant scopes.
>
> Any user with Azure Resilience Management Recovery Operator, Azure Resilience Management Recovery Contributor, or Azure Resilience Management Recovery Administrator can run failover on the plan. They can fail over every resource in the plan through the managed identity, including resources that the user can't manage directly.

## Related content

- [Support matrix for Azure Recovery Orchestration Plan](recovery-orchestration-plan-support-matrix.md).
- [Create and configure a Recovery Orchestration Plan](recovery-orchestration-plan-create-configure.md).
- [Execute failover and reprotect operations](recovery-orchestration-plan-execute.md).
