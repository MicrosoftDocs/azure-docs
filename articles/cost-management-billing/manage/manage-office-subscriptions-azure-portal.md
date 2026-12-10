---
title: Manage Microsoft 365 subscriptions in the Azure portal
titleSuffix: Azure Cost Management + Billing
description: View subscription details, change license quantities, and manage cancellation and renewal in the Azure portal.
author: mijeffer
ms.author: mijeffer
ms.service: cost-management-billing
ms.subservice: billing
ms.topic: how-to
ms.date: 12/09/2026
ai-usage: ai-assisted
---

# Manage Microsoft 365 subscriptions in the Azure portal

You can manage supported term-based subscriptions, such as Microsoft 365 products, directly in the Azure portal when the products were purchased using cloud subscriptions. These products appear as resources within their cloud subscriptions. You can view subscription details, change license quantities, schedule changes, cancel eligible subscriptions, or turn off auto-renew to let a subscription expire.

Start from **Cost Management + Billing**, where **All billing subscriptions** lists both usage-based and term-based subscriptions, or open the product from its cloud subscription's **Resources** page. For supported products purchased using cloud subscriptions, selecting **Manage** or **Cancel** in the billing experience opens the product's resource management experience in the Azure portal.

> [!NOTE]
> This Azure management experience is limited to products purchased using cloud subscriptions. Products not purchased using cloud subscriptions continue to direct you to the Microsoft 365 admin center for management. Appearing in **All billing subscriptions** doesn't by itself mean that a product supports management in Azure.

## Prerequisites

