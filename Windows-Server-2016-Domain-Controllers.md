# Windows Server 2016 Domain Controller Configurations
_The domain controllers serve as the actual server that houses the domain forest - basically all of the information needed for the domain to operate as intended.  In this situation, there are two of them.  This is to allow for redundancy, so that if the primary domain controller goes down for any reason, the backup domain controller is still active so that network features are still accessible._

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

## Installation of ADDS