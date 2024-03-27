# Steps

For the start of this step we need to make a new CentOS VM for our Wazuh setup I did this by running my 480-utils. Once this image is created, sysprep it and then save it to the BASEVM folder. Once this is done create a linked clone of the VM and name it Wazuh-Server (This will be the server that Wazuh will run off of).

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/83a9bb94-35dc-4b25-b881-08346cb39ccd)

Once this VM was created I ran the Linked Clone command again to manage Wazuh

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/d20899af-9d5a-4b73-a498-b1fe513dd9f8)

---
- name: Install Wazuh
  hosts: your_target_machine
  become: true

  tasks:
    - name: Add Wazuh repository GPG key
      apt_key:
        url: https://packages.wazuh.com/key/GPG-KEY-WAZUH
        state: present

    - name: Add Wazuh repository
      apt_repository:
        repo: deb https://packages.wazuh.com/4.x/apt/ stable main
        state: present

    - name: Update apt packages
      apt:
        update_cache: yes

    - name: Install Wazuh manager
      apt:
        name: wazuh-manager
        state: present

    - name: Install Wazuh agent
      apt:
        name: wazuh-agent
        state: present

    - name: Enable and start Wazuh manager service
      service:
        name: wazuh-manager
        state: started
        enabled: yes

    - name: Enable and start Wazuh agent service
      service:
        name: wazuh-agent
        state: started
        enabled: yes