---
title: About VPN roles and permissions
titleSuffix: VPN Gateway
description: Learn about roles and permissions for VPN 
author: aybatra
ms.service: azure-vpn-gateway
ms.topic: concept-article
ms.date: 12/4/2024
ms.author: diberry

# Customer intent: As a network administrator, I want to understand the roles and permissions required for managing a VPN gateway, so that I can ensure the appropriate access and functionality for users and resources involved in VPN operations.
---
# About roles and permissions for VPN 

The VPN utilize multiple resources, such as virtual networks and IP addresses, during both creation and management operations.
Because of this, it's essential to verify permissions on all involved resources during these operations.

## Azure built-in roles

You can choose to assign [Azure built-in roles](../role-based-access-control/built-in-roles.md) to a user, group, service principal, or managed identity such as [Network contributor](../role-based-access-control/built-in-roles.md#network-contributor), which support all the required permissions for creating the gateway.
For more information, see [Steps to assign an Azure role](../role-based-access-control/role-assignments-steps.md).

## Custom roles

If the [Azure built-in roles](../role-based-access-control/built-in-roles.md) don't meet the specific needs of your organization, you can create your own custom roles.
Just like built-in roles, you can assign custom roles to users, groups, and service principals at management group, subscription, and resource group scopes.
For more information, see [Steps to create a custom role](../role-based-access-control/custom-roles.md#steps-to-create-a-custom-role)  .

To ensure proper functionality, check your custom role permissions to confirm user service principals, and managed identities operating the VPN gateway have the necessary permissions.
To add any missing permissions listed here, see [Update a custom role](../role-based-access-control/custom-roles-portal.md#update-a-custom-role).

## Permissions

Depending on whether you're creating new resources or using existing ones, add the appropriate permissions from the following list:

|Resource | Resource status | Required Azure permissions |
|---|---|---|
| Subnet | Create new| Microsoft.Network/virtualNetworks/subnets/write<br>Microsoft.Network/virtualNetworks/subnets/join/action |
| Subnet | Use existing| Microsoft.Network/virtualNetworks/subnets/read<br>Microsoft.Network/virtualNetworks/subnets/join/action |
| IP addresses| Create new| Microsoft.Network/publicIPAddresses/write<br>Microsoft.Network/publicIPAddresses/join/action |
| IP addresses  | Use existing| Microsoft.Network/publicIPAddresses/read<br>Microsoft.Network/publicIPAddresses/join/action |
| Local Network Gateway  | Create new/ Update existing| Microsoft.Network/localnetworkgateways/write |
| Connection | Create new/ Update existing| Microsoft.Network/connections/write <br> Microsoft.Network/virtualNetworkGateways/write on each linked virtual network gateway when an operation triggers linked-resource authorization |
| Connection/Preshared Key | Update existing | Microsoft.Network/connections/sharedKey/action | 
| Azure VPN Gateway | Create new/ Update existing| Microsoft.Network/localnetworkgateways/write<br>Microsoft.Network/publicIPAddresses/join/action<br>Microsoft.Network/virtualNetworks/subnets/join/action | 

For more information, see [Azure permissions for Networking](../role-based-access-control/permissions/networking.md) and [Virtual network permissions](../virtual-network/virtual-network-manage-subnet.md#permissions).

# Linked-resource authorization for connections

A virtual network gateway connection references one or more virtual network gateways. When a connection operation requires Gateway Manager to apply or validate configuration on a linked gateway, Azure performs a linked-resource authorization check.

In these cases, the caller must have both:

- Microsoft.Network/connections/write on the connection

- Microsoft.Network/virtualNetworkGateways/write on each linked virtual network gateway identified by the operation

This requirement can apply to connection configuration changes, including but not limited to custom IPsec/IKE policy changes. It does not necessarily mean that the virtual network gateway ARM resource is directly modified; the permission authorizes the operation against the linked gateway.

If authorization is missing, the operation fails with LinkedAuthorizationFailed. The error identifies the required action and linked resource scope.

## Roles scope

In the process of custom role definition, you can specify a role assignment scope at four levels: management group, subscription, resource group, and resources. To grant access, you assign roles to users, groups, service principals, or managed identities at a particular scope.

These scopes are structured in a parent-child relationship, with each level of hierarchy making the scope more specific. You can assign roles at any of these levels of scope, and the level you select determines how widely the role is applied.

For example, a role assigned at the subscription level can cascade down to all resources within that subscription, while a role assigned at the resource group level will only apply to resources within that specific group. Learn more about scope level
For more information, see [Scope levels](../role-based-access-control/scope-overview.md#scope-levels).

> [!NOTE]
> Allow sufficient time for [Azure Resource Manager cache](../role-based-access-control/troubleshooting.md) to refresh after role assignment changes.

## Additional services

To view roles and permissions for other services, see the following links:

- [Azure Application Gateway](../application-gateway/configuration-infrastructure.md)

- [Azure ExpressRoute](../expressroute/roles-permissions.md) 

- [Azure Firewall](../firewall/roles-permissions.md) 

- [Azure Route Server](../route-server/roles-permissions.md)

- [Azure Virtual WAN](../virtual-wan/roles-permissions.md)

- [Managed NVA](../virtual-wan/roles-permissions.md#nva-resources)

## Next steps

- [What is Azure Role Based Access](../role-based-access-control/overview.md)

- [Azure Role Based Access Control](/azure/role-based-access-control/role-assignments-list-portal)

