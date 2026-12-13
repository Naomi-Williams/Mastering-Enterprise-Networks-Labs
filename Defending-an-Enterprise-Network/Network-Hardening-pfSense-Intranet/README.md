# Network Hardening - pfSense Intranet

## Purpose
The purpose of this lab was to get a better understanding of firewall and how they are used to block or accept incoming or outgoing request. Another purpose of this lab was to get practical experience in configuring a pfSense firewall. Which is something that students may have to do in a real-world environment as a cybersecurity professional. This lab is also important because it gives a practical view in how to harden a network and defend it from possible attacks like denial-of-service attacks. 

## Materials
- Ubuntu Desktop VM
- Ubuntu Server or Tiny Core Linux VM
- pfSense Firewall VM
- VM with internet access
- VPCS
- GNS3 VM
- GNS3 workspace
  
## Results
The result of this assignment includes that 

## Lessons Learned
The lessons I learned during this lab includes configuring pfSense VM to act as a DHCP server and a firewall via the command line/GUI. Another thing that I learned during this lab was how firewall rules and aliases work together to ensure that devices in a DMZ/LAN are able to access other devices that are acceptable while also blocking request from the internet. Another thing that I learned during this lab was how practical and easy firewalls are able to be configured if you have an understanding of how data moves throughout a network. 

## Deliverables
![GNS3 Workspace](./Images/GNS3_Workspace.png)

(Figure 1) GNS3 Workspace completed a fully running network.

![GNS3 Workspace](./Images/pfSense_Dashboard.png)
![GNS3 Workspace](./Images/Web_Server_Ping_LAN_and_Management.png)
![GNS3 Workspace](./Images/Firewall_Rule_To_Seperate_LAN_From_DMZ.png)
![GNS3 Workspace](./Images/Wireshark_Capture_Of_DMZ_pinging_LAN.png)
![GNS3 Workspace](./Images/Wireshark_Capture_Of_LAN_pinging_DMZ.png)
![GNS3 Workspace](./Images/DMZ_rules.png)
