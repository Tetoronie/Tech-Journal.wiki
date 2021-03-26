VMWare vMotion is a feature that enables the live migration of virtual machines from one physical host to another with zero downtime.

# Configuring hosts for vMotion

* vMotion VMKernal adapter on each host
* Clustered ESXI hosts
* Enable DRS, set to fully automated

## vMotion VMKernal Adapters
* In vSphere, configure ESXI host
* Networking > VMKernal adapters > 'Add Networking...'
* Select 'VMkernal Network Adatper'
* Select existing standard switch > vSwitch0
* Label vMotion
* Enable service 'vMotion'
* Configure IPv4 Settings
* * IP: 10.0.17.30
* * Gateway: 10.0.17.2
* Finish

Repeat for each host, and modifying IP address for each host

## Enable DRS

* Configure Cluster
* Services > vSphere DRS
* Click edit in top left
* Switch on DRS
* Verify "Automation Level" is set to "Fully Automated"



