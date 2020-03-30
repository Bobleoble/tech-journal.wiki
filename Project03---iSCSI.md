## iSCSI Project Overview:
### Description:
_iSCSI, or **I**nternet **S**mall **C**omputer **S**ystems **I**nterface, is a TCP layer protocol that allows for servers to transfer data to and from a central server.  The **target** server is the machine that actually houses the storage data in the form of disk images.  An **initiator** server can connect to the **target** server in order to view, read, and/or write to the disk.  That said, generally only one **initiator** server can be connected to the **target** at a time, as data corruption may occur otherwise.  This can be done with Windows Server 2016 machines, and the use of Server Manager._
### Structure:
* **3** Microsoft Windows Server 2016 machines
* **1** PfSense Firewall machine (optional - but not used for iSCSI)
* **1** Microsoft Windows 10 Workstation machine (optional - but not used for iSCSI)
#### Networking:
* iSCSI Target Server: **10.0.5.5**
* iSCSI Initiator Server (1): **10.0.5.7**
* iSCSI Initiator Server (2): **10.0.5.9**
* Pfsense Firewall: **10.0.5.2**
* Windows 10 Workstation: **10.0.5.100**
_Ensure that the machines have a valid Default Gateway and DNS.  In our case, this was **10.0.5.2** and **10.0.5.5**._