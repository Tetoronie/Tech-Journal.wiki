## Requirements and deliverables

## Setting up the servers
Two Ubuntu servers were provided to be used as the proxies and load balancers. These servers were placed on the DMZ and will forward web traffic to the webservers on the LAN. They first need to be networked to receive internet access. This is done using netplan
* Netplan configuration file is found at _/etc/netplan/_
* Edit the YAML config file. The following is the netplan configuration for ha01:
```yaml
network:
   ethernets:
      ens160:
         dhcp4: no
         addresses:
           - 10.0.4.10/24
         gateway4: 10.0.4.1
         nameservers:
             addresses: [10.0.4.1, 8.8.8.8]
```
* The hostname can be changed in the file _/etc/hostname_
### NAT
To reach out to the internet another NAT rule has to be created on the firewalls. This rule is added to both firewalls:
```
rule 20 {
     description "NAT from DMZ to WAN"
     outbound-interface eth0
     source {
         address 10.0.4.0/24
     }
     translation {
         address masquerade
     }
}
```
