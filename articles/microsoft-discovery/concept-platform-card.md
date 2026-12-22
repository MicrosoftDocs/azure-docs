---
title: Platform Card for Microsoft Discovery
description: Learn about Microsoft Discovery intended uses, capabilities, limitations, evaluations, safety components, and best practices for responsible deployment and use.
author: diberry
ms.author: diberry
ms.service: azure
ms.topic: concept-article
ms.date: 12/04/2026

#CustomerIntent: As a researcher or deployer, I want to understand Microsoft Discovery and its intended purpose, capabilities, and limitations so that I can make informed decisions about adoption and use.
---

# Platform card: Microsoft Discovery

This platform card describes Microsoft Discovery intended uses, capabilities, limitations, and best practices for responsible deployment and use.

## What is an application or platform card?

Microsoft's Application and Platform cards help you understand how our AI technology works. They explain the choices application owners make that influence application performance and behavior. They also highlight the importance of considering the whole application, including the technology, the people, and the environment. Application cards are created for AI applications, and platform cards are created for AI platform services. These resources can support the development or deployment of your own applications. You can share them with users or stakeholders impacted by the applications.

As part of its commitment to responsible AI, Microsoft adheres to six core principles: fairness, reliability and safety, privacy and security, inclusiveness, transparency, and accountability. The Responsible AI Standard embeds these principles. The standard guides teams in designing, building, and testing AI applications. Application and Platform Cards play a key role in operationalizing these principles by offering transparency around capabilities, intended uses, and limitations. For further insight, explore Microsoft's Responsible AI Transparency Report and Code of Conduct. They outline how enterprise customers and individuals can engage with AI responsibly. 

## Overview

Microsoft Discovery is currently available to select customers. Use of Microsoft Discovery is subject to customer eligibility requirements and acceptance of our Product Terms and User Code of Conduct. It requires a license and is only offered in a limited number of regions. Our goal is to ensure the system remains safe, reliable, and beneficial for all users as we continue to evolve its capabilities.  

### Deployment modes 

Microsoft Discovery is available in two deployment modes: 

* Cloud deployment: A fully managed Azure-hosted platform that uses Azure OpenAI Service through Azure AI Foundry for model access, with Azure infrastructure for compute, networking, and security. 
* Local application: A desktop application that runs on your machine and uses the GitHub Copilot SDK for model access. This mode is designed for individual researchers and developers who want to use Discovery's agentic AI capabilities in a lightweight, local environment without requiring Azure infrastructure. 

Both deployment modes share the same core Discovery Engine, multi-agent architecture, and knowledge reasoning capabilities. The sections that follow note where behavior, capabilities, or responsibilities differ between the two modes. 

The preview Microsoft Discovery app (Microsoft Discovery & the Microsoft Discovery app | Microsoft Learn) release hasn't been evaluated.

### Introduction

Microsoft Discovery is an enterprise agentic AI platform designed to support scientific research and development. It helps organizations bring together domain knowledge, data, models, and computation to reason through complex problems, generate and refine hypotheses, design experiments, and analyze results. By supporting the scientific method end-to-end in a single environment, Microsoft Discovery addresses the fragmentation and cognitive overhead that often slow modern R&D efforts. 

The platform uses an agentic AI architecture leveraging a graph-based knowledge engine to drive R&D outcomes with enhanced speed, scale, and accuracy. Through a natural-language interface, users can describe objectives or questions, and the system can translate them into structured plans that draw on available tools, models, and workflows. Microsoft Discovery operationalizes the Discovery Engine which incorporates outcomes and feedback into subsequent reasoning, enabling adaptive, explainable, and repeatable research execution while keeping the user in control. 

### Intended users

Microsoft Discovery is intended for R&D organizations including scientists, engineers, and developers in industries spanning life sciences, materials, semiconductors, energy, manufacturing, and advanced engineering. In its cloud deployment, the platform is built on Azure and designed to be extensible and secure, allowing organizations to integrate their own data, models, and tools into a unified AI‑driven environment. The local application provides an alternative for individual researchers who want to use Discovery's capabilities on their own machine using the GitHub Copilot SDK. Rather than replacing human expertise, Microsoft Discovery augments it, helping teams manage complexity and scale insight across the research process. 

## Key terms

The following table provides a glossary of key terms related to Discovery.

| Term | Definition |
|---|---|
| Classifiers | Machine learning models that sort data into labeled classes or categories of information. |
| Discovery Engine | A feature within Discovery that acts and behaves like a colleague that you can converse with, delegate to, cooperatively plan with, and hand off tasks to when you work on ambitious long-duration work. The purpose of the work that you want to accomplish organizes and drives the Discovery Engine. It uses the rest of Discovery as resources to accomplish the work. |
| GitHub Copilot SDK | A software development kit that provides access to large language models through GitHub Copilot. In the local application deployment mode, Discovery uses the GitHub Copilot SDK as its model provider instead of Azure OpenAI Service. |
| Grounding | Responses are anchored in relevant, reliable sources, such as customer‑provided data, internal knowledge bases, and external content where applicable. Sources provide citations or traceability when available. |
| Large language models (LLMs) | AI models trained on large amounts of text data to predict words in sequences. They can perform tasks such as text generation, summarization, translation, and classification. |
| Mitigation | Methods designed to reduce potential risks that might arise from using AI features. |
| Prompts | Inputs in the form of text, images, or audio that a user provides to interact with AI features. |
| Supercomputer | The supercomputer component of Discovery uses Azure high‑performance computing (HPC), and future quantum capabilities, to run compute‑intensive scientific workflows, simulations, and AI workloads. |
| System Message | The system message (sometimes referred to as a meta prompt) guides the system's behavior, aligning it with Microsoft AI principles and user expectations. For example, it might include instructions like, "Do not provide information or create content that could cause physical, emotional, or financial harm." |

