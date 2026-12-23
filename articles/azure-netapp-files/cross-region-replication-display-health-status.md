---
title: Display health status of Azure NetApp Files replication relationship
description: Describes how to view replication status on the source volume or the destination volume of Azure NetApp Files.
services: azure-netapp-files
author: b-hchen
ms.service: azure-netapp-files
ms.topic: how-to
ms.date: 03/03/2026
ms.author: anfdocs
# Customer intent: As a cloud administrator, I want to monitor the health status of replication relationships in Azure NetApp Files, so that I can ensure data integrity and continuity during cross-region replication processes.
---
# Display health and monitor status of replication relationship in Azure NetApp Files

You can view replication status on the source volume or the destination volume. You can also set alert rules in Azure Monitor to help you monitor the replication status.

## Display replication status

1. From either the source volume or the destination volume, select **Replication** under Storage Service for either volume.

    The following information about replication status and health is displayed:  
    * **End point type** – Identifies whether the volume is the source or destination of replication.
    * **Health** – Displays the health status of the replication relationship.
    * **Mirror state** – Shows one of the following values:
        * *Uninitialized*:  
            This is the initial and default state when a peering relationship is created. The state remains uninitialized until the initialization completes successfully.
        * *Mirrored*:   
            The destination volume has been initialized and is ready to receive mirroring updates.
        * *Broken*:   
            This is the state after you break the peering relationship. The destination volume is `‘RW’` and snapshots are present.
    * **Relationship status** – Shows one of the following values: 
        * *Idle*:  
            No transfer operation is in progress and future transfers aren't disabled.
        * *Transferring*:  
            A transfer operation is in progress and future transfers aren't disabled.
    * **Replication schedule** – Shows how frequently incremental mirroring updates will be performed when the initialization (baseline copy) is complete.

    * **Total progress** – Shows the total number of cumulative bytes transferred over the lifetime of the relationship. This amount is the actual bytes transferred, and it might differ from the logical space that the source and destination volumes report.  

    ![Replication health status](./media/cross-region-replication-display-health-status/cross-region-replication-health-status.png)

> [!NOTE] 
> The replication relationship shows health status as *unhealthy* if previous replication jobs aren't complete when a scheduled update starts. This status results from the previously replication update still being in progress. If this status happens, the relationship status shows transferring and health status shows unhealthy, indicating that there wasn't enough time to replicate all changes before the next scheduled updates started. Consider increasing the replication interval if this status happens frequently.

>[!NOTE]
>When you break the peering relationship, the health status displays as healthy. This is expected. To confirm the broken peering relationship, check that the Mirror state displays broken, and the Relationship status is idle. 

## Set alert rules to monitor replication

Create [alert rules in Azure Monitor](/azure/azure-monitor/alerts/alerts-overview) to help you monitor the status of cross-region replication:

1. In Azure Monitor, select **Alerts**.
2. From the **Alerts** window, select the **Create** dropdown then **Alert rule**.
3. From the **Scope** tab of the **Create an Alert Rule** page, choose **Select scope**. The **Select a Resource** page appears.
4. From the **Browse** tab, enter "Volumes" in the **Search to filter items...** field.
5. Select the target volume you'd like to monitor and select **Apply**.
6. From the **Condition** tab, use the **Signal name** dropdown to select **See all signals**. Identify the **Volume replication lag time** signal then select **Apply**.
7. Confirm **Greater than** is selected for the **Operator** field.
8. For the **Threshold** value field, enter the number of seconds equal to your replication schedule plus 20%. For example:
    * If your replication schedule is 10 minutes, enter 720 (10 minutes * 60 seconds * 1.2). 
    * If your replication schedule is hourly, enter 4,320 (60 minutes * 60 seconds * 1.2). 
    * If your replication schedule is daily, enter 103,680 (24 hours * 60 minutes * 60 seconds * 1.2).
9.	Select **Review + create**. The alert rule is ready for use.

:::image type="content" source="./media/cross-region-replication-display-health-status/alert-config-signal-logic.png" alt-text="Screenshot of the Azure interface that shows the configure signal logic step with a backdrop of the Create alert rule page." lightbox="./media/cross-region-replication-display-health-status/alert-config-signal-logic.png":::

## Next steps

* [Cross-region replication](replication.md)
* [Manage disaster recovery](cross-region-replication-manage-disaster-recovery.md)
* [Resize a cross-region replication destination volume](azure-netapp-files-resize-capacity-pools-or-volumes.md#resize-a-replication-destination-volume)
* [Volume replication metrics](azure-netapp-files-metrics.md#replication)
* [Delete volume replications or volumes](cross-region-replication-delete.md)
* [Troubleshoot cross-region replication](troubleshoot-cross-region-replication.md)
