## Requirements/Deliverable
Configure:
* vyos1
* vyos2
* xubuntu-wan
* xubuntu-lan
* web01
* single shared WAN ip between vyos1 and vyos2 for redundancy
* * port forward http to web01 on LAN
* * Port forward ssh to web01 on LAN, augmented with MFA and no root SSH
* redundant gateway for LAN

## VyOS high-availbility redundancy/VRRP
One router is elected a master and grabs the virtual address and lower priority routers become backups. The master sends keep alive packets to backups, and if it stops the backup router will take over.
* set high-availability vrrp group [GroupName] vrid [id]
* set high-availability vrrp group [GroupName] interface [interface]
* set high-availability vrrp group [GroupName] virtual-address [address]
* set high-availability vrrp group [GroupName] priority [1 to 255]
* * sets priority of which router becomes the master, higher numbers take priority first

### VRRP Config
**WAN:**
* Virtual address: 10.0.17.78/24
* Group: wangroup8
* VRID: 158
* Master: VyOS1

**LAN:**
* Virtual address: 10.0.5.1/24
* Group: langroup1
* VRID: 10
* Master: VyOS1

**DMZ:**
* Virtual address: 10.0.4.1/24
* Group: dmzgroup1
* VRID: 10
* Master: VyOS1

### Interface Config


### MFA on web01