# Cisco Switch/Router Commands:

## Define "Inside" & "Outside" interfaces
* interface fastethernet 0/x
* ip nat inside: Define inside interface
* ip nat outside: Define outside interface

## Configure PAT(Port Address Translation) on router
* ip nat pool [name] [start IP] [End IP] netmask [netmask]: Creates the public IP address pool to be used with PAT. Set start and end the same to set one public IP.
* access-list 1 permit [Private IP list] [Host ID]: permits private IP range to use public IP pool. Host ID should be reverse of subnet mask.
* ip nat inside source list 1 pool [name] overload: Allows access-list 1 to use the public IP address pool of [name] when going from "inside" to "outside". Overload allows for many more clients to use the pool.
* show ip nat translations: shows and tracks inside and outside IP addresses and ports being used.