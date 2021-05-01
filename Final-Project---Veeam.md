# Overview
Veeam Backup & Replication is a backup solution that is quite closely integrated with vCenter and HyperV virtualization environments. The software provides the standard function of backing up hosts and restoring them, on a schedule if needed. It also includes replication and failover plan features. These two features work together to reduce downtime. The failover plans create exact replicas of their original VMs to take the place of the original VM in the case of outage. For more complex and mature environments, Veeam also supports a handful of vendor specific storage solutions, as well as remote backup repositories and backup proxies.

Veeam Backup & Replication is a good solution for highly virtualized environments, with a simple interface and simple configuration. It proves a good solution for reducing both down time and data loss for organizations. 
# Infrastructure diagram
![](https://github.com/Tetoronie/Tech-Journal/blob/master/EnterpriseVirtualization/Veeam/Veeam%20Diagram.png)
# Installation & Configuration
## Installation
Installation is pretty straightforward and simple with the install wizard. Veeam only supports running on Windows and Windows server. For best results it should be installed on a domain bound Windows Server. 
* Open the installed and select the Install button on the left
* On the next pages, accept the license agreement and provide your license file
* We choose and review the components we want(Backup & Replication, Backup Catalog, Backup & Replication Console)
* On the next page, the setup wizard will check for any missing software requirements. If any are missing, the provided install button will help satisfy these requirements
* On the next page, specify a account/user to run Veeam. The local account is recommended and any accounts used must have administrator privileges on the host where Veeam is installed
* Specify a SQL server to be used by Veeam. We can install a local SQL server for this setup.
* We leave the port configurations as default, unless they conflict with any already in use ports.
* Leave the data location settings as default
* Next we verify and proceed to installation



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

### Replica Jobs
For a failover plan to work, the target VMs need to have previous replicas. Replicas in Veeam are different than backups. They are a full copy of the target VM using the same disk space and everything, whereas backups use compression and deduplication to reduce size and return to a previous point in time. Replicas will occasionally sync with their parent VM keeping the data up to date and current. Replicas are primarily for the purpose of reducing downtime in the event of disaster, simply booting up the replica which should be up to date of the failed VM and taking its position for a time.
* In the Home menu of Veeam, select Replication Job along the top bar, and Virtual Machine
* Set a name and description, there are a couple of checkboxes here that we don't really need for this project
* On the next page, add the VMs to be replicated, these should be the VMs set for the failover plan, or any VMs you plan to add to a failover plan
    * There is an option to instead replicate VMs from their backups instead of current state, but this makes the failover less effective
* Next page, choose the host/cluster, resource pool, and datastore.
* We can set the repository for replica metadata on the next page. The replica restore points are just VMWare snapshots, used in case the latest version of the replica is failing, a previous restore point can be used
* Leave the Data Transfer and Guest Processing pages default, we do not need them for this setup
* Next we can set a schedule. The schedule is important for the replica job so that the replicas stay sync and up to date with the parents, allowing for better failover.
* Finish and apply

### Failing over
Failover plans can be scheduled or started manually. Veeam does not natively support automatic failover for situations like unexpected downtime. Once the failover plan is started, veeam will start up any replicas attached. It will not touch their parents, so these should manually be shutdown or disconnected to prevent conflicts and IP overlap. 

After failover, there are three options: Failback, Undo failover and Permanent failover.

Failback will return to the original VM and write any changes from the replica to the original production VM and then powering off the replica VM.

Undo failover will return to the original VM without saving any changes and powering off the replica VM.

Permanent failover will make the replica the new production VM.

## Backup Jobs
Backup jobs are much simpler and work as any standard backup. The compressed backup is stored in the backup repository and can be restored by Veeam.
* On the Home scree, select Backup Job, Virtual Machine
* Set a name and description
* On the next page, select all VMs to be included in the backup job
* On the storage page, you can set retention policies, backup repository and other settings. I selected my added fileserver and left everything else default
* Guest processing allows for you to configure applications and the OS for backups. Skip this
* Schedule can be set to periodically take backups
* Apply and finish
    * Check 'Run the job when I click finish' to start it automatically


