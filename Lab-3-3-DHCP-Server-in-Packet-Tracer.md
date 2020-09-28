## DHCP Pool Configuration:
* Default Gateway: Router address of specific VLAN
* DNS: If using DNS, enter server address.  Otherwise, enter 0.0.0.0
* Start IP Address: First IP to assign.  Good starting points could be x.x.x.50, for example.
* Subnet Mask: Use the subnet mask for the VLAN.  DO NOT MESS THIS UP.
* Maximum Users: Set close to or just above the required amount of hosts for some leeway.
* TFTP Server: 0.0.0.0
* WLC Address: 0.0.0.0
## serverPool:
* serverPool is the default pool, and cannot be removed.
* Use this pool for VLAN 1 - make sure to use `no shutdown` for VLAN 1, so that it stays up.
* Set the Start IP Address' final octet high up enough as to not interfere with other machines.  For example, x.x.x.100 .
*