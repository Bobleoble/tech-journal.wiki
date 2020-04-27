## Documentation Overview
_A complete medium sized enterprise created from scratch over the course of three weeks.  This network includes a pfSense Firewall, two Windows workstations, two Windows Server 2016 Domain Controllers, two Windows Server 2016 Distributed File System machines, two CentOS 7 DHCP machines, one Windows Server 2016 Management machine, one CentOS 7 machine for testing, one Ubuntu Docker machine, and one Ubuntu Ansible machine._
## Machine Configuration
**_The following are all of the configurations for the machines used, however they are not listed in order of configuration.  The pages below are also simply the roots of the network, like prerequisites, and not the way each machine is being used.  That information can be found further below._**
* [[pfSense Firewall]] - **10.0.5.2**
* [[Windows Workstations]] - Dynamic IP Range between **10.0.5.100** and **10.0.5.150**
* [[Windows Server 2016 Domain Controllers]] - **10.0.5.5** and **10.0.5.6**
* [[Windows Server 2016 DFS Machines]] - **10.0.5.50** and **10.0.5.51**
* [[CentOS 7 DHCP Machines]] - **10.0.5.15** and **10.0.5.16**
* [[Windows Server 2016 MGMT Machine]] - **10.0.5.10**
* [[CentOS 7 Util Machine]] - **10.0.5.21**
* [[Ubuntu Docker Machine]] - **10.0.5.60**
* [[Ubuntu Ansible Machine]] - **10.0.5.11**
## Domain Group Policies
After any of the below, run **gpupdate /force** to update the Group Policy on that machine.  This must be done after any Group Policy is completed.  After running the command, relog.
* [[Remote Desktop]]
* [[Wallpaper]]
* [[Roaming Profiles]]
## Docker
Basic Teamspeak server that allows for communication between workstation machines.
* [[Docker]]
## Ansible
* [[Ansible]]