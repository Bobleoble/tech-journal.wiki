## Host Machine
* Run _**dhclient**_ for IP Address
* Type _**ip addr**_ to check for IP
* Install Apache with _**yum -y install httpd**_
* Allow port 80 for HTTP with _**firewall-cmd --permanent --add-port=80/tcp**_
* _**firewall-cmd --reload**_
