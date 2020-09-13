# Week 2 - Linux Hardening Assignment

### Add a Firewall rule for port 80 incoming UFW
* _ufw allow 80_
* allows all traffic on port 80

###  Deny the IP address 192.168.6.70 from accessing your host using ufw
* _ufw deny from 192.168.6.70_
* denies traffic from the specific IP address

### Install Logwatch and postfix
* _apt install logwatch_
* Logwatch is a tool for log-monitoring that can go through logs from any given period of time, and provide a report with the details requested. Postfix is a mail server that comes with logwatch, useful for e-mailing logs to administrators.

### Create three new users: Joe, Tracy, and Linda
* _useradd {Joe,Tracy,Linda}_
* adds all three users
* _passwd Joe_
* add a password to the user; done for all three users
![Users Added](https://drive.google.com/file/d/1d5SZjFNKZY0Noe2pVoBGQqfG578yQXfa/view?usp=sharing)

### Update sudo to create MAILADMIN, WEBADMIN, POWERUSER user alias and MANAGEMAIL, MANAGEWEB, WEBSOCKETS command alias
* _User_Alias MAILADMIN = Linda_
* _Cmnd_Alias MANAGEMAIL = _
* creates a user alias or command alias; repeat for each needed alias



[https://drive.google.com/file/d/1_zQG_elElEUuceNbe_RFLGZo39tNqJ9p/view?usp=sharing](Sudo File)