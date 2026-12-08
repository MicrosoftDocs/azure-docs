---
author: JackStromberg
ms.author: jstrom
ms.service: azure-application-gateway-containers
ms.topic: include
ms.date: 11/24/2026
---

Application Gateway for Containers reads frontend certificates from Kubernetes Secrets in the cluster. It can't reference a certificate in Azure Key Vault directly, and it can't mount certificates with the [Secrets Store CSI driver](/azure/aks/csi-secrets-store-driver). A listener can use an ECDSA and an RSA certificate at the same time.

# [cert-manager](#tab/tls-cert-manager)

If you already use cert-manager, keep it. Enable its Gateway API support and add an issuer whose HTTP-01 solver uses a `gatewayHTTPRoute` that points at your Gateway. See [cert-manager and Let's Encrypt with Gateway API](../how-to-cert-manager-lets-encrypt-gateway-api.md).

> [!TIP]
> An HTTP-01 challenge goes to whichever frontend the hostname resolves to. Until you change DNS, that's your current ingress controller. During validation, copy the current certificate into a Secret next to the Gateway, or use a DNS-01 solver. Switch to HTTP-01 on Application Gateway for Containers after cutover.

# [Azure Key Vault](#tab/tls-key-vault)

To use certificates that you keep in Azure Key Vault, sync them into Kubernetes Secrets with a tool that writes regular Secrets, or move to cert-manager. For validation, you can also import a certificate into a Secret by hand.

---

Plan for certificate rotation. Application Gateway for Containers picks up a renewed certificate when the referenced Secret changes.
