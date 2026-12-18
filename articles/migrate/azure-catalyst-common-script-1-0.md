---
title: "Custom script step type reference for Azure Catalyst"
description: "Reference the custom script step type, including its execution agent, target, credentials, parameters, timeout, and results in Azure Catalyst."
author: snehithm
ms.author: snmuvva
ms.date: 12/10/2026
ms.service: azure-migrate
ms.topic: reference
ai-usage: ai-assisted
---

# Custom script step type reference (version 1.0)

The custom script step type runs one registered custom script against one target through an Azure Catalyst execution agent. The target can be the appliance/execution agent host, a discovered source machine, or an Azure virtual machine. 

Use this reference to look up the step type's properties, prerequisites, inputs, and execution results. To add a custom script step to an execution plan, see [Configure a custom script step](configure-customize-wave.md#configure-a-custom-script-step).

## Step type at a glance

| Attribute | Value |
| --- | --- |
| Step type | Custom script (Implemented by method `azuremigrate-common-script`) |
| Version | 1.0 |
| Step reference | `common.script` |
| Scope | Per workload |
| Built-in dependencies | None |
| Execution targets | Execution-agent host (`Host`), discovered source machine (`SourceVM`), or Azure virtual machine (`AzureVM`) |
| Approvals | None |

## Prerequisites

Configure all inputs for the custom script step before wave execution starts. Settings aren't collected when the script starts.

### Source

- For `SourceVM`, have a discovered source machine that the selected execution agent can reach and a saved run-as account authorized to run the script on that machine.
- Review the script's source-side permissions, dependencies, and effects before including it. Script execution doesn't establish application compatibility or data-migration readiness.

### Target

- For `AzureVM`, have an existing, readable Azure virtual machine with completed provisioning.
- Have permission to grant the execution agent's identity **Virtual Machine Contributor** at the target virtual machine scope when its existing access doesn't permit virtual machine read and Run Command actions. The step checks access and assigns the missing virtual machine-scoped role.
- For `Host`, the execution-agent host is the target; prepare a saved run-as account with the script's required host access.

### Azure Catalyst and migration tools

- Have a registered execution agent with a populated authentication identity and connectivity to the selected target.
- Register the script in that agent's Script Store before execution. Prepare any software, files, or credentials required by the script.
- Store credentials securely and provide saved references, not passwords, private keys, or secret parameter values.


<a id="steps"></a>

<a id="step-execute"></a>

## Inputs

The step runs the selected script on the specified target and reports its output and errors.

Select the agent and target before wave execution, including values initially supplied from discovery. `scriptName`, `executionTarget`, and `timeoutInSeconds` are shared wave settings; agent, target ID, account, and parameter values are per workload.

| Parameter | Type | Required when | Description and validation |
| --- | --- | --- | --- |
| `executionAgentId` | string | Always | Registered execution-agent **name**, not its full resource ID. Length: 1–128 characters. Review the discovery-supplied selection before execution. |
| `scriptName` | string | Always | Name registered in the selected agent's Script Store. Length: 1–1,024 characters. Set as part of the execution-plan configuration before execution; it isn't an editable runtime selection. |
| `executionTarget` | string (enum) | Always | `Host` runs on the execution-agent host; `SourceVM` runs on a discovered source machine; `AzureVM` runs on an Azure virtual machine. Set before execution; it isn't an editable runtime selection. |
| `executionTargetId` | string | `SourceVM` or `AzureVM` | For `SourceVM`, the discovered machine resource ID; for `AzureVM`, a `Microsoft.Compute/virtualMachines` resource ID. Review the discovery-supplied value. Ignored for `Host`. |
| `runAsAccount` | string | `Host` or `SourceVM`; optional for `AzureVM` | Friendly name or reference of the saved run-as account, 1–256 characters. The agent resolves and validates it. Never enter a secret value. |
| `scriptParameters` | array of objects | Optional | Script arguments. Each object requires `key` and `value` and allows no other members. No item-count limit is specified. |
| `scriptParameters[].key` | string | Each supplied parameter | At least one character; must contain a non-whitespace character. |
| `scriptParameters[].value` | string | Each supplied parameter | Argument value. Use a reference instead of embedding a secret. |
| `timeoutInSeconds` | integer | Optional | At least 1 second. Default: `1800` seconds (30 minutes). A job that remains nonterminal at this limit is a failure. |

## Results and completion

The step validates the selected execution agent and target, submits the script, and tracks execution. `Finished` means success; `Failed` or `Cancelled`, or reaching the timeout before a terminal result, means failure.

Captured script output can be an object or a string. A string can contain a blob URI when output is too large to include directly, or non-JSON output. Structured errors contain a code and message and are empty on success. A successful job isn't proof that an application or migration is ready: verify the script's intended effects separately.
