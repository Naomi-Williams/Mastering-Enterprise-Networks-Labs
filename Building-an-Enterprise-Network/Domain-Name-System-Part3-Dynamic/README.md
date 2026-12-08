# Domain Name System Part 3 - Dynamic DNS

## Purpose
The purpose of this lab was to build a dynamic DNS server which show a more practical configuration of a DNS server. Another purpose of this lab was to learn how to troubleshoot software problems because there was a lot of problems that came up when trying to complete this assignment. Also, the purpose of this lab is to understand how DNS packets are sent over the network by identifying them in Wireshark.

## Materials
- Ubuntu Server VM
- DNS server configuration VM
- GNS3 VM
- GNS3 workspace
- Tiny Core Linux VMs
- MikroTik Router

## Results
The result of this lab include I was able to capture Blue PC and green pc successfully pinging each other by name (Figure 2), and (Figure 1), (Figure 1-2), (Figure 2), and (Figure 2-2). Another this that worked well was I was able to capture a blue pc and green pc successfully performing a DNS query resolution and with NS1 server in Wireshark (Figure 1-3), and (Figure 2-3). Another thing that worked well during this was I was able to het live stream of NS1 reports of the DHCP handshake and zone logs when blue pc 3 and green pc 3 was rebooted (Figure 1-4), and (Figure 2-4).

## Lessons Learned
The lessons that I learned during this lab was that it's important to have enough time to do this lab because it took a lot of time to troubleshoot through software problems. Another lesson I learned is that there be some software or configuration problems with the tiny core Linux VMs since it's hard to get the DNS packets show up in Wireshark. Another lesson I learned during this lab was how to configure a Dynamic DNS server.

## Deliverables
![DNS Part 3 - Dynamic](./Images/MEN_LAB_12_Figure1.png)
![DNS Part 3 - Dynamic](./Images/MEN_LAB_12_Figure1-2.png)
![DNS Part 3 - Dynamic](./Images/MEN_LAB_12_Figure1-3.png)
![DNS Part 3 - Dynamic](./Images/MEN_LAB_12_Figure1-4.png)

### Homework Assignment 1
![DNS Part 3 - Dynamic](./Images/MEN_LAB_12_Figure2.png)
![DNS Part 3 - Dynamic](./Images/MEN_LAB_12_Figure2-2.png)
![DNS Part 3 - Dynamic](./Images/MEN_LAB_12_Figure2-3.png)
![DNS Part 3 - Dynamic](./Images/MEN_LAB_12_Figure2-4.png)
