# Cisco Command line
## Assign IPv6 prefix
* From global config mode:
* ipv6 general-prefix {name or word} x:x:x:x::/64
## Assign IPv6 address to interface
* interface {interface}
* ipv6 address {selected prefix word} ::x:x:x:x/64
## Enable IPv6 Local routing
* From global config mode:
* ipv6 unicast-routing
## Assign address using EUI-64 (alternative to setting address manually)
* interface {interface}
* ipv6 address x:x:x:x::/64 eui-64
## Autoconfigure address on interface
* interface {interface}
* ipv6 address autoconfig
## Enable RIP on ipv6 interfaces
* interface {interface}
* ipv6 rip process1 enable

## Check ipv6 address and routes
* From enable mode:
* show ipv6 interface brief
* show ipv6 route