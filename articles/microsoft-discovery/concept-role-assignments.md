---
title: Role assignments in Microsoft Discovery
description: Learn about Azure role-based access control (RBAC) for Microsoft Discovery, including platform, project, and resource-specific roles and how to assign them.
author: mukesh-dua
ms.author: mukeshdua
ms.service: azure
ms.topic: concept-article
ms.date: 12/14/2026
---

# Role assignments in Microsoft Discovery

Microsoft Discovery uses Azure role-based access control permissions to control who can access resources and what actions they can perform. This article explains the platform, project, and resource-specific Microsoft Discovery roles, the other Azure roles commonly required alongside them, and how to assign roles by using the Azure portal, Azure CLI, or Azure PowerShell.

## Understanding role assignments

A role assignment is the mechanism by which access is granted or revoked in Azure. Each assignment binds a **security principal** (user, group, or service principal) to a **role definition** at a particular **scope** (subscription, resource group, or resource).

**Example:** "User Sarah Johnson has the *Microsoft Discovery Platform Contributor (Preview)* role assigned on the resource group `contoso-discovery-rg`."

In that example:

| Component | Value |
|-----------|-------|
| Principal | Sarah Johnson (user) |
| Role | Microsoft Discovery Platform Contributor (Preview) |
| Scope | Resource group `contoso-discovery-rg` |

For background on Azure RBAC concepts, see [Azure role-based access control documentation](../role-based-access-control/overview.md).

## Microsoft Discovery first-party service principals

Microsoft Discovery uses two Microsoft-owned first-party applications, not your user-assigned managed identity or a human persona, to provision and operate Discovery resources. Each application is represented by a service principal, visible as an Enterprise Application in your Microsoft Entra tenant.

| Service principal | Application (client) ID | Purpose |
| --- | --- | --- |
| Discovery control-plane service App | `92c174ac-8e41-4815-a1b7-d81b19ab03ce` | Provisions and manages Discovery infrastructure. |
| Discovery data-plane service App | `bc51a560-ae79-4282-99f5-9346aecfc860` | Runs Discovery service operations and accesses supporting resources. |

