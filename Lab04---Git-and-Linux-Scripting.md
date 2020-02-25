# Git Guide:
### Cloning a Repo:

_To begin, use the **git clone** command in order to clone your repository to the local machine._
* **git clone https://github.com/Bobleoble/tech-journal**

_This while prompt you for the username and password for that github account._


***


### Adding, Commiting, and Pushing:

_Create a directory structure that you want to push to the repository._
* **mkdir /home/tech-journal/SYS265**

_Next, the directory you created must be added to the git 'stage' as it's sometimes called.  This will allow you to commit it._
* **git add /home/tech-journal/SYS265**

_Create a commit, which is basically a comment for documentation and organizations sake._
* **git commit -m "Added a file!"**

_Then, you need to push this file to the repository using **git push**._
* **git push**

_If a different machine changes the repository, any machines not up to date with it must use **git pull** to retrieve the current version._
* **git pull**

***

# SSH Scripting Guide:
### Creating SSH Keys:

_Create the private key and a public key for the machine you want to be able to use to connect to others._
* **ssh-keygen -t rsa "sys265"**

_Store this keypair to the default location.  From there, add, commit, and push the **PUBLIC** key to the repository._
* **git add /home/felix/.ssh/id_rsa.pub**

***

### Creating SSH Script:

_Create a script (sh) file, and put the desired scripting information into it.  The script should be able to create a user for the original machine with the private key to be able to access and download the public key from the repository, store it for use._
* **[Example SSH Script](https://github.com/Bobleoble/tech-journal/blob/master/SYS-265/linux/centos7/secure-ssh.sh)**

_To run the script, use **./[scriptName] [username]**_
* **./secure-ssh testuser**

***

###

_Connect to this new user from the original machine using ssh.  In this example, my private key is stored on the web01 machine, and I have created a testuser user on the docker01 machine.  From web01, I ran the following:_
* **ssh testuser@docker01-felix**

_And that's it!  You should now be able to ssh into machines that are capable of running that script._
