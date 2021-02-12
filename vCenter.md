# 2/12/21
## DNS Configuration
First I created a reverse lookup zone for the 10.0.17.0 network. This allows for PTR records to be created when creating host records. I then added all of my hosts on that network to the forward lookup zone, chris.local. I created another reverse lookup zone for 192.168.3.0 for the ESXI host. I then added a host record for the ESXI host and a pointer record.

## Build vCenter server
Uploaded the VCSA.iso from the class share to the datastore in the vSphere web interface. I then mounted the iso to the MGMT01 box CD drive. Within the VM, open the ISO and select the folder for "vcsa-ui-installer" and then select the operating system. In this case "lin64". Open the "installer" file.

Follow the instructions in the install GUI, selecting Install from the first menu. Leave the deployment time set to "Embedded Platform Services Controller". Enter in the IP or FQDN of your ESXI host that you will be install VCSA on. Enter in your credentials for the host. On the next page, set a VM name and a root password. On the next page, select the deployment size. In this case tiny should be fine. Select a datastore to put the deployment on.

Next, configure the network settings. Choose the network, in this case "Nested-Lan". Create a name to use for the FQDN. I used "VCSA" for a FQDN of "VCSA.chris.local". Set the IP you would like the deployment to use and then put in the subnet mask, gateway and DNS servers. Review the settings, and finish. Make sure to add the name of VCSA to your DNS server, so add a host record for "VCSA" in my case.

After installing, it will prompt to open the web interface to continue. You can check your IP settings again if needed. Click Next.

Create a new SSO domain, as this is our first VCSA. Set the SSO domain name and password. I used the same domain name for VCSA. Finish with the setup and you should be prompted to login using the credentials you just created.

## Configuring vCenter Server
### Create new users
Select the menu drop down up top and then select administration. Under "Single Sign On", select "Users and Groups". Under the users tab, select the created domain and then click add user. After creating the user, find the group you wish to add them to under the groups tab. Edit the group and put the user in the group.

Go up to "Global Permissions". Add a new permission with the plus. Select the newly created user and the role you want them to have.

### Datacenter and Clusters
Browse to the "Hosts and Clusters" menu. Click the "Action" drop down and select "New Datacenter", giving it a name. Open the newly created data center, and again click the "action" drop down and select new cluster, naming it. Within the new cluster, go to the "Configure" tab and then "Quickstart". Click the add button to add hosts. Provide the IP or FQDN of each host you want to add, I added the FQDN of my three nested ESXI hosts.


Wait for the hosts to be migrated and ready for configuration. Once this is finished, click "configure cluster". Leave the distributed switch settings the same, except for adding the switch to a physical adapter. Leave the advanced options page alone, and finish configuring.
