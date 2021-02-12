# 2/12/21
## DNS Configuration

## Build vCenter server
Uploaded the VCSA.iso from the class share to the datastore in the vSphere web interface. I then mounted the iso to the MGMT01 box CD drive. Within the VM, open the ISO and select the folder for "vcsa-ui-installer" and then select the operating system. In this case "lin64". Open the "installer" file.

Follow the instructions in the install GUI, selecting Install from the first menu. Leave the deployment time set to "Embedded Platform Services Controller". Enter in the IP or FQDN of your ESXI host that you will be install VCSA on. Enter in your credentials for the host. On the next page, set a VM name and a root password. On the next page, select the deployment size. In this case tiny should be fine. Select a datastore to put the deployment on.

Next, configure the network settings. Choose the network, in this case "Nested-Lan". Create a name to use for the FQDN. I used "VCSA" for a FQDN of "VCSA.chris.local". Set the IP you would like the deployment to use and then put in the subnet mask, gateway and DNS servers. Review the settings, and finish.

