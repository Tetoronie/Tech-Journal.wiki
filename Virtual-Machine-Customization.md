In this guide we create a Windows 10 server 2019 template and a VM Customization Specification. Start by creating a Windows 10 server host VM as usual, installing the OS and then installing VMWare tools.

## Creating a Template
With the Windows 10 server VM ready we can now create a template.

For best practice, start by shutting down the VM. With it shut down, open the actions menu for the host and select 'Clone Virtual Machine to Template'. Give it a name, something like "Windows 10 Server 2019 Template". Select a compute resource, I am selecting the physical ESXI host as it has the most resources. Then select a datastore and finish up the template creation.

## Create VM Customization Specification
In the vSphere client browse to "Profiles and Policies" and "VM Customization Specifications". Click "New" to start the creation. Give it a name like "Windows Server 2019". Below are the following options we are configuring:
* Toggle on 'Generate a new security identity (SID)'
* Toggle on 'Use the virtual machine name'
* Set owner (These values can be arbitrary)
* Set admin password
* Set Time zone (UTC-5:00 Eastern Time)
* In Network, toggle 'Manually select custom settings'
* * Edit the NIC below
* * Toggle IPv4 settings to 'Prompt the user for an IPv4 address when the specification is used'
* * In DNS tab, set your DNS servers (Set to AD DNS server)
* Toggle join to 'Windows Server Domain'
* * Input valid domain account for adding to domain
* Finish

## Deploying the customized VM
Find your newly created VM Template within the 'VMs and Templates' section. Select the template and in the action menu, 'New VM from This Template'. Create the VM with a name(this will end up being the hostname). Select the compute resource and datastore to house the new VM on.

In the "Clone Options", toggle the 'Customize the Operating System'. In the next menu, you should see your Customization Specification. After selecting this, it should prompt to input network settings. Finish up the deployment.

The VM will start to deploy and may take some time. You may need to manually log in a few times for the VM to fully configure, or it may do it on its own.

### [VM Customization Spec XML](https://github.com/Tetoronie/Tech-Journal/blob/master/Windows%20Server%202019.xml)