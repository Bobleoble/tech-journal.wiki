# Milestone 1
## Machine Configuration
_The Firewall (fw1) was configured as a standard Pfsense machine.  Both wk1 and wk2 are not necessary to the network configuration other than testing, and are standard Windows machines connected to a domain.  Said domain is created on dc1, the Primary Domain Controller, with dc2 being the Backup Domain Controller in the event that dc1 goes down.  The mgmt1 server is a Windows server and is in control of both dc1 and dc2, both of which are also Windows servers.  The Primary DNS for all machines other than Domain Controllers must be the address of the Primary Domain Controller, dc1, with the Alternative DNS being the address of the Backup Domain Controller, dc2._
### Machine Addresses:
* **fw1**: 10.0.5.2
* **wk1**: 10.0.5.50
* **wk2**: 10.0.5.51
* **dc1**: 10.0.5.5
* **dc2**: 10.0.5.6
* **mgmt1**: 10.0.5.10
### dc1 Address Configuration:
* IP Address: 10.0.5.5
* Subnet Mask: 255.255.255.0
* Default Gateway: 10.0.5.2
* Primary DNS: 10.0.5.6
* Alternative DNS: 127.0.0.1
### dc2 Address Configuration:
* IP Address: 10.0.5.6
* Subnet Mask: 255.255.255.0
* Default Gateway: 10.0.5.2
* Primary DNS: 10.0.5.5
* Alternative DNS: 127.0.0.1
### Configuring dc1 as Primary Domain Controller:
* After network settings are configured, start a Powershell session.
* Use the command: `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools` to install ADDS
* Create a forest by using the command: `Install-ADDSForest -DomainName [domain.local]`
* Join the domain on all of the machines.
### Configuring dc2 as Backup Domain Controller:
* Add dc2 to the domain previously created.
* On mgmt1, using Server Manager, add dc2 to the list of servers, and install the ADDS role on it.
* Once complete, Server Manager will prompt you to **Promote this server to a domain controller**.  Select it.
* In the menu that appears, select **Add a domain controller to an existing domain**, and **Change** the current credentials to match dc1 administrator information.  Select Next.
* Keep the default settings, but create a DSRM password.  Click Next all the way through to the Prerequisites Check.
* Assuming everything passes the check, select Install.
* Now, as long as the Alternative DNS is set to the IP Address of the Backup Domain Controller, if dc1 goes down, there will still be a Domain Controller active.

| Requirement/POC  | Test | Expected Results | Actual Results | Pass/Fail |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1. | We turned off DC1 and logged into W1 and W2, then turned DC1 back on, turned DC2 off and logged into W1 and W2, showing the redundancy of ADDS if either went down. | Login to WKS1 and WKS2 should be successful as the other domain controller should take over for the one that went down. |  |  |
| DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1. | Turn off DHCP1, and from cmd on WK1 ipconfig/release and ipconfig/renew, then ipconfig to show DHCP's redundancy | Should be able to release and renew current IP configuration and DHCP should be able to assign a new IP to the machine while one of the DHCP's is down. |     |     |
| MGMT2 will be an Ansible controller system that can control your entire domain (including the firewall), with the exception of Windows workstations. You should be able to run interactive commands against all these systems. |   |  |  |