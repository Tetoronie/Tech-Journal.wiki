# Cisco Switch/Router Commands:
## General
* enable: Enter Privileged Execution mode
* configure terminal: Enter global configuration mode
* interface [fastethernet 0/x]: Enter an interface for configuration. Can be used with a range to configure multiple interfaces
* no shutdown: Turn on a port/interface
## VLAN commands
* vlan [id]: create a new VLAN using the ID.
* name [vlan-name]: add a name to the VLAN. Must be done while configuring that VLAN interface.
* switchport access vlan x: Defines the VLAN for interfaces currently being configured.
* switchport mode trunk: Switches the current interfaces to a trunk port.
* switchport trunk allowed vlan [add/remove/except/all] [x,y,z]: Allows or removes list of VLANs on trunk port

## Setup IP Routing on multi-layer switch
* configure terminal
* IP routing
* interface Vlan[x]
* ip address [IP address] [subnet mask]


## Router Default Route
* configure terminal
* ip route 0.0.0.0 0.0.0.0 [next hop IP]