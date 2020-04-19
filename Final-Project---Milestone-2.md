# Milestone 2
## Machine Configuration
_The dhcp01 (CentOS 7 Minimal) machine handled the range of 10.0.5.100 to 10.0.5.125, with dhcp02 (also CentOS 7 Minimal) going from 10.0.5.126 to 10.0.5.150.  However, in order to ensure both dhcp machines are operational, dhcp01 was only told to use one single IP for its range, so that wk2 would be able to verify that dhcp02 worked as well.  The mgmt02 machine was a standard Ubuntu cloud server with Ansible installed on it, and the util01 machine was a standard CentOS 7 Minimal machine simply configured and joined to the domain unlucky.local._
### Machine Addresses:
* **dhcp01**: 10.0.5.15
* **dhcp02**: 10.0.5.16
* **mgmt02**: 10.0.5.11
* **util01**: 10.0.5.21