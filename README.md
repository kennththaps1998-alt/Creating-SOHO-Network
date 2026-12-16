<img width="2957" height="1399" alt="image" src="https://github.com/user-attachments/assets/49b69f2b-b774-420c-92ac-6884732eefe8" />## End-to-end design, configuration and documentation of a small Office/Home Office (SOHO) network.
*The aim of this lab is to demonstrate what is happening in an small enterprise network that is build under "star topology network" 

# First i did connect 2 PC's and one Laptop on the Switch ports.
<img width="2060" height="1015" alt="image" src="https://github.com/user-attachments/assets/895e6749-1e13-4d46-bf52-43e6714b41b7" />

# Check IP Configurations of each node and ping each Node to check connectivity.
<img width="3055" height="1406" alt="image" src="https://github.com/user-attachments/assets/8848b82f-dfd9-4ff4-9f60-3301146724f5" />
<img width="2920" height="1548" alt="image" src="https://github.com/user-attachments/assets/379a4c11-2082-48bd-8650-aa3b02d9d634" />
<img width="2929" height="1403" alt="image" src="https://github.com/user-attachments/assets/f1434293-b8d3-4d40-aca6-a18b02387b9f" />

All the Nodes they have an IP Address but the IP is the APIPA because there's no DHCP server. With no DHCP no Packets can route external or reach the Internet

## Router will be added in the topology. 
<img width="1722" height="944" alt="image" src="https://github.com/user-attachments/assets/8019862a-0025-40f4-abd6-4df500dee424" />

## Since the Router is been added on, I performed this cmd command (ipconfig /renew) for nodes to receive automatic IP Address configurations from the DHCP server.
<img width="2987" height="1465" alt="image" src="https://github.com/user-attachments/assets/4d42aa31-b0a9-428a-a877-614a61992610" />
<img width="3007" height="1575" alt="image" src="https://github.com/user-attachments/assets/0de3b3a0-6b89-40f8-a69d-cdec0e4ebb0d" />
<img width="3047" height="1427" alt="image" src="https://github.com/user-attachments/assets/9f04946b-eb58-4a7b-9af9-2a552ad9bcd2" />

## Final step is to check whether the nodes they can communicate with each other in the network topology through the command (Ping)
*first PC (192.168.1.20) will ping (192.168.1.21) and (192.168.1.22) and (default gatewa
000
<img width="2960" height="1395" alt="image" src="https://github.com/user-attachments/assets/b63bb4a3-a034-4dfb-b470-4072d2e220a7" />
<img width="3039" height="1454" alt="image" src="https://github.com/user-attachments/assets/0e7f425d-f47c-4197-b845-890e36362e4f" />

*Second PC must ping (192.168.1.20) and (192.168.1.22) to check connectivity
<img width="2905" height="1521" alt="image" src="https://github.com/user-attachments/assets/b280cc5e-9842-41e9-a182-9295fd1bff23" />
<img width="2905" height="1521" alt="image" src="https://github.com/user-attachments/assets/724e3d19-84c3-4b9c-8a9f-36ac91026295" />

*Laptop must ping (192.168.1.20) and (192.168.1.21)
<img width="2882" height="1343" alt="image" src="https://github.com/user-attachments/assets/2806247f-9b8c-4923-bebf-7d376ddd2ded" />
<img width="2957" height="1399" alt="image" src="https://github.com/user-attachments/assets/82a5525b-fe99-4f64-86cd-c70fdb495377" />

## WHAT I LEARNED IN THIS LAB
I practiced setting up and verifying a basic Small Office/Home Office network. I connected workstations to a switch and router, verified dynamic IPv4 and DHCP in the Windows Powershell, I used command-line tools (ping) to test network connectivity towards the end-Nodes. 








