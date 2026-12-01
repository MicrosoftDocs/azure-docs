---
  title: Transparency FAQ for Azure Copilot Run SAP agent
  description: Learn how Azure Copilot Run SAP agent works, which preview experiences it supports, its limitations, and how to review its output.
  ms.author: vaidehikher
  author: vaidehikher
  ms.topic: faq
  ms.service: sap-on-azure
  ms.subservice: center-sap-solutions
  ms.date: 11/27/2026
---

# Transparency FAQ for Azure Copilot Run SAP agent

Use this FAQ to understand the intended use, supported preview experiences, reliability expectations, limitations, and responsible use of Azure Copilot Run SAP agent.

> [!IMPORTANT]
> Azure Copilot Run SAP agent provides assistive information, guidance, and generated scripts. It does not automatically run remediation scripts or change your SAP workload. Review and test all generated actions before you apply them.

## What is Azure Copilot Run SAP agent?

Azure Copilot Run SAP agent extends Azure Copilot with workload-aware capabilities for SAP systems that run on Azure.

The agent uses the workload context in Azure Workloads Center for SAP. This context connects an SAP system, its workload components, and the Azure resources that support them. You can use natural-language prompts to investigate configurations and selected operational issues without opening each Azure resource separately.

The agent is available through Azure Copilot in the Azure portal. Your SAP system must be onboarded to Azure Workloads Center for SAP as a workload virtual instance (WVI).

## What is the intended use of Azure Copilot Run SAP agent?

Azure Copilot Run SAP agent helps SAP operations and infrastructure teams:

- Investigate configuration deviations for an SAP workload.
- Retrieve current configuration values.
- Compare configuration values across workloads.
- Generate workload-aware remediation guidance and scripts.
- Investigate supported Azure platform impacts on SAP workloads.
- Understand which SAP workload components and Azure resources were affected.

The agent reduces the work needed to collect and correlate workload information. It does not replace operator review, change management, or validation.

## What preview experiences does the agent support?

Azure Copilot Run SAP agent supports these experiences:

| Experience | Primary question | Output |
|---|---|---|
| Configuration drift analysis | Which configurations differ from recommended practices? | A summary of deviations, affected components, impact, and remediation guidance. |
| Configuration retrieval | What is the workload configured to now? | Current configuration values for one or more WVIs and comparisons across systems. |
| Workload-aware remediation | How can I remediate selected configuration deviations? | Ordered remediation steps and, when supported, a downloadable script. |
| Impact analysis | Why was an Azure VM affected, and which SAP workloads and components were affected? | An impact summary, affected-resource list, and a downloadable JSON file with the blast radius. |

Each experience has separate data requirements and limitations. A successful result in one experience does not mean that all other experiences have the required data.

## How does configuration drift analysis work?

Configuration validation in Azure Workloads Center for SAP evaluates supported Azure resource and operating system configurations against recommended practices. The results are associated with the affected WVI, workload component, and Azure resource.

You can use Azure Copilot Run SAP agent to:

- Summarize configuration deviations.
- Filter deviations by impact.
- Review the affected workload components.
- Get remediation guidance.
- Request remediation steps or a script for supported deviations.

Configuration validation identifies deviations. It does not change the configuration of your SAP system or Azure resources.

## How does configuration retrieval work?

Configuration retrieval returns the current value of a supported configuration item for one or more WVIs. It can also compare values across systems and identify inconsistent values.

Supported configuration areas include:

- Azure infrastructure settings for resources in the WVI, such as networking, VM sizes, availability zones, and disks.
- Operating system settings on virtual machines in the WVI, such as kernel parameters, file systems, and cluster configuration.
- SAP profile parameters.

Configuration retrieval is read-only. It does not change your systems.

You can also use configuration retrieval after remediation to confirm the current value of a setting. A retrieved value confirms the value that the available data source reports. It does not by itself prove that the complete workload is healthy or that all related deviations are resolved.

## How does workload-aware remediation work?

Workload-aware remediation uses WVI topology, workload component roles, high-availability context, and configuration validation results to create an ordered remediation plan for a WVI.

When supported, the agent can generate one consolidated script for a WVI in each request. The script can use Azure CLI commands and VM Run Command for actions inside virtual machines. Actions that cannot be scripted are listed as manual steps.

By default, generated scripts include only non-disruptive changes. The agent separates these changes from actions that can interrupt a system or component, such as a restart or failover.

The agent does not run the script. Download, inspect, and test it in a non-production environment before you use it. Apply your normal approval, maintenance, backup, and rollback controls.

## How does impact analysis work?

Impact analysis correlates supported Azure platform signals with WVI topology. It helps identify why an Azure VM was affected and which SAP workloads, components, and resources were in the blast radius.

You can ask the agent to:

- Find the reason for an impact on a VM in a WVI.
- List affected VMs and workload components.
- Show the blast radius across WVIs in a region.
- Summarize the available impact evidence.

