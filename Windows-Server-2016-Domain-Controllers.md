# Windows Server 2016 Domain Controller Configurations
_The domain controllers serve as the actual server that houses the domain forest - basically all of the information needed for the domain to operate as intended.  In this situation, there are two of them.  This is to allow for redundancy, so that if the primary domain controller goes down for any reason, the backup domain controller is still active so that network features are still accessible._

**Configuration of dc01**
_Using sconfig for network and host settings:_
* 