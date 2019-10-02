## On Host Machine
* Copy the **websrv.crt** cert file to **/etc/pki/tls/certs** using _**cp websrv.crt /etc/pki/tls/certs**_
* Copy the **websrv.key** key to **/etc/pki/tls/private** using _**cp /var/www/html/websrv.key /etc/pki/tls/private**_
* Install ssl mod for Apache using _**yum -y install mod_ssl**_
* Update **/etc/httpd/conf.d/ssl.conf** by finding **SSLCertificateFile** and **SSLCertificateKeyFile** and adding correct file paths
* Update firewall to allow port 443 with _**firewall-cmd --zone=public --permanent --add-port=443/tcp**_
* _**firewall-cmd --reload**_
* Restart httpd with _**systemctl restart httpd**_
* Possible Error with domain can be resolved by changing **ServerName** to **localhost**