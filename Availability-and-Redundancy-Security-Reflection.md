## 1. 
### Problem
Group replication is not configured to use SSL, meaning database replication traffic is unencrypted
### Solution
Configure mysql to use SSL for group replication. This is built into mysql and requires enabling "SSL_mode" and modifying the config file to have certificate locations and information.

## 2.
### Problem
osTicket requires a single database user to be able to read and write to the database. This is input at installation. Because of this, all the databases must use the same user credentials so osTicket can write to whichever one is the current primary. Obtaining the password from any of the 5 systems would mean all three of the databases are compromised.
### Solution
Create and use a strong password across all three databases that is difficult to crack or brute-force. Also encrypt communication between the databases and webservers so it is not being passed in cleartext over the network.

## 3.
### Problem
Database and its users are allowed to connect and make SQL queries from any IP. This allows any potentially compromised boxes to query the databases.
### Solution
Restrict the allowed IPs for making SQL queries to the databases, only the webservers really need to query the database. Further, restrict certain firewalls by blocking the ports set on the SQL databases to ensure certain addresses or networks cannot query the databases.