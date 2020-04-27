# Windows Server 2016 Domain Controller Configurations
_The Domain Controllers serve as the actual server that houses the Domain Forest - basically all of the information needed for the domain to operate as intended.  In this situation, there are two of them.  This is to allow for redundancy, so that if the Primary Domain Controller (dc01) goes down for any reason, the Backup Domain Controller (dc02) is still active so that network features are still accessible._

## Network Configuration
**Configuration of dc01 using _sconfig_ for network and host settings:**
* IP Address: **10.0.5.5**
* Default Gateway: **10.0.5.2**
* Primary DNS Server: **10.0.5.6**
* Alternate DNS Server: **127.0.0.1**
* Domain: **unlucky.local** - It'll ask if a hostname change is wanted - **YES**
* Hostname: **dc01-unlucky**

**Configuration of dc02 using _sconfig_ for network and host settings:**
* IP Address: **10.0.5.6**
* Default Gateway: **10.0.5.2**
* Primary DNS Server: **10.0.5.5**
* Alternate DNS Server: **127.0.0.1**
* Domain: **unlucky.local** - It'll ask if a hostname change is wanted - **YES**
* Hostname: **dc02-unlucky**

## Installation of ADDS on dc01
* Open a powershell session with the `powershell` command.
* Install ADDS with `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`.
* Install Forest with `Install-ADDSForest -DomainName unlucky.local`.

## Setting dc02 up as Backup Domain Controller
* Add dc02 to the domain previously created.
* On mgmt01, using Server Manager, add dc02 to the list of servers, and install the ADDS role on it.
* Once complete, Server Manager will prompt you to **Promote this server to a domain controller**.  Select it.
* In the menu that appears, select **Add a domain controller to an existing domain**, and **Change** the current credentials to match dc01 administrator information.  Select Next.
* Keep the default settings, but create a DSRM password.  Click Next all the way through to the Prerequisites Check.
* Assuming everything passes the check, select Install.