# Network Hardening - pfSense Internet

## Purpose
The purpose of this lab was to configure a pfSense firewall to understand configuration that allows access to the outside internet. This lab also ensure that internet host can reach a DMZ network without reaching the LAN. This lab also teaches the concepts of network hardening and network defense from possible outside threats. Which is something that students may have to be configured in a real-world environment if a webserver is hosted by an organization as a cybersecurity professional. 

## Materials
- pfSense Firewall VM (Firewall)
- Ubuntu Server VM (Web Server)
- Ubuntu Desktop VM (IT Management PC)
- Tiny Core Linux - Firefox VM (External PC)
- VPCS (LAN PC)
- NAT Cloud (ISP)

## Results
The result of this lab includes configuring NAT rules inside of pfSense GUI on IT Management PC (Figure 1), and (Figure 1-2). The web server was accessible to the external PC in the network topology (Figure 2). This lab verifies that External PCs/Devices are able to access the web server's webpage while the webserver is unable to ping LAN PCs or the IT Management PC. 

## Lessons Learned
The lesson I learned during this lab includes configuring pfSense firewall with NAT rules to allow External PCs to access a webserver in a DMZ network. Another lesson that I learned during this lab was that the position of each firewall rule is important because it implements them from top to bottom. Also, it is important to ensure that webserver is accessible to the internet while also protecting access to a LAN or devices inside of a management network. 

## Deliverables

### (Figure 1) NAT Rules Configuration in pfSense Firewall GUI.

![NAT Rules Configuration](./Images/NAT_Rules.png)

### (Figure 1-2) Firewall Rules for ISP in pfSense Firewall GUI.

![NAT Rules Configuration Part 2](./Images/NAT_Rules2.png)

### (Figure 2) Ubuntu Server Webpage accessible to internet host. 

![Web Server Accessible to Internet Verification](./Images/Web_Server_Accessible_To_Internet.png)
