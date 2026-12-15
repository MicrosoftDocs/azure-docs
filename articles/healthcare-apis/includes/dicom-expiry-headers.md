---
title: DICOM expiry headers
description: Reusable DICOM expiry header definitions.
author: EXPEkesheth
ms.service: azure-health-data-services
ms.subservice: dicom-service
ms.topic: include
ms.date: 12/02/2026
ms.author: kesheth
---

| Header | Accepted values | Description | Required |
| --- | --- | --- | --- |
| `msdicom-expiry-time-milliseconds` | A finite duration greater than 0 milliseconds | The duration after which the resource becomes eligible for deletion. The resulting expiry time must not be later than `9999-12-31 23:59:59 UTC`. | Yes, to set expiry |
