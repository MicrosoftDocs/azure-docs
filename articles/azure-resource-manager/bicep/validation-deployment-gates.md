---
title: Validate Bicep changes and gate deployments
description: Add lint, snapshot, and what-if review steps to your Bicep CI/CD process, with GitHub Actions and Azure DevOps examples.
ms.topic: how-to
ms.date: 12/07/2026
ms.custom: devx-track-bicep, github-actions-azure
---

# Validate Bicep changes and gate deployments

A successful build doesn't prove that a deployment will succeed or that its changes are safe. Use several checks, each with a specific purpose, and review the proposed changes before deploying.

This article shows individual steps to insert into an existing continuous integration (CI) and continuous delivery (CD) process, rather than a complete pipeline. CI automatically builds and checks source changes to catch problems early. CD keeps validated changes ready for deployment, with review and approval before release.

GitHub Actions and Azure DevOps examples are provided in tabs. Adapt the triggers, job dependencies, access controls, and approval process to your organization.

## Choose checks for each stage

| When | Check | What it establishes | Limitations and access |
| --- | --- | --- | --- |
| CI: each pull request or source change | Lint | Bicep and parameter files compile, parameter values match their templates, and the files satisfy enabled linter rules at their configured severity. | Doesn't check Azure permissions, resource availability, or every parameter combination. Local, but restoring external modules can require registry authentication. Warnings don't fail the check. |
| CI: optional, for complex infrastructure | Validate snapshots | Predicted resource definitions match a reviewed baseline for specific inputs and context. | Doesn't compare with live Azure state or prove deployment feasibility. Local comparison; external module restoration might need authentication. |
| CI with trusted Azure access; refresh before deployment if stale | What-if and review | ARM and participating resource providers accept the template, and the predicted changes to live resources are shown for review. | Requires Azure authentication. Doesn't catch all runtime failures, apply changes, guarantee complete analysis, or produce a binding execution plan. The recommended `providerNoRbac` level checks resource read permissions rather than deployment write permissions. |
| CD: before applying changes | Approval | An authorized reviewer accepts the commit, target, and proposed changes. | Implement through your existing approval or change-management process. A successful check alone isn't approval. |
| CD: after approval | Deployment and verification | ARM reports completion, followed by checks of the deployed resources or application. | Changes resources and can incur charges. Deployment success doesn't establish application readiness. |

