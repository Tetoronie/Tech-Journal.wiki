# Overview
I chose to use the application osTicket for this lab, which has a web interface for a ticketing system, and uses databases to store most of its data.

## Pre-Setup
Three new ubuntu servers were provided to be used as the redundant database systems. I placed each of these systems on the LAN. I set up the networking of each system with Netplan and gave them the IPs of 10.0.5.21, 10.0.5.22, 10.0.5.23. and I also gave them the hostnames of db01, db02, db03.

With the networking setup we can move on.

# Setting up the webservers
OsTicket can be downloaded from the website or github. I chose to download the program from the website and then transfer the files over to the webservers with SCP.

First download and unzip the files within the downloaded zip. We only need the `upload` folder. Copy that over to the webservers:

`scp -r upload/ admin@10.0.5.100:/home/admin/`

Then on the webservers, we copy that folder over to the `/var/www/html/` folder and rename it to "osTicket" at the same time:

`sudo cp -r upload/ /var/www/html/osTicket`

We also need to install php on the webservers. We need php 7.2 or greater for osTicket so we must do a few extra steps. This can be done with:

```
sudo yum install epel-release –y
sudo yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm
sudo yum-config-manager ––enable remi–php72
sudo yum install php php-common php-mysql -y
```

# Setting up the databases
The database servers need mysql to be installed. This is done with:

` sudo apt install mysql-server -y`

Set the password and other security settings with:

` sudo mysql_secure_installation`

Open MySQL, Create a user and grant privileges with:
```
sudo mysql
CREATE USER 'USER'@localhost IDENTIFIED BY 'PASSWORD';
GRANT PRIVILEGE ON database.table TO 'USER'@localhost;
```
## Redundancy
MySQL Replication can be used to achieve redundancy across our database servers.