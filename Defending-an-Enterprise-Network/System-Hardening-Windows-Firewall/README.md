# Windows Firewall System Hardening Using Active Directory and Group Policies

## Project Purpose
This project involves configuring and implementing Windows Defender Firewall rules within a simulated enterprise network environment using GNS3, VirtualBox, Windows Server, Ubuntu Server, and Windows 11 Desktop. The purpose of this lab was to demonstrate how Active Directory and Group Policy can be used to centrally manage firewall configurations across domain-connected Windows Clients. I configured inbound and outbound firewall rules to restrict ICMPv4 communication between devices on different network segments. I then tested the firewall configurations to verify that unauthorized communication was successfully blocked.

## Materials
- **GNS3:** Network topology design and network simulation.
- **Oracle VirtualBox**: Virtual machine deployment and management.
- **Windows Server**: Server administration and Active Directory management.
- **Windows 11**: Domain-connected client machines.
- **Ubuntu Server**: Web Server deployed within the DMZ.
- **MikroTik Router**: Network routing and IP address configuration.
- **Windows Defender Firewall**: Host-based firewall configuration.
- **Group Policy Management (GPMC)**: Centralized security policy administration.

## Lab Objectives
- Deploy and configure a server-based firewall management environment.
- Integrate Windows clients into an Active Directory domain.
- Create and manage Organizational Units(OUs) and Group Policy Objects (GPOs).
- Configure inbound and outbound Windows Defender Firewall Rules.
- Restrict ICMPv4 Echo Requests between network segments.
- Verify firewall behavior through connectivity testing.

## Lessons Learned
This lab provided me with hands-on experience with centralized firewall management and network security enforcement in a simulated enterprise environment. A lesson I learned during this project was using Active Directory and Group Policies to distribute security configurations across multiple Windows clients. I also developed a better understanding of how inbound and outbound firewall rules control network communication and how connectivity testing can be used to validate security configurations. 

## Skills
- Windows Server Administration
- Active Directory Domain Services (AD DS)
- Group Policy Management (GPMC)
- Windows Defender Firewall Configuration
- Inbound and Outbound Firewall Rules
- Network Segmentation and DMZ Configuration
- ICMPv4 Traffic Filtering
- IP Addressing and Subnetting
- Router Configuration
- Network Troubleshooting
- Virtual Machine Deployment
- Network Security Hardening

## Deliverables/Lab Evidence
### (Figure 1) - GNS3 Network Topology
![GNS3 Network Topology](./Images/GNS3_Network_Topology.png)

### (Figure 2) - Router Configurations
![Router Configurations](./Images/Router_Configurations.png)

### (Figure 3) - Inbound and Outbound Firewall Rules for GPO (EagleOU)
![Firewall Rules in GPO](./Images/Firewall_Rules_GPO.png)

### (Figure 4) - Web Server successful ping to Windows Client 1 
![Web Server Unsuccessful ping to windows client](./Images/Web_Server_Unsuccessful_Ping.png)

### (Figure 5) - Windows Client 3 unsuccessful ping to Web Server 
![Windows Client Unsuccessful ping to Web Server](./Images/Blocked_Ping_Verification.png)

**Disclaimer: This project was completed in an isolated virtual lab environment and does not represent a production network deployment.**
