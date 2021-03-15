In this guide we create a Windows 10 server 2019 template and a VM Customization Specification. Start by creating a Windows 10 server host VM as usual, installing the OS and then installing VMWare tools.

# Creating a Template
With the Windows 10 server VM ready we can now create a template.

For best practice, start by shutting down the VM. With it shut down, open the actions menu for the host and select 'Clone Virtual Machine to Template'. Give it a name, something like "Windows 10 Server 2019 Template". Select a compute resource, I am selecting the physical ESXI host as it has the most resources. Then select a datastore and finish up the template creation.