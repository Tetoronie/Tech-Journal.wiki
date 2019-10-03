# Cisco Switch/Router Commands:

## Creating DHCP Pools
* Navigate to services tab, enable DHCP
* Enter network id, default gateway, subnet mask and pool ranges
* Repeat for each pool and network desired
* serverPool is default and cannot be removed

## Setting up IP Helper Address/DHCP Relay
* Each separate VLAN must have a relay to allow them to communicate with DHCP server
* On each VLAN on each switch, add the ip helper-address, the DHCP IP address
* interface vlan [x]: Enter into a vlan interface to add helper address
* ip helper-address [DHCP Server]: Tells router/switch where to forward DHCP broadcasts