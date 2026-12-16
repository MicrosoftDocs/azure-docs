---
title: Migrate VMware VMs agentless the Migration and modernization tool
description: Learn how to run an agentless migration of VMware VMs with Azure Catalyst.
author: piyushdhore-microsoft
ms.author: piyushdhore
ms.manager: vijain
ms.topic: tutorial
ms.service: azure-migrate
ms.reviewer: v-gajeronika
ms.date: 06/16/2026
ms.update-cycle: 365-days
ms.custom: vmware-scenario-422, mvc, engagement-fy23
# Customer intent: As an IT administrator migrating on-premises VMware or Azure VMware Solution VMs, I want to perform an agentless migration to Azure, so that I can seamlessly transition my workloads without the overhead of installing migration agents.
---

# Migrate VMware VMs to Azure (agentless)

This article shows you how to migrate on-premises VMware or Azure VMware Solution (AVS) VMs to Azure, using the [Migration and modernization](migrate-services-overview.md) tool, with agentless migration. You can also migrate VMware VMs using agent-based migration. [Compare](server-migrate-overview.md) the methods.

> [!NOTE]
> Tutorials show you the simplest deployment path for a scenario so that you can quickly set up a proof-of-concept. Tutorials use default options where possible, and don't show all possible settings and paths.


In this tutorial, you learn how to:

> [!div class="checklist"]
> * Ensure the prerequisites for agentless migration execution are met, including appliance setup, discovery and required permissions.
> * Start migration Execution.
> * Track and monitor migrations.
> * Run a test migration to make sure everything's working as expected.
> * Run a full VM migration.

If you don't have an Azure subscription, create a [free account](https://azure.microsoft.com/pricing/free-trial/) before you begin.

## Prerequisites

Before you begin this tutorial, you should:

1. [Complete the first tutorial](./tutorial-discover-vmware.md) to prepare Azure and VMware for migration.
2. We recommend that you complete the second tutorial to [assess VMware VMs](./tutorial-assess-vmware-azure-vm.md) before migrating them to Azure, but you don't have to.
3. Go to the already created project or [create a new project](create-manage-projects.md)
4. Verify permissions for your Azure account - Your Azure account needs permissions to create a VM, and write to an Azure managed disk.
5.  For the required Azure Migrate built‑in roles and permission details to create a project and run discovery, assessments, and migrations, see [Prepare Azure accounts for Azure Catalyst](prepare-azure-accounts.md).

> [!NOTE]
> If you're planning to upgrade your Windows operating system, Azure Catalyst may download the Windows SetupDiag for error details in case upgrade fails. Ensure the VM created in Azure post the migration has access to [SetupDiag](https://go.microsoft.com/fwlink/?linkid=870142). In case there's no access to SetupDiag, you may not be able to get detailed OS upgrade failure error codes but the upgrade can still proceed.

<a name="set-up-the-azure-migrate-appliance"></a>

## Set up the Azure Catalyst appliance

The Migration and modernization tool runs a lightweight VMware VM appliance that's used for discovery, assessment, and agentless migration of VMware VMs. If you follow the [assessment tutorial](./tutorial-assess-vmware-azure-vm.md), you've already set up the appliance. If  you didn't, set it up now, using one of these methods:

- **OVA template**: [Set up](how-to-set-up-appliance-vmware.md) on a VMware VM using a downloaded OVA template.
- **Script**: [Set up](deploy-appliance-script.md) on a VMware VM or physical machine, using a PowerShell installer script. This method should be used if you can't set up a VM using an OVA template, or if you're in Azure Government.

After creating the appliance, you check that it can connect to Azure Catalyst: Server Assessment, configure it for the first time, and register it with the Azure Catalyst project.
 

## Execute migrations

Azure Catalyst supports two ways to run migrations after discovery and planning. You can group applications and workloads into a migration wave and execute their migration together, or start migrations for selected servers without creating a wave.

### Orchestrate VMware agentless migrations using waves

Use Azure Catalyst to orchestrate VMware agentless migrations through waves. A wave is a logical group of resources that you want to migrate together. It brings together migration steps, dependencies, automation, and approval decisions to help coordinate migration activities across applications, workloads, and teams. For each wave, Azure Catalyst automatically generates an execution plan based on the resources, target Azure services, and migration methods you configure in the wave. The execution plan defines the sequence of migration activities for that wave. You can review and customize the plan, configure the required inputs, and start execution when you're ready. For more information, see:

 - [Overview of wave migrations](wave-migrations-overview.md).
 - [How wave migrations work](wave-migrations.md).
 - [Configure and customize waves](configure-customize-wave.md).

