## DHCP - How to create pools:
* Default Gateway: Router address of specific VLAN
* DNS: If using DNS, enter server address.  Otherwise, enter 0.0.0.0
* Start IP Address: First IP to assign.  Good starting points could be x.x.x.50, for example.
* Subnet Mask: Use the subnet mask for the VLAN.  DO NOT MESS THIS UP.
* Maximum Users: Set close to or just above the required amount of hosts for some leeway.
* TFTP Server: 0.0.0.0
* WLC Address: 0.0.0.0



## VLAN Configuration on switch:
### How to create VLAN on switch:
* Open switch GUI, and go to **VLAN Database**.
* Enter a **VLAN Number** and **VLAN Name** and select Add.
### Setting access and trunk ports on switch:
* Open switch GUI, and select the desired interface.
* On the left hand side of the window, select either **Access** or **Trunk**.
* If choosing **Access**, select which VLAN you want to use via the right hand side drop down menu.
* If choosing **Trunk**, select which VLANs you want to use via the right hand side drop down menu.
### Configure interfaces in ranges:
* `interface range FastEthernet 0/x-y` allows you to select multiple interfaces at once.
* `switchport access vlan x` defines the VLAN for all ports in the range