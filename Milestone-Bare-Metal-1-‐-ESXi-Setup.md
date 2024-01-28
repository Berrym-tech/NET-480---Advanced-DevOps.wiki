# Steps

The first step we have is to create our ESXI environment and install ESXI 8.0.0

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/86e86819-fadd-434a-a181-6474948bb9e4)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/0d605563-a412-4e57-b30a-ba0747812f78)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/082331b7-9ca0-409c-9864-d41e6a93ea1a)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/2b28f19b-fc17-4342-aa58-1ba3217ae963)

Now that ESXI is set up we need to create a second datastore. We can do this by going to the storage tab on the left side and clicking Add Storage.

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/e9b8f8e4-d46e-4c0e-b1f3-a6c08809563e)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/ca7be905-d8c9-4cd4-83b4-c7aab1f5a0b6)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/6e76c1de-a034-48ce-91d8-047bcaa6a994)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/6f79c98f-5d7b-45fa-951d-727d5b0973d2)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/1caa9059-e357-47f8-a8ae-b807884a7119)

Now that our datastore has been configured we need to configure 1 virtual switch and 1 port group.

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/6540b382-e6ae-41c0-a778-53614b647a4c)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/05de6aff-69cc-416d-973c-9904a9e4468d)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/580ccdf7-2ff5-4821-b327-b185c013a2cb)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/8eb77670-2903-4e68-970f-d60dd85357e2)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/753350b5-543f-48ad-a2f1-13d9328b6e7a)

Now we need to create our Firewall VM and our Ubuntu VM

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/fb85dca5-f8fd-4256-8605-059821cffc1c)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/199edca0-4b81-46dc-9e6b-678c9cfe2841)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/a8c32660-70e2-4fa6-bcf0-62f9e7afa447)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/2ddd4f41-203f-48d9-9db1-597f2e5c40f7)

BREAK

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/e1e6d6d4-b7d3-4847-8af2-82775e95a27b)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/a84c3820-8125-4d0f-952a-9fa572655a76)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/c9f788c1-cd31-4a8c-bacd-d3b6e76a5fdf)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/a3b75857-f773-4de4-aefd-4eeb08d2717d)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/745938f2-5ee8-4551-a507-995c53f33641)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/7fed7bee-4979-4f53-9995-a9a942aa9605)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/02884f1d-c709-47ee-820f-88f5febf448d)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/28c44698-e392-4a6a-82dd-6ffd2f08f0f1)

Now that our firewall is up we need to get it running. I used the following IP;s to give myself internet access and a Lan network set up.

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/48a7cd86-c69d-4e67-b57a-660c348ad298)

Now we need to configure our Ubuntu Wan VM

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/6435d85d-de97-4fff-b524-8f109490cfa0)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/0fa2575d-9cf9-4e82-9cff-256ca4c10dbe)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/6f119fa8-0db8-4e36-8635-da23691b5227)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/1b3c1466-63e2-4012-a2b6-d79fc1c9ce3a)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/7a24675e-9f2f-4d02-b04d-5ac23632a22d)
![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/2871ac90-ee7e-4e53-8b98-5b3ecfc31bc4)

Now that Ubuntu is installed, you need to configure the IP for it as well as make sure it can connect to the internet and lastly, you need to make an administrative user.

![image](https://github.com/Berrym-tech/NET-480---Advanced-DevOps/assets/71224774/9537ac67-4ccf-4023-a048-48afbd8f9962)

Commands to make a new administrative user are as follows:

* adduser Maxwell
* passwd Maxwell
* usermod -a -G wheel Maxwell