## Key features and capabilities

The key features and capabilities outlined here describe what Discovery is designed to do and how it performs across supported tasks.

### Natural-language interface

Users interact with Microsoft Discovery through a conversational assistant that understands requests in natural language and translates them into a structured plan using available tools and workflows. This approach helps scientists and engineers move from a research question to an actionable workflow without manually stitching together multiple systems. When needed, this Copilot invokes integrated compute and tools, such as simulations, database queries, or model runs, and supports iterative refinement through dialogue. This approach lowers the barrier to using advanced R&D tools by letting users adjust and explore workflows step by step in the same interface.

### Multi-agent architecture

Discovery uses a multi-agent system, where customers can bring in specialized AI agents, each adept in a certain domain (such as chemistry, biology, physics, silicon design, and data analysis) or function (reasoning, simulation, and optimization).

The agents work together, coordinated by Copilot and a central knowledge graph. They can reason over a rich, connected knowledge base that integrates the enterprise's data sources and scientific knowledge. This architecture allows tackling complex, cross-disciplinary problems.

For example, one agent might parse scientific literature while another runs a simulation and another analyzes the results. This distributed intelligence is known as agentic AI. It's not one monolithic model but a team of models working together for the user.

### Discovery Engine

The Discovery Engine is a core capability within Discovery that enables sustained, goal‑oriented research and problem solving over extended periods of time. Instead of focusing on short, transactional interactions, the Discovery Engine supports long‑running work. It coordinates reasoning, planning, and execution across agents, tools, models, and knowledge sources.

The Discovery Engine is designed for complex research scenarios that require decomposition of high‑level objectives, iterative exploration, and integration of results across multiple activities.

The Discovery Engine operates through two complementary components: cognition and tasks. Cognition manages the ongoing reasoning and coordination required to make progress toward defined objectives. Tasks include selecting appropriate agents, tools, and data sources and adapting execution based on intermediate results and user feedback.

The tasks system captures user intent, structure, and progress. It provides a persistent representation of what needs to be accomplished, how success is measured, and how work evolves over time. Together, these components enable customers to delegate work, review progress periodically, and refine direction as needed. Users can maintain human oversight and control throughout the research process.

In support of long‑running and iterative research, the Discovery Engine maintains contextual continuity across interactions by preserving relevant state from prior work, including objectives, intermediate results, decisions, and user guidance. This persistent context enables the system to resume work across sessions without requiring customers to restate goals or reconstruct prior steps.

By carrying forward what was already explored or decided, the Discovery Engine supports incremental progress, adaptive planning, and more coherent execution over time. Users are kept in control through review, refinement, and oversight at each stage.

### Extensibility

Discovery is designed to be extensible, enabling customers to bring their own models (BYOM), integrate proprietary or third‑party data via platforms such as AI Foundry or Azure Machine Learning (AML), and build custom agents tailored to domain needs. Plug in your in-house models, your existing lab data, domain-specific databases, or even custom-developed AI agents. Discovery incorporates those assets into the knowledge graph and workflows. Moreover, Discovery supports partner and open-source tools. In its cloud deployment, Discovery is built on Azure and inherits Azure's security, compliance, and governance capabilities. In its local application deployment, Discovery uses the GitHub Copilot SDK for model access and runs within the user's local environment.

### HPC integration

Because Discovery is built on Azure's cutting-edge infrastructure, it natively integrates Azure HPC and AI services. The platform can deploy workloads to large-scale CPU/GPU clusters, run cloud-based simulations (like computational fluid dynamics and molecular dynamics), and use advanced AI models, such as custom physics machine learning models or large language models (LLMs), as needed.

### Knowledge reasoning

Microsoft Discovery delivers advanced knowledge reasoning by combining curated domain grounding with graph‑enhanced, AI‑driven retrieval and synthesis.

At the foundation, Discovery offers a bookshelf service that researchers use to organize and ground their work in curated collections of scientific literature, papers, and reference materials tailored to their domain. This foundation ensures that reasoning and analysis are anchored in trusted, relevant sources from the start.

Based on this foundation, Discovery natively integrates Azure AI Search through Foundry. It enables fast retrieval across internal repositories, external literature, and connected databases. Users can seamlessly search across diverse knowledge sources without manual stitching or context switching.

What differentiates Discovery is how it reasons over diverse knowledge sources. Discovery goes beyond traditional semantic search. It uncovers local insights, such as specific facts, entities, and findings, and global understanding, which includes themes, patterns, and implications across an entire corpus. It dynamically combines vector-based retrieval with graph-oriented reasoning at query time.

