### dhcp01 Config
* Config the VM -> LAN-felix.workman
* Same User and Pass as fw01
* Check if IP is already set -> ifconfig
* Type nmtui
* Select **edit a connection*
* Select **ens192**
* Change IPv4 to _Manual_
* Address: **10.0.5.3/24**
* Gateway: **10.0.5.2**
* DNS Server: **10.0.5.5**
* Search Domain: **felix.local**
* Check Automatically Connect
* System Host Name: **dhcp01-felix**
* Quit
* systemctl restart network
* exit
* log back in as root
* useradd felix
* passwd felix and make password
* usermod -aG wheel felix
* exit
* log in as felix
* Test network -> ping google.com, ad01-felix, fw01-felix
* wks01 -> ping dhcp01-felix
### SSH Remote Access from ad01
* ssh felix@dhcp01-felix
* yes
* log in as felix
## [[DHCP Guide]]