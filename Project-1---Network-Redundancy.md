## Requirements/Deliverable
Configure:
* vyos1
* vyos2
* xubuntu-wan
* xubuntu-lan
* web01
* single shared WAN ip between vyos1 and vyos2 for redundancy
* * port forward http to web01 on LAN
* * Port forward ssh to web01 on LAN, augmented with MFA and no root SSH
* redundant gateway for LAN

## VyOS high-availbility redundancy/VRRP
One router is elected a master and grabs the virtual address and lower priority routers become backups. The master sends keep alive packets to backups, and if it stops the backup router will take over.
* set high-availability vrrp group [GroupName] vrid [id]
* set high-availability vrrp group [GroupName] interface [interface]
* set high-availability vrrp group [GroupName] virtual-address [address]
* set high-availability vrrp group [GroupName] priority [1 to 255]
* * sets priority of which router becomes the master, higher numbers take priority first

### VRRP Config
**WAN:**
* Virtual address: 10.0.17.78/24
* Group: wangroup8
* VRID: 158
* Master: VyOS1

**LAN:**
* Virtual address: 10.0.5.1/24
* Group: langroup1
* VRID: 10
* Master: VyOS1

**DMZ:**
* Virtual address: 10.0.4.1/24
* Group: dmzgroup1
* VRID: 10
* Master: VyOS1

## VyOS Interface Config
### VyOS1:
* eth0: 10.0.17.18
* eth1: 10.0.5.2
* eth2: 10.0.4.2
### VyOS2:
* eth0: 10.0.17.58
* eth1: 10.0.5.3
* eth2: 10.0.4.3

## NAT Config
**Destination:**

Rule 10: Port forward http to web01
* Source address: 10.0.17.38/24
* Destination port: 80/tcp
* Translation address: 10.0.5.100
* Inbound-interface: eth0

Rule 20: Port forward ssh to web01
* Source address: 10.0.17.38/24
* Destination port: 22/tcp
* Translation address: 10.0.5.100
* Inbound-interface: eth0

***

**Source:**

Rule 10: Port forward http to web01
* Source address: 10.0.5.0/24
* Outbound-interface: eth0
* Translation: Masquerade


## web01 Multi-Factor Authentication
* install epel-release and google authenticator
* sudo yum install epel-release
* sudo yum install google-authenticator
* Initialize google authenticator with the command: google-authenticator
* * It is best to do this over SSH otherwise the QR code generated may go off the screen, making it impossible to scan
* Configure it as needed, responding 'y' or 'n' to its questions. I responded yes to the question of increasing the time-skew
* Edit and append the following to _/etc/pam.d/sshd:_
```
auth    required      pam_unix.so     try_first_pass
auth    required      pam_google_authenticator.so
```
* Uncomment and edit the following in _/etc/ssh/sshd_config:_

`ChallengeResponseAuthentication yes`
```
Match User [user]
    AuthenticationMethods keyboard-interactive`
```

## Reflections
I found that setting up the firewall redundancy was much easier than I expected, only really needing a feel lines of commands. I decided to try out using ansible rather than configuring both firewalls individually, using a guide created by Brandon Wilbur. It was a bit tricky to get going, having to understand how the ssh keys worked with ansible. I also was having trouble using it after VRRP was running so I had to disable VRRP on the WAN momentarily, to allow for the playbook to run on both.


## References
* https://brandon-wilbur.github.io/sec440/network_redundancy/ansible_automation.html