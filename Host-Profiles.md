# 2/15/21
# Host Profiles
Host profiles work as a configuration template that can be applied to any other host to copy its configuration. It allows to create a base host with all of the needed settings that can then be deployed to other hosts or act as a compliance check, comparing the configuration of others to it. One use case could be to deploy a handful of Linux VMs with pre-configured networking, firewalls and packages, rather than manually. It could also be used to update DNS configuration if you make a change in your environment or also Active Directory configurations. If you need to modify firewalls, you can use a host profile to deploy new firewall configurations to a handful of other hosts. It can also be used to update networking configurations like port groups or vSwitches.

## ESXTOP
ESXTOP can be used to monitor the real-time performance of the ESXI host. It shows stats like CPU usage, memory usage. A issue I ran into with esxtop, was it not displaying properly making it very difficult to use. I found that all you have to do fix this is enter the command: `TERM=xterm` and it should display properly.

Once esxtop is displaying, you can hit the f key to bring up the fields to sort processes by.

## Created Host Profile
* Add Network Adapter
* Connect it to new vSwitch and Port Group (HostTest)
* Disable SSH
* Disable ESXi SHell
* Change NTP server from `pool.ntp.org` to `time.google.com`
* Create User `Admin` as an administrator and set role to Admin. Has a set password.

## Using Host Profiles
In the view of your host profile, select 'actions' and then 'attach/detach'. Here you can choose which clusters or hosts to attach this profile to. Once the profile is attached, you can select 'Check host compliance' in the action menu. This will compare the host profile settings to the hosts and return back their degrees of compliance.

To remediate the hosts not in compliance, select 'Remediate' from the action menu. You can then select all of the hosts you will to remediate and bring in line with the host profile. After the system is finished remediate, make sure to check the compliance again that the changes actually went through.

![](https://github.com/Tetoronie/Tech-Journal/blob/master/sys350-Lab3-ComplianceCheck1.PNG)
View of compliance check with failures


!{}(https://github.com/Tetoronie/Tech-Journal/blob/master/sys350-Lab3-ComplianceCheck2.PNG)
View of compliance check with all hosts compliant, after remediation
