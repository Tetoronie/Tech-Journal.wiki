## Unmount shares

Within the vSphere Client, go to the 'Storage' menu. Find both of your datastores from TrueNAS. Under the actions menu for the NFS and ISCSI shares, select 'Unmount Datastore'. Select all of the hosts to unmount it.

On each ESXI host, go to 'Configure' > 'Storage' > 'Storage Adapters'. Find the ISCSI adapter created for the ISCSI datastore. In the properties tab of the adapter, click 'Disable'. Each host then needs to be rebooted for the adapter to be removed. Once rebooted, remove the vSan VMKernal adapter under the networking configuration of each host.

On the physical host, browse to 'Storage' > 'Adapters'. Configure the ISCSI adapter and disable it.