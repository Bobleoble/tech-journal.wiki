## On CA Machine
* Add a user with _**useradd felix**_
* Add a password with _**passwd felix**_
* Add port 22 for ssh with _**firewall-cmd --zone=public --permanent --add-port=22/tcp**_
* Reload firewall with _**firewall-cmd --reload**
* Go to **/etc/pki/CA**
* Make index.txt with _**touch index.txt**_
* _**echo 1000 > serial**_
* Make CA private key with _**openssl genrsa -des3 -out private/cakey.pem 2048**_
* Create CA certificate with _**openssl req -new -x509 -days 365 -key private/cakey.pem -out cacert.pem**_
* Fill in all the information, using **Foster202** as Organization name
## On Host Machine
* Generate private key with _**openssl req -newkey rsa:2048 -keyout websrv.key -out websrv.csr**_
* Fill in the cert request, using **Foster 202** as Organization name
* SCP the **websrv.csr** file to the CA Machine using _**scp -c blowfish websrv.csr felix@ip:~**_
## On CA Machine
* Sign the Certificate using _**openssl ca -out websrv.crt -infiles websrv.csr**_
* Transfer the signed **websrv.crt** file to the Host Machine using _**scp -c blowfish websrv.crt root@ip:~**_
### [[HTTPS on Apache Guide]]