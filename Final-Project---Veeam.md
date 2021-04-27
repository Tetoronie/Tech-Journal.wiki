![](https://github.com/Tetoronie/Tech-Journal/blob/master/EnterpriseVirtualization/Veeam/Veeam%20Diagram.png)

## Connecting vSphere
Veeam connects to a vCenter server or vSphere Hypervisor(ESXi) to be able to see all of the inventory and be able to interact with them.
* Navigate to Inventory in the bottom left
* Select Virtual Infrastructure in the left pane, and select Add Server
* Choose VMWare vSphere, then vSphere
* Use your DNS name or IP as the name of the server
* On the next page, add your credentials for the vCenter server
* Apply and finish
After finishing the vCenter server should show up with all of its objects and VMs.


## Remote Backup Repository
Veeam uses the backup repository to store its backups. By default a backup repository is installed on the server where Veeam installed. Veeam supports adding more backup repositories, which can be network attached storage solutions. Either an NFS share or SMB share can be used for this. In this lab I used a separate windows server with the file server role to act as a second backup repository. Creating a Windows file server with a SMB share is simple enough and will not be covered here.

Once the share is created, you can add it in your Veeam Console:
* Go to Backup Infrastructure at the bottom left of the console
* Select Backup Repositories in the left pane, then click Add Repository on the top bar
* Select Network Attached Storage and then SMB
* Follow through the dialog boxes, naming the repository and setting the share location and any other settings needed.
* It is fine to not change any of the settings in the Repository and Mount Server stages of configuration
* Finish up and review, adding the repository

The repository should be successfully added, allowing for it to be selected as a storage location for backups.

## Failover Plans
Failover plans are used to restore selected resources to a previous state after they fail or go down. They can be configured to run with certain scripts, ordering and delays to specify which resource comes up first and when.
Creating a failover plan:
* In the Home menu, drop down Failover Plan along the top and select VMWare vSphere
* Give this plan a name and description. You can also add scripts to be run before or after failover. None are used in this guide.
* On the next page, select Add VM From Infrastructure. Choose as many VMs you want to be in the plan. Click Add.
* You can reorder the Failover plan with the up and down buttons near the bottom. Delays can also be set with the Set Delay button.
* Apply and finish.
