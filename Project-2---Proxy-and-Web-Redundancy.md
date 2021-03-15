## Requirements and deliverables
## Network Map
![](https://github.com/Tetoronie/Tech-Journal/blob/master/SystemSecurityMap.png)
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
* Open port 80
* sudo ufw enable
* sudo ufw allow from any to any port 80 proto tcp
* sudo ufw reload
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

## Install and configure HAProxy
Now that we have network access we can install HAProxy:
* `sudo apt install haproxy -y`
* Once HAProxy is installed, its configuration can be found at _/etc/haproxy_. To setup the load balancer and proxy we just have to add a few lines to the bottom of the _haproxy.cfg_ file:
```
frontend http_front
    bind *:80
    default_backend http_back

backend http_back
    balance roundrobin
    server web01 10.0.5.100:80 check
    server web02 10.0.5.101:80 check
```
Syntax Explained: 
* _frontend_ defines the listener, with "http_front" being the name of this frontend
* _bind_ specifies what address and port to listen on. Here it is listening for anything on port 80
* _default_backend_ specifies what backend to use with this frontend. "http_back" is used as the name.
*_backend_ specifies where the traffic will be forwarded to. The name "http_back" is used to match up with the frontend
* _balance_ specifies the load balancing algorithm to be used. Roundrobin is used here.
* _server_ specifies what servers the backend should forward too. A name and IP is specified. The "check" parameter will send periodic requests to the server to ensure it is readily available. 

## Installing and configuring keepalived
We also want the proxy servers to be redundant, switching to a backup when one goes down. To do this we can use the package _keepalived_.
* Install: `sudo apt install keepalived -y`
* To configure and setup keepalive, create the file `/etc/keepalived/keepalived.conf`. I created my file as below on HA1:
```
vrrp_sync_group proxyGroup1 {
    group {
        proxy
    }
}
 
vrrp_instance proxy {
    state MASTER
    interface ens160
    virtual_router_id 20
    priority 100
    advert_int 1
    unicast_peer {
        10.0.4.101
    }
    virtual_ipaddress {
        10.0.4.12
    }
}
```
Then I replicated this on HA2, slighty changing some of the values:
```
vrrp_sync_group proxyGroup1 {
    group {
        proxy
    }
}
 
vrrp_instance proxy {
    state BACKUP
    interface ens160
    virtual_router_id 20
    priority 90
    advert_int 1
    unicast_peer {
        10.0.4.100
    }
    virtual_ipaddress {
        10.0.4.12
    }
}
```

## Reconfiguring the firewalls
In project 1, we port forwarded all port 80 traffic to web01. We now want to forward port 80 to the proxies so that it can be properly balanced and our redundancy is not put to waste. To do this we simply change the existing NAT destination rule to point to the new virtual address of our proxy group. The new rule below:
```
nat {
    destination {
        rule 10 {
            description "Forward web traffic to proxies"
            destination {
                port 80
            }
            inbound-interface eth0
            protocol tcp
            translation {
                address 10.0.4.12
            }
```

