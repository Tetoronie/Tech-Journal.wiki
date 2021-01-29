## Physical ESXi server
* Mount cdrom and install
* Configure Network
### Access ESXI web interface
* Configure Datastores
* Create vSwitch for "Nested-LAN"
* Created port group "Nested-LAN" attach to "Nested-LAN" vSwitch
* Rename "VM Network" port group to "cyber" 
* Upload VyOS, Linux and Windows isos to datastore

## VyOS / FW01 configuration
**Set Interfaces:**
* set interfaces ethernet [eth0/eth1] address [ip address]

**Configure NAT:**
* set nat _source_ rule _10_ outbound-interface _eth0_
* set nat _source_ rule _10_ _source_ address [LAN ip]
* set nat _source_ rule _10_ translation address masquerade

**Set Hostname:**
* set system host-name [Hostname]

**Configure DNS:**
* set system name-server [DNS server IP]
* set service dns forwarding allow-from [LAN network ID]
* set service dns forwarding listen-address [LAN IP]
* set service dns forwarding system