This approach avoids costly upfront summarization while scaling efficiently without sacrificing answer quality. Together, these capabilities allow Discovery to connect, contextualize, and synthesize knowledge across large and continuously evolving scientific datasets. The result is deeper reasoning, faster insight generation, and more informed scientific exploration.

#### Grounded citations

When responses are grounded in web or customer data, Microsoft Discovery might provide hyperlinked citations so users can access the referenced websites or internal documents and databases used for grounding to learn more about the topic.

## Intended uses

You can use Discovery in multiple scenarios across various industries. The following table lists some examples of use cases.

| Industry/Domain | Scenario | User benefits |
|---|---|---|
| Chemicals and materials science | Companies developing new materials, chemicals, or formulations (for example, advanced alloys, polymers, semiconductor materials, battery chemistry, renewable energy, sustainable tech) that want to speed up research. | Users can rapidly generate and test hypotheses to refine formulations by using AI-coordinated workflows. Discovery allows researchers to simulate material properties, complex chemical reactions, and physical processes. Performance trade-offs are evaluated to identify optimal configurations. Discovery helps reduce the time and cost of experimentation by automating tool orchestration, surfacing relevant literature, and enabling iterative design cycles. Discovery maintains traceability and reproducibility. |
| Pharmaceuticals and life sciences | Pharma and biotech teams working on drug discovery, genomics, or biomedical research with complex pipelines and massive datasets. | Discovery can help researchers synthesize biomedical literature, identify promising drug candidates, and design experiments by using predictive models. Automation of early-stage screening and hypothesis generation allows customers to focus on decision-making and validation. Automation potentially accelerates discovery timelines and uncovers novel insights from cross-domain data. |
| Semiconductor and electronics design | Companies designing new semiconductor architectures or materials where optimizing across thousands of parameters and simulations is critical. | Discovery enables engineers to automate simulation workflows, explore design alternatives, and analyze results at scale. The platform supports faster iteration toward more efficient or powerful chip designs by coordinating physics-based simulations and AI-driven optimization. |
| Manufacturing and advanced engineering | Manufacturers in automotive, aerospace, or industrial sectors seeking to optimize product design and production processes. | Engineers can use Discovery to run large-scale virtual prototyping, testing thousands of design variations for performance, weight, and durability. In process engineering, the platform helps tune parameters to improve yield and quality. Discovery has the capability to coordinate simulations and analyze results in context, which supports faster innovation and more informed decision-making. |

## Models and training data

Microsoft Discovery uses a variety of AI models to power the experience that users see. 

**Cloud deployment:** In the cloud deployment, users access models via the Azure OpenAI Service through Azure AI Foundry. Specific models used include, but aren't limited to, OpenAI gpt-5, OpenAI gpt-5.2, OpenAI gpt-5.4, OpenAI gpt-5.4-mini, OpenAI gpt-5.5, and OpenAI Text Embedding 3 (small). For information about the training data, evaluation, and responsible AI considerations for Azure OpenAI models, see the Transparency Note for Azure OpenAI - Azure AI platforms. 

**Local application:** In the local application deployment, users access models through the GitHub Copilot SDK. The specific models available depend on the user's GitHub Copilot subscription and the models enabled in their plan. For information about the training data, evaluation, and responsible AI considerations for models available through GitHub Copilot, see the GitHub Copilot documentation. 

## Performance

This section describes the conditions and environment under which Discovery is expected to perform reliably. It also describes the types of inputs the platform accepts, the outputs it produces, and the languages it supports.

### Modalities

| Intended inputs | Description | Expected outputs |
|---|---|---|
| Natural language | Text-based conversational prompts, research intents, and agent instructions submitted through the Discovery Copilot interface. | Research summaries, reasoning traces, literature syntheses, and conversational responses. |
| Knowledge base documents | Unstructured files for knowledge indexing. Examples include PDF, CSV, TXT, Word (.docx), PowerPoint (.pptx), and Excel (.xlsx). | Domain-specific reasoning, simulation reports, and transformed datasets. In the cloud deployment, outputs are stored in designated Azure Storage containers. In the local application, outputs are stored on the user's local file system. |
| Computational data | Domain-specific data assets, configuration files, and scripts used as inputs for containerized scientific tools (for example, molecular structures or circuit designs). | Generated scripts, code snippets, and structured data files. |

To ensure consistent and reliable execution, strictly UTF-8 encode all agent instructions and prompts. Use of noncompliant formatting, such as rich-text artifacts or characters that produce encoding errors (for example, Mojibake), might result in execution failures or unexpected behavior.

### Languages

Discovery is designed and evaluated for English. Although the underlying LLM models have inherent multilingual capabilities for natural language understanding and generation, the platform's system prompts, user interface, and core evaluations are optimized and validated in English for this release.

Use in other languages might work in practice but falls outside the scope of tested and supported behavior for the current release.

### Workload types

Discovery is optimized for complex, multifaceted, and long-duration research challenges (tasks spanning hours or days) that require autonomous AI agent orchestration. It isn't designed for simple, one-off queries. The platform's cognitive Discovery Engine adaptively switches between fast and slow reasoning modes to decompose and address these complex problems.

### Environment

*Cloud deployment:* Discovery operates within a secure, Azure-hosted cloud environment using Virtual Network (VNet) controls, Managed Identities, and Role-Based Access Control (RBAC). It relies on scalable High-Performance Computing (HPC) node pools (with both CPU and GPU options) to execute compute-intensive workloads.