Follow these steps to configure and orchestrate VMware agentless migrations to Azure VMs.

1. Configure workload settings
    - In your Azure Catalyst project, go to **Execute** > **Waves**.
    - Open the wave containing the VMware servers you want to migrate and select **Overview**.
    - Select **Configure settings** > **Configure workload settings**.
    - Select **Export file** to download a ZIP file containing:
        - A CSV file with the current workload settings.
        - A README file with instructions for updating the settings.
    - Extract the ZIP file and open the CSV file. Follow the README instructions to configure the target service and migration method for the VMware servers.
        - For VMware agentless migration to Azure VMs, specify the following values:
        
		| Setting | Value |
        |---|---|
        | **Target Service** | `Azure VM` |
        | **Migration method** | `ServerMigrationAgentless` |

   > [!IMPORTANT]
   > Preserve the original CSV file structure, including column names and formatting.

    - Save the updated file in CSV format.

2. Validate and save workload settings

    - Return to **Configure workload settings** and select **Browse** to upload the updated CSV file.
    - Select **Validate file** to validate the workload settings.
    - If validation fails, download the errors file, correct the reported issues in the CSV, and upload the corrected file for validation again.
    - After validation succeeds, select **Save settings** to save the configuration.

3. Generate and review the execution plan

    - Open the **Execution plan** tab for the wave.
    - Azure Catalyst automatically generates the initial execution plan once all workloads in the wave have a target Azure service and migration method configured.
    - Review the generated execution plan, including the migration steps, dependencies, and required inputs.
    - Customize the execution plan and configure the required input parameters for each step.
    - For detailed instructions on configuring the required input parameters for each VMware agentless migration step, see [VMware VM agentless rehost](azure-catalyst-virtual-machine-rehost-agentless-2-1.md).

   > [!IMPORTANT]
   > If you modify the target Azure service or migration method after generating the execution plan, regenerate the plan before customizing its steps or configuring inputs.

4. Start wave execution

    - Verify that you configured the execution plan and required input parameters.
    - Start the **execution run** for the wave.
    - Azure Catalyst orchestrates the migration steps defined in the execution plan, including VMware agentless migration for servers configured with the `ServerMigrationAgentless` method.


### Execute direct VMware agentless migrations

For servers, you can also directly execute migrations without waves.

> [!Note]
> - Azure Catalyst doesn't support agentless migration of VMware VMs with VMDK containing non-ASCII characters.
> - You can run up to 500 replications simultaneously.
> - In the portal, you can select up to 10 VMs at once for migration. To migrate more machines, add them to groups in batches of 10.

Enable replication as follows:

1. In the Azure Catalyst project, go to **Manage** > **Server replication**, and select **Start replication**.

    :::image type="content" source="./media/tutorial-migrate-vmware/execute-migration.png" alt-text="Screenshot how to navigate to start the execution." lightbox="./media/tutorial-migrate-vmware/execute-migration.png":::

2. In **Specify intent**, > **What do you want to migrate**, select **Servers or Virtual Machines(VM)**. Under **Where do you want to migrate to**, select **Azure VM**.

3. In **How will you select workloads**, select one of the following options under **Azure Catalyst appliance sources**,
    - **From all inventory** to manually select servers 
    - **From an assessment** to use an existing assessment

4. In **Discovery method**, select the appliance that matches your source environment (VMware vSphere in this case). Under **Migration mode**, select **Agentless migration**.

    :::image type="content" source="./media/tutorial-migrate-vmware/discovery-method.png" alt-text="Screenshot shows how to select the appliance that matches the source environment under Migration mode." lightbox="./media/tutorial-migrate-vmware/discovery-method.png":::

