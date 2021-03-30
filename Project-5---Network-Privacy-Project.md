## ZeroTier
ZeroTier is a global peer to peer network.


### Install your own zero tier network manager
First, install ZeroTier-One as per the instructions on the [download](https://www.zerotier.com/download/) page. On linux it is a simple as:
```
curl -s https://install.zerotier.com | sudo bash
```

https://github.com/key-networks/ztncui

# 1. Install a package with repository for your system:
# On CentOS, install package centos-release-scl available in CentOS repository:
$ sudo yum install centos-release-scl-rh

# On RHEL, enable RHSCL repository for you system:
$ sudo yum-config-manager --enable rhel-server-rhscl-7-rpms

# 2. Install the collection:
$ sudo yum install rh-nodejs12

# 3. Start using software collections:
$ scl enable rh-nodejs12 bash