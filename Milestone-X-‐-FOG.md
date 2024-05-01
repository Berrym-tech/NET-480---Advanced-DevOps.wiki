# Steps

The first step you want to do is to create a new Rocky 8 VM from scratch with the stats of 2 CPU cores, 2 GB of RAM and 1 20 GB drive and a 40 GB drive.

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/3ffd5004-fdf5-4012-a248-92233da8d1b1)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/762e1702-22bb-48a5-8e32-e59c5752dc30)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/a216191e-44e5-4806-b5d6-728c8731bee2)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/62b97fd5-1407-4232-a73c-38128b8a7177)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/53b9136d-68b2-4e7e-a9d2-83e5cce57f6a)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/7e29c6b6-32dd-45a7-aff1-a8a264b58d47)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/486db91c-1621-43e7-9a82-72473d426a1e)

Once the Fog server is by powered on then the next step Install OpenSSH and disable IPv6. After this is done Power down and detatch the ISO and take a base snapshot called Fog.base. After this is done we need to run our linked clone script to create a linked clone of Fog.

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/343a3309-f6be-4a77-adce-1e17953b5d8a)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/a1f38020-9122-4251-abba-fdf03356a5bd)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/b36dcfc0-a7fa-40e1-9792-6bda2faca3cc)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/e3153c60-25ed-48a0-b1ea-31ab84bd363f)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/866db9f0-dffc-429e-bad2-8c27bd550a0d)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/30c16e55-8a6c-48fa-91f1-9c954e0b7e57)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/a38fa86b-94ae-462b-8d5a-d17426b0705c)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/c0952218-a8ff-4aa9-b6d7-300d743524ff)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/bb39b846-fb58-4553-a314-38d5c587cbe0)

Once the prep work for Fog is done, I followed Devins video on creating / setting up fog

* https://drive.google.com/file/d/1SvKK7z8B4tnCm7jNgKElpEuBAKsFXp61/view

I basically mounted my second drive and configured it using the commands below.

* fdisk /dev/sdb
* fdisk -l
* mkfs.ext4 /dev/sdb1
* useradd fog
* passwd fog
* usermod -aG wheel fog
* exit

From here I logged into the fog user and navigated to the root folder

* cd ~
* mkdir images

I then went to nano /etc/fstab and edited the last line of the file and added this

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/2c160a96-8456-4318-be4c-562dcbe97fcb)

From here I went and installed git so I could clone the fog project repo

*sudo yum install git
* git clone https://github.com/FOGProject/fogproject.git

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/7f42954f-37f7-408c-9d6f-0b02de5107ad)

Once I had this all set I went to the fogproject/bin/ and from here I ran the fog installfog.sh. Once this had been run I decided to set the following settings as shown as below.

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/e179bfa7-aeef-4f7c-94c7-66edecd267f3)

After the prompts ran through I was able to log into fog using the default credentials

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/93c26aae-5385-4607-b667-93b16e1572f4)

Once here you can navigate to the top bar to Hosts

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/884d3be1-14b2-4508-a5f7-dacec75f6b5e)

From Hosts you can click on the green down arrow or the orange up arrow to either deploy or capture an image

Green is to Deploy
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/a50b04f0-3fb6-4b04-b3b2-c9473355e12b)

Orange is to capture
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/a3c00bf4-72c0-497e-8e0f-e958acc9414d)

