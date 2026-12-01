---
title: Linux container support in Azure Functions
description: Describes the options for and benefits of running your function code in Linux containers in Azure.
ms.service: azure-functions
ms.custom: build-2024, linux-related-content
ms.topic: concept-article
ms.date: 12/01/2026

#CustomerIntent: As a developer, I want to understand the options that are available to me for hosting function apps in Linux containers so I can choose the best development and deployment options for containerized deployments of function code to Azure.
---

# Linux container support in Azure Functions

When you plan and develop your individual functions to run in Azure Functions, focus on the code itself. Azure Functions makes it easy to deploy just your code project to a function app in Azure. When you deploy your project to a Linux function app, your code runs in a container that Azure Functions creates for you automatically. This container seamlessly integrates with Functions management tools. 

Functions also supports containerized function app deployments. In a containerized deployment, you create your own function app instance in a local Docker container from a supported base image. You can then deploy this _containerized_ function app to a hosting environment in Azure. Creating your own function app container lets you customize or otherwise control the immediate runtime environment of your function code. 

[!INCLUDE [functions-linux-custom-container-note](../../includes/functions-linux-custom-container-note.md)]

Flex Consumption also supports customer-provided container images for apps that need OS-level dependencies. Your image contains the application, one supported language worker, and its dependencies, while Azure supplies and operates the Functions host outside your image. This worker-only container model is different from the complete Function App containers described in this article. For more information, see [Use OS-level dependencies via containers with Azure Functions Flex Consumption](flex-consumption-os-level-dependencies.md).

## Container hosting options

> [!TIP]
> For most containerized workloads, host your function apps in Azure Container Apps. Container Apps provides a fully managed, serverless Kubernetes-based environment with built-in event-driven scaling, scale-to-zero, and GPU support. To get started, see [Azure Functions on Azure Container Apps](../container-apps/functions-overview.md).

You have several options for hosting your containerized function apps in Azure:

