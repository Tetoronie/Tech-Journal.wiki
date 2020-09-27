## Using Windows Applocker to restrict unauthorized programs

* Windows Applocker lets the system admin prevent unknown executables, dlls, installers and scripts from being run.
* Open Windows local security policy and navigate to "Application Control Protocols" then "AppLocker"
* Click "Configure rule enforcement"
* ![](https://github.com/Tetoronie/Tech-Journal/blob/master/SEC-300-Week4-8.PNG)
* Check each setting and either set to audit or enforce
* * Enforce mode can break many unexpected apps and should be setup carefully

### Enable the Application Identity Service
* This service is required for AppLocker to work
* ![](https://github.com/Tetoronie/Tech-Journal/blob/master/SEC-300-Week4-2.PNG)
* ![](https://github.com/Tetoronie/Tech-Journal/blob/master/SEC-300-Week4-3.PNG)

### Using the rules
* Default rules can be created by right clicking the empty space in AppLocker
* These rules allow administrators to bypass AppLocker and also run programs in the windows and program files folders
* A custom rule here was created to allow users to run executables from the "Apps" folder in their "Downloads" folder
* ![](https://github.com/Tetoronie/Tech-Journal/blob/master/SEC-300-Week4-1.PNG)
* ![](https://github.com/Tetoronie/Tech-Journal/blob/master/SEC-300-Week4-4.PNG)
* ![](https://github.com/Tetoronie/Tech-Journal/blob/master/SEC-300-Week4-5.PNG)
* Create a new non-admin user to test AppLocker and the rules
* A portable executable program was downloaded and run from the "Documents" folder of the new user
* ![](https://github.com/Tetoronie/Tech-Journal/blob/master/SEC-300-Week4-6.PNG)
* It does not run and creates a log event showing it was prevented by AppLocker
* Next it was placed in the "Apps" folder in "Downloads"
* ![](https://github.com/Tetoronie/Tech-Journal/blob/master/SEC-300-Week4-7.PNG)
* This time it is allowed to run and creates a log event, because this was the folder we specified in the AppLocker rules
