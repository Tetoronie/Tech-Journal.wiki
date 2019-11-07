# Cisco Access List Command line
## Create Access list and add rules
* From Global Configuration
* ip access-list standard [name]
* Rules:
   * deny host [Host ID] - Denies a specfic IP address
   * deny [Network ID] [Wildcard Mask] - Denies an entire network
   * permit any - **Important:** Cisco will automatically block anything that does not match the rules set and treat it as a whitelist without this command

## Apply Access List to an interface
* interface [interface]
* ip access-group [name] {in/out} - Pay attention to in/out, whether traffic is going to be coming in or if it will be heading out when this access-list applies


## Extended Access list
* ip access-list extended [name]
* Rules:
   * deny tcp [Source Network IP] [Wildcard Mask] [Destination Network IP] eq [port number]
   * deny ip [Source Network IP] [Wildcard Mask] [Destination Network IP]
   * deny tcp host [Source IP] host [Destination IP] eq [port number]
   * deny ip host [Source IP] host [Destination IP]
   * permit ip any any
   * permit tcp any any eq [port number]

## Viewing access-list
* show access-list