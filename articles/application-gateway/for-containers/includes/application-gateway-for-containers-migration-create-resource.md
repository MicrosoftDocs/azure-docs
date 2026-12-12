---
author: JackStromberg
ms.author: jstrom
ms.service: azure-application-gateway-containers
ms.topic: include
ms.date: 11/24/2026
---

Choose a [deployment strategy](../overview.md#deployment-strategies), and follow its article:

- [Managed by ALB Controller](../quickstart-create-application-gateway-for-containers-managed-by-alb-controller.md): you create an `ApplicationLoadBalancer` resource in the cluster, and ALB Controller creates the Azure resources.
- [Bring your own (BYO) deployment](../quickstart-create-application-gateway-for-containers-byo-deployment.md): you create the Application Gateway for Containers resource, a frontend, and an association in Azure.

Either way, the association subnet needs to reach the pods behind your Ingress resources. Creating it in the cluster's virtual network is the simplest option.

The rest of this article uses these values from that article. Set them in your shell:

```bash
ALB_SUBNET_ID='<resource ID of the subnet delegated to Microsoft.ServiceNetworking/trafficControllers>'
RESOURCE_ID='<BYO only: resource ID of the Application Gateway for Containers resource>'
```

The examples in [Step 4](#step-4-translate-your-ingress-resources-to-gateway-api) assume an `ApplicationLoadBalancer` named `alb` in the `alb-infra` namespace for a managed deployment, or a frontend named `frontend-01` for BYO. Replace them with your names.
