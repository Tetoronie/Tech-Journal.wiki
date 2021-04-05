## ZeroTier
ZeroTier is a global peer to peer network. This allows for workstations around the world and behind various layers of NAT and protection to communicate as if they were on a LAN. It is similar to wireguard in that it is quite simple to configure, lightweight and only routes traffic intended for the VPN through the VPN unless configured otherwise. 

ZeroTier networks are configured on Zerotier network controllers. ZeroTier hosts plenty of them and you can use them for free or pay for access to features such as user management. Zerotier also supports setting up your own stand alone network controller. The ZeroTier network controller user interface (ztncui) created by third-party key networks makes the standalone network controller setup and management easy by creating a custom web interface. This can be used to reduce dependency on ZeroTier infrastructure and increase privacy.


### Install your own zero tier network manager
First, install ZeroTier-One as per the instructions on the [download](https://www.zerotier.com/download/) page. On linux it is a simple as:
```
curl -s https://install.zerotier.com | sudo bash
```


### Install dependencies for ZTNCUI
On Ubuntu:
```
curl -fsSL https://deb.nodesource.com/setup_14.x | sudo -E bash -
sudo apt install nodejs -y


sudo apt install g++
sudo npm install -g node-gyp
sudo apt install argon2
sudo apt install make
```

### Install ZTNCUI
```
git clone https://github.com/key-networks/ztncui
cd ztncui/src
npm install
```
Configure permissions:
```
sudo usermod -aG zerotier-one <username>
sudo chmod g+r /var/lib/zerotier-one/authtoken.secret
```

Copy your password file to prevent pull updates from git from overwriting passwords:
```
cp -v ztncui/src/etc/default.passwd ztncui/src/etc/passwd
```

With that configuration done, start the server with **npm start** while inside the ztncui/src/ directory. The server starts on localhost:3000 by default.

The default log is admin:password which will then prompt you to change the password. Once logged in, the web interface is similar to the zerotier web interface.

## Creating a network
In the top bar, select 'Add Network' and give it a name.

Select 'Easy Setup' in the network to configure IPv4 Addressing, or have it randomly generate a network for you. If needed, you can configure other settings like default routes or DNS. Otherwise, connect a peer to the network by copying the network ID into the GUI on Windows or on linux, use the command `zerotier-cli join {network ID}`.


## Refrences
* https://github.com/key-networks/ztncui
* https://key-networks.com/ztncui/
* https://zerotier.com/manual/