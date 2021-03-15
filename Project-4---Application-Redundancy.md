# Overview
I chose to use the application osTicket for this lab, which has a web interface for a ticketing system, and uses databases to store most of its data.

## Pre-Setup
Three new ubuntu servers were provided to be used as the redundant database systems. I placed each of these systems on the LAN. I set up the networking of each system with Netplan and gave them the IPs of 10.0.5.21, 10.0.5.22, 10.0.5.23. and I also gave them the hostnames of db01, db02, db03.

With the networking setup we can move on.

# Setting up the webservers
OsTicket can be downloaded from the website or github. I chose to download the program from the website and then transfer the files over to the webservers with SCP. We only need to transfer the files of osTicket to one webserver, because we will be transfering the files over to the other after the install to replicate it.

First download and unzip the files within the downloaded zip. We only need the `upload` folder. Copy that over to one of the webservers:

`scp -r upload/ admin@10.0.5.100:/home/admin/`

Then on the webserver, we copy that folder over to the `/var/www/html/` folder and rename it to "osTicket" at the same time:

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

` sudo apt install mysql-server mysql-client -y`

Set the password and other security settings with:

` sudo mysql_secure_installation`

Open MySQL, Create a user for osTicket and grant privileges with:
Now we need to create a database and a user with privileges for osTicket.
```
sudo mysql
CREATE database osTicket;
CREATE USER 'osticket'@'%' IDENTIFIED BY 'PASSWORD';
GRANT ALL PRIVILEGEs ON *.* TO 'osticket'@'%';
ALTER USER 'osticket'@'%' IDENTIFIED WITH mysql_native_password BY 'PASSWORD';
```

This user must be the same across all the databases for OsTicket to be able to communicate with all of them.

## Redundancy and Replication
Before setting up redundancy and replication within MySQL, we need to use a program like **keepalived** to bind the three databases to a single virtual IP. Setting up keepalive is simple:
* `sudo apt install keepalived -y`
* Create and edit file **/etc/keepalived/keepalived.conf**
* [Sample keepalive config](https://github.com/Tetoronie/Tech-Journal/blob/master/DatabaseRedundancy/keepalived.conf)
* Repeat this across each database, modifying the peers and priority

MySQL Replication can be used to achieve redundancy across our database servers. We will be using multi-primary, which means that any of the servers have the ability to write to the database, rather than only one master being able to make changes to the database in a typical master-slave system.

First create a user that will be used for redundancy
`GRANT REPLICATION SLAVE ON *.* TO 'osticket'@'%'`

Edit the file `my.cnf` found at `/etc/mysql/` and add all the lines found [here](https://github.com/Tetoronie/Tech-Journal/blob/master/DatabaseRedundancy/my.cnf) to the bottom of `my.cnf`. Modify the IPs for your systems. Within the host specific configuration at the bottom, ensure each host has a different `server_id` and `report_host` is set to the host IP of that system.

`CHANGE MASTER TO MASTER_USER='osticket', MASTER_PASSWORD='password' FOR CHANNEL 'group_replication_recovery';`

`INSTALL PLUGIN group_replication SONAME 'group_replication.so';`

Ensure the plugin is installed with `SHOW PLUGINS;` and look for **group_replication** at the bottom.

Repeat these steps for each database host.

### Starting the redundancy group
On the first system to join the group, these commands are needed:
```
SET GLOBAL group_replication_bootstrap_group=ON;
START GROUP_REPLICATION;
SET GLOBAL group_replication_bootstrap_group=OFF;
```
After initializing the first database, we only need to start group replication on the others:

`START GROUP_REPLICATION;`

To check that they are all connected, run:

`SELECT * FROM performance_schema.replication_group_members;`

The three hosts should appear with their IP address and the 'MEMBER_STATE' should be 'ONLINE' if set up correctly. Now any created databases should be replicated over to the other databases.

# osTicket install
Before install we need to create a database for osTicket to install to and populate. We will create a databse called 'osTicket' in mysql:

`create database osTicket;`

This should replicate to the other databases as well.

To install browse to your webserver: `http:/'webserver'/osTicket`. OsTicket will guide you through most of the process, providing steps and commands needed to be performed. It will ask you to copy a config file and then give it read/write permissions. You will also input a the database name and the database user which we created earlier. After doing this, it is likely that it will still not work. This is because of SELinux. To get around this we can simple disable it for now.

To disable SELinux, browse to _/etc/selinux/_
Modify the file _config_ and change the line `SELINUX=enabled` to `SELINUX=permissive`, then run the command `sudo setenforce 0`. This should allow you to proceed with the osTicket install.

With the setup complete on one webserver we only need to copy the osTicket files over to the other. This is done with:
* On the first webserver:
* `sudo scp -R /var/www/html/osTicket admin@10.0.5.101:/home/admin`
* On the second webserver:
* `sudo cp -R /home/admin/osTicket /var/www/html/osTicket`

You may have to modify SELinux as we did before to get it working on the second webserver

# Reflection
I learned a lot with databases and MySQL in this project and it is nice to have to brush up on my SQL syntax. At first I was looking into using a third party software called 'ClusterControl' to achieve redundancy and replication with the databases. It has a web interface that looked like it would make it quite simple. However after running into some install issues, I discovered that MySQL had its own built in group replication that looked much simpler. Another problem with this is that osTicket stores most of its data in the database, including most of its configurations/settings. This can become a problem in some cases when trying to distinguish the webservers from each other. With this setup there is not much way of avoiding that issue, although it was not much of an issue either way.

# References
* https://www.digitalocean.com/community/tutorials/how-to-configure-mysql-group-replication-on-ubuntu-16-04
* https://dev.mysql.com/doc/refman/8.0/en/group-replication.html