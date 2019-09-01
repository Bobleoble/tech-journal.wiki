## Item Description
_[OpnSense](https://opnsense.org/) is an open source firewall used in [[Lab 1 - Virtual Firewall and Windows 10 Configuration]]._
## Configuration Guide
**Step 1 - Assign Interfaces**
* Select 1 to _"Assign interfaces"_
* Configure VLANs now? **NO**
* WAN Interface name -> em0
* LAN Interface name -> em1
* When prompted for an option interface, press **ENTER**
* When prompted to proceed, do so  
  
**Step 2 - Set interface IP address**
* Select 2 to _"Set interface IP address"_
* Select 2 for WAN interface
* DHCP to configure WAN IPv4? **NO**
* Enter address of _10.0.17.x_, where x is assigned /24 octet
* Subnet mask bits -> 24
* WAN upstream gateway -> _10.0.17.2_
* IPv4 name server -> _10.0.17.2_
* DHCP to configure WAN IPv6? **NO**
* Bypass IPv6 configuration by pressing **ENTER**
* HTTP for GUI? **NO**
* Select 2 to _"Set interface IP address"_ again
* Select 1 for LAN interface
* DHCP to configure LAN IPv4? **NO**
* Enter address of _10.0.5.2_
* Subnet mask bits -> 24
* LAN upstream gateway isn't used -> **ENTER**
* DHCP to configure LAN IPv6? **NO**
* Bypass IPv6 configuration by pressing **ENTER**
* Enable LAN DHCP Server? **NO**
* Do not revert to HTTP



