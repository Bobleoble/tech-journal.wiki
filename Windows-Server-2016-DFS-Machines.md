# Windows Server 2016 Distributed File System Configurations
_These two machines are used to house data for the other machines on the network to access.  In the case of this network, their ultimate purpose is to provide storage for Roaming Profiles._


## Network Configuration
**dfs01 configuration**
* Hostname: **dfs01-unlucky**
* IP Address: **10.0.5.50**
* Primary DNS Address: **10.0.5.5**
* Alternate DNS Address: **10.0.5.6**
* Domain: unlucky.local

**dfs02 configuration**
* Hostname: **dfs02-unlucky**
* IP Address: **10.0.5.51**
* Primary DNS Address: **10.0.5.5**
* Alternate DNS Address: **10.0.5.6**
* Domain: unlucky.local