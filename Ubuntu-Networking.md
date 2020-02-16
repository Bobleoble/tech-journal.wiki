## Find the Default Network Configuration Lab:
_In order to find the default network config file, use the command **ls /etc/netplan**.  In the case of this lab, the file displayed would be **50-cloud-init.yaml**._

_Use the command **cat /etc/netplan/[file name from above]**._
* **cat /etc/netplan/50-cloud-init.yaml**

_The following is what the contents of the file must be changed to in the case of the SYS-265 network:_

```
network:
        ethernets:
                ens160:
                        dhcp4: false
                        addresses: [10.0.5.12/24]
                        gateway4: 10.0.5.2
                        nameservers:
                                addresses: [8.8.8.8,8.8.8.4]
        version: 2
```
_Run the command **sudo netplan apply**.  From there, verify that the IP has been set correctly by using **ip addr**._



