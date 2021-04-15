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


## Create and integrate AD groups into VMWare
* In Active Directory Users and Computers, go to chris.local, users:
* Right Click > New Group
* Make 'VCENTER_ADMIN' and 'VCENTER_READ_ONLY' groups
* Leave as global security group
* Add your domain admin user to 'VCENTER_ADMIN' and domain user to 'VCENTER_READ_ONLY'
