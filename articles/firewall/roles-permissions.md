---
title: About Azure Firewall roles and permissions
titleSuffix: Azure Firewall
description: Learn about roles and permissions for Azure Firewall.
author: raboilla
ms.service: azure-firewall
ms.topic: concept-article
ms.date: 03/28/2026
ms.author: diberry

# Customer intent: "As an IT administrator, I want to configure roles and permissions for Azure Firewall, so that I can ensure the right access controls and functionalities are in place for users managing network resources."
---
# About roles and permissions for Azure Firewall

Azure Firewall uses multiple resources, such as virtual networks and IP addresses, during both creation and management operations.
Because of this dependency, you need to verify permissions on all involved resources during these operations.

## Azure built-in roles

Assign [Azure built-in roles](../role-based-access-control/built-in-roles.md) to a user, group, service principal, or managed identity, such as [Network contributor](../role-based-access-control/built-in-roles.md#network-contributor), which supports all the required permissions for creating the gateway.
For more information, see [Steps to assign an Azure role](../role-based-access-control/role-assignments-steps.md).

## Custom roles

If the [Azure built-in roles](../role-based-access-control/built-in-roles.md) don't meet the specific needs of your organization, create your own custom roles.
Like built-in roles, assign custom roles to users, groups, and service principals at management group, subscription, and resource group scopes.
For more information, see [Steps to create a custom role](../role-based-access-control/custom-roles.md#steps-to-create-a-custom-role).

To ensure proper functionality, check your custom role permissions to confirm user service principals and managed identities operating the Azure Firewall have the necessary permissions.
To add any missing permissions listed here, see [Update a custom role](../role-based-access-control/custom-roles-portal.md#update-a-custom-role).

## Permissions

Depending on whether you're creating new resources or using existing ones, add the appropriate permissions from the following list for Azure Firewall in a hub virtual network:

| Resource | Resource status | Required Azure permissions |
|---|---|---|
| Subnet | Create new | Microsoft.Network/virtualNetworks/subnets/write<br>Microsoft.Network/virtualNetworks/subnets/join/action |
| Subnet | Use existing | Microsoft.Network/virtualNetworks/subnets/read<br>Microsoft.Network/virtualNetworks/subnets/join/action |
| IP addresses | Create new | Microsoft.Network/publicIPAddresses/write<br>Microsoft.Network/publicIPAddresses/join/action |
| IP addresses | Use existing | Microsoft.Network/publicIPAddresses/read<br>Microsoft.Network/publicIPAddresses/join/action |
| Azure Firewall | Create new or Update existing | Microsoft.Network/virtualNetworks/subnets/join/action<br>Microsoft.Network/publicIPAddresses/join/action<br>Microsoft.Network/virtualHubs/read |

If you're creating an Azure Firewall in Azure Virtual WAN, add the following permission:

| Resource | Resource status | Required Azure permissions |
|---|---|---|
| virtualHubs | Create new/Update existing | Microsoft.Network/virtualHubs/read |

For more information, see [Azure permissions for Networking](../role-based-access-control/permissions/networking.md) and [Virtual network permissions](../virtual-network/virtual-network-manage-subnet.md#permissions).

## Roles scope

When you create a custom role, specify a role assignment scope at one of four levels: management group, subscription, resource group, or resource. To grant access, assign roles to users, groups, service principals, or managed identities at a particular scope.

These scopes are structured in a parent-child relationship, with each level of hierarchy making the scope more specific. You can assign roles at any of these levels of scope, and the level you select determines how widely the role is applied.

For example, a role assigned at the subscription level can cascade down to all resources within that subscription, while a role assigned at the resource group level only applies to resources within that specific group.
For more information, see [Scope levels](../role-based-access-control/scope-overview.md#scope-levels).

## Additional services

To view roles and permissions for other services, see the following links:

- [Azure Application Gateway](../application-gateway/configuration-infrastructure.md)

- [Azure ExpressRoute](../expressroute/roles-permissions.md)

- [Azure Route Server](../route-server/roles-permissions.md)

- [Azure Virtual WAN](../virtual-wan/roles-permissions.md)

- [Managed NVA](../virtual-wan/roles-permissions.md#nva-resources)

- [Azure VPN Gateway](../vpn-gateway/roles-permissions.md)

> [!NOTE]
> After you change role assignments, allow sufficient time for [Azure Resource Manager cache](../role-based-access-control/troubleshooting.md) to refresh.

## Next steps

[What's Azure Role Based Access](../role-based-access-control/overview.md)
[Azure Role Based Access Control](/azure/role-based-access-control/role-assignments-list-portal)
