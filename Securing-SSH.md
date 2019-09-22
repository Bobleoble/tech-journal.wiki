## How to Secure SSH from Root
* Navigate to _/etc/ssh/sshd_config_
* Use VI or NANO to edit the text file
* Find _#PermitRootLogin yes_
* Change to _#PermitRootLogin no_
* Restart SSHD with _systemctl restart sshd_