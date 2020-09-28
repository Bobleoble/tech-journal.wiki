## DNS Configuration:
* Create a server, assign it an IP, and go to the **Services** tab.  From there, go to **DNS**, and turn it **On**.
* Create **A Records**, and in the case of this lab, one for both the DHCP server and DNS server.
* DHCP Server:
  - Type: A Record
  - Name: dhcp.station-sixty-six.com
  - Address: 10.66.6.25
* DNS Server:
  - Type: A Record
  - Name: ns.station-sixty-six.com
  - Address: 10.66.6.30
* To make DNS function with the DHCP server, you have to edit each pool to use the address of that DNS server.