- Sign in to the [Azure portal](https://portal.azure.com) with an account that has permission to manage the product. See the permissions table in the next section.
- Identify the subscription you want to change. Your organization can have multiple subscriptions for the same product.
- Review the current license quantity, term end date, auto-renew setting, cancellation eligibility, and scheduled actions before making changes.
- Before reducing licenses, review assignments and remove licenses from users as needed.

The following roles provide Azure resource management or Commerce product subscription management permissions. Whether Commerce billing roles independently authorize every operation in this Azure experience is pending validation.

| Authorization path | Roles that enable management | Documentation |
| --- | --- | --- |
| Azure Resource Manager (ARM) | **Owner** or **Contributor**, or another role that grants the required resource management permissions at a scope that includes the product resource. | [Azure built-in roles: Owner and Contributor](https://learn.microsoft.com/azure/role-based-access-control/built-in-roles/privileged) |
| Commerce billing | A role that permits management of the product subscription, such as **Billing account owner** or **Billing account contributor** on the associated billing account. | [Billing roles for Microsoft Customer Agreements](https://learn.microsoft.com/azure/cost-management-billing/manage/understand-mca-roles#manage-products-for-billing-account) |

Azure resource roles and Commerce billing roles are separate role systems. These permissions apply to managing the product subscription; they don't imply permission to assign user licenses or administer the product's services.

This article covers management of the purchased product subscription. Continue to use the appropriate Microsoft 365 or product administration tools to assign licenses to users and manage service settings.

## Determine whether your product was purchased using a cloud subscription

Use either of the following methods to find the management experience for your product.

### Check the cloud subscription's resources

1. In the Azure portal, search for and select **Subscriptions**. You see any cloud subscriptions you have access to.
1. Select a cloud subscription, then select **Resources** in its menu.
1. Find your product as a resource of type **Microsoft SaaS**.
1. Select the resource to open the new Azure management experience. Check **Plan / SKU** and **Provisioning tenant** to confirm that it's the product you want to manage.

### Check from All billing subscriptions

1. Open **Cost Management + Billing** and select your billing account.
1. Under **Products + services**, select **All billing subscriptions**.
1. Select your product subscription, then select **Manage**.
1. Check what opens. For a supported product purchased using a cloud subscription, the Azure resource management experience opens. For a product not purchased using a cloud subscription, a pane opens with a link to the **Microsoft 365 admin center**. Follow that link to manage the product there.

If you don't find a resource in a cloud subscription, it doesn't by itself establish how you purchased the product. Check that you can access the relevant cloud subscription, or use **Manage** from **All billing subscriptions** to find the appropriate experience.

## Understand product subscriptions and cloud subscriptions

A term-based product subscription is a purchase of a product for a defined commitment period. It has its own license quantity, billing frequency, renewal setting, and cancellation rules.

A cloud subscription is the Azure management container for product and service resources. The cloud subscription itself has no charge. The products and services within it can incur charges.

For supported term-based products purchased using a cloud subscription, the product subscription appears as a resource in that cloud subscription's **Resources** list. Select the resource to manage the product's licenses, term, renewal, and eligible cancellation actions.

Managing a Microsoft 365 product resource isn't the same as canceling its containing cloud subscription. Don't cancel a cloud subscription as a substitute for managing an individual product.

For more information, see [What is a cloud subscription?](https://learn.microsoft.com/azure/cost-management-billing/manage/cloud-subscription) It includes frequently asked questions about access, management, and cancellation.

## Open your product subscription

### Open from Cost Management + Billing

1. Sign in to the [Azure portal](https://portal.azure.com).
1. Search for and select **Cost Management + Billing**.
1. Select the billing account that contains your product subscription.
1. Under **Products + services**, select **All billing subscriptions**.
1. Find and select your subscription. Use the billing profile, invoice section, status, or text filters to narrow the list.
1. For a supported product purchased using a cloud subscription, select **Manage** to open the product's resource management page in the Azure portal. Selecting **Cancel** also takes you to the Azure management experience. For products not purchased using cloud subscriptions, follow the link to the Microsoft 365 admin center instead.

Opening the management experience doesn't itself cancel the subscription. Review the subscription and complete the applicable action.

### Find term-based products under a cloud subscription

1. In the Azure portal, search for and select **Subscriptions**.
1. Select the cloud subscription that contains your purchased product.
1. In the subscription menu, select **Resources**. This list can contain both term-based product resources and other Azure resources.
1. Find and select the resource for your term-based product. Its resource type is **Microsoft SaaS**.
1. On the resource's **Overview** page, confirm the **Plan / SKU**, **Provisioning tenant**, and subscription details to make sure you selected the correct product.
1. Use the resource's management actions to change license quantity, schedule a change, manage auto-renew, or cancel when eligible.

The resource name can differ from the product's plan name. Use **Plan / SKU** and the subscription details to identify the purchase rather than relying only on the resource name.

## Review subscription details

The billing list and resource management page provide information to help you identify the purchase and understand its current settings.

| Information | What to review |
| --- | --- |
| Name and product type | Identify the subscription and distinguish it from other purchases of the same product. |
| Plan / SKU | Identify the purchased product plan or stock-keeping unit. |
| Resource ID | Identify the product resource within its cloud subscription and resource group. |
| Provisioning tenant | Identify the Microsoft Entra tenant where the product is provisioned. |
| Quantity | Review the current number of purchased licenses. |
| Billing details | Review billing frequency and the available billing profile, invoice section, and invoice information. |
| Status | Check the subscription's current state before making a change. |
| Cancellation eligibility | Check whether cancellation is allowed and review the displayed cancellation deadline or explanation. |
| Term and renewal | Review the term start, term end, term duration, and auto-renew setting. |
| Scheduled actions | Review pending changes, including their timing, operation, and details. |

The subscription term is your commitment period. Billing frequency describes how payments are distributed during that term.

For example, an annual subscription billed monthly still has an annual commitment. A monthly charge doesn't start a new annual term or automatically create a new cancellation opportunity.

Turning off auto-renew stops the next renewal. It doesn't remove charges owed for the current term.

## Change the license quantity

You can request a license quantity change immediately or schedule it for later. The available timing options are subject to the subscription's rules.

| Timing | Intended use | What to check |
| --- | --- | --- |
| **Immediately** | Change the quantity without waiting for a future boundary. | Whether the requested increase or reduction is currently permitted. |
| **At next term boundary** | Change the quantity when the subscription renews. | The displayed boundary date, auto-renew setting, and desired quantity for the next term. |
| **At next charge** | Apply the change at the next billing charge. | The effective date and whether that change is permitted at that point in the term. |
| **On a specific date** | Schedule a change for a chosen date, up to one term ahead. | The **Effective date** and eligibility of the requested change. |

Scheduling a change doesn't bypass license-reduction restrictions or cancellation windows. In particular, the next charge date isn't necessarily the next term boundary.

### Request an immediate quantity change

1. Open the product's resource management page.
1. Review the current **Quantity**, term details, and existing **Scheduled actions**.
1. Use **Change** to request a quantity change.
1. Specify the desired license quantity.
1. Review the effective date and any displayed billing information before confirming.
1. After submitting, verify the current quantity.

### Schedule a quantity change

1. On the resource's **Overview** page, select **Schedule a change**.
1. In the **Schedule a change** pane, set **Change type** to **Quantity**.
1. Under **When**, select **On a specific date**, **At next term boundary**, or **At next charge**.
1. If you select **On a specific date**, enter the required **Effective date**. You can choose a date up to one term ahead. The other timing options don't require an entered effective date.
1. Enter the desired quantity in **New quantity**.
1. Review the change, then select **Schedule change**.
1. Verify that the change appears under **Scheduled actions**.

### Apply the license-change rules for your purchase

Microsoft 365 documents the following rules for subscriptions with a Microsoft Customer Agreement billing account:

- You can buy additional licenses at any time, subject to product limits and purchase-channel restrictions.
- You can reduce licenses within seven days after purchase or renewal.
- If you buy more licenses during a billing period, you have seven days to reduce those added licenses.
- Outside the applicable reduction window, a lower quantity generally takes effect at renewal rather than immediately.
- Before reducing purchased quantity, unassign user licenses as needed. Buying licenses and assigning licenses to users are separate tasks.

The Microsoft 365 admin center documentation also describes recurring-billing restrictions: removing licenses requires recurring billing to be on, and renewal-time additions aren't offered when recurring billing is off. Check the options available for your Azure-managed subscription rather than assuming every timing option applies.

For the source rules and purchase-channel guidance, see [Buy or remove licenses for a Microsoft business subscription](https://learn.microsoft.com/microsoft-365/commerce/licenses/buy-licenses).

Billing adjustments depend on the purchase agreement and effective date. Review the displayed billing information and subsequent invoice; don't assume all purchases have the same refund or invoice timing.

## Review or cancel a scheduled action

Use **Scheduled actions** to check changes that haven't taken effect.

1. Open the product's resource management page.
1. Find the pending action under **Scheduled actions**.
1. Review its timing, operation, and details.
1. To withdraw a pending action, select **Cancel** on that action. The action is canceled without a confirmation step.
1. Verify that the action is no longer listed.

Canceling a scheduled action isn't the same as canceling the product subscription. Use the subscription-level cancellation action when you intend to end the subscription.

## Cancel a subscription during an eligible window

Cancellation eligibility depends on the product, agreement, purchase channel, and time since purchase or renewal.

For eligible Microsoft 365 purchases with a Microsoft Customer Agreement, Microsoft documents a cancellation window of seven days after the subscription starts or renews. Eligible cancellations can receive a prorated credit or refund.

This cancellation window isn't a universal entitlement for every purchase. The Microsoft 365 documentation identifies exceptions, including Microsoft-seller-led proposal orders that require contacting the seller.

1. Open the product's resource management page.
1. Under **Status & health**, review the cancellation eligibility information.
1. If cancellation is available, select **Cancel** on the subscription toolbar.
1. Review the effective date and any displayed billing and service-impact information.
1. Confirm the cancellation, then verify the resulting status.

If the cancellation window has closed, turn off auto-renew to prevent renewal at the end of the current term.

> [!IMPORTANT]
> Before cancellation takes effect, arrange to preserve required data and plan for affected users to lose access. Data retention and deletion depend on the product and subscription lifecycle.

For Microsoft 365 cancellation rules, purchase-channel exceptions, and data-protection guidance, see [Cancel your Microsoft business subscription](https://learn.microsoft.com/microsoft-365/commerce/subscriptions/cancel-your-subscription).

That article explicitly excludes the Power BI service. Don't apply its cancellation window or refund rules to Power BI without confirming the rules for the specific offer.

## Turn off auto-renew to expire at the end of the term

Turn off auto-renew when you want to stop the subscription from renewing, rather than cancel it immediately.

1. Open the product's resource management page.
1. Under **Term & renewal**, review **Term end** and **Auto-renew**.
1. Next to **Auto-renew**, select **Turn off**.
1. Review the effect on renewal and pending changes, then confirm.
1. Verify that auto-renew is off and note the term end date.

The subscription remains active for the remainder of its current term. Charges owed for that term still apply. For example, an annual commitment billed monthly continues to incur monthly charges through the current term.

Microsoft 365 documentation calls this setting *recurring billing*. It states that turning recurring billing off cancels existing scheduled changes.

For background, see [Manage recurring billing in the Microsoft 365 admin center](https://learn.microsoft.com/microsoft-365/commerce/subscriptions/renew-your-subscription).

## Schedule renewal or end-of-term cancellation

The **Schedule a change** pane also provides **Auto-renew** and **Cancel subscription** change types. These use **At next term boundary**, rather than a specific date or the next charge.

### Schedule an auto-renew change

1. On the resource's **Overview** page, select **Schedule a change**.
1. Set **Change type** to **Auto-renew**.
1. Review **When**, which shows **At next term boundary**, and **Current auto-renew**.
1. Under **Auto-renew setting**, select **On**, **Off**, or **Renew once, then stop**.
1. Review the notice that auto-renew changes take effect at the start of the next term.
1. Select **Schedule change**, then review the entry under **Scheduled actions**.

   This procedure schedules a future auto-renew setting change. To prevent the current term from renewing, use **Turn off** under **Term & renewal**, or schedule end-of-term cancellation as described in the next section.

### Schedule cancellation at the end of the current term

1. On the resource's **Overview** page, select **Schedule a change**.
1. Set **Change type** to **Cancel subscription**.
1. Review **When**, which shows **At next term boundary**, and the **Cancellation effective** date.
1. Select the acknowledgment that the subscription will not renew and will end at the current term end.
1. Select **Schedule change**, then review the entry under **Scheduled actions**.

   The subscription stops renewing and ends at the close of its current term. This action isn't immediate cancellation. To cancel immediately, use **Cancel** on the **Overview** toolbar, subject to the applicable cancellation window.

## Choose the right management action

| Your goal | Action |
| --- | --- |
| Increase or reduce purchased licenses now | Request an immediate quantity change, subject to eligibility. |
| Use a different quantity next term | Schedule a quantity change for the next term boundary. |
| Plan a quantity change for another supported time | Use an eligible next-charge or specific-date option. |
| Withdraw a pending change | Cancel the individual scheduled action. |
| End the subscription during an eligible cancellation window | Cancel the product subscription. |
| Keep the current term but prevent renewal | Turn off auto-renew. |
| Schedule the subscription to end at the current term end | In **Schedule a change**, select **Cancel subscription** and acknowledge the end-of-term cancellation. |
| Schedule a future renewal setting | In **Schedule a change**, select **Auto-renew**, then **On**, **Off**, or **Renew once, then stop**. |
| Assign purchased licenses to individual users | Use Microsoft 365 or the appropriate product administration tools. |

## Related content

- [Cloud subscription overview and frequently asked questions](https://learn.microsoft.com/azure/cost-management-billing/manage/cloud-subscription)
- [Buy or remove licenses for a Microsoft business subscription](https://learn.microsoft.com/microsoft-365/commerce/licenses/buy-licenses)
- [Cancel your Microsoft business subscription](https://learn.microsoft.com/microsoft-365/commerce/subscriptions/cancel-your-subscription)
- [Manage recurring billing in the Microsoft 365 admin center](https://learn.microsoft.com/microsoft-365/commerce/subscriptions/renew-your-subscription)