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

**Configure DHCP:**
* set service dhcp-server global-parameters 'local-address 10.0.17.2;'
* set service dhcp-server shared-network-name [DHCPPOOLNAME] authoritative
* set service dhcp-server shared-network-name [DHCPPOOLNAME] subnet [Subnet] default-router [Router LAN IP]
* set service dhcp-server shared-network-name [DHCPPOOLNAME] subnet [Subnet] dns-server [DNS server or forwarder IP]
* set service dhcp-server shared-network-name [DHCPPOOLNAME] subnet [Subnet] domain-name [domain name]
* set service dhcp-server shared-network-name [DHCPPOOLNAME] subnet [Subnet] lease [Lease time]
* set service dhcp-server shared-network-name [DHCPPOOLNAME] subnet [Subnet] range POOL1 start [IP range start]
* set service dhcp-server shared-network-name [DHCPPOOLNAME] subnet [Subnet] range POOL1 stop [IP range end]

## Configure Nested ESXI servers
* Downloaded OVA from VMWare
* Deploy New Virtual Machine in ESXI, selecting 'Deploy from OVA'
* Select ESXI OVA
* Configure similar to physical ESXI server
* Set networking and IP address for each
* Create datastore on each nested ESXI instance

## Journal
* **1/29/21:**
* Uploaded vyos, vcas, xubuntu, windows server ISO to ESXI datastore
* Deployed FW01 and configured interfaces, dns, and NAT
* Deployed MGM01 xubuntu, added named user
* Deployed Windows server AD01, installed and promoted to Domain Controller
* Deployed 3 Nested ESXI servers from OVA, configured networking and datastores on each