| Hosting option | Benefits |
| --- | --- |  
| **[Flex Consumption containers](flex-consumption-os-level-dependencies.md)** | Add OS-level dependencies to a Flex Consumption app while Azure continues to supply, operate, and patch the Functions host outside your container image. This option uses a worker-only container model rather than a complete Function App container. |
| **[Azure Container Apps][Azure Container Apps v2] (Recommended)** | Azure Container Apps hosts and manages your function app containers natively by using the `Microsoft.App` resource provider. Run your functions in a fully managed, serverless Kubernetes-based environment with built-in support for open-source monitoring, mTLS, Dapr, and KEDA. Supports scale-to-zero, serverless pay-for-what-you-use billing, dedicated hardware, and GPUs via workload profiles. You benefit from the same Functions programming model and triggers while gaining the full feature set of Container Apps. _Recommended hosting option for containerized function apps in Azure._ |
| **[Azure Container Apps][Azure Container Apps] (legacy)** | Azure Functions provides integrated support for deploying containerized function apps to a [Container Apps](../container-apps/overview.md) environment by using the `Microsoft.Web` resource provider. While currently supported, this option is planned for future deprecation. For new workloads, use the recommended Container Apps hosting option instead. |
| **[Azure Functions]** | You can host your containerized function apps in Azure Functions by running the container in an [Elastic Premium](./functions-premium-plan.md) or an [App Service (Dedicated)](./dedicated-plan.md) plan. Premium plan hosting provides you with the benefits of dynamic scaling. You might want to use Dedicated plan hosting to take advantage of existing unused App Service plan resources. |  
| **[Kubernetes]** | Because the Azure Functions runtime provides flexibility in hosting where and how you want, you can host and manage your function app containers directly in Kubernetes clusters. [KEDA](https://keda.sh) (Kubernetes-based Event Driven Autoscaling) pairs seamlessly with the Azure Functions runtime and tooling to provide event driven scale in Kubernetes. **Important:** Kubernetes hosting of your containerized function apps, either by using KEDA or by direct deployment, is an open-source effort that you can use free of cost. _Best-effort_ support for this hosting scenario is provided only by contributors and by the community. You're responsible for maintaining your own function app containers in a cluster, even when deploying them to Azure Kubernetes Service (AKS). |

## Feature support comparison

The degree to which various features and behaviors of Azure Functions are supported when running your function app in a container depends on the container hosting option you choose.

| Feature/behavior | [Container Apps (recommended)][Azure Container Apps v2] | [Container Apps (legacy)](./functions-container-apps-hosting.md)<sup>1</sup> | [Premium plan](./functions-premium-plan.md) | [Dedicated plan](./dedicated-plan.md) | [Kubernetes] |
| ------ | ------ | ------ | ------ | ------ | ------|
| Product support | Yes | Yes | Yes | Yes | No |
| Functions portal integration | Yes | No | Yes | Yes | No |
| [Event-driven scaling](./event-driven-scaling.md) | Yes ([scale rules](../container-apps/scale-app.md#scale-rules)) | Yes<sup>5</sup> | Yes | No | No |
| Maximum scale (instances) | 1000<sup>2</sup> | 1000<sup>2</sup> | 100<sup>3</sup> | 10-30<sup>4</sup> | Varies by cluster |
| [Scale-to-zero instances](./event-driven-scaling.md#scale-in-behaviors) | Yes | Yes | No | No | KEDA |
| Execution time limit | Unbounded<sup>6</sup> | Unbounded<sup>6</sup> | Unbounded<sup>7</sup> | Unbounded<sup>8</sup> | None |
| [Core Tools deployment](./functions-run-local.md#deploy-containers) | No | No | No | No | [`func kubernetes`](./functions-core-tools-reference.md#func-kubernetes-deploy) |
| [Revisions](../container-apps/revisions.md) | [Yes](../container-apps/revisions.md) | [Yes](../container-apps/revisions.md) | No | No | No |
| [Deployment slots](./functions-deployment-slots.md) | No | No | Yes | Yes | No |
| [Streaming logs](./streaming-logs.md) | [Yes](../container-apps/log-streaming.md) | [Yes](../container-apps/log-streaming.md) | Yes | Yes | No |
| [Console access](../container-apps/container-console.md) | [Yes](../container-apps/container-console.md) | [Yes](../container-apps/container-console.md) | Yes (using [Kudu](./functions-how-to-custom-container.md#enable-ssh-connections)) | Yes (using [Kudu](./functions-how-to-custom-container.md#enable-ssh-connections)) | Yes (in pods [using `kubectl`](https://kubernetes.io/docs/reference/kubectl/)) |
| Cold start mitigation | [Scale rules](../container-apps/scale-app.md#scale-rules) | Minimum replicas | [Always-ready/pre-warmed instances](functions-premium-plan.md#eliminate-cold-starts) | n/a | n/a |
| [App Service authentication](../app-service/overview-authentication-authorization.md) | [Yes](../container-apps/authentication.md) | [Yes](../container-apps/authentication.md) | Yes | Yes | No |
| [Custom domain names](../app-service/app-service-web-tutorial-custom-domain.md) | [Yes](../container-apps/custom-domains-certificates.md) | [Yes](../container-apps/custom-domains-certificates.md) | Yes | Yes | No |
| [Private key certificates](../app-service/overview-tls.md) | [Yes](../container-apps/custom-domains-certificates.md) | [Yes](../container-apps/custom-domains-certificates.md) | Yes | Yes | No |
| Virtual networks | [Yes](../container-apps/networking.md) | [Yes](../container-apps/networking.md) | Yes | Yes | Yes |
| Availability zones | [Yes](/azure/reliability/reliability-azure-container-apps) | [Yes](/azure/reliability/reliability-azure-container-apps) | Yes | Yes | Yes |
| Diagnostics | [Yes](../container-apps/troubleshooting.md#use-the-diagnose-and-solve-problems-tool) | [Yes](../container-apps/troubleshooting.md#use-the-diagnose-and-solve-problems-tool) | [Yes](./functions-diagnostics.md) | [Yes](./functions-diagnostics.md) | No |
| Dedicated hardware | Yes ([workload profiles](../container-apps/workload-profiles-overview.md)) | Yes ([workload profiles](../container-apps/workload-profiles-overview.md)) | No | Yes | Yes |
| Dedicated GPUs | Yes ([workload profiles](../container-apps/workload-profiles-overview.md)) | Yes ([workload profiles](../container-apps/workload-profiles-overview.md)) | No | No | Yes |
| [Configurable memory/CPU count](../container-apps/workload-profiles-overview.md) | Yes | Yes | No | No | Yes |
| "Free grant" option | [Yes](../container-apps/billing.md#consumption-plan) | [Yes](../container-apps/billing.md#consumption-plan) | No | No | No |
| Pricing details | [Container Apps billing](../container-apps/billing.md) | [Container Apps billing](../container-apps/billing.md) | [Premium plan billing](./functions-premium-plan.md#billing) | [Dedicated plan billing](./dedicated-plan.md#billing) | [AKS pricing](/azure/aks/free-standard-pricing-tiers) |
| Service name requirements | 2-32 characters: limited to lowercase letters, numbers, and hyphens. Must start with a letter and end with an alphanumeric character. | 2-32 characters: limited to lowercase letters, numbers, and hyphens. Must start with a letter and end with an alphanumeric character. | Fewer than 64 characters: limited to alphanumeric characters and hyphens. Can't start with or end in a hyphen. | Fewer than 64 characters: limited to alphanumeric characters and hyphens. Can't start with or end in a hyphen. | Fewer than 253 characters: limited to alphanumeric characters and hyphens. Must start and end with an alphanumeric character. |

1. Planned for future deprecation. Instead, use native Container Apps hosting.
2. On Container Apps, the default is 10 instances, but you can set the [maximum number of replicas](../container-apps/scale-app.md#scale-definition), which has an overall maximum of 1000. This setting is honored as long as there's enough cores quota available. When you create your function app from the Azure portal, you're limited to 300 instances.
3. In some regions, Linux apps on a Premium plan can scale to 100 instances. For more information, see the [Premium plan article](functions-premium-plan.md#region-max-scale-out). <br/>
4. For specific limits for the various App Service plan options, see the [App Service plan limits](../azure-resource-manager/management/azure-subscription-service-limits.md#azure-app-service-limits).
5. Requires [KEDA](./functions-kubernetes-keda.md); supported by most triggers. To learn which triggers support event-driven scaling, see [Considerations for Container Apps hosting](functions-container-apps-hosting.md#considerations-for-container-apps-hosting).  
6. When the [minimum number of replicas](../container-apps/scale-app.md#scale-definition) is set to zero, the default timeout depends on the specific triggers used in the app.
7. There's no maximum execution timeout duration enforced. However, the grace period given to a function execution is 60 minutes [during scale in](event-driven-scaling.md#scale-in-behaviors), and a grace period of 10 minutes is given during platform updates.
8. Requires the App Service plan be set to [Always On](dedicated-plan.md#always-on). A grace period of 10 minutes is given during platform updates.

## FIPS considerations

Azure Functions Linux container images don't support FIPS 140. This applies across language stacks and hosting environments. There's currently no documented, supported procedure for adding a FIPS-validated cryptographic provider to these images.

FIPS 140 validates cryptographic modules, not entire containers. The Functions host, language worker, and your application can each use cryptographic libraries. Enabling FIPS mode on the node or operating system running a container doesn't make the container's cryptography FIPS-compliant. Functions containers might fail to start or encounter cryptographic errors in environments with FIPS mode enabled.

Turning off FIPS mode to start a container, or falling back to a nonvalidated cryptographic provider, doesn't make the container FIPS-compliant.

## Maintaining custom containers

When you create your own containers, keep the base image of your container updated to the latest supported base image. Supported base images for Azure Functions are language-specific and are found in the [Azure Functions base image repos](https://mcr.microsoft.com/catalog?search=functions). 

The Functions team is committed to publishing monthly updates for these base images. Regular updates include the latest minor version updates and security fixes for both the Functions runtime and languages. Regularly update your container from the latest base image and redeploy the updated version of your container. 

Choose your base image based on the language stack you're using in your function app. The following table provides examples for each stack. In general, the tag starts with `4-` to indicate the V4 Functions runtime. When new minor versions are released, this tag is updated to point to the new version. As you periodically rebuild your custom image, you pull the new versions through that same tag, so your app has the same updates. Don't use tags that specify minor runtime versions, as these tags don't receive updates. Your app potentially remains on an unpatched version, no matter how often you rebuild your custom image.

| Language Stack | Example recommended base image tags |
|----------------|----------------|
| .NET 11 and later (isolated worker model) | `mcr.microsoft.com/azure-functions/dotnet-isolated:4-dotnet-isolated<DOTNET_VERSION>-chiseled`<br/><br/>(For .NET 11, use `4-dotnet-isolated11.0-chiseled`.) |
| Earlier .NET versions (isolated worker model) | `mcr.microsoft.com/azure-functions/dotnet-isolated:4-dotnet-isolated<DOTNET_VERSION>` or<br/>`mcr.microsoft.com/azure-functions/dotnet-isolated:4-dotnet-isolated<DOTNET_VERSION>-appservice` |
| .NET (legacy in-process model) | `mcr.microsoft.com/azure-functions/dotnet:4-dotnet<DOTNET_VERSION>` or<br/>`mcr.microsoft.com/azure-functions/dotnet:4-dotnet<DOTNET_VERSION>-appservice`<br/><br/>(Support ends for the in-process model on November 10, 2026. [Migrate to the isolated worker model](https://aka.ms/af-dotnet-isolated-migration) as soon as possible.) |
| Java | `mcr.microsoft.com/azure-functions/java:4-java21` or<br/>`mcr.microsoft.com/azure-functions/java:4-java21-appservice`<br/><br/>(These examples target Java 21. Select the appropriate image for the Java version you need.) |
| Node.js (JavaScript or TypeScript) | `mcr.microsoft.com/azure-functions/node:4-node22` or<br/>`mcr.microsoft.com/azure-functions/node:4-node22-appservice`<br/><br/>(These examples target Node.js 22. Select the appropriate image for the Node.js version you need.) |
| PowerShell | `mcr.microsoft.com/azure-functions/powershell:4-powershell7.6` or<br/>`mcr.microsoft.com/azure-functions/powershell:4-powershell7.6-appservice`<br/><br/>(These examples target PowerShell 7.6. Select the appropriate image for the PowerShell version you need.) |
| Python | `mcr.microsoft.com/azure-functions/python:4-python3.12` or<br/>`mcr.microsoft.com/azure-functions/python:4-python3.12-appservice`<br/><br/>(These examples target Python 3.12. Select the appropriate image for the Python version you need.) |
| Custom handlers / other | `mcr.microsoft.com/azure-functions/base:4` or<br/>`mcr.microsoft.com/azure-functions/base:4-appservice` |

For .NET images, replace `<DOTNET_VERSION>` with the runtime version that matches your project's target framework and has a published tag in the [Azure Functions base image repos](https://mcr.microsoft.com/catalog?search=functions). Choose a version supported by your [programming model and hosting environment](dotnet-isolated-process-guide.md#supported-versions).

Starting with .NET 11, new runtime versions are published only as chiseled images, with tags ending in `-chiseled`. For .NET 11, use `mcr.microsoft.com/azure-functions/dotnet-isolated:4-dotnet-isolated11.0-chiseled` in your Dockerfile. The tags `4-dotnet-isolated11.0` and `4-dotnet-isolated11.0-appservice` aren't published.

Where available, base images ending in `-appservice` enable SSH and remote debugging from the platform. Unless you need these capabilities, use the base images without the `-appservice` suffix. Chiseled base images don't include a shell or SSH server.

> [!IMPORTANT]
> It isn't sufficient to just have one of the preceding tags in your Dockerfile. You need to regularly pull the latest image from that tag so that your custom image can be rebuilt to include the latest updates. If you don't pull the latest image and rebuild, your app continues to run on the old base image.

When you create or deploy your own containerized app by using a custom image, you're responsible for making sure that your custom image stays up-to-date with the released base images. In addition to new features and improvements, these base image updates can also include security updates that are critical for your app. To ensure your app is protected, make sure you're staying up to date. Regularly pull the latest version of the base image, rebuild your custom container image, and redeploy your app to use it.

In some cases, Microsoft is required to make platform-level changes that could mean that an app in a custom container using an old base image might stop working properly. For such major changes, Microsoft rolls out updated images well in advance so that apps that take regular updates aren't negatively impacted. To avoid potential problems with your apps running in custom containers, make sure you don't fall too far behind the latest minor version released. During a support case, if Microsoft determines that your app is experiencing problems because it's on an older or unsupported version, Microsoft requests that you update your container to the latest base image version before continuing with support.

## Getting started

 Use these links to get started working with Azure Functions in Linux containers:

| I want to... | See article: |
| --- | --- |
| Deploy functions to Azure Container Apps (recommended) | [Create your first containerized functions on Azure Container Apps](../container-apps/functions-usage.md) |
| Create my first containerized functions locally | [Create a function app in a local Linux container](functions-create-container-registry.md) |
| Deploy containerized functions to a Premium or Dedicated plan | [Create your first containerized Azure Functions](functions-deploy-container.md) |

## Related articles

+ [Working with containers and Azure Functions](functions-how-to-custom-container.md)


[Azure Container Apps v2]: ../container-apps/functions-overview.md
[Azure Container Apps]: functions-container-apps-hosting.md
[Kubernetes]: functions-kubernetes-keda.md
[Azure Functions]: functions-how-to-custom-container.md?pivots=azure-functions#azure-portal-create-using-containers
