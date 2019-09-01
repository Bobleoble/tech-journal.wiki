## Lab Description
_This lab was focused on using a Windows machine and [[OpnSense Firewall]] via vSphere to create a private local area network that allows the Windows machine to access the internet.  The OpnSense Firewall connects the LAN (the private network), and the WAN (the classes network) with vSphere.  Then, the Windows machine must be connected to a network.  In this case, it's the LAN network.  After the machine is connected to the LAN properly using the [[(TCP/IPv4) Properties]] Panel, the Firewall has to be configured.  This is done using the GUI Configuration accessed by entering the LAN address in a browser's search bar.  Using the Firewall's System Wizard, the Hostname of the Firewall was changed, and under [[RFC1918 Networks]], "Block Private networks from entering via WAN" must be unchecked.  This concludes Lab 1 - Virtual Firewall and Windows 10 Configuration._

***

**LAN Address:** _10.0.5.2_  
**WAN Address:** _10.0.17.x, 'x' is a student specific value_

## Researched Items
* [[RFC1918 Networks]]
* [[Powershell]]
* [[Internet Protocol Version 4 Properties]]
