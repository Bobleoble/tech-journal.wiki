Firewall Configuration (fw01-felix):
* Ensure that Network Adapter 1 is WAN and Network Adapter 2 is the correct LAN network
* Fetch IP from the excel IP list
* Go through the typical steps for firewall config from basically all of the last semester
* Ensure that the firewall is properly connected to internet by pinging google.com
Workstation Configuration (wks01-felix):
* Ensure Network Adapter is LAN
* Create local admin
* Ethernet properties -> IPv4, IP = 10.0.5.100, netmask 255.255.255.0, gateway = 10.0.5.2, DNS = 10.0.5.2
* https://10.0.5.2, login with admin/pfsense
* hostname: fw01-felix
* domain: felix.local
* primary DNS server: 8.8.8.8
* Uncheck block RFC1918
* wks01 ping google.com and fw01
Domain Controller Configuration (ad01-felix):
* Network Adapter 1 LAN
* sconfig to access settings
* press 8 for network settings, 1 for network adapter
* s for static IP -> IP = 10.0.5.5, Netmask = 
