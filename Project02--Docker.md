## Docker Project Overview:
_For my docker project, I created a Teamspeak Server.  Teamspeak is a VOIP client, but it also allows for text based chatting.  This project was done using docker-compose, and allows users on the network to join the network's teamspeak server!  What purpose does it actually serve if I'm the only one using the network?  There isn't one.  But, it's still really cool, and while I couldn't use voice chat (microphones can'
t go into the Horizon client), the chat still worked._

## Build Documentation for Docker + Teamspeak Server
**Ensure Docker is setup correctly before the following, and that docker-compose is installed.**

_Make a directory to store your container._
* **mkdir teamspeak_server**

_Create a .yml file for the docker-compose configuration._
* **touch teamspeak.yml**

_Copy the following into the .yml file:_
```
version: '3.1'
services:
  db:
    image: mariadb
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: [input password of your choice]
      MYSQL_DATABASE: teamspeak

  teamspeak:
    image: teamspeak
    restart: always
    ports:
      - 9987:9987/udp
      - 10011:10011
      - 30033:30033
    environment:
      TS3SERVER_DB_PLUGIN: ts3db_mariadb
      TS3SERVER_DB_SQLCREATEPATH: create_mariadb
      TS3SERVER_DB_HOST: db
      TS3SERVER_DB_USER: root
      TS3SERVER_DB_PASSWORD: [input password of your choice]
      TS3SERVER_DB_NAME: teamspeak
      TS3SERVER_DB_WAITUNTILREADY: 30
      TS3SERVER_LICENSE: accept
```
_Open the firewall ports for the above ports._
* **firewall-cmd --permanent --add-port=9987/udp**
* **firewall-cmd --permanent --add-port=10011/tcp**
* **firewall-cmd --permanent --add-port=30033/tcp**
* **firewall-cmd --reload**

_Use docker-compose to start the Teamspeak Server._
* **docker-compose -f teamspeak.yml up**

_This will start the server, along with the database.  Once the terminal states that it is listening, you should be able to connect.  Open up Teamspeak, select connect, and input the required information.  One drawback is that it seems Teamspeak doesn't support using a hostname.  I had to use the IP for the docker01-felix machine.  The following is what I had to use to access the Teamspeak server._
* **Server Address: 10.0.5.12:9987**
* **Server Password: teamspeak**

_And that's it!  Any machine on the network should be able to connect using the IP of the docker machine.  Again, I have no idea why the hostname of the docker machine didn't work, but it seems to be related to teamspeak taking quite some time to recognize hostnames (I saw upwards of 48 hours online)._

_Here is a rather short Demonstration of the Teamspeak Server in action:_
* **[Demo Video](https://drive.google.com/file/d/1VBo1rNjox60UHRhWtegC6dgT47lFQiyk/view?usp=sharing)**