The response includes an impact summary and an affected-resource list. The list can include the WVI, workload type, component type, affected VM resource ID, and reason for impact. The agent also creates a downloadable JSON file with the full blast-radius result.

Impact analysis is currently limited to impacts on Azure virtual machines. It does not provide complete impact analysis for every Azure resource type or every SAP application symptom.

## Is impact analysis a live view?

No. Impact analysis returns a point-in-time snapshot. Run the prompt again when you need an updated result.

## What information should I include in an impact-analysis prompt?

Provide enough information to identify the impact:

- WVI name or VM name.
- Azure region.
- Impact date and time.
- Time zone.

If you do not specify a time zone, the agent uses UTC. The preview source also defines fallback time behavior when no impact time is supplied. To reduce ambiguity, always provide the exact date, time, and time zone.

## What are the known impact-analysis limitations during preview?

During preview:

- Impact analysis is scoped to Azure virtual machines.
- The agent retrieves events from the previous 30 days.
- If WVI coverage spans more than three regions, the agent might select only the first three regions.
- A prompt requires impact time, time zone, region, or VM context to produce a precise result.
- Results depend on the availability and freshness of the platform and workload-topology data.
- The output is a point-in-time snapshot and can become outdated.

## What is a workload virtual instance?

A workload virtual instance is a logical representation of an SAP system that runs on Azure. It associates SAP workload components, such as Central Services, application servers, database servers, and Web Dispatchers, with the Azure compute, storage, and networking resources that support them.

Azure Copilot Run SAP agent uses this association to understand which SAP system an Azure resource belongs to and what role the resource has in the workload.

## Why does WVI accuracy matter?

The agent depends on WVI topology and resource associations. Missing, incorrect, or outdated associations can cause incomplete or incorrect workload context.

Keep the WVI aligned with the actual SAP environment. The update behavior depends on the discovery method:

- API-based discovery refreshes supported associations automatically.
- Azure Resource Graph query-based discovery periodically reruns discovery rules.
- Manual mappings must be maintained by the user.

Review the affected WVI and resource associations when an output omits an expected resource or associates a resource with the wrong component.

## What prerequisites apply?

Before you use Azure Copilot Run SAP agent:

- You must have access to Azure Copilot. By default, Azure Copilot is available to all users in a tenant unless a tenant administrator restricts it
- The SAP workload must be onboarded to Azure Workloads Center for SAP as a WVI.
- You must have permission to access the workload and the Azure resources that you want to investigate.
- The WVI must have the data, identity, and resource associations required by the selected experience.

Individual scenarios can have additional prerequisites. Review the scenario-specific documentation before you begin.

## What data does the agent access?

The agent uses:
- The WVI definition: components, component roles, mapped resource IDs, and workload details such as environment type
- The configuration validation results of the WVI
- Azure platform events for the VMs in the WVI
- Your prompt and the earlier messages in the same conversation


## Can the agent access data that I am not authorized to view?

No. The agent runs in Azure Copilot with your permissions. Azure Copilot accesses only the resources that you have access to. It respects Azure role-based access control (Azure RBAC), Microsoft Entra Privileged Identity Management, Azure Policy, and resource locks

## What data does the agent collect

Azure Copilot Run SAP Agent doesn't use user data, prompts, or responses to train or improve underlying AI models. To improve Microsoft products and services, it might collect usage engagement data, such as the number of sessions, session duration, selected skills, and feedback, subject to the [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement) and applicable consent requirements. The agent doesn't collect personally identifiable information (PII).

## Does the agent make changes automatically?

No.

- Configuration retrieval is read-only.
- Configuration validation does not change the SAP system or its Azure resources.
- The agent does not automatically run generated remediation scripts.
- You decide which actions to apply and when to apply them.

Treat generated remediation content as a proposed change. Review it for technical correctness, environment-specific requirements, service interruption, security impact, and rollback needs.

## Are the outputs authoritative?

No. The outputs are assistive. You are responsible for validating them before you make a change or use them for an incident decision.

For configuration results, confirm that the correct WVI, resource, and setting were selected. For impact analysis, confirm the time, time zone, region, affected VM, and workload associations.

## Are the results always reliable?

No AI-assisted system is perfect. Output quality depends on:

- The accuracy of WVI topology and resource associations.
- Configuration validation coverage.
- Access to the required resources and data.
- Data freshness and retention.
- The scope and precision of the prompt.
- The supported scenarios and resource types.
- The correctness of generated guidance and scripts.

Validate the result against the Azure portal, the affected resources, current Microsoft and SAP guidance, and your operational records.

## How current is the information?

Data freshness depends on the source and processing path.

Configuration checks are evaluated on an hourly schedule in the preview guide. A corrected deviation can remain visible until a later validation run evaluates it again. Impact-analysis results are point-in-time snapshots and must be requested again for an updated result.

