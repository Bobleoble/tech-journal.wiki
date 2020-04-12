# Milestone 1
## Machine Configuration
_The firewall (fw1) was configured as a standard pfsense machine.  Both wk1 and wk2 are not necessary to the network configuration other than testing, and are standard Windows machines connected to a domain.  Said domain is created on dc1, the Primary Domain Controller, with dc2 being the Backup Domain Controller in the event that dc1 goes down.  The mgmt1 server is a Windows server and is in control of both dc1 and dc2, both of which are also Windows servers.  The Primary DNS for all machines other than domain controllers must be the address of the Primary Domain Controller, dc1, with the Alternative DNS being the address of the Backup Domain Controller, dc2._
### Machine Addresses:
* **fw1**: 10.0.5.2
* **wk1**: 10.0.5.50
* **wk2**: 10.0.5.51
* **dc1**: 10.0.5.5
* **dc2**: 10.0.5.6
* **mgmt1**: 10.0.5.10
### dc1 Address Configuration:
* IP Address: 10.0.5.5
* Subnet Mask: 255.255.255.0
* Default Gateway: 10.0.5.2
* Primary DNS: 10.0.5.6
* Alternative DNS: 127.0.0.1
### dc2 Address Configuration:
* IP Address: 10.0.5.6
* Subnet Mask: 255.255.255.0
* Default Gateway: 10.0.5.2
* Primary DNS: 10.0.5.5
* Alternative DNS: 127.0.0.1
### Configuring dc1 as Primary Domain Controller:
*