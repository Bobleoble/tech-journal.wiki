### Server 2019
* Change network adapter 1 for **ad01** to LAn-felix.workman
* Use Defaults except:
* Product Key -> Later
* Admin Password
* **Server Manager** from Start Menu
* Go to Local Server
* Set the Following in ethernet properties:
* IP Address: **10.0.5.5**
* Netmask: **255.255.255.0**
* Gateway: **10.0.5.2** (make sure fw01 is up)
* DNS: **10.0.5.2**
* If discover dialogue appears, select **yes**
* Time should be UTC-5:00 Eastern Time
* Computer name: **ad01-felix**
* **Reboot**
* whoami, and ping google.com to check if everything works
### ADDS if it isn't installed
* Open Server Manager, in Manage menu, select **Add Roles and Features**
* Active Directory Domain Services -> Add Features
* When in Server Roles, Pick Active Directory Domain Services (checkmark)
* Choose Restart Destination Server option, and select yes on confirmation dialogue
* Click red flag with ! and click **promote this server to a domain controller**
* Go to deploy configuration and select **add new forest**
* root domain name: felix.local
* DSRM password set
* Lengthy Reboot RIP
* Server Manager -> DNS -> AD01 Context Menu, select DNS Manager
* Find and expand forward lookup zone
* Select felix.local
* Select New Host (A or AAAA)
* Name: **fw01-felix**
* IP address: **10.0.5.2**
* Check Create Associated pointer record
* Select Add Host, and ignore error
* Select Reverse Lookup Zones, right click, and New Zone
* Click next until Network ID -> 10.0.5.
* Follow Instructions until finished
* Click on fw01-felix
* Select box for Update associated pointer record
* Click Apply and Ok
* Do the same for ad01-felix
* Check that they're in the Reverse Lookup Zones
* Server Manager -> AD DS -> select AD01-FELIX -> Active Directory Users and Computers
* felix.local -> users -> new -> user
* Create Admin Account
* First name: Felix
* Last name: Workman
* Full name: Felix Workman (ADM)
* User logon name: felix.workman-adm
* Finish making user -> right click -> add to group
* Object: **Domain Admins**
* Do that again, but make felix.workman, and not admin
### wks01 joining felix.local
* Go to IPv4 Properties
* Preferred DNS server: **10.0.5.5**
* Ping fw01-felix.felix.local
* Ping felix.local
* Computer Name/Domain Changes -> Domain: **felix**
* Sign in with felix.workman-adm
* Restart wks01
## [[Linux Configuration Guide]]