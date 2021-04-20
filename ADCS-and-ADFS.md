## Create Certificate Template
* Open up the Certificate Authority management interface
* Right click 'Certificate Templates' > Manage
* Find "Workstation Authentication" Right click, Duplicate
* Modify the name in the 'General' tab and the validity period
* Check off both tick boxes in "General tab
* In the 'Security' tab, Select 'Domain Computers'
* Check off 'Read' and 'Autoenroll' for allow
* In the extensions tab, edit 'Application Policies'
* Add 'Server Authentication'
* In subject name, check off 'DNS name'
* Apply and finish

**AutoEnroll**

Open group policy on the domain controller. Create a new group policy for auto enrollment.
* Edit the group policy
* Navigate to Computer Configuration > Policies > Windows Settings > Security Settings > Public Key Policies
* Edit "Certificate Services Client - Certificate Enrollment Policy" and enable
* Edit "Certificate Services Client - Auto-Enrollment"
* Tick off both check boxes and apply
* Close the GPO and enforce it


Check back in the Certificate Authority. Certificates should be auto issued under "Issues Certificates"

## Federated Services
* Install the Active Directory Federation Services role
* Configure after install
* Create First federation server
* Sign in using a service account