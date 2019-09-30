### PuTTY
* Server Manager -> Local Server
* Find IE Enhanced Security Configuration
* Disable IE Enhanced Security Configuration for Admins
* Install [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
* Choose 64bit
* Connect using PuTTY
* Host Name: dhcp01-felix
* Port: 22
* Open and log in
* sudo yum install dhcp
* sudo -i
* vi /etc/dhcp/dhcpd.conf
* `subnet 10.0.5.0 netmask 255.255.2550 {`
* indent `option routers 10.0.5.2;`
* indent `option subnet-mask 255.255.255.0;`
* indent `option domain-name "felix.local";`
* indent `option domain-name-servers 10.0.5.5;`
* indent `range 10.0.5.100 10.0.5.150;`
* `}`
* [Amber's Incase this breaks](https://github.com/adaley0518/Tech_Journal/wiki/Configure-DHCP-Services-with-PuTTY)
* save file
* systemctl start dhcpd
* systemctl status dhcpd
* systemctl enable dhcpd
* firewall-cmd --list-all
* firewall-cmd --add-service=dhcp --permanent
* firewall-cmd --reload
* firewall-cmd --list-all -> should see ssh dhcpv6-client dhcp
* exit until out of PuTTY
### Windows 10 Client
* Set wks01 to Auto for IP and DNS in IPv4 Properties
* ipconfig /all 
* DHCP server as 10.0.5.3 should display
* IP should be in range 10.0.5.101
* Domain: felix.local
* Netmask: 255.255.255.0
* Gateway: 10.0.5.2
* DNS: 10.0.5.5
### Back to PuTTY
* sudo cat /var/log/messages | grep wks01-felix (may need to vary)
## [[ADDS Guide]]