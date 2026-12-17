---
author: ggailey777
ms.service: azure-functions
ms.topic: include
ms.date: 12/16/2026
ms.author: glenga
---

1. In the [Azure portal](https://portal.azure.com), locate your function app and select **Settings** > **Configuration** on the left-hand side.

1. Select the **Function runtime settings** tab and verify that your function app is running on the latest version of the Functions runtime. 

1. Select the **General settings** tab. Set **Node.js Version** to Node.js 26 for Linux apps or Node.js 24 for Windows apps. Node.js 26 isn't supported on Windows. Before you change the version, verify locally that your functions run on that version.

1. When notified about a restart, select **Continue**, and then select **Save**. 
