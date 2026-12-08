# Domain Name System Part 1 - Authoritative DNS

## Purpose
The purpose of this of this lab is to learn how to configure an authoritative DNS server in GNS3 workspace. Another purpose of this lab is to get practical knowledge in how DNS servers work and how they must be configured correctly for them to actually work. Another purpose of this lab is to demonstrate a basic primary authoritative DNS server for multiple LANs.

## Materials
- GNS3 workspace
- GNS3 VM
- VirtualBox
- Ubuntu Server VM
- Tiny Core Linux VMs
  
## Results
The results of this lab include getting a screenshot of the GNS3 working environment with all the network configured and labeled (Figure 1), (Figure 2), and (Figure 3). Another thing that worked well include capturing forward domain resolution packets (Figure 1-2), (Figure 2-2), (Figure 3-2), and (Figure 3-5). Another thing that worked well include capturing reverse domain resolution packets (Figure 1-3), (Figure 2-3), (Figure 3-3), and (Figure 3-4). Something that also worked well was I was able to successfully ping PC2 by name from PC3 (Figure 1-4).

## Lessons Learned
The lessons that I learned during this lab include that it's important to follow the instructions to the letter because if I didn't things would work on the tiny core Linux VMs. Another thing that worked during this lab was I was able to configure a basic authoritative DNS server for multiple local area networks. Another thing I learned during this lab is that its import to save the configuration every time on the tiny core Linux VMs because if it's not the DNS services won't work.

## Deliverables
![DNS Part 1 - Authoritative](./Images/MEN_LAB_10_Figure1.png)
![DNS Part 1 - Authoritative](./Images/MEN_LAB_10_Figure1-2.png)
![DNS Part 1 - Authoritative](./Images/MEN_LAB_10_Figure1-3.png)
![DNS Part 1 - Authoritative](./Images/MEN_LAB_10_Figure1-4.png)

### Homework Assignment 1
![DNS Part 1 - Authoritative](./Images/MEN_LAB_10_Figure2.png)
![DNS Part 1 - Authoritative](./Images/MEN_LAB_10_Figure2-2.png)
![DNS Part 1 - Authoritative](./Images/MEN_LAB_10_Figure2-3.png)

### Homework Assignment 2
![DNS Part 1 - Authoritative](./Images/MEN_LAB_10_Figure3.png)
![DNS Part 1 - Authoritative](./Images/MEN_LAB_10_Figure3-2.png)
![DNS Part 1 - Authoritative](./Images/MEN_LAB_10_Figure3-3.png)
![DNS Part 1 - Authoritative](./Images/MEN_LAB_10_Figure3-4.png)
![DNS Part 1 - Authoritative](./Images/MEN_LAB_10_Figure3-5.png)
