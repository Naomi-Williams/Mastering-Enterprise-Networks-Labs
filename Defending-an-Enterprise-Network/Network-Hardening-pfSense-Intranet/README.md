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
The result of this assignment includes building an enterprise network comprised of four different networks that include the internet, Management, LAN, and DMZ network (Figure 1). All of these networks where assigned IPs statically via DHCP configuration inside of pfSense (Figure 2). Connectivity was then tested before adding firewall rules to the DMZ network by pinging the Management PC and a LAN PC (Figure 3). A firewall rule was then created for the DMZ network that separated it from the LAN (Figure 4). This rule was then tested and demonstrated within Wireshark to show that the DMZ PC unsuccessfully pinged a LAN PC (Figure 4-2). This rule was also tested and demonstrated within the Wireshark capture of the LAN PC successfully pinging the DMZ PC/Web Server (Figure 4-3). The final result of this lab included a screenshot of the three firewall rules that were created based on the descriptions from mastering enterprise networks (Figure 5). 

## Lessons Learned
The lessons I learned during this lab includes configuring pfSense VM to act as a DHCP server and a firewall via the command line/GUI. Another thing that I learned during this lab was how firewall rules and aliases work together to ensure that devices in a DMZ/LAN are able to access other devices that are acceptable while also blocking request from the internet. Another thing that I learned during this lab was how practical and easy firewalls are able to be configured if you have an understanding of how data moves throughout a network. 

## Deliverables

### (Figure 1) GNS Workspace completed a fully running network. 

![GNS3 Workspace](./Images/GNS3_Workspace.png)

### (Figure 2) pfSense Dashboard after configuring DHCP for each interface.

![GNS3 Workspace](./Images/pfSense_Dashboard.png)

### (Figure 3) Web Server successfully pinging a LAN PC and a Management PC.

![GNS3 Workspace](./Images/Web_Server_Ping_LAN_and_Management.png)

### (Figure 4) Firewall rule to separate the LAN from the DMZ network.

![GNS3 Workspace](./Images/Firewall_Rule_To_Seperate_LAN_From_DMZ.png)

### (Figure 4-2) Wireshark capture of DMZ unsuccessfully pinging LAN PC. 

![GNS3 Workspace](./Images/Wireshark_Capture_Of_DMZ_pinging_LAN.png)

### (Figure 4-3) Wireshark capture of LAN PC successfully pinging web server. 

![GNS3 Workspace](./Images/Wireshark_Capture_Of_LAN_pinging_DMZ.png)

### (Figure 5) Screenshot of all three DMZ firewall rules. 

![GNS3 Workspace](./Images/DMZ_rules.png)
