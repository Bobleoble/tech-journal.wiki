## iSCSI Project Overview:
### Description:
_iSCSI, or **I**nternet **S**mall **C**omputer **S**ystems **I**nterface, is a TCP layer protocol that allows for servers to transfer data to and from a central server.  The **target** server is the machine that actually houses the storage data in the form of disk images.  An **initiator** server can connect to the **target** server in order to view, read, and/or write to the disk.  That said, generally only one **initiator** server can be connected to the **target** at a time, as data corruption may occur otherwise.  This can be done with Windows Server 2016 machines, and the use of Server Manager._
### Structure:
* **3** Microsoft Windows Server 2016 machines
* **1** PfSense Firewall machine (optional - but not used for iSCSI)
* **1** Microsoft Windows 10 Workstation machine (optional - but not used for iSCSI)
### Networking:
* iSCSI Target Server: **10.0.5.5** -> srv01
* iSCSI Initiator Server (1): **10.0.5.7** -> srv02
* iSCSI Initiator Server (2): **10.0.5.9** -> srv03
* Pfsense Firewall: **10.0.5.2** -> fw01
* Windows 10 Workstation: **10.0.5.100** -> wks01

_Ensure that the machines have a valid Default Gateway and DNS.  In our case, this was **10.0.5.2** and **10.0.5.5**._
## iSCSI Build Guide:
### Install iSCSI Target Server:
* Choose a valid server machine to do this on.  Needing to change it in the future is a pain.
* On Server Manager, on that machine, go to **Tools -> iSCSI**.  This will open the Add Roles and Features Wizard with the relevant iSCSI options for a target server.  Then, run through the wizard and complete the install.
* After that, an iSCSI page will be visible as one of the far left options on Server Manager.  Select it, and choose _To create an iSCSI virtual disk, start the New iSCSI Virtual Disk Wizard_.  It will be hard to miss.
* Select a target disk, for example the **C:** drive, and select Next.
* Choose a disk name, for example **Data**, add an optional description, and then select Next again.
* Now, pick the size for the disk.  A good test size would be 10 GB.  A **Fixed Size** is recommended when the size is lower, but a **Dynamically Expanding** drive is good for low intensity, large size drives.  Click Next.
* If an existing iSCSI target doesn't already exist, select **New iSCSI target**, and click Next. Then, enter a name, and select Next again.
* This is where you have to grant access for servers to become an initiator, and therefore connect to the target.  Select **Add**, and choose **Enter a value for the selected type** at the bottom.  Change the type to **IP Address**, and enter them.  For example, **10.0.5.7** and **10.0.5.9**, each entered separately.  Press OK, and then finish the wizard by just continuing on.
* The target server has now been fully configured!  Good Work!
### Setting up Initiator(s):
* Log in to the other machine being used as a server, and prepare to configure it by opening Server Manager.
* Go to **Tools -> iSCSI Initiator**.  If you are prompted by a dialogue, select **Yes**.
* Now, select the **Discovery** tab at the top of the menu.  Select **Discover Portal**, and enter the **IP Address** or the iSCSI target server.  For example, **10.0.5.2**, with the default port of **3260**.  Select advanced, and set the Local adapter to **Microsoft iSCSI Initiator**, and the Initiator IP to the IP of the server being used.  For example, 10.0.5.7.  Click OK, and then OK again to exit the Discover Portal.
* Go to the **Targets** tab at the top of the menu.  Here, there should be a Discovered target in the center of the menu.  Select it, and click **Connect**.  Select advanced, and ensure that the Local adapter is set to **Microsoft iSCSI Initiator**, the Initiator IP is the IP of the server being used (10.0.5.7), and the Target portal IP is the target server's IP (10.0.5.5).  Click OK, and then OK again.
* Select the **Volumes and Devices**, and select **Auto Configure** towards the bottom of the menu.  Click OK to close the Initiator Properties menu.
### Creating a Volume:
* On the iSCSI Initiator select **File and Storage Services** and click on **Disks**.  There should be a disk that has the Bus Type of iSCSI, with the size of the drive created previously.
* Right click it, and select **Bring Online**.  If there is a dialogue, select **Yes**.  Right click it again, and select **Initialize**.  Click on **Yes** once again.
* In the bottom right of Server Manager, in the Volumes section, select _To create a volume, start the New Volume Wizard_.
* Select Next, select the disk being used for iSCSI, and select Next again.
* For the size, it's recommended to just do the simple option of making the Volume size the same as the Available Capacity.  Select Next.  Select a Drive letter, and click Next again.
* For the File system, choose **NTFS**.  For the Allocation unit size select **Default**.  Then, name the Volume label.  Select Next.
* Select Create, and then wait for the volume to be created.  When this is complete, click Close.
### Accessing the Volume:
* To access the volume, open File Explorer on an Initiator.  Then, go to **This PC**.  The volume should be located there.
* It is important to note that only one Initiator can be safely connected to the Target machine at a time.  In order to change which Initiator is connected, right click the disk, and select **Bring Offline**, and then choose the other Initiator's disk and select **Bring Online** from the Target machine.
## Test Script:
* Begin with both Initiator volumes offline.
* Bring srv02's volume online.
* Upload file to srv02 Initiator's volume.
* Bring down srv02's volume, and bring online srv03's volume.
* Check to see if the file is now available to srv03 within its volume.
### Demo Video:
[iSCSI Demonstration Video](https://drive.google.com/file/d/1Dsmhzrh4HTtuIZKAn_mnpoluhciKNIna/view?usp=sharing)