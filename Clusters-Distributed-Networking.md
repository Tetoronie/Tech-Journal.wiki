# Creating a distributed switch
Navigate to the networks menu and then browse to your datacenter. In the actions menu, select the option to create a 'new distributed switch'. Follow the prompts, naming the Distributed Switch and configuring its uplinks. For this lab we are only using one uplink. You can add one of your vLans to start and can add the others later. 

Once the distributed switch is created, we need to configure and add more port groups. The port groups we will be setting up in this lab are:
* VLAN 5 - Storage
* VLAN 10 - Servers
* VLAN 20 - ESXI Management
* VLAN 40 - Guest
* VLAN 60 - DMZ
First we have to give our first port group a VLAN ID. Browse to the action menu of your new switch, selecting 'Manage Distributed Port Groups' under 'Distributed Port Groups'. Select "VLAN" as the policy for the first question, then select the port group that we want to add a VLAN ID to. Set the VLAN type to "VLAN" and then set its ID, in this case I set the VLAN storage to 5.

Now we can proceed to creating the other port groups. Under the same menu, select 'New Distributed Port Group' this time. Give it a name and then set its VLAN type to 'VLAN' and give it a VLAN ID. Repeat this for each of the port groups that need to be created.

## Ephemeral ports VS Static Ports
When creating these port groups there is an option to select between ephemeral binding or static binding. Static binding, when selected a port is automatically selected and reserved for that group. It is always active and does not go away. In ephemeral binding, a port is only assigned when a virtual machine connected to that port group is powered on and it NIC is active. Ephemeral ports can be useful for recovery purposes. It is not often that recovery needs to be done, so reserving a port for it would be somewhat of a waste, by making it ephemeral it allows for access in those rare cases. Therefore it may be useful on a management VLAN. 

## Adding hosts to your distributed 
In the action menu of your new distributed switch, select "Add and Manage Hosts". We want to add hosts here in the first menu. Then we can select our new hosts on the page, adding all of the nested ESXI hosts. In the next menu we select the Virtual NIC to connect the distributed switch to. It is best and safest to connect it to a new Virtual NIC that is not in use by any other switches. Select the 'Assign Uplink' button at the top and select 'uplink 1', applying this for all hosts.