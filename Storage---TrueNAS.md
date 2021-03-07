# TrueNAS storage
3/5/2021

## Creating ISCSI and NFS share in TrueNAS
Within the TrueNAS interface, navigate to the 'Services' tab. Turn on both the 'NFS' and 'ISCSI' services and set them to start automatically.

Next navigate to 'Pools' under the 'Storage' tab. For this, we will be creating two pools, one for NFS and one for ISCSI. Click the 'Add' button and create a new pool, giving it an appropriate name and in this case, add 3 of the 6 drives for each pool. Once finished with that we should have two pools named 'NFS' and 'ISCSI'. 

On the 'Pools' page click the three dots next to your new pool and 'add Zvol'. Give it a name and select a size. I selected 72 GB for each Zvol. Create another Zvol for the other pool.

Next we can create our shares, starting with ISCSI. Navigate to the 'Shares' menu and select 'Block Shares(ISCSI)'. Click the 'Wizard' button in the top right.

Give the share a name and under 'Device' select the ISCSI ZVOL created earlier. Hit Next. Create a new portal. For now, we can set the portal authentication method to 'None' and then set the ip address to '10.0.17.55' to set it to listen on its IP. We also leave the 'Initiators' page as is and finish up our share.

## NFS Share
In the same 'Sharing' menu, select 'Unix Shares (NFS)'. Here we can create our NFS share. Add a new share. At the top select the path for this share, making sure to select the 'NFS' pool created earlier. Below a description can be set if wanted. There is also the 'All Dirs' option that mounts any subdirectories within in the share as well. Under advanced options, there are options to set permissions, and authorized networks/hosts and also read only options. For this lab, none of this needs to be modified. Click submit when done.

