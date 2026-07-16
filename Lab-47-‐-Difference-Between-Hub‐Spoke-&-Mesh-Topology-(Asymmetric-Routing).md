## Introduction to Network Topology

- A network topology is the physical or logical arrangement of devices, networks, and communication paths within an IT infrastructure. It defines how different systems communicate and how data travels from one location to another.

In Oracle Cloud Infrastructure (OCI), network topology plays a significant role in designing secure, scalable, and highly available cloud environments. A well-designed topology simplifies management, reduces operational costs, improves performance, and enhances security.

Organizations choose different topologies depending on their business requirements, number of Virtual Cloud Networks (VCNs), security policies, and future scalability.

**Key Benefits**

* Defines communication paths between networks
* Improves network organization
* Simplifies troubleshooting
* Enhances security and traffic control
* Supports future expansion

<img width="757" height="505" alt="image" src="https://github.com/user-attachments/assets/359f229d-f1a9-426f-99fa-1c803e7cac8a" />


## What is Mesh Topology


A Mesh Topology is a network architecture where every network has a direct connection with every other network.

For example, if four VCNs exist, each VCN establishes a separate connection to every other VCN.

This creates multiple communication paths, allowing traffic to travel directly to its destination without passing through any intermediate network.

Because every VCN maintains direct connectivity, communication is very fast and does not rely on a central point.

However, as the number of networks increases, the number of connections increases rapidly, making the architecture difficult to manage.

**Example**

Suppose there are four departments:

* HR
* Finance
* Production
* Sales

Each department is connected directly with all the others.

If Finance wants to communicate with Sales, it uses its own dedicated connection.

**Advantages**

* Very low latency
* Direct communication
* No single point of failure
* Faster packet delivery

**Disadvantages**

* Large number of connections
* Complex routing tables
* Difficult management
* Higher operational cost
* Not ideal for large enterprises

<img width="508" height="505" alt="image" src="https://github.com/user-attachments/assets/b4e7bf03-55d1-4d38-85b1-557392fb9492" />


## What is Hub-Spoke Topology

A Hub-Spoke Topology is a centralized network architecture where one central VCN (called the Hub) manages communication between all other VCNs (called Spokes).

Unlike Mesh topology, the spoke networks do not communicate directly with each other.

Whenever one spoke needs to communicate with another, the traffic first reaches the Hub and is then forwarded to the destination spoke.

The Hub usually contains shared services such as:

* Firewall
* NAT Gateway
* DRG
* Bastion Host
* DNS
* Load Balancer
* Network Virtual Appliance (NVA)

This design allows administrators to apply security policies from one central location instead of configuring every individual VCN.

**Example**

Suppose an organization has four departments:

* HR
* Finance
* Production
* Sales

Instead of creating connections between every department, each department connects only to the Hub.

If HR needs to communicate with Sales:

HR → Hub → Sales

**Advantages**

Centralized security
Easier management
Better scalability
Reduced routing complexity
Lower maintenance cost
Easy monitoring

**Disadvantages**

* Hub failure can affect communication (unless designed for high availability)
* Slightly higher latency because traffic passes through the Hub

<img width="665" height="725" alt="image" src="https://github.com/user-attachments/assets/c5d4b853-8336-4895-a4b7-c07bc07bbfd8" />

## Difference Between Mesh & Hub-Spoke Topology

<img width="683" height="380" alt="image" src="https://github.com/user-attachments/assets/01d566e3-f0af-47a1-b888-68a066900d04" />

<img width="839" height="456" alt="image" src="https://github.com/user-attachments/assets/16d13992-f5eb-4679-b502-29b16f7a736e" />

## Understanding Asymmetric Routing

Asymmetric routing occurs when network packets travel from the source to the destination using one path but return using a different path.

**For example:**

Forward path:

```
Client
   ↓
Firewall-1
   ↓
Server
```

Return path:

```
Server
   ↓
Firewall-2
   ↓
Client
```

Since the firewall that received the request never receives the response, the session information becomes invalid.

Stateful firewalls maintain a session table.

If return traffic arrives through another firewall, the firewall cannot match the session and may drop the packets.

This results in:

* Connection failures
* Packet drops
* Application timeout
* Difficult troubleshooting

**Why Hub-Spoke Helps Prevent Asymmetric Routing**

In Hub-Spoke architecture, all traffic flows through the Hub.

Example:

```
Client
   ↓
Firewall
   ↓
Hub
   ↓
Spoke
```

Return:

```
Spoke
   ↓
Hub
   ↓
Firewall
   ↓
Client
```

Both directions use the same security device, so the firewall maintains the session correctly.

Benefits include:

* Symmetric routing
* Better firewall inspection
* Consistent security policy
* Easier troubleshooting
* Predictable traffic flow

<img width="840" height="458" alt="image" src="https://github.com/user-attachments/assets/1676db50-8cf5-472c-ac91-eec3362c0930" />
