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