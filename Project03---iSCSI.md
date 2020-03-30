## iSCSI Project Overview:
### Description:
_iSCSI, or **I**nternet **S**mall **C**omputer **S**ystems **I**nterface, is a TCP layer protocol that allows for servers to transfer data to and from a central server.  The **target** server is the machine that actually houses the storage data in the form of disk images.  An **initiator** server can connect to the **target** server in order to view, read, and/or write to the disk.  That said, generally only one **initiator** server can be connected to the **target** at a time, as data corruption may occur otherwise.  This can be done with Windows Server 2016 machines, and the use of Server Manager._
### Structure:
* **3** _Microsoft Windows Server 2016 machines_
* **1** _PfSense Firewall machine_
* **1** _Microsoft Windows 10 machine (optional - but not used for iSCSI)_
#### Networking:
* __