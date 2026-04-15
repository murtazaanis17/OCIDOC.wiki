# CIDR and IP Subnetting with MXToolbox

## What is CIDR

CIDR (Classless Inter-Domain Routing) is the standard method used to manage and allocate IP addresses on the internet and within private networks.

The Core Concept: The "Slash" Notation
CIDR uses a format called CIDR notation, which looks like an IP address followed by a forward slash and a number (e.g., 192.168.1.0/24).

The number after the slash represents the prefix length—specifically, how many bits of the 32-bit IP address are "locked" to identify the network. The remaining bits are available to identify individual devices (hosts) on that network.

<img width="658" height="585" alt="image" src="https://github.com/user-attachments/assets/195cd961-9817-4d3b-87e3-4016e4ca9a42" />


## Masking

Masking is a way to restrict the user from moving to the next bit of IP address. Masking increment happens from left to right. When masking is done, you can not use this IP.

<img width="891" height="394" alt="image" src="https://github.com/user-attachments/assets/f46a8c4f-027b-46aa-9868-c381b83dd02f" />


## IP Subnetting

IP Subnetting is the practice of dividing a single large network into two or more smaller, manageable sub-networks (called subnets).

In networking, every IP address belongs to a network. If you have thousands of devices on one single network, it becomes congested, slow, and difficult to secure. Subnetting solves this by carving that big block of addresses into smaller "rooms."

We have a very important tool where we can do subnet calculation.

Visit Subnet Calculator Mxtoolbox

<img width="1546" height="800" alt="image" src="https://github.com/user-attachments/assets/607ef6ab-88a9-4e0b-ae45-fb047d795028" />



Put the IP address and select the subnet range (CIDR) to see the complete information about that IP address.

<img width="1020" height="465" alt="image" src="https://github.com/user-attachments/assets/8d7fa7e8-d898-444d-bb7e-296832608435" />



<img width="1019" height="474" alt="image" src="https://github.com/user-attachments/assets/cb2d1077-2a01-47b2-bab9-97f3715f30d1" />



<img width="678" height="333" alt="image" src="https://github.com/user-attachments/assets/67695966-9482-4ddf-85ee-ea33962851ae" />


Assigning the IP address is a crucial part of networking. We have to be very careful with the CIDR range.
