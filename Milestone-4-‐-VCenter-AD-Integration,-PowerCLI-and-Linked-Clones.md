# Steps for Milestone 4.1
The starting point for us is to login to our Xubuntu-WAN VM and ssh into our Domain Controller.

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/45dff61f-d1a1-4594-8cf7-abb87c106519)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/403450ec-d0f2-4f64-9db3-1cbfb46ac4b4)

Once we have logged in we need to install Active Directory Certificate Authority.

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/111d553a-f5af-4432-acf6-b751bdae6b45)

The next step we need to do is create a new Organization Unit called accounts and put all the accounts you have created inside of it. To do this navigate to Users and computers and follow the screenshots for how to configure everything.

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/6e5651a4-5c69-4f25-8aec-fea2d75d94eb)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/ce090aeb-1947-4bb3-828a-9e88c0ae5e7f)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/a805e638-60ad-4239-8c57-5f7c2fee9b90)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/6a74b44e-3633-426b-9d64-37603e884b1b)

Once this is all setup we need to navigate to our Vcenter page and click on administration to add our Vcenter to our Domain

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/a554b59e-b1b3-4a0b-8b37-97739ea54ff8)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/a47ce349-c622-4f13-8d15-a8746ec3bf6c)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/8ff356db-9891-4e77-b57b-085143c36751)

Once at configuration you will need to click on adding this vcenter to a domain and then you will see a page similar to the one below

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/df8cfdf0-d4b8-4b52-82e8-e709efa81848)

After you get to this area, click on join AD and fill out the prompt

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/3c555548-10e5-464c-80a6-4de26c02474a)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/d86936e7-bf8a-4854-b837-cc983f1b33e8)

After this has been added, reboot vcenter to apply the changes. To do this go to system configuration, select Vcenter.maxwell.local and then hit reboot node.

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/246d4f23-33d1-4f71-8e86-354276e49556)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/bde567c0-23b4-4504-98b6-1279299837fb)

Once you reboot your system log back in, go back to configuration and click on Identity sources:

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/7ce60661-3dc7-426f-a61e-440289e48c8a)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/be08be20-f8ee-4505-875f-db7f6cca9686)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/c088021f-a2b8-48e4-bf15-ef33a5c039c0)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/b8671578-7b27-4754-b740-88798cef96a6)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/97dfbf33-5c69-4dce-8d0a-99b6560f3ada)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/d11ede83-8226-47de-bd3f-1205f79c9cd9)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/68ac3bfc-1a65-40ee-a6b7-b6d5f165581a)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/1c83b7b2-128c-420c-9e27-734e4b76a0d0)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/c619a5bb-9748-45b7-b017-d1264302486f)

After all this was done I restarted my node to apply all the changes that I just did. When the node restarted and I logged back in I was able to log back in via my domain user.

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/66075544-0963-4455-9613-bd551ab61154)

# Steps for Milestone 4.2
Next run the following commands from root:

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/36cad147-e5fd-4c65-a56c-b0ee59a8c0f3)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/8627e6f2-8c35-4179-8391-edb6e07fb682)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/a462b9a9-3272-481f-a365-afcdcd63107b)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/6d817636-e5e4-473f-b1e8-04088606a90c)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/0ce7203a-1e20-4b3d-b46e-0245d8e466f0)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/45aa7959-b367-44da-b912-76d0d75da423)

After these commands were run I needed to install powershell on my Xubuntu box and I did this by running the following command:

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/993f1a87-a1a8-465c-a797-2f20bcb05917)

I then used the command below to get me into powershell:

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/e29dad4b-a2b8-42c2-a5f7-c8d603c54088)

Once in Powershell I had to make sure everything was configured correctly so I ran the following commands to do so:

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/8aed73a9-89ab-450d-8dae-9ab89a21ade1)

After this was done I set the following things according to Devin's commands from greenmountaincyber.com:

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/e3efbea7-76b1-47b9-aa12-274ae1d8de2d)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/e04d1f6a-85c3-41d5-8edd-47c80d0abd97)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/fa743daf-aca3-4c1d-b388-d57187ea5f73)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/e6b2f083-c106-4975-9f9e-90c520ff21eb)

After these steps were in order I just repeated them over for my Pfsense Firewall VM and my Ubuntu-VM's and the only thing I changed was the snapshot base.

This is the base image commands for PFsense

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/e861b191-ff3b-4ea1-a984-4755b7599d4f)

This is the base image commands for Ubuntu

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/4bf4aadc-7db2-4bea-90f7-7fb1e7514431)

# Steps for Milestone 4.3

