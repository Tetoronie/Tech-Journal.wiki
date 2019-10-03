# Cisco Switch/Router Commands:
## Static NAT
* interface fastethernet 0/x: Pick an interface to be the inside and another to be outside
* ip nat inside: Sets interface as the inside NAT interface
* ip nat outside: Sets interface as the outside NAT interface
* exit: exits interface
* ip nat inside source static [destination/outside IP] [inside IP]: creates a static rule to map an outside IP to an inside IP. Inside IP can be set to anything as long as it does not overlap with existing IPs.
