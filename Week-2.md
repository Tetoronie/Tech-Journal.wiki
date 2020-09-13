# Week 2 - Linux Hardening Assignment

### Add a Firewall rule for port 80 incoming UFW
* _ufw allow 80_
* allows all traffic on port 80
![](https://github.com/Tetoronie/Tech-Journal/blob/master/SEC-300-week2%20-1.PNG)

###  Deny the IP address 192.168.6.70 from accessing your host using ufw
* _ufw deny from 192.168.6.70_
* denies traffic from the specific IP address
![](https://github.com/Tetoronie/Tech-Journal/blob/master/SEC-300-week2%20-2.PNG)

### Install Logwatch and postfix
* _apt install logwatch_
* Logwatch is a tool for log-monitoring that can go through logs from any given period of time, and provide a report with the details requested. Postfix is a mail server that comes with logwatch, useful for e-mailing logs to administrators.

### Create three new users: Joe, Tracy, and Linda
* _useradd {Joe,Tracy,Linda}_
* adds all three users
* _passwd Joe_
* add a password to the user; done for all three users
![Users Added](https://github.com/Tetoronie/Tech-Journal/blob/master/SEC-300-week2%20-4.PNG)

### Update sudo to create MAILADMIN, WEBADMIN, POWERUSER user alias and MANAGEMAIL, MANAGEWEB, WEBSOCKETS command alias
* _User_Alias MAILADMIN = Linda_
* _Cmnd_Alias MANAGEMAIL = _
* creates a user alias or command alias; repeat for each needed alias
![Portion of Sudoers file](https://github.com/Tetoronie/Tech-Journal/blob/master/SEC-300-week2%20-5.PNG)



[Sudo File](https://github.com/Tetoronie/Tech-Journal/blob/master/sudo.txt)