For details, see [linter settings](./bicep-config-linter.md), [snapshots](./snapshots.md), [preflight validation](./deploy-preflight.md), and [what-if limitations](./deploy-what-if.md#limitations).

## Prepare your pipeline

The following snippets assume:

- Your pipeline checks out the source revision to validate or deploy. Run the steps from the repository root.
- The repository contains *main.bicep* and *main.bicepparam*, with `using './main.bicep'` in the parameter file. Substitute your own paths as needed.
- Local-check jobs use a Linux runner or agent with the [standalone Bicep CLI installed](./install.md#install-manually) on `PATH`. Pin the same compiler version locally and in CI; the deployment examples use **0.49.2**.
- Authenticated steps target an existing resource group named `exampleRG`. Replace that name and the subscription configuration with your own target.

The [Bicep Deploy action](https://github.com/Azure/bicep-deploy) and [Azure Pipelines Bicep Deploy task](/azure/devops/pipelines/tasks/reference/bicep-deploy-v0) install their own Bicep CLI. Setting their compiler version doesn't install the standalone CLI for earlier shell steps.

### Configure access for authenticated steps

Run local checks without Azure credentials where possible. For authenticated steps, create two separate Microsoft Entra identities, such as application service principals or user-assigned managed identities, and configure workload identity federation for each. The CI identity can read but not change the target resources. The CD identity can apply changes but is used only after approval.

| Identity | Purpose | Azure access at the target scope |
| --- | --- | --- |
| CI identity | Read live configuration and preview changes. | Reader plus permission to invoke what-if. Don't grant resource write or delete permissions. |
| CD identity | Apply approved changes. | Only the resource write/delete and deployment-operation permissions required by the template. |

For CI, assign [Reader](/azure/role-based-access-control/built-in-roles/general#reader) at the target resource group and add a [custom role](/azure/role-based-access-control/custom-roles) granting `Microsoft.Resources/deployments/whatIf/action` at that scope. If you also run standalone validation, add `Microsoft.Resources/deployments/validate/action`.

Reader alone doesn't grant these actions. This is read-only access to the target resources, plus permission to request previews. Scope access to referenced resources separately; don't grant subscription-wide access merely because a template reads another resource group.

This setup relies on the `providerNoRbac` validation level in the CI what-if step. It keeps resource-provider validation but checks read permissions on each resource instead of deployment write permissions. With the default `provider` level, the CI identity would need write access.

For CD, assign a role that permits the intended deployment at the same target scope. [Contributor](/azure/role-based-access-control/built-in-roles/privileged#contributor) at the target resource group is a common starting point; prefer a narrower custom role when practical. Contributor can't create role assignments. If the template manages role assignments or needs data-plane access, grant those permissions separately rather than defaulting to Owner.

Use the CI identity only in jobs that preview changes, and expose the CD identity only to trusted deployment jobs after your approval process. Ensure the CI identity doesn't inherit write access through another role assignment. Separate client IDs or service connections don't provide isolation if both authenticate as the same underlying identity.

A successful `providerNoRbac` check doesn't establish that the CD identity can deploy every resource. To catch missing write permissions before deployment, also run what-if with the CD identity at the `provider` level as part of CD.

# [GitHub Actions](#tab/github-actions)

Configure [OpenID Connect authentication](/azure/developer/github/connect-from-azure-openid-connect) separately for the CI and CD identities, restricting each federated credential to the trusted workflow context that uses it. Store their client IDs as `AZURE_CI_CLIENT_ID` and `AZURE_CD_CLIENT_ID`. Add the following permissions to the authenticated CI job and insert this login step before the what-if step:

```yaml
permissions:
  contents: read
  id-token: write

steps:
  - uses: azure/login@v3
    with:
      client-id: ${{ secrets.AZURE_CI_CLIENT_ID }}
      tenant-id: ${{ secrets.AZURE_TENANT_ID }}
      subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
```

In the separate CD job, use the same login step with `AZURE_CD_CLIENT_ID` instead. Keep the tenant and subscription configuration consistent with the reviewed target. The GitHub `id-token: write` permission lets a job request an OIDC token; it doesn't itself grant Azure resource write access. Azure role assignments determine that access.

The remaining GitHub Actions snippets are entries to add under a job's `steps`. For production, [pin actions to reviewed full-length commit SHAs](https://docs.github.com/en/actions/reference/security/secure-use#using-third-party-actions) rather than the readable major-version tags shown here.

# [Azure DevOps](#tab/azure-devops)

Configure two [Azure Resource Manager service connections](/azure/devops/pipelines/library/connect-to-azure), preferably with workload identity federation: `example-ci-connection` for the CI identity and `example-cd-connection` for the CD identity. Check their Azure role assignments; don't leave Contributor assigned to the CI identity if connection setup granted it automatically. Restrict which pipelines can use the CD connection rather than authorizing it for all pipelines.

Replace the example connection names with your own and define the pipeline variable `subscriptionId` with the target subscription ID. Ensure that both connections and this variable refer to the reviewed subscription.

The Azure DevOps snippets are entries to add under a job's `steps`. Each `BicepDeploy@0` task authenticates through the specified service connection; no separate login script is needed.

---

> [!IMPORTANT]
> Don't expose Azure credentials or service connections to untrusted pull-request code. For example, don't use `pull_request_target` to execute checked-out pull-request code with Azure credentials. If a pull request can't safely use Azure access, run local checks there and run what-if in a trusted process before deployment.

## 1. Lint Bicep and parameter files during CI

Insert this step early in CI, before any Azure operations. Require it to pass before accepting the source change.

`bicep lint` performs the same checks as `bicep build` and `bicep build-params`, without generating JSON output. It reports compile errors, checks parameter values against their associated templates, and runs the linter rules. Use `build` or `build-params` instead only when a later step needs the compiled JSON, for example to publish it as a pipeline artifact.

The command exits with a nonzero code when it finds an error, which fails the step. Warnings don't fail it, so set linter rules that must block a change to `error` in [bicepconfig.json](./bicep-config-linter.md).

To check every file in a repository, use `--pattern` with a quoted glob. Narrow the pattern, for example to `'./infra/**/*.bicep'`, if your repository contains Bicep files that shouldn't be checked. For more information, see [Process multiple files](./bicep-cli.md#process-multiple-files).

# [GitHub Actions](#tab/github-actions)

```yaml
- name: Lint Bicep and parameter files
  shell: bash
  run: |
    set -euo pipefail
    bicep lint --pattern './**/*.bicep'
    bicep lint --pattern './**/*.bicepparam'
```

# [Azure DevOps](#tab/azure-devops)

```yaml
- bash: |
    set -euo pipefail
    bicep lint --pattern './**/*.bicep'
    bicep lint --pattern './**/*.bicepparam'
  displayName: Lint Bicep and parameter files
```

---

These checks don't deploy resources or validate the live target. If you use private modules, configure appropriately scoped registry access separately rather than granting deployment access just to lint.

## 2. Compare snapshots during CI (optional)

Snapshots are most useful for complex infrastructure as code, such as deployments with many modules, loops, conditions, or shared libraries. They compare the predicted resource definitions rather than the source code, so the check keeps passing when you refactor code without changing what it deploys, and fails when a change alters a resource. For a small or simple deployment, reviewing the source diff and what-if results might be enough, and the effort of maintaining baselines might not be worthwhile.

To use snapshots, insert snapshot validation after linting. First [create and review a snapshot baseline](./snapshots.md#create-a-baseline) locally, then commit it with the code. These examples assume *main.snapshot.json* was created with the simulated context shown below.

# [GitHub Actions](#tab/github-actions)

```yaml
- name: Validate reviewed snapshot
  shell: bash
  run: |
    set -euo pipefail
    bicep snapshot main.bicepparam \
      --mode validate \
      --subscription-id aaaa0a0a-bb1b-cc2c-dd3d-eeeeee4e4e4e \
      --resource-group snapshot-test-rg \
      --location eastus
```

# [Azure DevOps](#tab/azure-devops)

```yaml
- bash: |
    set -euo pipefail
    bicep snapshot main.bicepparam \
      --mode validate \
      --subscription-id aaaa0a0a-bb1b-cc2c-dd3d-eeeeee4e4e4e \
      --resource-group snapshot-test-rg \
      --location eastus
  displayName: Validate reviewed snapshot
```

---

The simulated subscription and resource group aren't the live deployment target. Use exactly the same context and compiler version when creating and validating baselines.

Don't automatically overwrite a failing baseline. For intentional infrastructure changes, review the baseline diff with the code change. Use nonsecret test inputs, cover important parameter combinations, and inspect snapshot diagnostics and unevaluated expressions. A passing comparison doesn't prove that every expression was evaluated or that all inputs preserve behavior.

## 3. Generate and review what-if results during CI

Insert what-if after the local checks, in a CI job that can safely authenticate to Azure. If that option isn't possible during pull-request CI, run it in a trusted predeployment job. Use the same template, parameters, subscription, and resource group that you intend to deploy. The action and task write the predicted changes to the job log.

What-if runs the same server-side [preflight validation](./deploy-preflight.md) as a validate operation before it calculates changes, so you don't need a separate validation step. If the template fails validation, what-if fails with the same errors.

The snippets set `validation-level` (GitHub Actions) or `validationLevel` (Azure DevOps) to `providerNoRbac` so the read-only CI identity can run them. `template` performs less validation and skips resource-provider preflight; don't switch to it merely to make a failed check pass. Provider validation is best effort and doesn't establish application correctness.

# [GitHub Actions](#tab/github-actions)

```yaml
- name: Preview deployment changes
  uses: azure/bicep-deploy@v2
  with:
    type: deployment
    operation: whatIf
    scope: resourceGroup
    subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
    resource-group-name: exampleRG
    parameters-file: ./main.bicepparam
    bicep-version: '0.49.2'
    validation-level: providerNoRbac
```

# [Azure DevOps](#tab/azure-devops)

```yaml
- task: BicepDeploy@0
  displayName: Preview deployment changes
  inputs:
    azureResourceManagerConnection: example-ci-connection
    type: deployment
    operation: whatIf
    scope: resourceGroup
    subscriptionId: '$(subscriptionId)'
    resourceGroupName: exampleRG
    parametersFile: ./main.bicepparam
    bicepVersion: '0.49.2'
    validationLevel: providerNoRbac
```

---

Review the results in the job logs before approving the change. In particular:

- Confirm the source revision, target subscription, resource group, and parameter values.
- Check that the expected resources and nested deployments were analyzed.
- Review deletions and property-level modifications, including removed properties and changes that could disrupt a service.
- Investigate diagnostics, unevaluated expressions, and `Ignore`, `Deploy`, or unsupported change results. These results can indicate incomplete analysis, not an absence of changes.
- Investigate unexpected changes rather than dismissing them as noise. For explanations of the results, see [What-if change types](./deploy-what-if.md#change-types).

A successful what-if request only means the operation completed. An empty change list doesn't prove that all resources were analyzed, and a `Modify` result doesn't establish that the change is nondestructive. Don't exclude change types merely to simplify review.

What-if isn't a saved execution plan that ARM later applies. If the code, parameters, dependencies, permissions, or live target change after review, generate a fresh preview and review it again before deployment. Refresh stale CI previews during the predeployment stage of CD. Coordinate with other pipelines and people that deploy to the same target, so a concurrent deployment doesn't invalidate the review.

> [!CAUTION]
> What-if logs can contain resource properties and sensitive values. Limit access and retention appropriately. Don't publish results in public pull-request comments or assume secret masking removes every sensitive value.

## 4. Approve, deploy, and verify during CD

Place deployment after the preceding checks and your organization's approval or change-review step. Configure the pipeline so a failed check or missing approval blocks deployment. The following snippets only perform deployment; they don't implement job ordering, branch restrictions, or an approval mechanism.

Deploy the same source revision, parameter values, compiler version, and target that you reviewed. Don't rebuild from a newer branch tip.

# [GitHub Actions](#tab/github-actions)

```yaml
- name: Deploy reviewed change
  uses: azure/bicep-deploy@v2
  with:
    type: deployment
    operation: create
    name: deploy-${{ github.run_id }}-${{ github.run_attempt }}
    scope: resourceGroup
    subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
    resource-group-name: exampleRG
    parameters-file: ./main.bicepparam
    bicep-version: '0.49.2'
```

# [Azure DevOps](#tab/azure-devops)

```yaml
- task: BicepDeploy@0
  displayName: Deploy reviewed change
  inputs:
    azureResourceManagerConnection: example-cd-connection
    type: deployment
    operation: create
    name: 'deploy-$(Build.BuildId)-$(System.JobAttempt)'
    scope: resourceGroup
    subscriptionId: '$(subscriptionId)'
    resourceGroupName: exampleRG
    parametersFile: ./main.bicepparam
    bicepVersion: '0.49.2'
```

---

Both deployment steps wait for the ARM deployment operation to complete. Don't treat an accepted request or a fire-and-forget operation as success. After deployment, add checks appropriate to your resources:

- Confirm expected resources and required outputs are present.
- Test application readiness or data-plane access where applicable; management-plane provisioning alone isn't enough.
- Use bounded retries for eventual consistency and fail explicitly if the expected state isn't reached.

If deployment fails, inspect the errors and [deployment operations](../templates/deployment-history.md) before retrying. Partial resource changes might already exist; a failed deployment doesn't undo them. Re-evaluate the live target and refresh what-if rather than retrying against a stale review.

## Use deployment stacks

The same steps work with [deployment stacks](./deployment-stacks.md), which track the resources a deployment manages and control what happens to resources you remove from the template. To use a stack, set `type` to `deploymentStack` in the what-if and deployment steps. Add a stack name, the action for unmanaged resources, and the deny settings mode, and use the same values in both steps:

# [GitHub Actions](#tab/github-actions)

```yaml
- name: Preview stack changes
  uses: azure/bicep-deploy@v2
  with:
    type: deploymentStack
    operation: whatIf
    name: example-stack
    scope: resourceGroup
    subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
    resource-group-name: exampleRG
    parameters-file: ./main.bicepparam
    bicep-version: '0.49.2'
    action-on-unmanage-resources: detach
    deny-settings-mode: none
```

# [Azure DevOps](#tab/azure-devops)

```yaml
- task: BicepDeploy@0
  displayName: Preview stack changes
  inputs:
    azureResourceManagerConnection: example-cd-connection
    type: deploymentStack
    operation: whatIf
    name: example-stack
    scope: resourceGroup
    subscriptionId: '$(subscriptionId)'
    resourceGroupName: exampleRG
    parametersFile: ./main.bicepparam
    bicepVersion: '0.49.2'
    actionOnUnmanageResources: detach
    denySettingsMode: none
```

---

For the deployment step, change `operation` to `create`. [Stack what-if](./deployment-stacks-what-if.md) also reports resources that it would detach or delete, and it filters out many differences that aren't real changes. Review `Delete` and `Detach` results as carefully as other changes.

Stacks change the access requirements described earlier:

- **CI identity:** Stack what-if creates a stored result resource, so the identity needs `Microsoft.Resources/deploymentStacksWhatIfResults/write` and `Microsoft.Resources/deploymentStacksWhatIfResults/whatIf/action` instead of `Microsoft.Resources/deployments/whatIf/action`. Released versions of the Bicep Deploy action and task also ignore the validation level for stack what-if, so it runs at the default `provider` level and checks deployment write permissions. Until a release includes that fix, the read-only CI identity can't preview stack changes. Run stack what-if in a trusted predeployment job with an identity that has write access, such as the CD identity, as these snippets do.
- **CD identity:** Contributor can manage stacks when the deny settings mode is `none`. Other deny settings modes also need `Microsoft.Resources/deploymentStacks/manageDenySetting/action`, for example through the [Azure Deployment Stack Owner](./deployment-stacks.md#built-in-roles) role. For details, see [Protect managed resources](./deployment-stacks.md#protect-managed-resources).

## Next steps

- [Deploy Bicep files by using GitHub Actions](./deploy-github-actions.md).
- [Integrate Bicep with Azure Pipelines](./add-template-to-azure-pipelines.md).
- [Test Bicep changes with snapshots](./snapshots.md).
- [Preview deployment changes with what-if](./deploy-what-if.md).
- [Preview deployment stack changes with what-if](./deployment-stacks-what-if.md).