Do not interpret a delayed result as proof that the underlying condition still exists. Confirm the data timestamp and retrieve the current configuration when needed.

## What can cause an incomplete or incorrect result?

Common causes include:

- An expected resource is not associated with the WVI.
- A manual resource mapping is outdated.
- An Azure Resource Graph discovery rule does not include the expected resource.
- The user or managed identity does not have the required permissions.
- A configuration check failed or was skipped.
- The prompt does not include enough workload, resource, region, or time context.
- The event is outside the supported impact-analysis retention period.
- The requested resource type or scenario is not supported.
- Data is delayed or unavailable.

An incomplete result is not evidence that no issue exists.

## How should I review a generated remediation script?

Before you run a generated script:

1. Confirm that the script targets the intended WVI and resources.
2. Compare every action with the reported deviation.
3. Identify actions that require a restart, failover, or service interruption.
4. Check SAP, operating system, database, network, and Azure requirements.
5. Remove steps that do not apply to your environment.
6. Test the script in a representative non-production environment.
7. Use your standard approval, maintenance, backup, and rollback process.
8. Validate the configuration after execution.

Do not run a script only because the agent generated it.

## What operational factors support effective and responsible use?

- Keep WVI components and resource associations current.
- Use precise workload and resource names.
- Include exact dates, times, time zones, and regions for impact investigations.
- Maintain the required user and managed-identity permissions.
- Review failed and skipped configuration checks.
- Treat generated scripts as unapproved change proposals.
- Test changes in non-production before production use.
- Recheck configuration and workload health after a change.
- Record the evidence used for important incident and change decisions.

## How was Azure Copilot Run SAP agent evaluated?

Microsoft evaluated the agent in an internal preview environment using WVIs for SAP. The evaluation covered:

- Configuration deviation analysis against known conditions.
- Impact analysis using controlled changes to non-production VMs.
- Validation of identified components, impacts, and reasons.
- Review of resolution steps against published Microsoft guidance.
- Testing of unsupported and incomplete prompts.
- Engineering review and tracking of issues identified during testing.


## What data does the agent collect, retain, or use for model training?

- Your prompts and the agent's responses aren't used to train, retrain, or improve the foundation models that generate responses
- Prompts and responses are used to improve Microsoft products and services only when you give explicit consent by including them in feedback
- Microsoft collects engagement data, such as the number of chat sessions, session duration, the agent that you used, and thumbs up or thumbs down. This data is retained and used as described in the [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement)
- The agent doesn't send your data to SAP

When you delete a WVI, Azure Workload Center for SAP removes the workload representation and its health model. It doesn't delete the SAP system or other Azure resources that were mapped to it

## What should I do if the output is unexpected?

- Confirm that you selected **Run SAP** when you started the Azure Copilot conversation.
- Confirm the WVI and affected resources.
- Check the WVI resource associations.
- Review permissions, failed checks, skipped checks, and data timestamps.
- Add the missing workload, resource, region, time, or time-zone context.
- Compare the result with the Azure portal and current operational evidence.
- Do not apply a remediation action that the evidence does not support.
- Provide feedback through the approved preview feedback channel.

## How do I provide feedback?

You can give feedback in three ways:
- In the Copilot pane, select thumbs up or thumbs down on a response, and add a comment
- In the Azure portal, select **Feedback** on the top bar
- Email the Azure Workload Center preview team. During the limited preview, the team works with each customer directly

Include:
- The scenario that you used.
- The prompt, after you remove confidential information that is not required.
- The WVI and resource scope.
- The expected result.
- The result that the agent returned.
- The evidence that shows why the result was useful or incorrect.


## What are the main preview boundaries?

- The WVI preview is intended for non-production SAP environments.
- Your workload must be onboarded as a WVI.
- The agent supports defined configuration and impact-analysis scenarios, not unrestricted SAP troubleshooting.
- Configuration support depends on the available checks and retrieval types.
- Impact analysis is limited to Azure VM-related impacts in the preview.
- Generated remediation scripts are not executed automatically.
- Output quality depends on workload topology, permissions, data availability, and prompt scope.

## Where can I read more about responsible AI?

The agent is built on Azure Copilot. Azure Copilot follows the Microsoft [AI principles](https://www.microsoft.com/ai/principles-and-approach) and the [Responsible AI Standard](https://aka.ms/RAIStandardPDF). It has mitigations that reduce offensive content, but you might still see unexpected results. For more information, see [Responsible AI FAQ for Azure Copilot](/azure/copilot/responsible-ai-faq)

## Related content

- [Azure Workloads Center for SAP overview](azure-workloads-center-sap-overview.md)
- [Workload Virtual Instance overview](workload-virtual-instance-overview.md)
- [Get started with Azure Copilot Run SAP agent](run-sap-agent.md) 
