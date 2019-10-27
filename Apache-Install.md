## Install httpd
* **_sudo yum install httpd_*
* **_systemctl start httpd_**
## Firewall Config
* **_firewall-cmd --permanent --add-port=80/tcp_** for http
* **_firewall-cmd --permanent --add-port=443/tcp_** for https
* Check firewall with **_firewall-cmd --list-all_**