These application (client) IDs are shared across all Microsoft Entra tenants. Each service principal also has a separate, tenant-specific **object ID**, which is what Azure role assignments reference in your tenant. To look up the object ID in your tenant, see [Verify the service principal](how-to-configure-network-security.md#verify-the-service-principal).

### Permissions on the managed resource group

A [managed resource group](concept-security-overview.md#deployment-and-trust-boundary) (MRG) contains the Azure resources that Microsoft Discovery creates and manages on your behalf. Discovery's managed-resource configuration grants both first-party service principals platform-managed **Owner** access on the MRG. Provisioning also creates explicit role assignments for specific service operations and data access, and these assignments vary by resource type. They're listed separately because management-plane Owner access doesn't automatically grant every data-plane permission a service needs.

| Managed resource group | Control-plane additional roles | Data-plane additional roles |
| --- | --- | --- |
| Supercomputer | Azure Kubernetes Service RBAC Admin | Reader, Azure Kubernetes Service RBAC Admin |
| Workspace | Azure AI User, Cognitive Services OpenAI User, Storage Blob Data Contributor | Azure AI User, Cognitive Services OpenAI User, Storage Blob Data Contributor, Storage Queue Data Contributor, Log Analytics Reader, Contributor |
| Bookshelf | Azure AI Owner, Search Index Data Contributor | Azure AI Owner, Search Index Data Contributor, Log Analytics Data Reader, Storage Blob Data Contributor, Storage Queue Data Contributor |

These assignments are made at the MRG scope, so they apply to the applicable resources inside that group. Don't modify or remove these service-managed role assignments; see [What the service manages automatically](concept-managed-identities.md#what-the-service-manages-automatically).

### Permissions on customer-owned resources

MRG role assignments don't extend to resources you own outside the MRG, such as an existing virtual network, subnet, or user-assigned managed identity. For supercomputer networking, Discovery separately creates **Network Contributor** role assignments for:

- The **Discovery control-plane service App** on the configured main subnet.
- The **AKS cluster managed identity** on the main subnet, and on the management subnet when one is supplied.

The AKS cluster managed identity is distinct from the two Discovery first-party service principals in the preceding table. It's the [supercomputer cluster identity](concept-managed-identities.md#supercomputer) backed by your user-assigned managed identity. For the subscription-level roles the control-plane service principal also needs for network hardening, see [Required role assignments](concept-network-security.md#required-role-assignments).

## Built-in Microsoft Discovery roles

Microsoft Discovery provides platform-wide roles and least-privilege roles for individual projects and shared resources. Platform roles are listed first in order of decreasing permissions.

### Microsoft Discovery Platform Administrator (Preview)

**Role definition ID:** `7a2b6e6c-472e-4b39-8878-a26eb63d75c6`

**Target persona:** Platform admins (IT administrators, DevOps engineers)

Platform admins manage the infrastructure that scientists and engineers depend on. They're familiar with Azure, prioritize security and governance, and are responsible for creating the core resources that other users need to work with Microsoft Discovery.

**Assignable scopes:** Subscription, resource group

**Primary interfaces:** Azure portal, Microsoft Discovery Studio, REST APIs, CLIs, and SDKs

**Description:** Grants full access to manage all `Microsoft.Discovery` resources, including both control plane and data plane operations.

**Key capabilities:**

- Full administrative access to all Microsoft Discovery resources
- Create, update, and delete workspaces, supercomputers, storage containers, and node pools
- Complete control over project lifecycle management
- Manage tools, models, agents, workflows, investigations, and bookshelves
- Full access to data containers and data assets
- Configure platform settings and manage access controls

> [!NOTE]
> Assigning any of the Microsoft Discovery built-in roles requires the **Owner**, **User Access Administrator**, or **Role Based Access Control Administrator** role at the target scope. The Microsoft Discovery Platform Administrator (Preview) role doesn't grant the ability to assign the Microsoft Discovery built-in roles to other users or groups.

**Permissions:**

| Permission | Purpose |
|------------|---------|
| `Microsoft.Discovery/locations/operationStatuses/read` | Fetch the status of ongoing API operations |
| `Microsoft.Discovery/checkNameAvailability/action` | Verify workspace name uniqueness during creation |
| `Microsoft.Discovery/*` | Read, write, and delete access to all Microsoft Discovery resource types |
| `Microsoft.Authorization/*/read` | Check assigned permissions for each resource |
| `Microsoft.Insights/alertRules/*` | Read and modify alert rules on resources |
| `Microsoft.Resources/deployments/*` | Fetch deployment status of resources in the resource group |
| `Microsoft.Resources/subscriptions/resourceGroups/read` | Read resources within a resource group |
| `Microsoft.Network/virtualNetworks/subnets/read` | Read subnet configuration used during supercomputer deployment |
| `Microsoft.Network/virtualNetworks/read` | Read virtual network configuration during supercomputer deployment |
| `Microsoft.Network/virtualNetworks/subnets/join/action` | Linked access check for supercomputer node pool subnet references |
| `Microsoft.Support/*` | Raise support tickets for the subscription |
| `Microsoft.Authorization/roleAssignments/write` | Assign supporting infrastructure roles to service principals such as managed identities during resource provisioning |
| `Microsoft.Authorization/roleAssignments/delete` | Revoke those supporting role assignments when required |

**Data actions:** `Microsoft.Discovery/*`

---

### Microsoft Discovery Platform Contributor (Preview)

**Role definition ID:** `01288891-85ee-45a7-b367-9db3b752fc65`

**Target persona:** Scientists and researchers (computational scientists, domain experts, research teams)

Contributors are end users of the platform: trained scientists and researchers working at commercial enterprises who are domain experts in science verticals such as chemistry, physics, or biology. They work across multiple early-stage R&D projects and are not comfortable with Azure administration or high-performance computing setup.

**Assignable scopes:** Subscription, resource group

**Primary interface:** Microsoft Discovery Studio

**Description:** Grants permissions to view and operate on most Discovery platform resources—including workspaces, supercomputers, storages, agents, bookshelves, data containers, models, tools, workflows, and investigations—and to perform data plane actions. Doesn't allow creating, updating, or deleting core infrastructure resources such as workspaces, supercomputers, storages, bookshelves, node pools, or projects. This role is in preview and subject to change.

**Key capabilities:**

- Create, modify, and manage investigations, tools, models, agents, and workflows
- Full control over data containers and data assets
- Read access to workspaces, supercomputers, storages, bookshelves, and node pools
- Share and collaborate on research through conversations and shared investigations

**Key limitations:**

- Can't create, update, or delete workspaces, supercomputers, storages, bookshelves, node pools, or projects
- Can't manage platform configuration or assign roles to other users

**Permissions:**

| Permission | Purpose |
|------------|---------|
| `Microsoft.Discovery/locations/operationStatuses/read` | Fetch the status of ongoing API operations |
| `Microsoft.Discovery/operations/read` | Fetch operations and their details |
| `Microsoft.Discovery/workspaces/read` | Read workspace details |
| `Microsoft.Discovery/supercomputers/read` | Read supercomputer details |
| `Microsoft.Discovery/storages/read` | Read discovery storage details |
| `Microsoft.Discovery/agents/*` | Read, write, and delete agents |
| `Microsoft.Discovery/bookshelves/read` | Read bookshelf details |
| `Microsoft.Discovery/dataContainers/*` | Read, write, and delete data containers; for backward compatibility with v1 |
| `Microsoft.Discovery/dataContainers/dataAssets/*` | Read, write, and delete data assets within data containers; This is for backward compatibility with v1 |
| `Microsoft.Discovery/storageContainers/*` | Read, write, and delete storage containers |
| `Microsoft.Discovery/storageContainers/storageAssets/*` | Read, write, and delete storage assets within storage containers |
| `Microsoft.Discovery/models/*` | Read, write, and delete models; for backward compatibility with v1 |
| `Microsoft.Discovery/supercomputers/nodePools/read` | Read node pools within supercomputers |
| `Microsoft.Discovery/tools/*` | Read, write, and delete tools |
| `Microsoft.Discovery/workflows/*` | Read, write, and delete workflows; for backward compatibility with v1 |
| `Microsoft.Discovery/workspaces/projects/read` | Read project details |
| `Microsoft.Insights/alertRules/*` | Read and modify alert rules on resources |
| `Microsoft.Authorization/*/read` | Read role assignments for a resource |
| `Microsoft.Resources/deployments/*` | Fetch resource deployment details, including status |
| `Microsoft.Resources/subscriptions/resourceGroups/read` | Read resource groups within the scope |
| `Microsoft.Support/*` | Create support tickets when assistance is required |

**Not actions (excluded from this role's permissions):**

The `NotActions` setting subtracts permissions from this role's `Actions`; it isn't a deny assignment. Another role can grant an excluded action. Review all effective and inherited assignments when assessing a user's access.

| Not action | Description |
|------------|-------------|
| `Microsoft.Discovery/workspaces/write` | Can't create or update workspaces |
| `Microsoft.Discovery/workspaces/delete` | Can't delete workspaces |
| `Microsoft.Discovery/supercomputers/write` | Can't create or update supercomputers |
| `Microsoft.Discovery/supercomputers/delete` | Can't delete supercomputers |
| `Microsoft.Discovery/storages/write` | Can't create or update storages |
| `Microsoft.Discovery/storages/delete` | Can't delete storages |
| `Microsoft.Discovery/bookshelves/write` | Can't create or update bookshelves |
| `Microsoft.Discovery/bookshelves/delete` | Can't delete bookshelves |
| `Microsoft.Discovery/supercomputers/nodePools/write` | Can't create or update node pools |
| `Microsoft.Discovery/supercomputers/nodePools/delete` | Can't delete node pools |
| `Microsoft.Discovery/workspaces/projects/write` | Can't create or update projects |
| `Microsoft.Discovery/workspaces/projects/delete` | Can't delete projects |

**Data actions:** `Microsoft.Discovery/*`

---

### Microsoft Discovery Platform Reader (Preview)

**Role definition ID:** `3bb7c424-af4e-436b-bfcc-8779c8934c31`

**Target persona:** Observers and reviewers (guest users, internal teams, partners)

Readers have limited privileges to view and review information. They can't create or update resources and can't perform any computational work on the platform.

**Assignable scopes:** Subscription, resource group

**Primary interface:** Microsoft Discovery Studio (read-only)

**Description:** Grants read-only permissions to view all `Microsoft.Discovery` resources for both control plane and data plane operations. This role is in preview and subject to change.

**Key capabilities:**

- Read-only access to all resources, including workspaces, projects, investigations, and research outputs
- Monitor research activities, workflow executions, and results
- Read access to bookshelves, conversations, and shared research data
- View tools, models, agents, and workflow configurations

**Key limitations:**

- Can't create, update, or delete any resources
- Can't run workflows, start investigations, or perform computational work
- Can't upload or modify data containers or data assets

**Permissions:**

| Permission | Purpose |
|------------|---------|
| `Microsoft.Discovery/*/read` | List and view all Microsoft Discovery resource types |
| `Microsoft.Resources/deployments/read` | List and view deployments of resources within the scope |
| `Microsoft.Resources/subscriptions/resourceGroups/read` | Read resource group details within the scope |

**Data actions:** `Microsoft.Discovery/*/read`

---

### Project-level roles

Assign project roles directly to an individual project so a user can work in one project without gaining access to every project in the workspace.

| Role | Capabilities | Recommended scope |
|---|---|---|
| **Microsoft Discovery Project Contributor (Preview)** | Manage an existing project's investigations, shared sessions, agents, tasks, Discovery Engine operations, and project settings. Can't create a new project or assign roles. | Project |
| **Microsoft Discovery Project Reader (Preview)** | Read a project and its project-owned content without creating, changing, running, or deleting resources. | Project |

Project roles don't automatically grant access to shared tools, chat model deployments, storage containers, storage accounts, or bookshelves. Assign project roles as part of the following access bundles:

- Pair **Project Contributor** with Tools Reader, Chat Model Reader, Storage Account Contributor, Storage Blob Data Contributor, Storage Container Contributor, and Bookshelf Index Data Reader when the user authors agents and manages project artifacts.
- Pair **Project Reader** with Storage Container Reader and Storage Blob Data Reader to review investigation assets and content. Add Tools Reader if the user must view tool definitions. Add Bookshelf Index Data Reader only if the user should also be able to list and query accessible knowledge bases.

You don't need Tools Reader and Chat Model Reader solely to run agents that a platform administrator already created. Project Contributor also permits Discovery Engine execution without a separate Chat Model Reader assignment for its platform-configured `gpt-5-4` deployment.

For the complete access model, see [Project-level access control in Microsoft Discovery](concept-project-rbac.md).

---

### Resource-specific roles

Use resource-specific roles with project roles to grant access only to the shared resources that a project user needs.

| Role | Capabilities | Recommended scope |
|---|---|---|
| **Microsoft Discovery Tools Reader (Preview)** | Read and select registered tools, including attaching an approved tool to an agent. | Tool, resource group, or subscription |
| **Microsoft Discovery Chat Model Reader (Preview)** | Read and select chat model deployments when creating or updating an agent. | Chat model deployment or workspace |
| **Microsoft Discovery Storage Container Reader (Preview)** | Read Discovery storage container and storage asset metadata. | Storage container |
| **Microsoft Discovery Storage Container Contributor (Preview)** | Create, update, and delete Discovery storage assets without managing the container resource itself. | Storage container |

The storage container roles don't grant access to the underlying blob contents. Assign **Storage Blob Data Reader** or **Storage Blob Data Contributor** separately on the backing Azure Storage scope.

---

### Microsoft Discovery Bookshelf Index Data Reader - Preview

**Role definition ID:** `8ec773c5-7ce6-4b78-91d1-182f8faa536d`

**Target persona:** AI developers who need to discover and query knowledge bases they didn't create

**Assignable scopes:** Subscription, resource group, resource

**Primary interface:** REST APIs, SDKs

**Description:** Grants query access to search and retrieve data from Microsoft Discovery Bookshelf knowledge bases and read-only access to list bookshelves and their knowledge bases.

**Key capabilities:**

- Retrieving data from Microsoft Discovery Bookshelf knowledge base versions using Discovery Agents
- Minimum required access for agents to query linked knowledge bases
- Discovering and listing bookshelves and knowledge bases that you can access

**Key limitations:**

- Can't create, update, index, or delete bookshelves or knowledge bases
- Can't manage knowledge base versions or indexing operations
- Doesn't grant access to Microsoft Discovery operations beyond the listed bookshelf and knowledge base permissions

**Permissions:**

| Permission | Purpose |
|------------|---------|
| `Microsoft.Discovery/bookshelves/read` | List and read accessible Bookshelf resources |
| `Microsoft.Discovery/bookshelf/knowledgebases/read` | List accessible knowledge bases |
| `Microsoft.Discovery/bookshelf/knowledgebases/operations/read` | Read knowledge base operation status |
| `Microsoft.Discovery/bookshelf/knowledgeBaseVersions/query/action` | Query and retrieve data from knowledge base versions |

**Data actions:** Knowledge base list, operation-status read, and query actions shown in the preceding table

---

### Discovery NSP Perimeter Joiner (custom role)

**Target persona:** Microsoft Discovery first-party service principal (**Discovery control-plane service App**, app ID `92c174ac-8e41-4815-a1b7-d81b19ab03ce`) — *not* a human user.

**Assignable scopes:** Subscription

**Primary interface:** Azure CLI, Azure PowerShell, Azure portal (created by a subscription Owner during initial setup)

**Description:** A *customer-created custom role* that grants the Microsoft Discovery control plane the minimum permissions it needs to associate (join) managed PaaS resources to the workspace's Network Security Perimeter (NSP) when provisioning network-hardened workspaces, supercomputers, and bookshelves. The NSP itself, and its access-rule profiles, are created by the Discovery service in the workspace's managed resource group; this role only authorizes the *resource-association* step. Network hardening is enabled by default for all new Discovery resources, so this role assignment is a one-time setup step per subscription.

**Key capabilities:**

- Joins managed PaaS resources (Azure OpenAI, Cosmos DB, Key Vault, Storage, Azure AI Search) to the Discovery-managed NSP at deployment time (creates the `resourceAssociations` entry on the NSP)
- Reads NSP operation status to track association progress

**Key limitations:**

- Can't create, modify, or delete the NSP resource itself, its profiles, or its access rules
- Can't create, modify, or delete `resourceAssociations` outside the join action (no broad write/delete on the NSP)
- Can't read or modify any other Azure resource
- Doesn't grant any data plane access

**Permissions:**

| Permission | Purpose |
|------------|---------|
| `Microsoft.Network/networkSecurityPerimeters/joinPerimeterRule/action` | Join managed resources to a Network Security Perimeter |
| `Microsoft.Network/locations/networkSecurityPerimeterOperationStatuses/read` | Read the status of NSP operations |

**Data actions:** None

> [!IMPORTANT]
> This role isn't a built-in Azure role — you create it once per subscription. Workspace, supercomputer, and bookshelf creation fail with NSP association errors if this role isn't assigned to the **Discovery control-plane service App** service principal before the first deployment. For full instructions, see [Assign the NSP Perimeter Joiner role](how-to-configure-network-security.md?tabs=azure-cli#assign-the-nsp-perimeter-joiner-role).

---

## Roles required by persona

For onboarding automation, distinguish these target-user personas from the identity executing each stage. Planning and default readiness checks use subscription Reader; landing-zone preparation requires separate elevated authority. See [Onboarding permissions by stage](reference-deployment-permissions.md). Activate PIM-eligible roles before the operation that needs them; eligibility alone doesn't grant active access.

The following lists summarize the recommended role combinations for each user persona. Assign roles at the subscription or resource group scope, except where a specific scope is listed. You can add more roles as your requirements grow.

> [!TIP]
> Start with least-privilege roles scoped to the narrowest scope needed, and expand permissions only as required.

### Platform administrator

The platform administrator persona uses the following roles:

[!INCLUDE [Platform Administrator persona roles](includes/platform-administrator-roles.md)]

### Scientist or researcher

The scientist persona uses the following roles:

[!INCLUDE [Scientist persona roles](includes/scientist-roles.md)]

### Reader or viewer

- Microsoft Discovery Platform Reader (Preview)
- Reader

## Other Azure roles definition

Some workflows require Azure built-in roles beyond the Microsoft Discovery roles. The following table lists the most common ones.

| Role | Scenario | Recommended scope |
|------|----------|-------------------|
| Managed Identity Contributor | Create, read, update, and delete User Assigned Managed Identity (UAMI) resources | Subscription, resource group |
| Managed Identity Operator | Read and assign a managed identity to an Azure resource; doesn't grant role-assignment authority | Subscription, resource group, resource |
| Storage Account Contributor | Manage Azure Storage account configuration and account keys; doesn't grant Microsoft Entra-authorized access to blob contents | Subscription, resource group, resource |
| Storage Blob Data Contributor | Upload, manage, and delete files within Azure Blob Storage containers | Subscription, resource group, resource |
| Storage Blob Data Reader | Read files within Azure Blob Storage containers | Subscription, resource group, resource |
| Network Contributor | Create, read, update, and delete virtual network resources | Subscription, resource group |
| AcrPush | Upload tool or model images to Azure Container Registry | Subscription, resource group, resource |
| Reader | Read API operation status for deployments | Subscription |

> [!IMPORTANT]
> If you deploy the networking resources into a separate resource group from your other Discovery resources, make sure you assign yourself the appropriate permissions on the virtual network's resource group so that the supercomputer resource deploys successfully. The permissions worth considering are **Network Contributor** and **Microsoft Discovery Platform Administrator (Preview)**.

## Who can assign Microsoft Discovery roles

To assign Azure roles, you need one of the following roles at the assignment scope:

[!INCLUDE [Role-assignment authority](includes/role-assignment-authority.md)]

Owner manages resources and user access and is recommended for initial platform setup. User Access Administrator manages user access without requiring full resource management permissions. Role Based Access Control Administrator manages role assignments without the broader access management permissions of User Access Administrator.

The **Microsoft Discovery Platform Administrator (Preview)** role can't assign the Microsoft Discovery built-in roles. Use one of the role-assignment roles instead.

## Understanding assignment scopes

Assign Microsoft Discovery roles at the scope levels that each role supports:


**Subscription scope**
- Grants access to all Microsoft Discovery resources within the subscription.
- Best suited for platform administrators who need broad access.
- Use sparingly and only for trusted administrators.

**Resource group scope**
- Grants access to all Microsoft Discovery resources within a specific resource group.
- Well suited for team-based access where multiple workspaces exist in the same resource group.
- Recommended: Assign roles after the resource group containing Discovery resources is created to avoid inheritance gaps.

**Resource scope**
- Grants access to one workspace, project, tool, chat model deployment, storage container, or bookshelf, depending on the role.
- Best suited for project isolation and least-privilege access to shared resources.
- Recommended for project users who shouldn't inherit access to sibling projects or resources.

## Assign roles

### Azure portal

1. Navigate to the appropriate scope (subscription, resource group, or resource).
1. Select **Access control (IAM)** from the left menu.
1. Select **Add** > **Add role assignment**.
1. On the **Role** tab, search for the Microsoft Discovery role you want to assign and select it.
1. Select **Next**.
1. On the **Members** tab, ensure **Assign access to** is set to **User, group, or service principal**.
1. Select **+ Select members**, choose the principals, and select **Next**.
1. Review the assignment and select **Review + assign**.

> [!IMPORTANT]
> Ensure that workspaces and resource groups are fully provisioned before assigning workspace-scoped or resource group-scoped roles to avoid access gaps.

### Azure CLI

```azurecli
# Assign Platform Administrator role to a user at subscription scope
az role assignment create \
  --assignee user@contoso.com \
  --role "Microsoft Discovery Platform Administrator (Preview)" \
  --scope "/subscriptions/{subscription-id}"

# Assign Platform Contributor role to a user at resource group scope
az role assignment create \
  --assignee user@contoso.com \
  --role "Microsoft Discovery Platform Contributor (Preview)" \
  --scope "/subscriptions/{subscription-id}/resourceGroups/{rg-name}"

# Assign Platform Reader role to a group at resource group scope
az role assignment create \
  --assignee-object-id {group-object-id} \
  --role "Microsoft Discovery Platform Reader (Preview)" \
  --scope "/subscriptions/{subscription-id}/resourceGroups/{rg-name}"

# Assign Bookshelf Index Data Reader role to a managed identity at resource group scope
az role assignment create \
  --assignee {managed-identity-object-id} \
  --role "Microsoft Discovery Bookshelf Index Data Reader - Preview" \
  --scope "/subscriptions/{subscription-id}/resourceGroups/{rg-name}"
```

### Azure PowerShell

```azurepowershell
# Assign Platform Administrator role to a group at resource group scope
New-AzRoleAssignment `
  -ObjectId {group-object-id} `
  -RoleDefinitionName "Microsoft Discovery Platform Administrator (Preview)" `
  -Scope "/subscriptions/{subscription-id}/resourceGroups/{rg-name}"

# Assign Platform Contributor role to a user at resource group scope
New-AzRoleAssignment `
  -SignInName user@contoso.com `
  -RoleDefinitionName "Microsoft Discovery Platform Contributor (Preview)" `
  -Scope "/subscriptions/{subscription-id}/resourceGroups/{rg-name}"

# Assign Platform Reader role to a user at subscription scope
New-AzRoleAssignment `
  -SignInName user@contoso.com `
  -RoleDefinitionName "Microsoft Discovery Platform Reader (Preview)" `
  -Scope "/subscriptions/{subscription-id}"

# Assign Bookshelf Index Data Reader role to a managed identity at resource group scope
New-AzRoleAssignment `
  -ObjectId {managed-identity-object-id} `
  -RoleDefinitionName "Microsoft Discovery Bookshelf Index Data Reader - Preview" `
  -Scope "/subscriptions/{subscription-id}/resourceGroups/{rg-name}"
```

## Assign all persona roles in one step

If you need to grant the full set of roles required by the **Platform Administrator** or **Scientist** persona to one or more users, you can do this in a single, idempotent command using the open-source `Set-DiscoveryRoleAssignments.ps1` script published in the [microsoft/discovery](https://github.com/microsoft/discovery/tree/main/utilities/rbac-roles-assignment) repository.

The script validates the executor's permissions, supports both subscription and resource group scope, handles guest users, and prints a clear three-section summary (Assigned / Failed / Skipped). For step-by-step instructions, see [Assign Microsoft Discovery persona roles with a PowerShell script](how-to-assign-persona-roles.md).

## Related content

- [Project-level access control in Microsoft Discovery](concept-project-rbac.md)
- [Configure project-level access](how-to-configure-project-rbac.md)
- [Assign Microsoft Discovery persona roles with a PowerShell script](how-to-assign-persona-roles.md)
- [What is Microsoft Discovery?](overview-what-is-microsoft-discovery.md)
- [Resource provider registration in Microsoft Discovery](how-to-register-resource-providers.md)
- [Azure RBAC documentation](../role-based-access-control/overview.md)
- [Azure built-in roles](../role-based-access-control/built-in-roles.md)
