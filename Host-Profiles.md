# 2/15/21
# Host Profiles
Host profiles work as a configuration template that can be applied to any other host to copy its configuration. It allows to create a base host with all of the needed settings that can then be deployed to other hosts or act as a compliance check, comparing the configuration of others to it. One use case could be to deploy a handful of Linux VMs with pre-configured networking, firewalls and packages, rather than manually. It could also be used to update DNS configuration if you make a change in your environment or also Active Directory configurations. If you need to modify firewalls, you can use a host profile to deploy new firewall configurations to a handful of other hosts. It can also be used to update networking configurations like port groups or vSwitches.

## ESXTOP
ESXTOP can be used to monitor the real-time performance of the ESXI host. It shows stats like CPU usage, memory usage.

## Created Host Profile
* Add Network Adapter
* Connect it to new vSwitch and Port Group (HostTest)
* Disable SSH
* Disable ESXi SHell
* Change NTP server from `pool.ntp.org` to `time.google.com`
* Create User `Admin` as an administrator and set role to Admin. Has a set password.
