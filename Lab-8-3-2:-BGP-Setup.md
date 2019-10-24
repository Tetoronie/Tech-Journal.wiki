## Create BGP instance
* configure terminal
* router BGP [AS number for router]

## Add BGP neighbors
* Only add immediate neighbors
* From BGP configuration:
* neighbor [Peer IP] remote-as [AS number of peer]

## Advertise networks within AS
* From BGP configuration
* network [network address] mask [subnet mask]
* repeat for each internal network you wish to advertise

## Distribute previously built OSPF tables
* router OSPF [instance]: enter the appropriate OPSF instance
* default-information originate
* router BGP [AS number for router]: enter into BGP configuration
* redistribute OSPF [ospf instance]

