# Week 3 - Windows Hardening

## Local System Password Policies
* Password polices can be changed in the Local Security Policy app
* Settings like password age, length, and history can be changed here
* ![](https://github.com/Tetoronie/Tech-Journal/blob/master/SEC-300-week3-1.1.PNG)
* Lockout settings can also be changed to configure how long to lock an account after a number of failed attempts
* ![](https://github.com/Tetoronie/Tech-Journal/blob/master/SEC-300-week3-1.2.PNG)
* A system warning message can also be created to warn the user. This is found under the 'Security Options' tab
* ![](https://github.com/Tetoronie/Tech-Journal/blob/master/SEC-300-week3-2.PNG)
* It is also a good idea to rename the Administrator and Guest accounts to hide them from attackers. This is also found in the 'Security Options' tab
* ![](https://github.com/Tetoronie/Tech-Journal/blob/master/SEC-300-week3-3.PNG)

## Controlled Folder Access
* In Windows Defender, controlled folder access can be configured to prevent unknown and untrusted applications from writing to defined folders.
* This will cause an error and alert the user when an app tries to write to them.
* This script was used to test this by writing to the Documents folder. When ran it generates an error and Windows Defender sends out an alert.
* ![](https://github.com/Tetoronie/Tech-Journal/blob/master/SEC-300-week3-4.PNG)
* Another test of trying to save a file with the word processor, BabelPad. It fails to save because of the controlled access.
* ![](https://github.com/Tetoronie/Tech-Journal/blob/master/SEC-300-week3-4a.PNG)

### Allowing access through controlled folder access
* Controlled Folder access can be configured to let any application through that you trust.
* This is done through Windows Defender > 'Virus & Threat Protection' > "Controlled Folder Access"
* BabelPad is added to this list to allow it to save files to our controlled folders
* ![](https://github.com/Tetoronie/Tech-Journal/blob/master/SEC-300-week3-5.1.PNG)
* Now it can successfully save files
* ![](https://github.com/Tetoronie/Tech-Journal/blob/master/SEC-300-week3-5.2.PNG)


