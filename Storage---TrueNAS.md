# TrueNAS storage
3/5/2021

## Creating ISCSI and NFS share in TrueNAS
Within the TrueNAS interface, navigate to the 'Services' tab. Turn on both the 'NFS' and 'ISCSI' services and set them to start automatically.

Next navigate to 'Pools' under the 'Storage' tab. For this, we will be creating two pools, one for NFS and one for ISCSI. Click the 'Add' button and create a new pool, giving it an appropriate name and in this case, add 3 of the 6 drives for each pool. Once finished with that we should have two pools named 'NFS' and 'ISCSI'. 