# Ansible
## Ansible Network Setup
* Create a folder for everything to go in, named **Ansible**.
* Create an [inventory.txt](https://raw.githubusercontent.com/Bobleoble/tech-journal/master/SYS-265/inventory.txt) file, an [inventoryW.txt](https://raw.githubusercontent.com/Bobleoble/tech-journal/master/SYS-265/inventoryW.txt) file, and an [inventoryU.txt](https://raw.githubusercontent.com/Bobleoble/tech-journal/master/SYS-265/inventoryU.txt) file.
## Using Ansible
* Create another folder inside, called **roles**.
* Create a [utilap.yml](https://raw.githubusercontent.com/Bobleoble/tech-journal/master/SYS-265/utilap.yml) playbook.
* In order to run it, use `ansible-playbook -i inventoryU.txt roles/utilap.yml --extra-vars "ansible_sudo_pass=unlucky"`.