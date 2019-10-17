## Enable MD5 authentication
For each interface in OSPF area
* interface [interface]
* ip ospf message-digest-key 1 md5 [password]
* router ospf [instance number]
* area [area number] authentication message-digest

Show OSPF configuration
* sh ip ospf int [interface]
* Look for: "Message digest authentication enabled, youngest key id is 1"
