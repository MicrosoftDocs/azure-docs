---
title: How to manage Azure Backup Immutable vault operations
description: This article explains how to manage Azure Backup Immutable vault operations.
ms.topic: how-to
ms.service: azure-backup
ms.date: 12/17/2026
author: AbhishekMallick-MS
ms.author: v-mallicka
ms.custom: engagement-fy24, ignite-2024
# Customer intent: As a backup administrator, I want to enable and manage immutability for my backup vaults, so that I can protect backup data from loss or unauthorized changes and ensure compliance with data integrity requirements.
---

# Manage Azure Backup Immutable vault operations

This article describes how to manage Azure Backup Immutable vault operations for Recovery Services vault and Backup vault.

[Immutable vault](backup-azure-immutable-vault-concept.md) can help you protect your backup data by blocking any operations that could lead to loss of recovery points. Further, you can lock the Immutable vault setting to enable WORM storage immutability and make it irreversible to prevent any malicious actors from disabling immutability and deleting backups.

> [!NOTE]
> For supported regions, vault types, and workloads, see the [support matrix](backup-azure-immutable-vault-concept.md#support-matrix).

## Enable Immutable vault

You can enable immutability for a vault through its properties.

**Choose a vault**

# [Recovery Services vault](#tab/recovery-services-vault)

To enable Immutable vault for a Recovery Services vault, follow these steps:

1. Go to the **Recovery Services vault** for which you want to enable immutability.

1. On the vault, go to **Properties** > **Immutable vault**, and then select **Settings**.

   :::image type="content" source="./media/backup-azure-immutable-vault/enable-immutable-vault-settings.png" alt-text="Screenshot showing how to open the Immutable vault settings.":::

1. On **Immutable vault**, select the **Enable vault immutability** checkbox to enable immutability for the vault.

   At this point, immutability of the vault is reversible, and it can be disabled, if needed.

1. Choose how you want immutability to apply to recovery points:

   - **Enable based on backup policy**: The immutability duration matches the retention period configured in the backup policy for each protected item.
   - **Enable for specific duration**: Immutability applies for the number of days you specify, irrespective of the overall retention period in the backup policy. After the specified duration passes, recovery points continue to exist as per the policy retention, but they're no longer immutable. For how policy retention changes behave, see [the time-based immutability guidance](backup-azure-immutable-vault-concept.md#immutability-enablement-options).

   Learn more about these [immutability enablement options](backup-azure-immutable-vault-concept.md#immutability-enablement-options).

1. Once you enable immutability, the option to lock the immutability for the vault appears.

   When you enable this lock, it makes the immutability setting for the vault irreversible and uses WORM storage for backups. While this change helps secure the backup data in the vault, make sure you understand the implications before you lock it. You can also test and validate how the current settings of the vault, backup policies, and so on, meet your requirements and lock the immutability setting later. <br><br> If you chose **Enable for specific duration**, locking the setting also locks the configured duration, so ensure the duration meets your compliance needs before you lock it.

1. Select **Apply** to save the changes.

   >[!NOTE]
   >Immutability can't be locked during vault creation. You can enable immutability during vault creation and lock it through the preceding steps in vault properties.

   :::image type="content" source="./media/backup-azure-immutable-vault/backup-azure-enable-immutability.png" alt-text="Screenshot showing how to enable the Immutable vault settings.":::

# [Backup vault](#tab/backup-vault)

To enable Immutable vault for a Backup vault, follow these steps:

1.	Go to the **Backup vault** for which you want to enable immutability.

1. In the vault, go to **Properties** > **Immutable vault**, and then select **Settings**.

   :::image type="content" source="./media/backup-azure-immutable-vault-how-to-manage/enable-immutable-vault-settings-backup-vault.png" alt-text="Screenshot showing how to open the Immutable vault settings for a Backup vault." lightbox="./media/backup-azure-immutable-vault-how-to-manage/enable-immutable-vault-settings-backup-vault.png":::

1. On **Immutable vault**, select the **Enable vault immutability** checkbox to enable immutability for the vault.

   At this point, immutability of the vault is reversible, and it can be disabled, if needed.

1. Choose how you want immutability to apply to recovery points. Both options are available in all Azure regions:

   - **Enable based on backup policy**: The immutability duration matches the retention period configured in the backup policy for each protected item.
   - **Enable for specific duration**: Immutability applies for the number of days you specify, irrespective of the overall retention period in the backup policy. After the specified duration passes, recovery points continue to exist as per the policy retention, but they're no longer immutable. For how policy retention changes behave, see [the time-based immutability guidance](backup-azure-immutable-vault-concept.md#immutability-enablement-options).

   Learn more about these [immutability enablement options](backup-azure-immutable-vault-concept.md#immutability-enablement-options).

1. Once you enable immutability, the option to lock the immutability for the vault appears.

   When you enable this lock, it makes the immutability setting for the vault irreversible. While this lock helps secure the backup data in the vault, ensure you understand the implications before you lock it. You can also test and validate how the current settings of the vault, backup policies, and so on, meet your requirements, and lock the immutability setting later. <br><br> If you chose **Enable for specific duration**, locking the setting also locks the configured duration, so ensure the duration meets your compliance needs before you lock it.

1. Select **Apply** to save the changes.

   :::image type="content" source="./media/backup-azure-immutable-vault/backup-azure-enable-immutability.png" alt-text="Screenshot showing how to enable the Immutable vault settings for a Backup vault.":::

---

## Perform operations on Immutable vault

As per the [Restricted operations](backup-azure-immutable-vault-concept.md#restricted-operations), certain operations are restricted on Immutable vault. However, other operations on the vault or the items it contains remain unaffected.

### Perform restricted operations

[Restricted operations](backup-azure-immutable-vault-concept.md#restricted-operations) depend on the vault type. The following example shows a Recovery Services vault blocking a policy change that would reduce retention below the configured immutability duration. In a Backup vault, you can lower the policy's retention setting while immutability is enabled, but the change affects only newly created recovery points; it doesn't shorten the retention of existing points. See the [time-based immutability guidance](backup-azure-immutable-vault-concept.md#immutability-enablement-options) for details.

Consider a policy with a daily backup point retention of *35 days* and weekly backup point retention of *two weeks*, as shown in the following screenshot.

:::image type="content" source="./media/backup-azure-immutable-vault/view-backup-policy.png" alt-text="Screenshot showing how to view a backup policy for modification.":::

Now, let's try to reduce the retention of daily backup points to *30 days*, reducing by *5 days*, and save the policy.

You'll see that the operation fails because the new retention period is below the Recovery Services vault's configured immutability duration.

:::image type="content" source="./media/backup-azure-immutable-vault/modify-policy-to-reduce-retention.png" alt-text="Screenshot showing how to modify backup policy to reduce backup retention.":::

Now, let's try to increase the retention of daily backup points to *40 days*, increasing by *5 days*, and save the policy.

This time, the operation successfully passes as no recovery points can be deleted as part of this update.

:::image type="content" source="./media/backup-azure-immutable-vault/modify-policy-to-increase-retention.png" alt-text="Screenshot showing how to modify backup policy to increase backup retention.":::

However, increasing the retention of backup items that are in suspended state isn't supported.

Let's try to stop backup on a VM and choose **Retain as per policy** for backup data retention.

>[!NOTE]
> When you stop backups and retain as per policy, the last hardened (vaulted) restore point and the latest restore point are retained forever to ensure recovery against any unforeseen ransomware scenarios. You must manually delete this RP after the backup policy expires to stop incurring PI charges.

:::image type="content" source="./media/backup-azure-immutable-vault/attempt-to-increase-retention-of-backup-items-in-suspended-state.png" alt-text="Screenshot shows an attempt to increase retention of backup items in suspended state.":::

Now, let's go to **Modify Policy** and try to increase the retention of daily backup points to *45 days*, increasing the value by *5 days*, and save the policy.

:::image type="content" source="./media/backup-azure-immutable-vault/error-on-attempt-to-increase-retention-of-backup-items-in-suspended-state.png" alt-text="Screenshot shows an error has occurred when you try to increase retention of backup items that are in suspended state.":::

When you try to update the policy, the operation fails with an error and you can't modify the policy as the backup is in suspended state.

## Disable immutability

You can disable immutability only for vaults that have immutability enabled, but not locked. To disable or enable immutability on a vault, you need to have _Backup Contributor_ permissions on the vault.

**Choose a vault**

# [Recovery Services vault](#tab/recovery-services-vault)

To disable immutability for a Recovery Services vault, follow these steps:

1. Go to the **Recovery Services** vault for which you want to disable immutability.

1. In the vault, go to **Properties** > **Immutable vault**, and then select **Settings**.

   :::image type="content" source="./media/backup-azure-immutable-vault/disable-immutable-vault-settings.png" alt-text="Screenshot showing how to open the Immutable vault settings to disable.":::

1. On the **Immutable vault** pane, clear the **Enable vault Immutability** checkbox.

   This operation is protected and requires verification of access to the Resource Guard.

1. Select the directory containing the Resource Guard and authenticate yourself.

   >[!NOTE]
   >This action isn't required if the Resource Guard is in the same directory as the vault.

1. Select **Apply** to save the changes.

   :::image type="content" source="./media/backup-azure-immutable-vault/backup-azure-disable-immutability.png" alt-text="Screenshot showing how to disable the Immutable vault settings.":::

   The request fails with an error you don't have sufficient permissions on the Resource Guard to perform this operation.

# [Backup vault](#tab/backup-vault)

To disable immutability for a Backup vault, follow these steps:

1. Go to the **Backup vault** for which you want to disable immutability.

1. In the vault, go to **Properties** > **Immutable vault**, and then select **Settings**.

   :::image type="content" source="./media/backup-azure-immutable-vault-how-to-manage/disable-immutable-vault-settings-backup-vault.png" alt-text="Screenshot showing how to open the Immutable vault settings to disable for a Backup vault." lightbox="./media/backup-azure-immutable-vault-how-to-manage/disable-immutable-vault-settings-backup-vault.png":::

1. On the **Immutable vault** pane, clear the **Enable vault Immutability** checkbox.

1. Select **Apply** to save the changes.

   :::image type="content" source="./media/backup-azure-immutable-vault/backup-azure-disable-immutability.png" alt-text="Screenshot showing how to disable the Immutable vault settings for a Backup vault.":::

---

## Next step

Learn [about Immutable vault for Azure Backup](backup-azure-immutable-vault-concept.md).
