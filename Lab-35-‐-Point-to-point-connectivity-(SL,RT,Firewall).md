When troubleshooting connectivity between two servers (for example, Server A → Server B on port 443), a simple way to think about it is:

## Point-to-Point Connectivity Flow

<img width="360" height="588" alt="image" src="https://github.com/user-attachments/assets/fb1c1a10-7a59-4428-907d-828b490aadde" />

### 1. Security List (SL) / NSG

In OCI, Security Lists and NSGs act like a network firewall.

For traffic to reach Server B on port 443:

Ingress Rule on Destination

```
Source: Server A IP/CIDR
Protocol: TCP
Port: 443
Action: Allow
```

If this is missing:

* Telnet usually times out
* Packets are dropped before reaching the server

### 2. Route Table (RT)

The Route Table tells OCI where to send packets.

Example:

```
Destination CIDR    Target
10.0.1.0/24         Local
10.0.2.0/24         DRG/LPG
0.0.0.0/0           Internet Gateway
```

If a route is missing:

* Traffic never reaches the destination subnet
* Ping and telnet usually fail

### 3. OS Firewall

Even if OCI allows traffic, the Linux firewall can still block it.

Oracle Linux 9 uses firewalld.

Check:

```
sudo firewall-cmd --list-all
```

Allow HTTPS:

```
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --reload
```

If blocked:

* Usually results in timeout
* Depends on firewall configuration