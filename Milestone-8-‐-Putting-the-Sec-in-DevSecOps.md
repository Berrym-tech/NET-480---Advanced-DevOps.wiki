# Steps

For the start of this step we need to make a new CentOS VM for our Wazuh setup I did this by running my 480-utils. Once this image is created, sysprep it and then save it to the BASEVM folder. Once this is done create a linked clone of the VM and name it Wazuh-Server (This will be the server that Wazuh will run off of).

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/83a9bb94-35dc-4b25-b881-08346cb39ccd)

Once this VM was created I ran the Linked Clone command again to manage Wazuh

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/d20899af-9d5a-4b73-a498-b1fe513dd9f8)

Code for this can be found at the Ansible folder under the NET-480---Advanced-DevOps folder in code