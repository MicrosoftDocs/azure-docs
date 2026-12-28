---
title: Create an application assessment
description: Learn how to create an application assessment using Azure Catalyst.
author: ankitsurkar06
ms.author: ankitsurkar
ms.service: azure-migrate
ms.topic: concept-article
ms.reviewer: v-gajeronika
ms.date: 12/24/2026
ai-usage: ai-assisted
ms.update-cycle: 1825-days
# Customer intent: As a cloud architect, I want to create an application assessment using Azure Catalyst, so that I can evaluate migration strategies, identify optimal targets, and understand the cost and readiness of my application workloads for the cloud transition.
---

# Create an application assessment

This article shows you how to create an application assessment to migrate or modernize your application workloads using Azure Catalyst. Creating an application assessment for your application provides you with multiple migration strategies that you can use to migrate your workloads identify the recommended as well as alternative targets and key insights such as **readiness**, **target right-sizing**, and **cost** to host and run these workloads on Azure month over month.  

You can include applications, individual workloads, or both in the assessment scope. When you select applications, you get an application view and their constituent workloads. When you select only individual workloads, you get a workload-only assessment without an application view.

Web apps included in an application assessment support performance-based sizing when performance data is available. See [Target right-sizing for web apps](create-web-app-assessment.md#target-right-sizing-for-web-apps).

In this article, you’ll learn how to:  

- Set up your Azure Catalyst environment to assess applications.

- Choose the applications, individual workloads, or both to include in the assessment.

- Customize general and advanced assessment configurations to provide your preferences while creating an assessment for each constituent workload.  

## Prerequisites 

- You discovered the inventory of all the workloads and applications you intend to assess. 

- If you plan to include applications, ensure you have [defined the applications](define-manage-applications.md#add-applications) and verified their constituent workloads.

- You resolved any data collection issues that your workloads are flagged for. 

Learn about the assessment prerequisites and how to implement them.

## Create an application assessment 

1. There are multiple ways you can start with the creation of an application/cross-workload assessment: 
    1. If you're on the **Overview** page, you can start by selecting the **Create assessment** button on the **Assessments** card.

       :::image type="content" source="./media/create-application-assessment/create-assessment.png" alt-text="The screenshot that shows where the user can start to create an application assessment." lightbox="./media/create-application-assessment/create-assessment.png":::
    
    1.	On the Azure Catalyst project overview page, under **Plan** > **Assessments** > **Create assessment**.

2. Enter a name for the assessment.

3. Add applications, individual workloads, or both to the assessment scope:

    - To include applications, select **Add applications**. Select the applications you want to assess and add them to the assessment scope.
    - To include individual workloads, select **Add workloads**. Select the workloads you want to assess and add them to the assessment scope.

4. Review the selected applications, their constituent workloads, and any individually selected workloads.

5. Select **Next**.

6. On the **General** tab, modify assessment properties that apply across all Azure targets. [Learn more](assessment-properties.md) about general settings.
    :::image type="content" source="./media/create-application-assessment/general-settings.png" alt-text="The screenshot that shows how to update general settings for an application assessment." lightbox="./media/create-application-assessment/general-settings.png":::
7. Select **Next** to move to the **Advanced** tab. Customize workload-specific properties for different types of workloads added to the scope. Select **Edit defaults** for the workload type to update advanced assessment properties of the selected workloads. [Learn more](assessment-properties.md) about customizing assessments.

    :::image type="content" source="./media/create-application-assessment/advanced-settings.png" alt-text="The screenshot that shows how to update advanced settings for an application assessment." lightbox="./media/create-application-assessment/advanced-settings.png":::
8. Review and create the assessment.