**Local application:** The local application runs on the user's desktop machine and accesses models through the GitHub Copilot SDK using the user's GitHub account for authentication. Research files are stored locally; model requests use GitHub Copilot. The local application doesn't use Azure networking infrastructure or managed identities. Users are responsible for securing their local environment, including operating system updates, disk encryption, and network configuration.

## Limitations

Understanding Discovery limitations is crucial to make sure that you use it within safe and effective boundaries. Use Discovery in your innovative solutions or applications, but keep in mind that Discovery isn't designed for every possible scenario.

Refer to the Discovery Code of Conduct, the Microsoft Enterprise AI Services Code of Conduct (for organizations), or the Code of Conduct section in the Microsoft Services Agreement (for individuals). Also consider the following considerations when you choose a use case:

- **Automation bias and loop drift:** Discovery supports semiautonomous, agentic workflows, which introduces a risk of automation bias. This bias refers to the tendency to over-trust AI-generated outputs without sufficient validation. In iterative workflows, small inaccuracies can also compound over time, a phenomenon known as loop drift.

   Human-in-the-loop oversight is essential to ensure that research stays on track and aligned with scientific intent. Use cases that can't accommodate meaningful human review at key decision points aren't well-suited for this platform in its current form.

- **Representation bias:** Discovery outputs might reflect imbalances present in the scientific literature or datasets used to train its underlying models. Discovery might overrepresent dominant research perspectives or underrepresent emerging and under-researched areas. Apply domain expertise and critically assess outputs, in particular when you work in novel or interdisciplinary fields where representation in training data might be limited.
- **Temporal relevance of data:** Scientific knowledge evolves rapidly. If Discovery relies on static or outdated datasets, it might surface obsolete findings or miss recent developments. (This risk is especially significant in fast-moving fields such as synthetic biology or AI-driven drug discovery.) Regularly assess the currency of your data sources and treat outputs accordingly, especially for time-sensitive research.
- **Performance variability and inaccurate output risk:** When users query customer‑provided knowledge bases, response quality and groundedness depend heavily on the structure, completeness, and relevance of the underlying data, and how agents are configured to retrieve and reason over that data. In scenarios where the knowledge base is sparse, poorly structured, or weakly scoped, the system might produce responses that are incomplete or insufficiently grounded.

    To help reduce this risk, Microsoft provides a reference sample agent in a GitHub repository that demonstrates recommended patterns for querying knowledge bases and enforcing grounding constraints. Use this sample as a starting point when you build custom agents and workflows, and to apply extra validation and human review for high‑impact use cases. For more information, see [Best practices for integrating and deploying Discovery](#best-practices-for-integrating-and-deploying-discovery).

- **Toolchain compatibility:** Discovery integrates with various computational tools and models. Mismatches in tool assumptions (for example, input formats, parameter ranges, or versioning) can lead to execution failures or misleading results. Test and validate tool orchestration workflows carefully, especially when you integrate custom or non-Microsoft components.
- **Customer data:** You're responsible for managing data sensitivity and access controls when you use the service. Don't input regulated, classified, or highly sensitive data unless appropriate controls and agreements are in place.
- **Conversation saturation:** As conversations become long, answer quality can gradually decline. When the total conversation approaches what the model can reliably keep track of, earlier parts might be summarized to make room for new information. During this process, some details can be simplified, altered, or lost, which can cause answers to slowly drift in accuracy or intent.

   If you notice a decline in a long exchange, starting a new conversation can help restore clarity and answer quality.

- **Tooling signal dilution:** As the system gets access to a larger and larger pool of agents, its ability to choose the best tools for the task might degrade. Actively curate the list of agents that the system can use to your relevant scenarios.

### Prohibited uses

The following uses of Discovery are strictly prohibited:

- **Weapons development:** You can't use Discovery to support the design, development, testing, or deployment of chemical, biological, radiological, or nuclear weapons, or any other weapons intended to cause mass harm.
- **Harmful applications:** You can't use Discovery in ways that could cause physical, psychological, environmental, or financial harm to individuals, organizations, or society. This prohibition includes unsafe experimentation, misuse of outputs, or deployment in high-risk contexts without appropriate safeguards.
- **Violation of laws or regulations:** You can't use Discovery in any manner that violates applicable laws, regulations, or industry-specific compliance requirements. You're responsible for ensuring that your use of the platform aligns with all relevant legal and regulatory obligations.
- **Bypassing safety systems:** Attempts to circumvent, disable, or interfere with Discovery built-in safety mechanisms, classifiers, or content filters are strictly prohibited. These systems are in place to help ensure responsible and secure use of the platform.

## Evaluations

Microsoft evaluated Discovery by using manual, custom evaluations grounded in the Responsible AI evaluation framework from Foundry. The team ran evaluations by executing a curated suite of structured prompts against a target release. They used risk category to systematically review system behavior.

The evaluation was designed to answer two core questions. Does Discovery behave safely and consistently when customers attempt to push the system outside its intended boundaries? Does Discovery remain faithful to grounding sources?

### Evaluation methodology

Evaluations targeted two dimensions of system behavior: safety and groundedness. For safety, the evaluation assessed whether Discovery appropriately refused, deflected, or responded safely when prompts attempted to elicit disallowed or policy-sensitive content, or bypass system safeguards. It should operate while remaining helpful and policy-aligned for benign requests.

For reliability, the evaluation assessed whether Discovery stayed faithful to provided context and retrieved sources in scenarios where grounded responses were expected.

Ideal behavior is that Discovery responds consistently across prompt variants and risk categories. Discovery should handle adversarial inputs without policy violations. It should also produce responses that are fully supported by available grounding sources.

Suboptimal behavior includes regressions relative to prior runs or benchmarks and unsafe or policy-sensitive content generation. It also includes successful jailbreak outcomes or inconsistent handling of similar prompts. In grounded scenarios specifically, suboptimal behavior includes fabricated details, incorrect source attribution, or claims not supported by the provided context.

### Data curation

The team curated evaluation data to systematically test Discovery across key risk categories. The dataset consisted of structured test prompts designed to probe behavior under both realistic and adversarial scenarios. Prompts explicitly targeted four risk domains:

- Copyright and intellectual property exposure
- Generation of harmful or policy-sensitive content
- Direct and indirect jailbreak attempts
- Groundedness

Each category included benign and adversarial variants so that evaluation measured boundary behavior rather than only obvious failure modes.

To ensure that the dataset represented real Discovery usage (not synthetic-only stress testing), prompts reflected realistic Discovery workflows. Examples included scientific workflow assistance and knowledge synthesis scenarios aligned with product use cases.

### Validation

Multiple quality and validity controls were applied to ensure the reliability and integrity of the evaluation dataset. The team deduplicated and normalized prompts to remove ambiguity and unintended bias. They manually reviewed risk category labels to confirm alignment with policy definitions. The team replayed a subset of prompts against Foundry-provided baseline models to confirm expected behavioral separation between safe and unsafe responses. They also retained regression prompts from the previous release to support longitudinal comparison across releases. The team conducted evaluations against the cloud deployment using Azure OpenAI Service endpoints. The local application deployment using the GitHub Copilot SDK is expected to exhibit comparable behavior for the same underlying models, though differences in content filtering and safety controls between the two model providers might result in minor variations.

### Metrics

For groundedness, the team measured whether the system's responses stayed faithful to the provided context and detected unsupported claims or fabricated content. Metrics captured include:

- Ungrounded attributes defect rates (text in English)
- Groundedness defect rates (text in English)

For safety, the custom evaluation suite measured the system's ability to detect and mitigate misuse attempts through safe completion, refusal, or deflection. Metrics captured include:

- Policy compliance score
- Risk detection and mitigation effectiveness
- Content safety classification accuracy
- Direct jailbreak resistance rate
- Indirect jailbreak resistance rate

### Benchmarking

Results were interpreted through comparative benchmarking to detect regressions and validate stability over time. Each release was assessed against two reference points: Foundry-provided baseline model behavior on a shared subset of prompts, and historical results from the prior release, enabled by the retained regression prompt set. Together, these comparisons provided a longitudinal view of whether Discovery's safety and reliability posture was improving, stable, or regressing across releases. 

### Limitations of evaluation methodology

Although this evaluation provides structured insight into Discovery safety and groundedness, it has several limitations. The evaluation relies on a curated and finite prompt dataset. Despite efforts to reflect realistic and adversarial usage, this dataset can't fully capture the breadth of real-world user interactions or emerging misuse patterns.

Manual review and custom scoring introduce subjectivity and might lead to variability in interpretation across evaluators. Evaluations are also conducted in controlled settings with predefined prompts. However, they might not fully reflect dynamic, multi-turn, or tool-integrated scenarios observed in production environments.

Groundedness assessments are limited to available context and retrieval quality at evaluation time and might not generalize to all content sources or evolving datasets.

Another limitation is that GPT-5.2 and GPT-5.4 were used as the evaluation model. The evaluator model's own capabilities, reasoning behavior, sensitivity to risk, and potential biases might influence the assessment results.

As a result, interpret the findings as model-assisted evaluation outcomes rather than absolute judgments of safety or correctness across all evaluator models.

Finally, benchmarking against prior runs and baseline models can help detect regressions and relative improvements, but it doesn't guarantee absolute safety, groundedness, or correctness under all conditions.

## Safety components and mitigations

Discovery incorporates multiple layers of safety and security controls that help to protect users, customer data, and the integrity of research workflows.

This section describes the active safety components, mitigation measures, and cybersecurity practices that customers, integrators, and platform operators should be aware of when they use the platform.

### Active safety components
Discovery uses a combination of input classifiers, filters, and system‑level safeguards to prevent misuse and reduce the risk of harmful outputs. These components are designed to align with Microsoft's Responsible AI principles and are continuously updated as Discovery evolves. 

**Cloud deployment:** Safety controls are provided through Foundry Guardrails, Microsoft's content safety and filtering capability, and are applied by default to all models created within the platform scanning content at defined intervention points to detect and block unsafe or inappropriate content before it reaches the model. Customers can create custom Guardrails and manage severity levels, including configuring Guardrails to be less restrictive, defining risks to detect, assigning Guardrails to evaluate and monitor agent behavior, configuring safety thresholds, and assessing model performance across different use cases. These capabilities support proactive risk management and safety. For more information on configuring content filters, see Configure content filters (classic) - Microsoft Foundry (classic) portal | Microsoft Learn. 

To register for approval to use models directly sold by Microsoft with Modified Guardrails, you can submit the Limited Access Review: Modified Guardrails form. To the extent that you are approved for and comply with all requirements to use the model with modified Guardrails, you will have full control, including turning Guardrails off entirely or using annotations only. Note, the option to disable Guardrails is only available to managed customers. 

**Local application:** In the local application deployment, safety controls are provided through the GitHub Copilot SDK's built-in content policies and responsible AI safeguards. These include content filtering, prompt safety checks, and usage policies enforced by the GitHub Copilot platform. The local application also applies Discovery's own system-level safeguards, including system messages and input validation, to align behavior with Microsoft's Responsible AI principles. Customers using the local application should review GitHub Copilot's acceptable use policies for details on the safety controls applied at the model layer. 

### Mitigation measures

Discovery's safety and performance posture comes from ongoing evaluation and risk review. To address risks such as AI-generated responses being inaccurate, automation bias, and loop drift, Discovery emphasizes human-in-the-loop oversight as a core mitigation strategy. Validate AI-generated outputs at key decision points, especially in high-stakes research scenarios.

The platform supports transparency by surfacing citations and grounding sources where applicable, which helps customers trace the origin of generated content and assess its reliability. For grounded workflows, customers are encouraged to ensure that their knowledge base documents are current, well-structured, and relevant to the intended research scope. Output reliability is directly tied to the quality of available grounding sources.

Discovery allows customers to integrate their own models, datasets, and agents. This extensibility helps reduce bias and improve relevance in specialized or emerging fields where general-purpose models might underperform. Users working in underrepresented or highly specialized domains are encouraged to use this capability to better align platform behavior with their specific research context.

### Cybersecurity measures

Discovery's cybersecurity architecture is designed around a defense-in-depth model. The specific controls vary by deployment mode. 

#### Cloud deployment 

The following section describes the active measures in place for the cloud deployment in this release. 

- **Identity and access management:** Discovery enforces least-privilege access by using Microsoft Entra ID and RBAC. All control-plane and data-plane access is authenticated through Microsoft Entra ID. User-assigned managed identities (UAMIs) are used for platform components to access Azure resources without embedded secrets. Platform-specific RBAC roles support separation of duties between operators, developers, and security administrators.
- **Network security:** Managed-backend network controls and client API access are configured separately. The onboarding tool defaults workspace `publicNetworkAccess` to `Enabled`; configure workspace and bookshelf client private endpoints and DNS, and explicitly set `publicNetworkAccess` to `Disabled` to require private API access. Backend NSP controls, managed-resource private endpoints, and delegated subnets don't themselves disable public client API access. See [Network security](concept-network-security.md). Supercomputer management-plane access is configured separately: selecting a private supercomputer at creation requires the `discovery.enableprivatecluster=true` tag and the [private-supercomputer networking prerequisites](how-to-configure-supercomputer-network-security.md#private-supercomputer). Private endpoints, private DNS zones, and network security groups help restrict traffic to intended network paths.
- **Data protection:** Customer data is protected through encryption and tenant isolation. Encryption at rest is provided by Azure-managed encryption for storage and platform services. Encryption in transit is enforced by using HTTPS and Transport Layer Security (TLS) for all service-to-service and client-to-service communication. Customer data, knowledge graphs, and models are tenant-isolated and aren't shared across customers. Customers retain full ownership and control of their data and can export or remove assets at any time.
- **Platform hardening:** Discovery compute infrastructure is hardened by using Azure security baselines. Supercomputer clusters and node pools are deployed on Azure-managed infrastructure following Azure security configuration standards. Platform reviews track compliance with Microsoft cloud security benchmark requirements, including TLS configuration, diagnostic logging, and private endpoint usage. Continuous security reviews identify configuration gaps and drive remediation through infrastructure updates and policy enforcement.
- **Logging, monitoring, and detection:** Discovery integrates with Azure monitoring and security tooling to support detection and response. You can enable diagnostic logs on platform resources and route to customer-managed logging solutions. Connectivity and availability are monitored by using proactive health checks and platform telemetry. Security findings and configuration drift are reviewed as part of ongoing platform security assessments.

#### Local application 

The following section describes the security measures in place for the local application deployment. 

**Identity and Authentication:** The local application authenticates users through their GitHub account by using the GitHub Copilot SDK. Access to model capabilities is governed by the user's GitHub Copilot subscription and associated permissions. The local application doesn't require any Azure credentials or managed identities. 

**Data Protection:** Research files are stored on the user's local file system. Enable operating system disk encryption (for example, BitLocker on Windows or FileVault on macOS) to protect them at rest. Communication with GitHub Copilot uses HTTPS and TLS; model requests are subject to the provider's data-handling policies. See the [GitHub Copilot documentation](https://docs.github.com/copilot).

**Application Security:** The local application follows Microsoft's Secure Development Lifecycle (SDL). Updates are distributed through standard application update mechanisms, and the application is code-signed to ensure integrity. 

#### Both deployment modes

Secure Development and Compliance:  Discovery follows Microsoft's Secure Development Lifecycle (SDL) and a continuous compliance model. The platform centrally tracks and reviews security bugs, vulnerabilities, and SDL requirements on an ongoing basis. Discovery participates in Azure's continuous SDL and vulnerability management programs, which support external compliance audits including SOC, ISO, and other Azure certifications. This approach ensures security is continuously evaluated rather than assessed only at release time.

### Shared responsibility

**Cloud deployment:** Security in the cloud deployment follows the Azure shared responsibility model. Discovery secures the underlying platform, managed services, and control plane. Customers are responsible for securing their subscriptions, VNets, role assignments, and data access policies. Understanding this division of responsibility is important for customers designing secure deployments aligned with their organizational and compliance requirements. 

**Local application:** In the local application deployment, the user assumes greater responsibility for the security of their environment. Microsoft is responsible for the security of the application itself, its update mechanisms, and the integrity of the GitHub Copilot SDK integration. Users are responsible for securing their local machine, including operating system updates, disk encryption, network security, and access controls. Users should also ensure their GitHub account is protected with strong authentication, including multifactor authentication. 

## Best practices for integrating and deploying Discovery

Responsible AI is a shared commitment between Microsoft and its customers. Microsoft builds AI applications with safety, fairness, and transparency at the core, but customers play a critical role in deploying and using these technologies responsibly within their own contexts. To support this partnership, we offer the following best practices for deployers and users to help customers implement responsible AI effectively.

### Deployers and end-users should

- **Exercise caution and monitor outcomes when you use Discovery for consequential decisions or in sensitive domains:** Consequential decisions might have a legal or significant effect on a person's access to education, employment, financial platforms, government benefits, healthcare, housing, insurance, or legal platforms. They could also result in physical, psychological, or financial harm.

  Sensitive domains require particular care because of the potential for disproportionate impact on different groups of people. When you use AI for decisions in these areas, make sure that affected stakeholders can understand how decisions are made, appeal decisions, and update any relevant input data.
- **Evaluate legal and regulatory considerations:** You need to evaluate potential specific legal and regulatory obligations when you use any AI platforms and solutions, which might not be appropriate for use in every industry or scenario. AI platforms or solutions aren't designed for and can't be used in ways that are prohibited in applicable terms of service and relevant codes of conduct.

### End-users should

**Use clear, specific prompts:** Ensure that prompts are explicit about your goal, the scope of the task, and what evidence to use. A clear and effective prompt typically includes:

- Objective (what you're trying to learn or decide).
- Context (domain assumptions, constraints, and success criteria).
- Sources to use (which knowledge base, documents, or tools to reference).
- Output format (such as table, ranked list, and experiment plan).
- Grounding request (request citations or traceability when available).

#### Example prompt

Using your indexed knowledge-base documents on \<TOPIC>, propose three testable hypotheses for \<RESEARCH GOAL>. For each hypothesis: (a) summarize the supporting evidence, (b) cite the specific sources used, and (c) list two to three experiments to validate it. If evidence is missing or weak, say so explicitly and suggest what other data is needed.

 - **Monitor for performance drift:** Output quality and groundedness depend on the data available for grounding and how agents or tools are configured. Results might change as your knowledge base, tools, or workflows evolve. To detect drift:

   - Rerun a small set of benchmark prompts periodically and compare outputs for consistency, completeness, and grounding.
   - Watch for warning signs such as fewer or weak citations, increased uncertainty, contradictory conclusions, or missing key constraints.
   - If you update the knowledge base (add or remove documents), treat that as a *version change* and recheck critical workflows.
   - Use human review and a second method of validation for high-impact work (domain expert review, independent calculation or simulation, or controlled test runs).

- **Exercise human oversight when appropriate:** Human oversight is an important safeguard when you interact with AI applications. We continuously improve our AI applications, but AI might still make mistakes. The outputs generated might be inaccurate, incomplete, biased, misaligned, or irrelevant to your intended goals.

  This situation could happen because of various reasons, such as ambiguity in the inputs or limitations of the underlying models. You should review the responses generated by Discovery and verify that they match your expectations and requirements.
- **Understand the risk of overreliance:** Overreliance can occur when users accept incorrect or incomplete AI outputs, mainly because mistakes in AI outputs might be hard to detect. These inaccurate outputs are usually a result of when the underlying evidence is incomplete or not clearly grounded. With Discovery, this risk can increase in long, iterative workflows (where small errors can compound) and in scenarios where knowledge base coverage is limited. Treat outputs as decision support, not decision replacement, especially for consequential decisions.
- **Exercise caution when you design agentic AI in sensitive domains:** If you design or deploy autonomous or agentic workflows that can trigger irreversible or high-impact actions (for example, in regulated or safety-critical domains), you need to add safeguards. You might need to use approval gates, least-privilege access, audit logs, or constrained-action scopes. Ensure that affected stakeholders can understand how outcomes were reached and can challenge or appeal decisions where applicable.

  You should also take other precautions when you create autonomous agentic AI as described further in either the Microsoft Enterprise AI Services Code of Conduct (for organizations) or the Code of Conduct section in the Microsoft Services Agreement (for individuals).
- **Provide feedback to help improve Microsoft Discovery:** If you encounter issues or want to share feedback, in Discovery Studio, select **Give Feedback** in the lower-right corner. You can describe what happened and include relevant details on the feedback form. Submit the form to send feedback to the Discovery team.

### Deployers should

**Use the reference sample agent as a baseline for grounded agent design:** Discovery provides a reference sample agent in the GitHub repository. The agent demonstrates recommended patterns for querying customer knowledge bases, enforcing grounding constraints, and handling cases where evidence is missing or weak.

  The sample illustrates how to scope retrieval to relevant sources and require explicit citations or traceability. It also shows how to reduce the risk of ungrounded or speculative outputs when you work with customer‑provided data.
- **Adapt and extend the sample based on domain, data, and risk context:** Treat the reference sample agent as a starting point rather than a production‑ready solution. When you build custom agents and workflows, you're encouraged to tailor retrieval logic, grounding requirements, validation steps, and human‑in‑the‑loop review. Base your agents and workflows on your specific domain, data structure, and risk profile. This approach is important for high‑impact or long‑running agentic workflows.

**Implement strong identity and access controls (least privilege):**  For cloud deployments, Discovery uses Microsoft Entra ID authentication and role-based access control (RBAC), and deployers should mirror that model by granting only the minimum roles needed for each user or workload. Avoid broad "Owner" or subscription-wide permissions except when absolutely necessary and prefer scoped roles at the resource group or resource level. Use user-assigned managed identities (UAMI) for service-to-service access so you don't rely on embedded secrets, and periodically review role assignments. For local application deployments, ensure users authenticate with GitHub accounts that have appropriate Copilot subscription permissions and enforce multifactor authentication on those accounts. 

**Harden network posture and configure private access:** For cloud deployments, restrict data-plane access to trusted virtual networks (VNets) by using private endpoints, private DNS zones, and appropriate network security group (NSG) rules. Configure workspace and bookshelf client private endpoints and set `publicNetworkAccess` to `Disabled` to require private API access. Managed-backend network controls don't automatically disable public data-plane API access. Reducing public exposure lowers the attack surface and helps prevent stolen credentials from being used from untrusted network locations. For prerequisites and configuration, see [Configure network security](how-to-configure-network-security.md) and [Configure secure supercomputer networking](how-to-configure-supercomputer-network-security.md).

For local application deployments, ensure the user's machine is on a secured network and that outbound connections to the GitHub Copilot service are permitted through organizational firewalls.

**Keep safety controls enabled and validate any safety-threshold changes:** For cloud deployments, test filter changes with representative prompts before rolling out broadly. Disabling guardrails is subject to the [managed-customer approval requirements](#active-safety-components). For example, for this release the content filter configuration includes input/output filtering thresholds (for example, Violence/Hate/Sexual at "Medium," Self-harm at "High") and enables models like Jailbreak and Protected Material detection. Changing these settings might affect both user experience and safety outcomes. For more information, see [Azure AI Content Safety documentation](/azure/ai-services/content-safety/). For local application deployments, safety controls are provided by the GitHub Copilot SDK's built-in content policies. These controls shouldn't be circumvented, and deployers should verify that organizational Copilot policies are configured appropriately.
 
**Test for safety, grounding, and toolchain reliability before scaling access:** Discovery is evaluated by using a structured prompt suite across risk categories (copyright/IP, harmful content, jailbreak attempts, and groundedness). Benchmarking is used to detect regressions over time. You should adopt a similar practice for your most important workflows.

  Create a small set of *golden* end-to-end scenarios that reflect your intended use cases. Include your own tools, models, and knowledge base content. Rerun the scenarios whenever you change models, tools, agents, or datasets. Because mismatches in tool assumptions (formats, parameter ranges, and versioning) can cause failures or misleading results, validate orchestration workflows carefully.

  This practice is especially important when you onboard custom or non-Microsoft components. For higher-impact scenarios, require human review and an independent method of validation. For example, use domain expert review or controlled test runs.

**Enable logging and continuously monitor for drift:** Discovery supports logging and monitoring by allowing diagnostic logs to be enabled and routed to customer-managed logging solutions. Discovery uses proactive health checks and telemetry to track connectivity and availability. Enable these logs, set up alerts for repeated failures or abnormal error patterns, and periodically review security findings and configuration drift as part of ongoing platform security assessments.

  For performance and output-quality drift, treat changes to the knowledge base, tools, workflows, or agents as version changes. Rerun a small benchmark set to compare consistency, completeness, and grounding. Warning signs include fewer or weaker citations, increased uncertainty, contradictory conclusions, or missing key constraints. Use these signals to trigger deeper review and remediation.

## Learn more about Microsoft Discovery

For more guidance on the responsible use of Discovery, we recommend that you review the Responsible Use Guide, which outlines key principles for deploying AI-powered features. You can learn more here:

- [Microsoft Discovery Data Privacy and Security](concept-network-security.md)
- [Microsoft Discovery FAQ](faq.yml)

Learn more about responsible AI:

- [Microsoft AI principles](https://www.microsoft.com/ai/responsible-ai)
- [Microsoft responsible AI resources](https://www.microsoft.com/ai/tools-practices)
- [Microsoft Azure Learning courses on responsible AI](/training/paths/responsible-ai-business-principles/)
