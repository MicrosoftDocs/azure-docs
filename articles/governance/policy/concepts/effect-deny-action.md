---
title: Azure Policy definitions denyAction effect
description: Azure Policy definitions denyAction effect determines how compliance is managed and reported.
ms.date: 03/04/2025
ms.topic: reference
---

# Azure Policy definitions denyAction effect

The `denyAction` effect is used to block requests based on intended action to resources at scale. The only supported action today is `DELETE`. This effect and action name helps prevent any accidental deletion of critical resources.

## DenyAction evaluation

When a request call with an applicable action name and targeted scope is submitted, `denyAction` prevents the request from succeeding. The request is returned as a `403 (Forbidden)`. In the portal, the `Forbidden` can be viewed as a deployment status that was prevented by the policy assignment.

`Microsoft.Authorization/policyAssignments`, `Microsoft.Authorization/denyAssignments`, `Microsoft.Blueprint/blueprintAssignments`, `Microsoft.Resources/deploymentStacks`, `Microsoft.Resources/subscriptions`, and `Microsoft.Authorization/locks` are all exempt from `denyAction` enforcement to prevent lockout scenarios.

### Subscription deletion

Policy doesn't block removal of resources that happens during a subscription deletion.

### Resource group deletion

Policy evaluates resources that support location and tags against `denyAction` policies during a resource group deletion. Only policies that have the `cascadeBehaviors` set to `deny` in the policy rule block a resource group deletion. Policy doesn't block removal of resources that don't support location and tags nor any policy with `mode:all`.

### Cascade deletion

Cascade deletion occurs when deleting of a parent resource is implicitly deletes all its child and extension resources. Policy doesn't block removal of child and extension resources when a delete action targets the parent resources. For example, `Microsoft.Insights/diagnosticSettings` is an extension resource of `Microsoft.Storage/storageaccounts`. If a `denyAction` policy targets `Microsoft.Insights/diagnosticSettings`, a delete call to the diagnostic setting (child) fails, but a delete to the storage account (parent) implicitly deletes the diagnostic setting (extension).

[!INCLUDE [azure-policy-deny-action](../../includes/policy/azure-policy-deny-action.md)]

## DenyAction properties

The `details` property of the `denyAction` effect has all the subproperties that define the action and behaviors.

- `actionNames` (required)
  - An _array_  that specifies what actions to prevent from being executed.
  - Supported action names are: `delete`.
- `cascadeBehaviors` (optional)
  - An _object_ that defines which behavior is followed when a resource is implicitly deleted when a resource group is removed.
  - Only supported in policy definitions with [mode](./definition-structure-basics.md#resource-manager-modes) set to `indexed`.
  - Allowed values are `allow` or `deny`.
  - Default value is `deny`.

## DenyAction example

Example: Deny any delete calls targeting database accounts that have a tag environment that equals prod. Since cascade behavior is set to deny, block any `DELETE` call that targets a resource group with an applicable database account.

```json
{
  "if": {
    "allOf": [
      {
        "field": "type",
        "equals": "Microsoft.DocumentDb/accounts"
      },
      {
        "field": "tags.environment",
        "equals": "prod"
      }
    ]
  },
  "then": {
    "effect": "denyAction",
    "details": {
      "actionNames": [
        "delete"
      ],
      "cascadeBehaviors": {
        "resourceGroup": "deny"
      }
    }
  }
}
```

## AuditAction

The `auditAction` effect is the audit form of `denyAction`. It uses the same `details` properties as `denyAction`, but it doesn't block the request. Use it to see which requests a `denyAction` policy would block before you turn on enforcement.

A policy definition can let the assignment choose between the two effects with a parameter. For example, the built-in definition [Users must authenticate with multi-factor authentication to delete resources](https://github.com/Azure/azure-policy/blob/master/built-in-policies/policyDefinitions/General/MFA_DenyAction.json) allows `AuditAction`, `DenyAction`, and `Disabled`, and defaults to `AuditAction`.

When a request matches an `auditAction` policy, the request succeeds and Azure Policy adds a `Microsoft.Authorization/policies/audit/action` operation to the activity log. Because the effect evaluates requests and not resources, the compliance view for the assignment shows no resources. To find the events, query the activity log. For an example, see [Apply MFA self-enforcement through Azure Policy](../tutorials/mfa-enforcement.md#audit-mode).

### AuditAction example

Example: Log any delete call that targets a database account with a tag environment that equals prod, without blocking it.

```json
{
  "if": {
    "allOf": [
      {
        "field": "type",
        "equals": "Microsoft.DocumentDb/accounts"
      },
      {
        "field": "tags.environment",
        "equals": "prod"
      }
    ]
  },
  "then": {
    "effect": "auditAction",
    "details": {
      "actionNames": [
        "delete"
      ]
    }
  }
}
```

## Next steps

- Review examples at [Azure Policy samples](/azure/governance/policy/samples/index).
- Review the [Azure Policy definition structure](definition-structure-basics.md).
- Understand how to [programmatically create policies](../how-to/programmatically-create.md).
- Learn how to [get compliance data](../how-to/get-compliance-data.md).
- Learn how to [remediate non-compliant resources](../how-to/remediate-resources.md).
- Review [Azure management groups](../../management-groups/overview.md).