5. In **Workloads**,
   - Select the **Target VM security type**.
        - Azure Catalyst supports migration to Trusted Launch Virtual Machines (TVMs). By default, it migrates eligible VMs as TVMs. These VMs provide enhanced security features such as secure boot and virtual TPM at no extra cost.
        - You can also migrate eligible machines to Confidential virtual machines [Learn more](../confidential-computing/confidential-vm-overview.md). If you select **Confidential virtual machines**, only eligible servers are available for selection and the rest are greyed out. Refer [CVM support matrix](migrate-to-trusted-launch-virtual-machines-with-azure-migrate.md#supported-operating-systems-for-migrating-to-confidential-virtual-machines).
   - Then, select the machines you want to replicate and migrate and click **Next**.

6. In **Target settings**, select the subscription, target region, and Storage account.
     
    - **Storage account**: Keep the default option to use the cache storage account that the portal automatically creates for the project. To use a different storage account for replication, select it from the drop-down list.
    
   > [!NOTE]
   > - If you use private endpoint as the connectivity method for the Azure Catalyst project, grant the Recovery Services vault access to the cache storage account. [**Learn more**](migrate-servers-to-azure-using-private-link.md#grant-access-permissions-to-the-recovery-services-vault)
   > - To replicate by using ExpressRoute with private peering, create a private endpoint for the cache storage account. [**Learn more**](migrate-servers-to-azure-using-private-link.md#create-a-private-endpoint-for-the-storage-account-1)
   > - After you start the first replication of a VM, the target region and storage account can't be changed. The default option selected in the drop-down list is used to create a new storage account. If no option is selected, the storage account is created in the final step of enabling replication.
   
    - **Azure Hybrid Benefit**: Apply Azure Hybrid Benefit and save up to 76% compared to pay-as-you-go costs by using an eligible Windows Server and or Enterprise Linux license.
      Select Check boxes applicable to your license (Windows Server license or Enterprise Linux license).
    - **Virtual network**: Select the Azure virtual network and subnet that the Azure VMs join after migration.
    - **Availability options**: Select one of the following options:
       - **Availability Zone** – Pins the migrated machine to a specific Availability Zone in the region. Use this option to distribute machines that are part of a multinode
             application tier across Availability Zones. If you select this option, specify the Availability Zone for each selected machine on the **Compute** tab. This option is
             available only if the selected target region supports Availability Zones.
       - **Availability Set** – Places the migrated machine in an Availability Set. The selected target resource group must contain one or more availability sets.
       - **No infrastructure redundancy required**– Select this option if you don't require Availability Zones or Availability Sets for the migrated machines.
        
   -  In **Security Details**,
         - If the selected target security type is **Standard or Trusted Launch virtual machines**:
            - **Secure boot** is enabled by default (recommended). You can choose to remove this option. Then, proceed to **Disk encryption type** selection.
         - If the selected target security type is **Confidential virtual machines**:
            - You can optionally choose to confidentially encrypt the OS disks. This encryption provides an additional layer of encryption that binds the disk encryption keys to the
              virtual machine's TPM and makes the disk content accessible only to the VM.
            - To enable this encryption, select the **Confidential compute encryption** option and proceed to **OS disk encryption type** selection. Otherwise, proceed to **Disk
              encryption type** selection.
            - Under **OS disk encryption type**, select one of the following options:
               - Encryption at rest with platform-managed key (default, if you didn't select **Confidential compute encryption**)
               - Confidential encryption with platform-managed key (available, if you selected **Confidential compute encryption**)
               - Confidential encryption with customer-managed key (available, if you selected **Confidential compute encryption**)
                  > [!NOTE]
                  > - Secure Boot is enabled by default on target VMs when Confidential OS disk encryption is selected.
                  > - Only customer-managed key (CMK) are supported for confidential OS disk encryption for disks larger than 127 GB. For disks smaller than 127 GB, both platform-managed key (PMK) and customer-managed key (CMK) are supported.
                  > - Confidential OS disk encryption can lengthen the standard initial VM creation time during migration due to the encryption process.
                  > - Data disks currently don't support confidential encryption. However, you can secure them by using host-based encryption with customer-managed keys (CMK) or platform-managed keys (PMK).
	   
         - **Disk encryption type**, select:
              - Encryption-at-rest with platform-managed key
              - Encryption-at-rest with customer-managed key
              - Double encryption with platform-managed and customer-managed keys   
         
   > [!NOTE]
   > - To replicate VMs with customer-managed keys (CMK), [create a disk encryption set](/azure/virtual-machines/disks-enable-customer-managed-keys-portal#set-up-your-disk-encryption-set) under the target resource group. A disk encryption set object maps managed disks to a Key Vault that contains the CMK to use for SSE.
   > - The seed disk is created in Azure during replication/staging before cutover. Encrypting it protects data right from the first write while it resides in Azure. The **Disk encryption type** setting applies to both seed disks and the managed disks after final migration.

7. In **Compute**, review the VM name, size, OS disk type, and availability configuration (if selected in the previous step). Ensure that the VMs conform to [Azure requirements](migrate-support-matrix-vmware-migration.md#azure-vm-requirements).

    - **VM size**: If you're using assessment recommendations, the VM size dropdown shows the recommended size. Otherwise, Azure Catalyst picks a size based on the closest match in the Azure subscription. Alternatively, pick a manual size in **Azure VM size**.
    - **OS disk**: Specify the OS (boot) disk for the VM. The OS disk is the disk that has the operating system bootloader and installer.
    - **Availability Zone**: Specify the Availability Zone to use.
    - **Availability Set**: Specify the Availability Set to use.
    - **Capacity reservation**: If you already have a capacity reservation for the VM SKU in the target subscription and location, specify it here for this deployment. Capacity
      reservations ensure that the required VM SKU is available when you start migration. You can associate a reservation now or skip this step and configure it later during the
      migration. The capacity reservation for the SKU can be in any resource group within the target subscription and location.[Learn more](/azure/virtual-machines/capacity-reservation-create).

    > [!NOTE]
    > If you want to select a different availability option for a set of virtual machines, go to step 1 and repeat the steps by selecting different availability options after starting replication for one set of virtual machines.

8. In **Disks**, specify whether the VM disks should be replicated to Azure, and select the disk type (Premium SSD v2, Ultra Disk, Standard SSD, Standard HDD, or Premium SSD) for the replicated disks. Then, select **Next**.

    > [!NOTE]
    > To optimize costs and enhance performance, you can now migrate to Premium SSD v2 as data disk.

9. In **Tags**, choose to add tags to your Virtual machines, Disks, and NICs.
 
10. In **Review and start execution**, review the settings, and then select **Execute migration** to start the initial replication for the servers.

   > [!NOTE]
   > If Azure connectivity is disrupted or apppliance services are unavailable for more than 90 minutes, replication cycles resets from 0%.

11. When you select **Execute migration**, you start replication for the selected servers. Replication proceeds as follows:
    - When the start replication job finishes successfully, the server begins initial replication to Azure.
    - During initial replication, a VM snapshot is created. Disk data from the snapshot is replicated to replica managed disks (seed disks) in Azure.
    - After initial replication finishes, delta replication begins. The process periodically replicates incremental changes to the source disks to the replica disks in Azure and the server is ready for migration in delta replication. 

## Track and migrate replicating servers
To track overall migration progress, including wave migrations, see [Track wave migrations](track-wave-migrations.md).

You can also track server replication specific information as follows:

1. In Azure Catalyst project, go to **Manage** > **Server replication**.
2. The following columns show the replication and migration status of your servers for which you initiated replication:
    - **Replication status**: Displays the current state of replication for the server. Learn more about [replication states](concepts-vmware-agentless-migration.md#replication-states).
    - **Replication health**: Indicates whether replication is Healthy, Warning, or Critical.
    - **Last sync**: Shows when the latest replication data was synchronized to Azure.
    - **Test migration status**: Indicates the current or most recent test migration status for the replicating server or shows as **Pending**.
    - **Migration status**: Displays the current or most recent migration status for the replicating server or shows as **Ready to migrate** if the initial replication is completed.
3. **Test migration**:
    - For servers that complete initial replication and are in **Delta sync**, you can run a test migration to validate your workloads and applications in Azure before final migration. Use an isolated Azure virtual network to avoid impacting your production environment. Test migration doesn't interrupt ongoing delta replication, and you can run multiple test migrations as needed. After validation is complete, ensure to clean up the test migration resources.
    - For the server you want to test, select the menu on the right, and then select **Test migration**.
  
       :::image type="content" source="./media/tutorial-migrate-vmware/start-test-migration.png" alt-text="Screenshot how to navigate to start test migration." lightbox="./media/tutorial-migrate-vmware/start-test-migration.png":::
       
    - In **Test migration** page:
       - Choose the **Virtual network** and **Subnet**.
       - Optionally, upgrade the operating system. To perform OS upgrade, select **Upgrade available** (only supported for Windows OS, currently in preview). Learn more about [Upgrading windows OS upgrade](how-to-upgrade-windows.md). 
       - After configuring the above settings, select **Test migration**.
        
After validation is complete, select the menu on the right of the server, and then select **Clean up test migration** to remove the test VM and associated resources.

4.  **Migration**:
    - Servers that are ready for migration show as **Ready to migrate** under the column **Migration status**.
    - To perform migration for these servers, select **Migrate** in the **Server replication** page.
    - In the **Migrate** page,
       - Select the servers you want to migrate.
       - Optionally, select the Target OS if you want to upgrade the OS (only supported for Windows OS, currently in preview). Learn more about [Upgrading windows OS upgrade](how-to-upgrade-windows.md).
       - Choose to shut down virtual machines if you want to perform a planned migration with no data loss.
       - After configuring the above settings, select **Migrate**.
  
5. View the status and migration completion time for migrated servers in the **Migration status** column.

6. **Optional replication actions**:
   The following actions are optional and needed only for specific replication or recovery scenarios. You can access them from the menu for each server.
     - **Pause replication**: Temporarily pauses replication for the server. Use this option to free up replication resources for higher-priority servers. Available only when the server is in **Delta sync**.
     - **Resume replication**: Resumes replication for a server that was previously paused.
     - **Stop replication**: Stops replication for the server when you no longer want to replicate or migrate it.
     - **Repair replication**: Repairs or Resynchronizes the server when replication needs to be re-established to bring the replica back in sync with the source. 
     - **Complete migration**: Stops replication, and cleans up temporary migration resources after you verify that the migrated Azure VM is working as expected.  

     - **Repair replication**: Repairs or Resynchronizes the server when replication needs to be re-established to bring the replica back in sync with the source.
     - **Complete migration**: Stops replication, and cleans up temporary migration resources after you verify that the migrated Azure VM is working as expected.
       
7. Update **Compute**, **Network**, and **Disk** settings after initiating replication: You can update the Compute, Network, and Disk settings (OS disk selection and disk name only) of a replicating VM when no replication or migration operations are actively running.
     - **Delta sync**: Settings can be updated when the VM is in the Delta sync state and no delta synchronization cycle is in progress.
     - **Initial replication**: If initial replication is queued or in progress, wait for the initial replication cycle to complete before updating the settings.
     - **Active delta sync**: If a delta synchronization cycle is in progress, wait for the cycle to complete before making changes.
     - **Migration**: Settings can't be updated once final migration has been initiated. Does not apply to Test Migration.
       
    > [!NOTE]
    > - After initiating final migration, you can't modify the Compute, Network, or Disk settings. To change these settings, stop replication and reinitiate it with the required configuration.
    > - You can now register your servers running SQL Server with SQL VM RP to take advantage of automated patching, automated backup, and simplified license management by using SQL IaaS Agent Extension.
    > - Select the servers replicating under **Manage** >**Server replication** page. In Compute and Network settings, select checkbox associated with register with SQL IaaS extension.
    > - Select Azure Hybrid Benefit for SQL Server if you have SQL Server instances that are covered by active Software Assurance or SQL Server subscriptions and you want to apply the benefit to the machines you're migrating.


## Monitor and expedite migrations to remediate slow or stuck replications
       
1. You can use PowerShell to view **Time Remaining** across all stages of server migration in Azure Catalyst. This helps you monitor replication progress and remediate slow or stuck replications and plan cutover accurately. You can use PowerShell, Windows PowerShell, or Cloud Shell on Azure portal.
2. Open the **Azure portal**, and then select the **Cloud Shell** at the top. Select **PowerShell** when prompted.
3. Run this command in Azure Cloud Shell to monitor the migration status of the server you need.

    ```powershell
    
    Get-AzMigrateServerMigrationStatus -ProjectName "<your-project-name>"   -ResourceGroupName "<your-resource-group>" -MachineName "<your-server-name>"

    ```
4. Replace `your-project-name`, `your-resource-group`, and `your-server-name` with the actual Azure Catalyst project, resource group, and server name.
5. You run this command and get the following output: 

    :::image type="content" source="./media/tutorial-migrate-vmware/run-command.png" alt-text="Screenshot shows the output when you run the command." lightbox="./media/tutorial-migrate-vmware/run-command.png":::

6. The output shows the server replication status, disk progress, time left, upload speed, and datastore details.
7. **Remediate slow or stuck replications using "Expedite" command**: To retrieve appliance operating parameters and a prioritized list of recommended actions to help reduce the remaining migration time for the specified server and to remediate slow or stuck replications. Run the command with the Expedite flag.

    ```powershell

    Get-AzMigrateServerMigrationStatus -ProjectName "<your-project-name>"   -ResourceGroupName "<your-resource-group>" -MachineName "<your-server-name>" -Expedite 

    ```

8. You get the following output: 
    
  :::image type="content" source="./media/tutorial-migrate-vmware/server-migration.png"alt-text="Screenshot shows the output of the server migration status. "lightbox="./media/tutorial-migrate-vmware/server-migration.png":::
    
9. You can run the command without `-MachineName` to view migration status and time remaining for all servers in the project. For example: 

    ```powershell

    Get-AzMigrateServerMigrationStatus -ProjectName "<your-project-name>" -ResourceGroupName "<your-resource-group>"
    ```
10. Replace `your-project-name` and `your-resource-group` with the actual Azure Catalyst project and resource group names.
11. You run this command and get the following output: <br /><br />

    :::image type="content" source="./media/tutorial-migrate-vmware/replication-status.png"alt-text="Screenshot shows the overall replication status. "lightbox="./media/tutorial-migrate-vmware/replication-status.png":::
12. If there's a problem with replication or cutover, the `-Health` flag shows **errors, possible causes, and recommended actions** to troubleshoot the migration.

```powershell
    
    Get-AzMigrateServerMigrationStatus   -ProjectName "<your-project-name>"   -ResourceGroupName "<your-resource-group>"   -            MachineName "<your-server-name>" -Health
```
13. You run this command and get the following output: <br /><br />

:::image type="content" source="./media/tutorial-migrate-vmware/replication-complete.png" alt-text="Screenshot shows the               replication complete status." lightbox="./media/tutorial-migrate-vmware/replication-complete.png":::

14. To view the migration status, time remaining, and health details for **all servers connected to that appliance**, run the command with only `-ApplianceName`.

```powershell
   Get-AzMigrateServerMigrationStatus -ProjectName "<your-project-name>"   -ResourceGroupName "<your-resource-group>" -                ApplianceName "<your-appliance-
 ```
15. Replace `your-project-name`, `your-resource-group`, and `your-appliance-name` with the actual values from your Azure Catalyst setup.

16. Run this command to get the following output: <br /><br />

:::image type="content" source="./media/tutorial-migrate-vmware/appliance-name.png" alt-text="Screenshot shows Azure Migrate server migration status." lightbox="./media/tutorial-migrate-vmware/appliance-name.png":::

>[!NOTE]
> You can run the above commands in Azure Cloud Shell. You can also use PowerShell or Windows PowerShell on any Windows machine. A machine refers to any Windows PC, not an appliance, or server, as long as it has access to the Azure Catalyst project.


## Post-migration best practices

- For increased resilience:
    - Keep data secure by backing up Azure VMs using the Azure Backup service. [Learn more](../backup/quick-backup-vm-portal.md).
    - Keep workloads running and continuously available by replicating Azure VMs to a secondary region with Site Recovery. [Learn more](../site-recovery/azure-to-azure-tutorial-enable-replication.md).
- For increased performance:
    - By default, data disks are created with host caching set to "None". Review and adjust data disk caching to your workload needs. [Learn more](/azure/virtual-machines/premium-storage-performance#disk-caching).  
- For increased security:
    - Lock down and limit inbound traffic access with [Microsoft Defender for Cloud - Just in time administration](../security-center/security-center-just-in-time.md).
    - Manage and govern updates on Windows and Linux machines with [Azure Update Manager](../update-manager/overview.md).
    - Restrict network traffic to management endpoints with [Network Security Groups](../virtual-network/network-security-groups-overview.md).
    - Deploy [Azure Disk Encryption](/azure/virtual-machines/disk-encryption-overview) to help secure disks, and keep data safe from theft and unauthorized access.
    - Read more about [securing IaaS resources](https://azure.microsoft.com/services/virtual-machines/secure-well-managed-iaas/), and visit the [Microsoft Defender for Cloud](https://azure.microsoft.com/services/security-center/).
- For monitoring and management:
-  Consider deploying [Microsoft Cost Management](../cost-management-billing/cost-management-billing-overview.md) to monitor resource usage and spending.


## Next steps

Investigate the [cloud migration journey](/azure/architecture/cloud-adoption/getting-started/migrate) in the Azure Cloud Adoption Framework.
