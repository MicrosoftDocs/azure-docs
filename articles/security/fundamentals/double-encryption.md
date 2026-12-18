---
title: Double encryption in Microsoft Azure
description: This article describes how Microsoft Azure supports double encryption for data at rest and data in transit.
services: security
author: diberry

ms.assetid: 9dcb190e-e534-4787-bf82-8ce73bf47dba
ms.service: security
ms.subservice: security-fundamentals
ms.topic: article
ms.date: 12/18/2026
ms.author: diberry
ai-usage: ai-assisted
---
# Double encryption

Double encryption uses two or more independent layers of encryption to protect against compromises of any one layer of encryption. Two layers of encryption mitigate threats that come with encrypting data. For example:

- Data encryption configuration errors.
- Encryption algorithm implementation errors.
- Compromise of a single encryption key.

Azure supports double encryption for data at rest and data in transit.

## Data at rest

Most Azure services that store data encrypt it at rest by default by using one layer of service-level encryption. Some services let you add a second, independent layer of encryption at the infrastructure level. In most services that support it, this second layer is off by default, so you must enable it.

- **Service-level encryption**. The service encrypts data by using platform-managed keys or, where the service supports them, customer-managed keys in Azure Key Vault or Azure Key Vault Managed HSM. For more information, see [Data encryption models](encryption-models.md).
- **Infrastructure encryption**. When you enable it, the infrastructure encrypts the data again by using a separate platform-managed key.

Because the two layers use separate keys, a compromise of one key or one layer on its own doesn't expose the data.

In most services, a customer-managed key applies to the service-level layer rather than adding a layer. Some services, such as [Azure Cosmos DB](/azure/cosmos-db/database-encryption-at-rest), apply customer-managed key encryption as a second layer on top of encryption with service-managed keys. Check each service's documentation. Similarly, envelope encryption, where a key encryption key wraps a data encryption key, protects the keys for a single layer rather than adding a second layer. For more information, see [Envelope encryption with a key hierarchy](encryption-atrest.md#envelope-encryption-with-a-key-hierarchy).

You can also add application-level encryption on top of service-level encryption. For example, use client-side encryption to encrypt data before you upload it to Azure Storage. For more information, see [Client-side encryption for blobs](../../storage/blobs/client-side-encryption.md).

Support and configuration vary by service. For example:

- **Azure Storage**: Enable infrastructure encryption when you create a storage account or encryption scope. You can't enable or disable it afterward. For more information, see [Enable infrastructure encryption for double encryption of data](../../storage/common/infrastructure-encryption-enable.md).
- **Azure managed disks**: Use a disk encryption set configured for double encryption. The service layer uses your customer-managed key, and the infrastructure layer uses a platform-managed key. For more information, see [Enable double encryption at rest for managed disks](/azure/virtual-machines/disks-enable-double-encryption-at-rest-portal).

For most scenarios, a single layer of encryption is sufficient. Use double encryption when your compliance or security requirements call for it.

## Data in transit

Azure supports two layers of encryption for data in transit:

- **Transit encryption by using Transport Layer Security (TLS) to protect data when it travels between cloud services and you**. Most Azure services require TLS 1.2 or later. Use TLS 1.3 where your clients and services support it. TLS provides strong authentication, message privacy, and integrity (enabling detection of message tampering, interception, and forgery), interoperability, algorithm flexibility, and ease of deployment and use.
- **Extra layer of encryption at the infrastructure layer**. Whenever Azure customer traffic moves between datacenters outside physical boundaries that Microsoft or Microsoft representatives don't control, a data-link layer encryption method that uses the [IEEE 802.1AE MAC Security Standards](https://1.ieee802.org/security/802-1ae/) (also known as MACsec) applies from point to point across the underlying network hardware. The packets are encrypted and decrypted on the devices before being sent, preventing physical person-in-the-middle, snooping, or wiretapping attacks. Because this technology is integrated on the network hardware itself, it provides line rate encryption on the network hardware with no measurable link latency increase. This MACsec encryption is on by default for all Azure traffic traveling within a region or between regions, and you don't need to take action to enable it. Traffic between datacenters is encrypted, even when both datacenters are in the same region.

## Next steps

Learn how [Azure uses encryption](encryption-overview.md).
