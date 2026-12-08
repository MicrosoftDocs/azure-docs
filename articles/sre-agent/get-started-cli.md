---
title: Start with the SRE Azure CLI extension
titleSuffix: Azure SRE Agent
description: Install the preview SRE Agent Azure CLI extension, create an agent, and try CLI examples.
ms.service: azure-sre-agent
ms.topic: quickstart
ms.date: 11/20/2026
author: fiveisprime
ms.author: maherna
ms.ai-usage: ai-assisted
---

# Start with the SRE Azure CLI extension

Use the `sre` Azure CLI extension to create and configure an Azure SRE Agent from a terminal. In this quickstart, you install the extension, create an agent, give its managed identity read access to a resource group, and ask the agent a question. Optional examples show how to connect data, share the agent, add a skill, and configure incident response.

> [!IMPORTANT]
> The `sre` Azure CLI extension for Azure SRE Agent is in preview. Commands and installation steps might change.

## Prerequisites

- [Azure CLI version 2.75.0 or later](/cli/azure/install-azure-cli).
- A Bash terminal with `curl` and either `sha256sum` or `shasum`, or a PowerShell terminal.
- Internet access to GitHub to download the public installer and extension.
- An Azure subscription with an existing resource group for the new agent and an existing resource group containing Azure resources to inspect. This example uses the same subscription for both.
- **Owner**, or **Contributor** and **User Access Administrator**, on the agent resource group. You also need permission to assign roles and read resources on the resource group to inspect, such as **Owner** on that group.
- The `Microsoft.App` and `Microsoft.ManagedIdentity` resource providers registered in the subscription. For more information, see [Register a resource provider](/azure/azure-resource-manager/management/resource-providers-and-types#register-resource-provider).
- A supported region for your subscription.
- Browser access to `*.azuresre.ai` and `sre.azure.com`.

Creating an agent and using a model can incur charges. For details, see [Pricing and billing](pricing-billing.md).

## Install the extension

Install the public preview of the `sre` extension. The installer verifies the wheel's SHA-256 checksum and installs or upgrades the extension.

### [Bash](#tab/bash)

```bash
curl -fsSL https://aka.ms/az-sre-cli-install | bash
```

### [PowerShell](#tab/powershell)

```powershell
irm https://aka.ms/az-sre-cli-install-ps | iex
```

---

Check the installed version and available commands:

```azurecli
az sre version
az sre --help
```

## Create an agent

Sign in as the user who should administer the agent, and select the subscription containing both resource groups:

```azurecli
az login
az account set --subscription "<subscription-id>"
```

Set the resource names and a supported Azure region. Use a new, unique agent name, and replace the other placeholders with your existing resources:

### [Bash](#tab/bash)

```bash
AGENT_RG="<agent-resource-group>"
AGENT_NAME="<new-agent-name>"
TARGET_RG="<resource-group-to-inspect>"
LOCATION="<supported-region>"
```

### [PowerShell](#tab/powershell)

```powershell
$AGENT_RG = "<agent-resource-group>"
$AGENT_NAME = "<new-agent-name>"
$TARGET_RG = "<resource-group-to-inspect>"
$LOCATION = "<supported-region>"
```

---

Create the agent and check its provisioning state. The command waits for creation and grants the signed-in user the **SRE Agent Administrator** role on the new agent. This example doesn't specify a model; to choose one, see `az sre agent list-models --help` and `az sre agent create --help`.

### [Bash](#tab/bash)

```bash
az sre agent create --resource-group "$AGENT_RG" --name "$AGENT_NAME" \
  --location "$LOCATION" \
  --grant-access-to-me admin

az sre agent show --resource-group "$AGENT_RG" --name "$AGENT_NAME" \
  --query '{name:name,provisioningState:properties.provisioningState,model:properties.defaultModel}' \
  --output json
```

### [PowerShell](#tab/powershell)

```powershell
az sre agent create --resource-group $AGENT_RG --name $AGENT_NAME `
  --location $LOCATION `
  --grant-access-to-me admin

az sre agent show --resource-group $AGENT_RG --name $AGENT_NAME `
  --query '{name:name,provisioningState:properties.provisioningState,model:properties.defaultModel}' `
  --output json
```

---

The provisioning state should be `Succeeded`. By default, the extension also creates a new user-assigned managed identity in the agent resource group and enables a system-assigned identity. If creation fails after starting a deployment, check for a partially created agent or identity before retrying.

## Give the agent access to a resource group

The user-assigned identity is the identity to configure for this example. First, inspect the identities attached to the new agent:

### [Bash](#tab/bash)

```bash
az sre identity show --resource-group "$AGENT_RG" --agent-name "$AGENT_NAME" \
  --query userAssignedIdentities --output json
```

### [PowerShell](#tab/powershell)

```powershell
az sre identity show --resource-group $AGENT_RG --agent-name $AGENT_NAME `
  --query userAssignedIdentities --output json
```

---

Confirm that the output contains exactly one user-assigned identity. If it doesn't, stop and identify the correct identity before continuing. Record its full resource ID and the target resource group's ID. Verify that both printed values are nonempty:

### [Bash](#tab/bash)

```bash
IDENTITY_ID="$(az sre identity show --resource-group "$AGENT_RG" \
  --agent-name "$AGENT_NAME" --query 'keys(userAssignedIdentities)[0]' --output tsv)"
TARGET_SCOPE="$(az group show --name "$TARGET_RG" --query id --output tsv)"

printf 'Identity: %s\nTarget scope: %s\n' "$IDENTITY_ID" "$TARGET_SCOPE"
```

### [PowerShell](#tab/powershell)

```powershell
$IDENTITY_ID = az sre identity show --resource-group $AGENT_RG `
  --agent-name $AGENT_NAME --query 'keys(userAssignedIdentities)[0]' --output tsv
$TARGET_SCOPE = az group show --name $TARGET_RG --query id --output tsv

Write-Output "Identity: $IDENTITY_ID"
Write-Output "Target scope: $TARGET_SCOPE"
```

---

Grant **Reader** and **Monitoring Reader** at the target resource-group scope. Then configure the new agent to use that identity and include the resource group in its managed resources. The action mode is set to `Review`.

### [Bash](#tab/bash)

```bash
az sre managed-resource grant --resource-group "$AGENT_RG" --agent-name "$AGENT_NAME" \
  --identity "$IDENTITY_ID" --scope "$TARGET_SCOPE" --roles Reader "Monitoring Reader"

az sre agent update --resource-group "$AGENT_RG" --name "$AGENT_NAME" \
  --knowledge-graph-configuration "{identity:$IDENTITY_ID,managed-resources:[$TARGET_SCOPE]}" \
  --action-configuration "{identity:$IDENTITY_ID,mode:Review}"
```

### [PowerShell](#tab/powershell)

```powershell
az sre managed-resource grant --resource-group $AGENT_RG --agent-name $AGENT_NAME `
  --identity $IDENTITY_ID --scope $TARGET_SCOPE --roles Reader "Monitoring Reader"

az sre agent update --resource-group $AGENT_RG --name $AGENT_NAME `
  --knowledge-graph-configuration "{identity:$IDENTITY_ID,managed-resources:[$TARGET_SCOPE]}" `
  --action-configuration "{identity:$IDENTITY_ID,mode:Review}"
```

---

The `--identity` argument explicitly selects the user-assigned identity for the role assignments. Without it, `managed-resource` commands select the configured knowledge graph identity, then the action identity. If neither is configured, they use the system-assigned identity, or the only user-assigned identity if there is no system-assigned identity.

Selecting an identity for role assignments doesn't change the agent's runtime identity or add the resource group to its managed resources; the update does that separately. The explicit `--roles` value avoids the command's more permissive default of **Reader** and **Monitoring Contributor**.

Use this update example only for the new agent in this quickstart. On an existing agent, it can replace existing knowledge-graph or action configuration. These role assignments provide read access at the selected scope; other assignments or inherited permissions can grant additional access.

Check the configuration and the selected identity's role assignments:

### [Bash](#tab/bash)

```bash
az sre agent show --resource-group "$AGENT_RG" --name "$AGENT_NAME" \
  --query '{knowledgeGraph:properties.knowledgeGraphConfiguration,action:properties.actionConfiguration}' \
  --output json

az sre managed-resource list --resource-group "$AGENT_RG" --agent-name "$AGENT_NAME" \
  --identity "$IDENTITY_ID" --output table
```

### [PowerShell](#tab/powershell)

```powershell
az sre agent show --resource-group $AGENT_RG --name $AGENT_NAME `
  --query '{knowledgeGraph:properties.knowledgeGraphConfiguration,action:properties.actionConfiguration}' `
  --output json

az sre managed-resource list --resource-group $AGENT_RG --agent-name $AGENT_NAME `
  --identity $IDENTITY_ID --output table
```

---

Confirm that both configuration identities match `IDENTITY_ID`, that `managedResources` contains `TARGET_SCOPE`, and that the table includes the two roles at that scope. The list command shows the selected identity's role assignments under the current subscription, including roles beyond this example. Role assignments can take several minutes to propagate.

## Ask your agent a question

The CLI manages the agent but doesn't provide chat. Open [Azure SRE Agent](https://sre.azure.com/), select your new agent, and start a new chat. Replace the placeholder in this prompt with the name of your target resource group:

> List the names and Azure resource types in the `<resource-group-to-inspect>` resource group. Don't change any resources.

Compare the response with the resource names and types returned by Azure CLI:

### [Bash](#tab/bash)

```bash
az resource list --resource-group "$TARGET_RG" \
  --query '[].{Name:name,Type:type}' --output table
```

### [PowerShell](#tab/powershell)

```powershell
az resource list --resource-group $TARGET_RG `
  --query '[].{Name:name,Type:type}' --output table
```

---

Your user and the agent's identity can have different permissions, so their results might differ. If the agent can't access the resource group, check the identity, scope, and role assignments in the preceding sections, and allow time for role propagation.

This setup doesn't link Application Insights for agent traces. For more setup steps, see [Create and set up Azure SRE Agent](create-and-set-up.md).

The following examples are optional. They use the agent and subscription selected earlier and can be run independently.

## Connect a GitHub repository

Connect an existing repository that your GitHub account or token can read. If you don't set `GITHUB_TOKEN` or `GH_TOKEN`, the command displays a one-time code and opens a browser for sign-in.

The agent stores one GitHub credential for all its connected GitHub repositories. Connecting another repository can replace that credential, so use one that can read every repository the agent needs.

### [Bash](#tab/bash)

```bash
az sre repo connect --resource-group "$AGENT_RG" --agent-name "$AGENT_NAME" \
  --repo-url "https://github.com/<org>/<repo>"
```

### [PowerShell](#tab/powershell)

```powershell
az sre repo connect --resource-group $AGENT_RG --agent-name $AGENT_NAME `
  --repo-url "https://github.com/<org>/<repo>"
```

---

For more information, see [Set up a GitHub connector](setup-github-connector.md).

## Connect Azure Data Explorer

To query an existing Azure Data Explorer database, create a Kusto connector and grant its query identity the **Viewer** role on the database. You need Contributor or Owner access to the cluster and the `kusto` Azure CLI extension. The cluster can be in a different subscription from the agent.

Set the cluster and database details, choose a new principal-assignment name, and create the connector:

### [Bash](#tab/bash)

```bash
CLUSTER_SUBSCRIPTION_ID="<cluster-subscription-id>"
CLUSTER_RG="<cluster-resource-group>"
CLUSTER_NAME="<cluster-name>"
CLUSTER_ENDPOINT="https://<cluster>.<region>.kusto.windows.net"
DATABASE_NAME="<database-name>"
PRINCIPAL_ASSIGNMENT_NAME="${AGENT_NAME}-viewer"

az sre connector create --resource-group "$AGENT_RG" --agent-name "$AGENT_NAME" \
  --name production --data-connector-type Kusto \
  --data-source "$CLUSTER_ENDPOINT/$DATABASE_NAME"

KUSTO_PRINCIPAL_ID="$(az sre agent show --resource-group "$AGENT_RG" \
  --name "$AGENT_NAME" --query identity.principalId --output tsv)"
KUSTO_TENANT_ID="$(az sre agent show --resource-group "$AGENT_RG" \
  --name "$AGENT_NAME" --query identity.tenantId --output tsv)"
printf 'Principal ID: %s\nTenant ID: %s\n' "$KUSTO_PRINCIPAL_ID" "$KUSTO_TENANT_ID"
```

### [PowerShell](#tab/powershell)

```powershell
$CLUSTER_SUBSCRIPTION_ID = "<cluster-subscription-id>"
$CLUSTER_RG = "<cluster-resource-group>"
$CLUSTER_NAME = "<cluster-name>"
$CLUSTER_ENDPOINT = "https://<cluster>.<region>.kusto.windows.net"
$DATABASE_NAME = "<database-name>"
$PRINCIPAL_ASSIGNMENT_NAME = "${AGENT_NAME}-viewer"

az sre connector create --resource-group $AGENT_RG --agent-name $AGENT_NAME `
  --name production --data-connector-type Kusto `
  --data-source "$CLUSTER_ENDPOINT/$DATABASE_NAME"

$KUSTO_PRINCIPAL_ID = az sre agent show --resource-group $AGENT_RG `
  --name $AGENT_NAME --query identity.principalId --output tsv
$KUSTO_TENANT_ID = az sre agent show --resource-group $AGENT_RG `
  --name $AGENT_NAME --query identity.tenantId --output tsv
Write-Output "Principal ID: $KUSTO_PRINCIPAL_ID"
Write-Output "Tenant ID: $KUSTO_TENANT_ID"
```

---

Confirm that the connector was created and both printed values aren't empty. A Kusto connector created without `--identity` uses the agent's system-assigned identity for queries, not the user-assigned identity configured for managed resources earlier. A **Connected** status means the connector was saved; it doesn't confirm database access.

If needed, install the `kusto` extension:

```azurecli
az extension add --name kusto
```

Grant the system-assigned identity **Viewer** on the database. Confirm that `PRINCIPAL_ASSIGNMENT_NAME` isn't already in use before running the command:

### [Bash](#tab/bash)

```bash
az kusto database-principal-assignment create --subscription "$CLUSTER_SUBSCRIPTION_ID" \
  --cluster-name "$CLUSTER_NAME" --resource-group "$CLUSTER_RG" \
  --database-name "$DATABASE_NAME" --principal-assignment-name "$PRINCIPAL_ASSIGNMENT_NAME" \
  --principal-id "$KUSTO_PRINCIPAL_ID" --principal-type App --role Viewer \
  --tenant-id "$KUSTO_TENANT_ID"
```

### [PowerShell](#tab/powershell)

```powershell
az kusto database-principal-assignment create --subscription $CLUSTER_SUBSCRIPTION_ID `
  --cluster-name $CLUSTER_NAME --resource-group $CLUSTER_RG `
  --database-name $DATABASE_NAME --principal-assignment-name $PRINCIPAL_ASSIGNMENT_NAME `
  --principal-id $KUSTO_PRINCIPAL_ID --principal-type App --role Viewer `
  --tenant-id $KUSTO_TENANT_ID
```

---

To check access, ask the agent in the portal to run `.show tables` on the database at the cluster endpoint. For other ways to grant access and troubleshoot the identity used by a query, see the [CLI guide](https://github.com/microsoft/sre-agent/blob/main/cli/README.md#connect-a-data-source) and [Connect Kusto](kusto-connector.md).

## Share the agent

Grant a teammate or group the **SRE Agent Standard User** role on the agent. This role grants access to the agent, not to the Azure resources that the agent can inspect. Use an object ID for a principal that doesn't already have this direct assignment, and keep `ASSIGNEE` for cleanup.

### [Bash](#tab/bash)

```bash
ASSIGNEE="<user-or-group-object-id>"
az sre access grant --resource-group "$AGENT_RG" --agent-name "$AGENT_NAME" \
  --role user --assignee "$ASSIGNEE"
az sre access list --resource-group "$AGENT_RG" --agent-name "$AGENT_NAME" --output table
```

### [PowerShell](#tab/powershell)

```powershell
$ASSIGNEE = "<user-or-group-object-id>"
az sre access grant --resource-group $AGENT_RG --agent-name $AGENT_NAME `
  --role user --assignee $ASSIGNEE
az sre access list --resource-group $AGENT_RG --agent-name $AGENT_NAME --output table
```

---

For the available roles, see [User roles and permissions](user-roles.md).

## Add a custom skill

In a new local working directory, save the following code as `SKILL.md`:

```markdown
---
description: Assess service health before escalation
---

# Service health assessment

1. Inspect error rates for the past hour.
2. Compare them with the same period on the previous day.
3. Summarize the findings before escalation.
```

Create the skill from the file:

### [Bash](#tab/bash)

```bash
az sre skill create --resource-group "$AGENT_RG" --agent-name "$AGENT_NAME" \
  --name service-health-check --file-path "./SKILL.md"
```

### [PowerShell](#tab/powershell)

```powershell
az sre skill create --resource-group $AGENT_RG --agent-name $AGENT_NAME `
  --name service-health-check --file-path ".\SKILL.md"
```

---

A skill describes a procedure; it doesn't grant access to data or tools. For more information, see [Create a skill](create-skill.md).

## Configure incident response

This example connects Azure Monitor as the incident platform and creates a subagent and response plan. Use it with the new agent from this quickstart: updating the incident configuration can replace an existing platform configuration.

### [Bash](#tab/bash)

```bash
az sre agent update --resource-group "$AGENT_RG" --name "$AGENT_NAME" \
  --incident-management-configuration '{type:AzMonitor,connection-name:azmonitor}'
```

### [PowerShell](#tab/powershell)

```powershell
az sre agent update --resource-group $AGENT_RG --name $AGENT_NAME `
  --incident-management-configuration '{type:AzMonitor,connection-name:azmonitor}'
```

---

Save the following file as `subagent.json` in your working directory. The `instructions` value must contain at least 50 characters.

```json
{
  "instructions": "Review high-severity alerts and summarize evidence, likely causes, and follow-up steps.",
  "handoffDescription": "Use for Azure Monitor alert triage."
}
```

Create the subagent and a disabled response plan for severity 0 and severity 1 incidents:

### [Bash](#tab/bash)

```bash
az sre subagent create --resource-group "$AGENT_RG" --agent-name "$AGENT_NAME" \
  --name triage --value '@subagent.json'
az sre response-plan create --resource-group "$AGENT_RG" --agent-name "$AGENT_NAME" \
  --name sev1-api --platform AzMonitor --subagent triage --priority Sev0 Sev1 \
  --mode review --disabled true
```

### [PowerShell](#tab/powershell)

```powershell
az sre subagent create --resource-group $AGENT_RG --agent-name $AGENT_NAME `
  --name triage --value '@subagent.json'
az sre response-plan create --resource-group $AGENT_RG --agent-name $AGENT_NAME `
  --name sev1-api --platform AzMonitor --subagent triage --priority Sev0 Sev1 `
  --mode review --disabled true
```

---

Review mode requires approval for proposed actions. The plan is disabled until you enable it.

> [!CAUTION]
> Enabling this plan can start investigations for matching severity 0 and severity 1 Azure Monitor incidents. This example doesn't restrict the plan to a specific resource. Enable it only when you intend to route those incidents.

When you're ready to route matching incidents, enable the plan:

### [Bash](#tab/bash)

```bash
az sre response-plan enable --resource-group "$AGENT_RG" --agent-name "$AGENT_NAME" \
  --name sev1-api
```

### [PowerShell](#tab/powershell)

```powershell
az sre response-plan enable --resource-group $AGENT_RG --agent-name $AGENT_NAME `
  --name sev1-api
```

---

For more information, see [Set up an incident trigger](response-plan.md).

## Clean up resources

When you're finished, remove the assignments made by this example and delete the new agent. Keep the same terminal session and subscription, and remain signed in as the user who created the agent.

If you created the optional response plan, disable it before deleting the agent:

### [Bash](#tab/bash)

```bash
az sre response-plan disable --resource-group "$AGENT_RG" --agent-name "$AGENT_NAME" \
  --name sev1-api
```

### [PowerShell](#tab/powershell)

```powershell
az sre response-plan disable --resource-group $AGENT_RG --agent-name $AGENT_NAME `
  --name sev1-api
```

---

If you created the optional Azure Data Explorer principal assignment, delete it from the cluster subscription. Verify the cluster, database, and assignment name before running this command:

### [Bash](#tab/bash)

```bash
az kusto database-principal-assignment delete --subscription "$CLUSTER_SUBSCRIPTION_ID" \
  --cluster-name "$CLUSTER_NAME" --resource-group "$CLUSTER_RG" \
  --database-name "$DATABASE_NAME" --principal-assignment-name "$PRINCIPAL_ASSIGNMENT_NAME" \
  --yes
```

### [PowerShell](#tab/powershell)

```powershell
az kusto database-principal-assignment delete --subscription $CLUSTER_SUBSCRIPTION_ID `
  --cluster-name $CLUSTER_NAME --resource-group $CLUSTER_RG `
  --database-name $DATABASE_NAME --principal-assignment-name $PRINCIPAL_ASSIGNMENT_NAME `
  --yes
```

---

If you granted the optional user role, revoke only the assignment you created for this quickstart:

### [Bash](#tab/bash)

```bash
az sre access revoke --resource-group "$AGENT_RG" --agent-name "$AGENT_NAME" \
  --role user --assignee "$ASSIGNEE"
```

### [PowerShell](#tab/powershell)

```powershell
az sre access revoke --resource-group $AGENT_RG --agent-name $AGENT_NAME `
  --role user --assignee $ASSIGNEE
```

---

First, revoke the two resource-group roles and your agent administrator role. The `managed-resource` command removes matching assignments for the selected identity and exact scope, so review them before running it if the identity has been reused. If a grant failed, inspect the actual assignments and adjust the cleanup to remove only those created.

### [Bash](#tab/bash)

```bash
az sre managed-resource revoke --resource-group "$AGENT_RG" --agent-name "$AGENT_NAME" \
  --identity "$IDENTITY_ID" --scope "$TARGET_SCOPE" --roles Reader "Monitoring Reader"

az sre access revoke --resource-group "$AGENT_RG" --agent-name "$AGENT_NAME" \
  --assignee-me --role admin
```

### [PowerShell](#tab/powershell)

```powershell
az sre managed-resource revoke --resource-group $AGENT_RG --agent-name $AGENT_NAME `
  --identity $IDENTITY_ID --scope $TARGET_SCOPE --roles Reader "Monitoring Reader"

az sre access revoke --resource-group $AGENT_RG --agent-name $AGENT_NAME `
  --assignee-me --role admin
```

---

Delete the agent:

### [Bash](#tab/bash)

```bash
az sre agent delete --resource-group "$AGENT_RG" --name "$AGENT_NAME" --yes
```

### [PowerShell](#tab/powershell)

```powershell
az sre agent delete --resource-group $AGENT_RG --name $AGENT_NAME --yes
```

---

The user-assigned identity is a separate resource. If the identity you created for this quickstart still exists, check that no other resource uses it before deleting it:

### [Bash](#tab/bash)

```bash
az identity delete --ids "$IDENTITY_ID"
```

### [PowerShell](#tab/powershell)

```powershell
az identity delete --ids $IDENTITY_ID
```

---

The existing resource groups and workloads aren't deleted. If the identity is shared, don't delete it. Review your GitHub authorizations separately if you want to revoke access granted when connecting a repository.

## Related content

- [Create and set up Azure SRE Agent](create-and-set-up.md)
- [Agent identity in Azure SRE Agent](agent-identity.md)
- [Manage permissions for Azure SRE Agent](manage-permissions.md)
- [SRE Agent CLI documentation](https://github.com/microsoft/sre-agent/tree/main/cli)
- [SRE Agent CLI command reference](https://github.com/microsoft/sre-agent/blob/main/cli/command-reference.md)
