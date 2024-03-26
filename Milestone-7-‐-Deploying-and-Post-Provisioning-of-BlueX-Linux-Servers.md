# Steps

## 7.1 Create a Rocky 9.1 Base VM

The first step in this lab is to create a Rocky 9.1 Base VM

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/525b3077-5220-41b3-9405-cc4e74ee4f9f)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/eb76b342-1935-47de-b83e-9526ed33fe1f)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/9dd06745-35d5-439b-bbfb-3d465d79050d)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/d0f0380f-f0fb-491e-821a-4865205ceb66)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/f7e37de3-a4c7-409c-890c-30ecf558ef7a)

After you have created the Rocky VM run through the startup configs

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/daeb31b7-1968-4bb6-ae08-d6e431c597a5)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/65234e6b-0f8d-439c-97ac-35620a480134)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/a059e0be-683d-4751-bca9-453d64798634)

After the configs have been set and you can get into the VM, Run the following commands to sysprep it and get it setup. Log into root first

* usermod -aG wheel Maxwell
* exit

Log into your user account now that it has root permissions

* sudo yum install wget
* wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh
* sudo su
* /bin/bash rhel-sealer.sh

Once the script finishes, your VM should power off, indicating that the script was successfully run. Once this runs your VM has been Sysprepped

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/06eede92-d276-4818-bda7-23fa7a33d048)

From this I then decided to take a quick snapshot just in case anything ever broke

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/ca4cf9e2-e600-4808-85a8-dfe84cdc34a1)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/7ac961be-aa35-49b4-8b07-690b2937d78a)

## 7.2 DHCP Services on fw-blue1 and a static (or dynamic) route on 480-fw

For this portion of the lab we need to get into our PFsense firewall and make a change adding a static route to our BLUEX-LAN. Got to System >> Routing

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/b8423510-c15d-4711-ab59-e9eb34f6d577)

From here create a new Gateway for the Blue-fw

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/42ff0b36-e082-4177-a997-b48fd3c6d04d)

From here go to the Static Routes tab and add a static route for BLUEX-LAN

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/07bb24ba-c206-46c4-941a-ea1fabcd4c1e)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/cdba2176-3651-4efa-8d53-6b9bbdb30927)

Once this is done create your 2 new yaml files fw-blue-vars.yaml and vyos-blue.yml. You can see them at the code portion of this repository under the NET-480---Advanced-DevOps-main folder.

## 7.3 Post Provisioning Rocky-1-3 with Ansible

to start this off, I copied Devins code in the Demo Video for Rocky 1-3 and modified the linux.yaml file a little with my Rocky host IP's and my own public key shown below

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/39939e87-553b-42cf-ab67-d8f1659fb0bc)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/9fa67d54-8bd0-4841-892e-28ed18c5c880)

## 7.4  Post Provisioning Ubuntu 1-2 with Ansible

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/d995fd28-6513-4718-ac9f-ce67e6cb92c5)
