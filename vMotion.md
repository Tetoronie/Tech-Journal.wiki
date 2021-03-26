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


# Migrating VMs
* Browse to powered on VM
* Under action menu, select 'Migrate'
* Change migration type to 'Change both compute resource and storage'
* Select compute resource and datastore of the host you are migrating to
* Network can stay the same
* vMotion priority set to 'Schedule with high priority'


When the migration begins a task will appear on the bottom of the screen called 'Relocate Virtual Machine'. The progress bar will show the progress of this task. During this process your VM should stay powered on and have no change in power state if configured correctly. The VM console may disconnect briefly but can be refreshed if needed to resume once migrated. The migrated VMs summary should change to reflect the new host and datastore.