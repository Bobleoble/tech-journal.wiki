_The following assumes [[Lab 5-1 NAT Configuration - Static NAT]] has been read, as I have no reason to repeat information here._
## Configure Routing:
* Make sure that Router 1 has `ip route 0.0.0.0 0.0.0.0 30.0.0.2` (example), as a last resort.
## Configuring PAT:
* Define Inside and Outside interfaces, covered in [[Lab 5-1 NAT Configuration - Static NAT]].
* Create pool with `ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0` (example).
* Then, create an access-list for that pool with `access-list 1 permit 192.168.0.0 0.0.0.255` (example).
* Assign pool and access rule with `ip nat inside source list 1 pool test overload`
* To make sure that it's working run `show ip nat translations`, after making some connections.