* Deploy a new windows 10 2019 server
* Give ip of 10.0.17.5
* Install ADDS and DNS on server
* Configure as secondary domain controller

## Transfering FSMO roles
* On your primary domain controller, run `netdom query fsmo` in powershell
* This shows all of the FSMO roles and which server they are on. They should all be on the primary domain controller as of now
* There are five roles, but as we are in a single domain forest setup, the infrastructure master role does nothing.
* We can move the PDC and RID roles over to our secondary DC
In Powershell:
```
Move-ADDirectoryServerOperationMasterRole -identity ADFS -OperationMasterRole pdcemulator, ridmaster
```
* Select yes for each role move
* Run `netdom query fsmo` to confirm the move
* Use machine account


## Create and integrate AD groups into vCenter
* In Active Directory Users and Computers, go to chris.local, users:
* Right Click > New Group
* Make 'VCENTER_ADMIN' and 'VCENTER_READ_ONLY' groups
* Leave as global security group
* Add your domain admin user to 'VCENTER_ADMIN' and domain user to 'VCENTER_READ_ONLY'

Make sure the vCenter server DNS name is correct on the DNS and that the time between the DCs and vCenter is synced
* In the administration menu, navigate to Single Sign on > Configuration > Active Directory Domain
* Click 'Join AD'
* Input domain name and credentials
* After success, navigate to Deployment > System Configuration
* Reboot node

* Navigate to identity sources tab
* Click add, set to 'Active Directory' and input domain name
* Go to 'Global Permissions' below 'Access Control'
* Click '+' to add group
* Search domain (chris.local)
* Search for groups and set to appropriate role
* 'VCENTER_READ_ONLY' = read-only
* 'VCENTER_ADMIN' = Administrator