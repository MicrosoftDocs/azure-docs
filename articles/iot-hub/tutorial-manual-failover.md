---
title: Tutorial - Manually failover an Azure IoT hub
description: Learn how to perform a manual failover of your IoT hub to a different region and then return it to the original region.
author: dimatx
manager: lizross
ms.service: azure-iot-hub
services: iot-hub
ms.topic: tutorial
ms.date: 11/17/2022
ms.author: dimatokar
ms.custom:
  - [mvc,mqtt]
  - build-2025
#Customer intent: As an IT Pro, I want to be able to perform a manual failover of my IoT hub to a different region, and then return it to the original region.
---

# Tutorial: Perform manual failover for an IoT hub

Manual failover is a feature of the IoT Hub service that allows customers to [failover](https://en.wikipedia.org/wiki/Failover) their hub's operations from a primary region to the corresponding [Azure geo-paired region](/azure/reliability/cross-region-replication-azure). The manual failover feature is offered to customers at no additional cost for IoT hubs created after May 18, 2017.

> [!NOTE]
> Manual failover can be done in the event of a regional disaster or an extended service outage. You can also perform a planned failover to test your disaster recovery capabilities, although we recommend using a test IoT hub rather than one running in production. 

In this tutorial, you perform the following tasks:

> [!div class="checklist"]
>
> * Using the Azure portal, create an IoT hub.
> * Perform a failover.
> * See the hub running in the secondary location.
> * Perform a failback to return the IoT hub's operations to the primary location. 
> * Confirm the hub is running correctly in the right location.

For more information about manual failover and Microsoft-initiated failover with IoT Hub, see [Reliability in Azure IoT Hub](/azure/reliability/reliability-iot-hub).

## Prerequisites

* An Azure subscription. If you don't have an Azure subscription, create a [free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn) before you begin.

## Create an IoT hub

[!INCLUDE [iot-hub-include-create-hub](../../includes/iot-hub-include-create-hub.md)]

## Perform a manual failover

> [!NOTE]
> You can perform up to four successful customer-initiated operations—two failovers and two failbacks—for an IoT hub in a rolling 24-hour window. Operations are counted when they complete successfully, not when they are initiated.
>
> The limit doesn't reset at midnight UTC. Each successful operation stops counting toward the limit 24 hours after it completes. You must also wait at least one hour after an operation completes successfully before initiating another failover or failback.

1. Navigate to your IoT hub in the Azure portal.

1. Under **Hub settings** on the navigation menu, select **Failover**.

   :::image type="content" source="./media/tutorial-manual-failover/trigger-failover-01.png" alt-text="Screenshot showing IoT Hub properties pane.":::

1. On the **Failover** pane, you see the **Current location** and the **Failover location** listed for your IoT hub. The current location always indicates the location in which the hub is currently active. The failover location is the standard [Azure geo-paired region](/azure/reliability/cross-region-replication-azure) that is paired to the current location. You cannot change the location values.

1. At the top of the **Failover** pane, select **Start failover**.

   :::image type="content" source="./media/tutorial-manual-failover/trigger-failover-02.png" alt-text="Screenshot showing Manual Failover pane.":::

1. In the confirmation pane, fill in the name of your IoT hub to confirm it's the one you want to failover. Then, to initiate the failover, select **Failover**.

   :::image type="content" source="./media/tutorial-manual-failover/trigger-failover-03-confirm.png" alt-text="Screenshot showing Manual Failover confirmation pane.":::

   The amount of time it takes to perform the manual failover is proportional to the number of devices that are registered for your hub. For example, if you have 100,000 devices, it might take 15 minutes, but if you have five million devices, it might take an hour or longer.

   While the manual failover process is running, a banner appears to tell you a manual failover is in progress.

   If you select **Overview** to view the IoT hub details, you see a banner telling you that the hub is in the middle of a manual failover.

   After it's finished, the current and failover regions on the Manual Failover page are flipped and the hub is active again. In this example, the current location is now `WestCentralUS` and the failover location is now `West US 2`.

   :::image type="content" source="./media/tutorial-manual-failover/trigger-failover-06-finished.png" alt-text="Screenshot showing failover is complete.":::

   The overview page also shows a banner indicating that the failover is complete and the IoT Hub is running in the paired region.

## Perform a failback

After you perform a manual failover, you can switch the hub's operations back to the original primary region. This action is called a *failback*. You must wait at least one hour after the failover completes successfully before requesting a failback. A failback counts toward the limit of four successful customer-initiated operations—two failovers and two failbacks—in a rolling 24-hour window. If either limit prevents your request, IoT Hub returns a throttling message with a UTC timestamp indicating when to retry.

A failback is performed just like a manual failover. These are the steps:

1. To perform a failback, return to the **Failover** pane for your IoT hub.

2. Select **Start failover** at the top of the **Failover** pane.

3. In the confirmation pane, fill in the name of your IoT hub to confirm it's the one you want to failback. To then initiate the failback, select **Failover**.

   :::image type="content" source="./media/tutorial-manual-failover/trigger-failover-03-confirm.png" alt-text="Screenshot showing Manual Failover confirmation pane.":::

   After the failback is complete, your IoT hub again shows the original region as the current location and the paired region as the failover location, as you saw originally.

## Troubleshoot failover throttling

IoT Hub can throttle a manual failover or failback request for either of the following reasons:

| Reason | Example error message | What to do |
| --- | --- | --- |
| The one-hour minimum wait after the last successful operation hasn't elapsed. | `The minimum wait time between failovers has not elapsed. Please retry after '2026-10-14 16:47:18 UTC'.` | Wait until the UTC time specified in the message before retrying. |
| Four successful operations have already been counted in the rolling 24-hour window. | `The maximum number of failovers allowed in the past 24 hours has been reached. Please retry after '2026-10-14 16:47:18 UTC'.` | Wait until the UTC time specified in the message before retrying. Waiting until midnight UTC doesn't reset the limit. |

The timestamps in these examples are illustrative. The service returns a timestamp based on your IoT hub's operation history. Both the rolling-window limit and the one-hour minimum wait must be satisfied before another operation can begin.

## Clean up resources

To remove the resources you've created for this tutorial, delete the resource group. This action deletes all resources contained within the group. In this case, it removes the IoT hub and the resource group itself.

1. Click **Resource Groups**.

2. Locate and select the resource group that contains your IoT hub.

3. If you want to delete the entire group and all the resources in it, select **Delete resource group**. When prompted, enter the name of the resource group and select **Delete** to confirm the action.

   If you only want to delete specific resources from the group, check the boxes next to each resource you want to delete then select **Delete**. When prompted, type **yes** and select **Delete** to confirm the action.

## Next steps

In this tutorial, you learned how to configure and perform a manual failover, and how to initiate a failback.

Advance to the next tutorial to learn how to configure your device from a back-end service.

> [!div class="nextstepaction"]
> [Configure your devices](tutorial-device-twins.md)
