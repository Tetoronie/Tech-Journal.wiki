## Upgrade vCenter using the vCenter Appliance Management Interface
Browse to your vCenter web interface and use port **5480**
```
chris.vcsa.local:5480
```
Select the 'Update' tab on the left. Choose the latest or desired update version here. Select 'Stage and Install' to download and install now, or select 'Stage' to download now and install later.

Sit back and wait while it installs.

## Create Custom ESXI Baseline within VMware Update Manager
Select one of your ESXI hosts and browse to the 'Updates' tab.

At the bottom of the screen, under 'Attached Baselines' drop down the 'Attach' menu and select 'Create and Attach Baseline'.

Here we can select either 'upgrade', 'patch' or 'extension'. Since we only want to patch for now, we select the patch option. Give it a name and description.

On the next page, 'Select Patches Automatically', we want to select our ESXI version which is 6.7, and also the severity of the patches. In this case we will only select 'Critical' for now. This will automatically add any critical patches for 6.7 to the baseline. We can leave the 'Category' set to 'Any' to get all patches for this selection.

Skip the next page as we already chose the patches automatically. You could manually select patches to add to the baseline here if needed.

Review and finish the baseline.

To apply the baseline, select it from the bottom menu and select 'Remediate'. Alternatively, select 'Stage' to prepare it for updates and select 'Remediate' later.

After initiating the remediation process, you will notice the host go into maintenance mode and restart and a couple of other tasks that you can monitor at the bottom of the vCenter dashboard.

After finishing, the host should say it is compliant with the baseline that was just deployed.

Baselines can also be attached to the cluster to remediate all hosts at the same time. Because our physical host is also within the same cluster, we will not use this to prevent it from causing any issues.



## Upgrade vCetner from ISO
Mount the newly downloaded ISO to a client machine on the same network, Ubuntu works.

Select the VCSA UI installer and choose the linux installer. Select upgrade in the GUI. Follow the prompts in the GUI to install.


## Install ESXI from ISO


