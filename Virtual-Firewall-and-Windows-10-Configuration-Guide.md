## Alright, let's get this show on the road!
### OpnSense fw01
* Go to vSphere _https://vcenter01.cyber.local_
* **Right Click** _fw01-sys255-felix.workman_ and select **Settings**
* First network adapter should be **WAN**, Second network adapter should be **LAN-felix.workman**
* Boot fw01
* Username: root
* Password: Ch@mpl@1n!19
* Select 1 - Assign Interfaces
* **DO NOT** configure VLANs
* WAN interface name = **em0**
* LAN interface name = **em1**
* When prompted for optional interface, just press **ENTER**
* When prompted to proceed, do so...
* Select 2 - Set Interface IP Address
* Select 2 to select **WAN** interface
* **DO NOT** use DHCP to configure WAN IPv4
* Enter address of **10.0.17.133**
* 24 bit subnet mask
* For WAN, upstream gateway is **10.0.17.2**
* Use **10.0.17.2** as the IPv4 name server
* **NO IPv6 or DHCP**, press ENTER to bypass IPv6
* When asked about HTTP for GUI, respond **NO**
* Select 2 - Set Interface IP Address
* Select 1 to select **LAN** interface
* **DO NOT** use DHCP to configure LAN IPv4
* Enter address of **10.0.5.2**
* 24 bit subnet mask
* Press **ENTER** to skip upstream LAN gateway
* **NO IPv6 or DHCP**, press ENTER to bypass IPv6
* **DO NOT** enable LAN DHCP Server
* **DO NOT** revert to HTTP
### Windows 10 wks10
* Set Network adapter to **LAN-felix.workman**
* Turn on wks01
* **MAKE AN ADMIN USER**
* Manage your account
* Sign-in options - Add Password
* Other people - add new local user
* User name: felix.workman-loc
* Full name: felix.workman
* Description: felix.workman Local Account
* Set password, and uncheck user must change password box
* Go to _Local Users and Groups_
* Select Users, and felix.workman-loc properties
* Select **Member Of**
* Select Add
* Enter Object: **WKS01-FELIX\Administrators**
* Press Okay... Should see administrator group added
* RELOG as felix.workman-loc
* Go to control panel
* Select _Network and Internet_
* Select _Network and Sharing Center_
* Select _Ethernet_
* Select _Properties_
* Find Internet Protocol Version 4 (TCP/IPv4)
* Use the following IP address settings:
* IP address: **10.0.5.100**
* Subnet mask: **255.255.255.0**
* Default gateway: **10.0.5.2**
* Preferred DNS server: **10.0.5.2**
* **Change Hostname**
* My PC, properties, settings, Change
* **Computer Name: wks01-Felix**
* **Domain: felix.local**
* Restart Computer
* Go to https://10.0.5.2 and bypass cert warning
* System Wizard: General Information
* Hostname: fw1-felix
* Domain: felix.local
* System Wizard: Configure WAN Interface
* RFC1918 Networks: Uncheck Block private networks from entering via WAN
* System Wizard: Set Root Password
* Powershell: whoami, ping champlain.edu, hostname
* [[ADDS and DNS Guide]]