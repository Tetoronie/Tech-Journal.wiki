# Cisco Access List Command line
## Create Access list and add rules
* From Global Configuration
* ip acces-list standard [name]
* Rules:
   * deny host [Host ID] - Denies a specfic IP address
   * deny [Network ID] [Wildcard Mask] - Denies an entire network
   * permit any - **Important:** Cisco will automatically block anything that does not match the rules set and treat it as a whitelist without this command

## Apply Access List to an interface
* interface [interface]
* ip access-group [name] {in/out} - Pay attention to in/out, whether traffic is going to be coming in or if it will be heading out when this access-list applies