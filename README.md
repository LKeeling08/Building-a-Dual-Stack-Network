# Building-a-Dual-Stack-Network
**How to build a dual stack network on Cisco Packet Tracer.**

<img width="1920" height="1041" alt="image" src="https://github.com/user-attachments/assets/0f3c9fac-9582-42b2-9db4-9ad99c987f5f" />
Use Copper Straight-Through cable to connect the node with the router & switch.
Why do we use Straight-Through cables to connect the nodes to the switch & router?
We use Straight-Through cables because this kind of cable can connect different device types together to form a connection where as a crossover cable would be able to form a connection with like-devices.

<img width="687" height="706" alt="image" src="https://github.com/user-attachments/assets/7c34c98d-2788-4852-bd5e-58e1eb72f842" />

**Once connected go to PC1 & go to Desktop, click on IP Configuration then use static addressing because we want to make a dual-stack (IPV4 & IPV6).**
**Add valid IP addresses for PC1, I used 192.168.1.10 for PC1. What you would want to do next is configure the IPv6 address which for example let's say if I put 172.16.1.19 for the IPv4 Address then that would convert into (2001:DB8:ACAD:1::19).**
**Reason why it would be like that is because 2001:DB8 is the documentation prefix for IPv6 addressing & :1 is the subnet ID, while ::19 is the interface ID.**
**Also add a default gateway for both IPv4 & IPv6 or else this doesn't work because the default gateway acts like a entrance to gaining access to the internet so you're able to form a connection & explore websites publicly.**

<img width="1920" height="1039" alt="image" src="https://github.com/user-attachments/assets/c1187e8a-b52d-44a7-a65f-7be3d40266cd" />

**What you want to do now is go to Switch 1 & go to command line then put these commands in.**

<img width="678" height="569" alt="image" src="https://github.com/user-attachments/assets/3968ac5d-88b0-407d-b808-5094b4efaa7c" />

**These commands help configure the switch for dual stacking but also gives it a default gateway so it can know who to communicate with the router on the network.**

<img width="555" height="251" alt="image" src="https://github.com/user-attachments/assets/235e1cd1-ac67-4ea9-9aa6-4d4a9cdcd6c8" />
<img width="1872" height="646" alt="image" src="https://github.com/user-attachments/assets/e24dea43-8fc2-4f20-870c-e24096e5da2e" />

**These commands for the router configure dual stacking & also helps setup the default gateway, subnet mask for the router while also verifying connectivity.**
**ALWAYS MAKE SURE TO VERIFY CONNECTIVITY.**

<img width="1896" height="800" alt="image" src="https://github.com/user-attachments/assets/4ca9c7db-879d-4cbb-8989-b49e90ce8849" />


**Go onto once of the PCs that you've configured before, now what you want to do is ping the default gateway & ping the other computer to see if you can get a response back. What you should get is "Reply from XXX.XXX.XXX.XXX: bytes=32 time<1ms TTL=XXX". All we are doing is making sure the connectivity works & if it does then you have successfully built a dual stack network.**
