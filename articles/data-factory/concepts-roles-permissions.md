---
title: Roles and permissions for Azure Data Factory 
description: Describes the roles and permissions required to create Data Factories and to work with child resources.
ms.date: 07/29/2025
ms.topic: concept-article
ms.subservice: security
author: nabhishek
ms.author: abnarain
---

# Roles and permissions for Azure Data Factory

[!INCLUDE[appliesto-adf-xxx-md](includes/appliesto-adf-xxx-md.md)]

[!INCLUDE [Migrate to Data Factory in Microsoft Fabric](includes/migrate-to-fabric.md)]

Most roles needed for Azure Data Factory are some of the standard [Microsoft Entra built-in roles](/entra/identity/role-based-access-control/permissions-reference): Owner, Contributor, Reader, etc.

Though there is one special Azure Data Factory role: [**Data Factory Contributor**](#scope-of-the-data-factory-contributor-role)

This article explains what permissions are needed to perform actions in Azure Data Factory, what capabilities the **Data Factory Contributor** role has, and how to set up permissions.

## Permissions to create Data Factory instances

**To create Data Factory instances**, the user account that you use to sign in to Azure must be a member of the *contributor* role, the *owner* role, or an *administrator* of the Azure subscription. 

To view the permissions that you have in the subscription, in the Azure portal, select your username in the upper-right corner, and then select **My permissions**. If you have access to multiple subscriptions, select the appropriate subscription.

## Permissions to create and manage resources within Data Factory

- **To create and manage child resources in the Data Factory portal** - including datasets, linked services, pipelines, triggers, and integration runtimes you need **Data Factory Contributor** OR [**Microsoft Entra ID Contributor**](../role-based-access-control/built-in-roles.md#contributor) permissions at the **Resource Group** level or above.
  
  > [!NOTE]
  > If you already assigned the **Contributor** role at the **Resource Group** level or above, you do not need the **Data Factory Contributor** role. The [Contributor role](../role-based-access-control/built-in-roles.md#contributor) is a superset role that includes all permissions of the [Data Factory Contributor role](../role-based-access-control/built-in-roles.md#data-factory-contributor).

## Permissions to manage permissions within Data Factory

To give this access to other users, you need **Data Factory Contributor** permissions on the **Resource Group** that contains the Data Factory.

## Scope of the Data Factory Contributor role

Membership of the **Data Factory Contributor** role lets users do the following things:
- Create, edit, and delete data factories and child resources including datasets, linked services, pipelines, triggers, and integration runtimes.
- [Deploy Resource Manager templates.](#resource-manager-template-deployment) Resource Manager deployment is the deployment method used by Data Factory in the Azure portal.
- Manage App Insights alerts for a data factory.
- Create support tickets.

For more info about this role, see [Data Factory Contributor role](../role-based-access-control/built-in-roles.md#data-factory-contributor).

### Resource Manager template deployment

The **Data Factory Contributor** role, at the resource group level or above, lets users deploy Resource Manager templates. As a result, members of the role can use Resource Manager templates to deploy both data factories and their child resources, including datasets, linked services, pipelines, triggers, and integration runtimes. Membership in this role does not let the user create other resources.

Permissions on Azure Repos and GitHub are independent of Data Factory permissions. As a result, a user with repo permissions who is only a member of the Reader role can edit Data Factory child resources and commit changes to the repo, but can't publish these changes.

> [!IMPORTANT]
> Resource Manager template deployment with the **Data Factory Contributor** role does not elevate your permissions. For example, if you deploy a template that creates an Azure virtual machine, and you don't have permission to create virtual machines, the deployment fails with an authorization error.

   In publish context, **Microsoft.DataFactory/factories/write** permission applies to following modes.
- That permission is only required in Live mode when the customer modifies the global parameters.
- That permission is always required in Git mode since every time after the customer publishes, the factory object with the last commit ID needs to be updated.

## Custom scenarios and custom roles

Sometimes you may need to grant different access levels for different data factory users. For example:
- You may need a group where users only have permissions on a specific data factory.
- Or you may need a group where users can only monitor a data factory (or factories) but can't modify it.

You can achieve these custom scenarios by creating custom roles and assigning users to those roles. For more info about custom roles, see [Custom roles in Azure](..//role-based-access-control/custom-roles.md).

Here are a few examples that demonstrate what you can achieve with custom roles:

- Let a user create, edit, or delete any data factory in a resource group from the Azure portal.

  Assign the built-in **Data Factory contributor** role at the resource group level for the user. If you want to allow  access to any data factory in a subscription, assign the role at the subscription level.

- Let a user view (read) and monitor a data factory, but not edit or change it.

  Assign the built-in **reader** role on the data factory resource for the user.

- Let a user edit a single data factory in the Azure portal.

  This scenario requires two role assignments.

  1. Assign the built-in **contributor** role at the data factory level.
  2. Create a custom role with the permission  **Microsoft.Resources/deployments/**. Assign this custom role to the user at resource group level.

- Let a user be able to test connection in a linked service or preview data in a dataset

    Create a custom role with permissions for the following actions: **Microsoft.DataFactory/factories/getFeatureValue/read** and **Microsoft.DataFactory/factories/getDataPlaneAccess/action**. Assign this custom role on the data factory resource for the user.

- Let a user update a data factory from PowerShell or the SDK, but not in the Azure portal.

  Assign the built-in **contributor** role on the data factory resource for the user. This role lets the user see the resources in the Azure portal, but the user can't access the  **Publish** and **Publish All** buttons.

  
- Let a user run a pipeline without editing it.

  Create a custom role with the permission **Microsoft.DataFactory/factories/pipelines/createRun/action** and assign it at the narrowest required scope (add **Reader** only if portal visibility or run-output monitoring is needed).

  > [!NOTE]
  > Principals granted `pipelines/createRun/action` can supply runtime values for any [pipeline](concepts-parameters-variables.md) or [linked-service parameters](parameterize-linked-services.md) exposed by the pipeline author (including parameterized queries or connection targets), and the run executes using the permissions of the pipeline's configured managed identity or credentials rather than the caller's direct data-store permissions. Grant execution access only to trusted principals, apply least privilege on downstream data stores, and keep queries or targets fixed (using bound query parameters for data values) when callers shouldn't control them. Activity `secureInput`/`secureOutput` settings mask monitoring logs only and don't restrict execution.


## How to assign Microsoft Entra ID roles

For sample instructions about how to add a user to a Microsoft Entra ID role, see the [Add roles](/entra/identity/role-based-access-control/manage-roles-portal?tabs=admin-center) article.

## Related content

- Learn more about roles in Azure - [Understand role definitions](../role-based-access-control/role-definitions.md)
- Learn more about the **Data Factory contributor** role - [Data Factory Contributor role](../role-based-access-control/built-in-roles.md#data-factory-contributor).
