## ZeroTier
ZeroTier is a global peer to peer network.


### Install your own zero tier network manager
First, install ZeroTier-One as per the instructions on the [download](https://www.zerotier.com/download/) page. On linux it is a simple as:
```
curl -s https://install.zerotier.com | sudo bash
```

https://github.com/key-networks/ztncui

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

# Configure permissions
sudo usermod -aG zerotier-one <username>
sudo chmod g+r /var/lib/zerotier-one/authtoken.secret

```