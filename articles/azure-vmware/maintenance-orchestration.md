---
title: Plan maintenance for Azure VMware Solution
description: Learn how to schedule & plan maintenance for Azure VMware Solution.
author: jobingeorge-microsoft
ms.author: jobingeorge
ms.topic: how-to
ms.service: azure-vmware
ms.date: 03/17/2026
ms.custom: engagement-fy24
# Customer intent: As a cloud administrator, I want to schedule & reschedule planned maintenance for my Azure VMware Solution, so that I can manage my resources effectively and minimize downtime during critical business periods.
---

# Plan maintenance for Azure VMware Solution

In this article, you learn how to use the maintenance orchestration feature to schedule or reschedule planned maintenance directly from the Azure portal. For more information, see [Host maintenance and lifecycle management](architecture-private-clouds.md).

## Prerequisites

Before scheduling or rescheduling maintenance, ensure you have the following setup:

- An Azure VMware Solution private cloud in place.
- Contributor Level access is required to view and edit the information on Maintenance on the left navigation.

## Schedule maintenance

To schedule maintenance, follow these steps:

1.	Access the Maintenance pane by clicking the Schedule link in the banner. You see a list of upcoming maintenance events.

    :::image type="content" source="media/maintenance-orchestration/schedule-maintenance.png" alt-text="Screenshot showing the Maintenance pane with upcoming maintenance events and the Schedule button highlighted." lightbox="media/maintenance-orchestration/schedule-maintenance.png":::

2. Hover over the info icon near the **Schedule** button to view the scheduling deadline for each maintenance event.
    
3. Select **Schedule**, input your preferred date and time, and confirm the selection.

>[!Note] 
> If maintenance is not scheduled before the deadline, the system will automatically assign a maintenance window based on availability.

## Check maintenance readiness

Before scheduling, verify the Maintenance Ready status for the event:
- If the status is No, there could be configuration issues blocking maintenance.
- To view detailed information with an action plan to address the issues, select the provided hyperlink.

Addressing readiness issues ensures a smooth maintenance process and prevents automatic cancellations.

## Reschedule maintenance

If the assigned maintenance slot isn't suitable, you can reschedule the event using the following steps:
1. Navigate to **Operations** in the left menu and select **Maintenance**.
1. Under the **Upcoming Maintenance** tab, select the **Reschedule** option next to the event.
1. Input your revised date and time, then confirm by clicking **Reschedule**.
Once rescheduled, the system updates the schedule with the new date, visible in the portal.

> [!Note]
> Users cannot reschedule maintenance after the upgrade deadline, on freeze days, or for tasks addressing critical security vulnerabilities.

## Multi-activity maintenance
Multi-activity maintenance provides a simpler and more transparent experience for planned maintenance in Azure VMware Solution by grouping multiple related maintenance activities under a single maintenance schedule. You can see the activities included in the maintenance event without tracking each activity as a separate schedule. This approach provides a consolidated view of the planned work and makes it easier to understand and plan for maintenance that affects your environment.

:::image type="content" source="media/maintenance-orchestration/multiple-activity-maintenance.png" alt-text="Screenshot showing multiple activities consolidated together for a simpler and transparent experience." lightbox="media/maintenance-orchestration/multiple-activity-maintenance.png":::

## Create alerts for planned maintenance and advisories
Create email, phone, and ITSM alerts for upcoming planned maintenance operations and health advisories. Keep individuals and teams informed about maintenance on AVS and any action required from their side. To create an alert:
1. Sign in to the Azure portal and navigate to your AVS private cloud.
1. Select **Maintenance** under **Operations**.

    :::image type="content" source="media/maintenance-orchestration/configure-alerts.png" alt-text="Screenshot showing navigation for creating alerts for planned maintenance." lightbox="media/maintenance-orchestration/configure-alerts.png":::

1. Select **Configure service health alerts**.
1. Select **Planned maintenance** on the left navigation menu to show the list of all planned maintenance operations.
1. Select **Create service health alert** and then provide the email ID or action group to send the notifications on a particular channel or email.
1. Ensure you choose **Azure VMware Solution** in the **Services** drop-down and **Planned maintenance** in the **Event types**. Choose **Health advisories** to get notified about action required to unblock maintenance operations.
1. Select **Create** to create the alert.

:::image type="content" source="media/maintenance-orchestration/alerts.png" alt-text="Screenshot showing configuring alerts for planned maintenance." lightbox="media/maintenance-orchestration/alerts.png":::


## Errors and restrictions
The following system error or warning messages appear while trying to reschedule maintenance tasks:
- Each maintenance event has an internal deadline. You can schedule/reschedule maintenance only before the maintenance deadline. Dates beyond the deadline appear greyed out on the portal. To reschedule past this point, raise a support ticket. 
- Critical maintenance or fixes for critical security vulnerabilities can cause the reschedule option to be disabled.
- You can reschedule maintenance up to 24 hours before the start of the maintenance.
- This feature is enabled only for specific maintenance activities. As a result, not all Azure VMware Solution maintenance tasks appear in this section or provide the option to reschedule.
