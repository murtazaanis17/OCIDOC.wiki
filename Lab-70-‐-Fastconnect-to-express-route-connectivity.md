# Lab: FastConnect to ExpressRoute Connectivity (OCI to Azure)

## 1. Overview of FastConnect

**Oracle Cloud Infrastructure (OCI) FastConnect** is a dedicated, private connectivity service that enables organizations to connect their on-premises data centers or supported cloud environments to OCI without relying on the public internet for the private network path.

FastConnect provides more predictable network performance, consistent bandwidth, and lower network variability compared with internet-based connectivity. It can be used for enterprise workloads, hybrid cloud connectivity, and cloud-to-cloud migration scenarios.

When connecting OCI with Microsoft Azure, FastConnect works alongside **Microsoft Azure ExpressRoute** to establish private connectivity between the two cloud environments. This connectivity can be implemented through supported Oracle–Microsoft interconnection locations or through a network service provider, depending on the deployment architecture.

### Key Components

- **OCI FastConnect:** Provides private connectivity to OCI.
- **Azure ExpressRoute:** Provides private network connectivity to Azure.
- **OCI DRG (Dynamic Routing Gateway):** Connects the OCI VCN to the external private network.
- **Azure ExpressRoute Gateway:** Connects an Azure Virtual Network (VNet) to an ExpressRoute circuit.
- **Private routing:** Uses BGP to exchange network routes between supported endpoints.
- **Private IP addressing:** Enables communication between workloads using private IP addresses, subject to routing and security configurations.

## 2. Objective of the Lab

The objective of this lab is to understand and demonstrate private network connectivity between Oracle Cloud Infrastructure (OCI) and Microsoft Azure using OCI FastConnect and Azure ExpressRoute.

This lab simulates an **Azure-to-OCI migration scenario** in which workloads hosted in an Azure Virtual Network communicate with workloads hosted in an OCI Virtual Cloud Network (VCN) through a private network connection.

The lab will focus on understanding the connectivity architecture, configuring the required network gateways and routing components, exchanging routes using BGP where supported, and validating private IP connectivity between the two cloud environments.

### Expected Outcomes

- Understand the role of FastConnect and ExpressRoute in cloud-to-cloud connectivity.
- Understand the purpose of DRG and Azure ExpressRoute Gateway.
- Understand private routing and BGP route exchange.
- Establish or simulate private connectivity between Azure and OCI, depending on the available lab environment.
- Validate connectivity between Azure and OCI private IP addresses.
- Understand how private connectivity supports secure data transfer and workload migration between clouds.

## 3. High-Level Architecture

```text
          MICROSOFT AZURE
    +--------------------------+
    |      Azure VNet           |
    |                           |
    |   Azure VM                |
    |   Private IP              |
    +-------------+-------------+
                  |
       ExpressRoute Gateway
                  |
          ExpressRoute Circuit
                  |
       Supported Private Interconnect
         or Network Provider
                  |
            OCI FastConnect
                  |
       OCI Dynamic Routing Gateway
                  |
    +-------------+-------------+
    |        OCI VCN              |
    |                             |
    |   OCI Compute Instance     |
    |   Private IP               |
    +----------------------------+

      Private Network Connectivity
```

## 4. Important Note

FastConnect and ExpressRoute are not simply gateways that can be connected directly in every environment. The actual implementation depends on the supported Oracle–Microsoft interconnection model, the selected region, and the availability of a supported connectivity provider.

A real end-to-end lab requires the appropriate FastConnect and ExpressRoute provisioning, circuit or connection configuration, gateway attachments, routing, and network security rules. If dedicated connectivity is unavailable in the lab environment, the architecture can be documented or simulated, but this should not be presented as a live FastConnect connection.

---

## 5. Practical Step by Step Lab

### Prepare Azure Architecture

Step 1 - Setup an account in Azure

<img width="1516" height="587" alt="image" src="https://github.com/user-attachments/assets/9854fc2b-3c5d-48e3-b331-ed87ce9263f2" />

---

Step 2 - Create compartments/Subscription and Resource Group

As we have created parent compartment > Child compartment in OCI, the same we need subscription and Resource group in Azure

<img width="1384" height="534" alt="image" src="https://github.com/user-attachments/assets/2a26dd3c-66e7-4e12-a061-fb6e67d5e9fc" />

We have a subscription created here, we will go ahead and create a resource group

<img width="448" height="654" alt="image" src="https://github.com/user-attachments/assets/6bb99b39-7e63-4101-8a6b-f8c26d38d754" />

<img width="1508" height="360" alt="image" src="https://github.com/user-attachments/assets/ddc9b3fe-335f-454d-bc90-648900397678" />

---

Step 3 - Create VCN/Virtual Network (Vnet)

In OCI we call it VCN but in Azure we have Vnet

<img width="559" height="654" alt="image" src="https://github.com/user-attachments/assets/bf458a82-382f-4c3e-ad05-fa97a2e6d145" />

As we can see deployment is in progress

<img width="1177" height="425" alt="image" src="https://github.com/user-attachments/assets/8dc544ed-0b7b-4c61-a77b-d0a92cd7251d" />

---

Step 4 - Create virtual network gateway

We will create VNG with expressroute gateway 

<img width="575" height="638" alt="image" src="https://github.com/user-attachments/assets/debfc115-ac7c-4f2e-9bbd-b7279212de17" />

.

<img width="1216" height="386" alt="image" src="https://github.com/user-attachments/assets/62730fd8-0c84-4628-8bf0-bec69b262c42" />

---

Step 5 - Next we will create virtual machine

<img width="1269" height="516" alt="image" src="https://github.com/user-attachments/assets/91c560a0-b247-4aff-9d1f-b6c3daef4b53" />

---

Step 6 - Next we will have express route in place to connect with OCI fastconnect

<img width="1224" height="446" alt="image" src="https://github.com/user-attachments/assets/11e70a8b-1dfc-4b9d-947e-30acc7b44036" />

---

Step 7 - Connect VM using SSH using Azure CLI

<img width="689" height="584" alt="image" src="https://github.com/user-attachments/assets/a4775e10-b37f-48ea-9eb1-f3ac1ca46909" />

.

<img width="483" height="286" alt="image" src="https://github.com/user-attachments/assets/cf366e4f-8f42-4f75-8c8c-cd8adb3d2bee" />

---

### Prepare OCI Architecture

Step 1 - Login to OCI console, Go to Fastconnect >> Create fastconnect

**1. Connection type**

Connection type = FastConnect partner
Redundancy level = Single virtual circuit

**2. Configuration**

Virtual circuit

Name = toAzureFC ||
Compartment = hub_network_compartment ||
Partner = Microsoft Azure: ExpressRoute

Virtual circuit type = Private virtual circuit ||
Traffic = All traffic ||
Select DRG Compartment and DRG ||
bandwidth = 1GBPS ||
Partner Service Key = (We will get it from Azure)

BGP IP addresses 

Primary

Customer BGP IPv4 address - 172.17.0.2/30

Oracle BGP IPv4 address - 172.17.0.1/30

Secondary

Customer BGP IPv4 address - 172.17.0.6/30

Oracle BGP IPv4 address - 172.17.0.5/30

Review and Create

<img width="1253" height="344" alt="image" src="https://github.com/user-attachments/assets/ca15501b-2a3c-4ea1-88cc-d3a1f252625a" />

---

### Proceed to establish connection

Step 1 - Go to Azure Express route >> Connection >> Add connection

<img width="954" height="457" alt="image" src="https://github.com/user-attachments/assets/9a92352b-54ca-45a2-be4d-bb8af33bd94a" />

---

Step 2 - In OCI, the FastConnect virtual circuit To-Azure-FC is Provisioned and the IPv4 BGP state is Up. The private connection between Azure and OCI is established. 

<img width="1259" height="540" alt="image" src="https://github.com/user-attachments/assets/2d106319-b5d3-487d-9a18-86d0a68c1baf" />

.

<img width="1023" height="575" alt="image" src="https://github.com/user-attachments/assets/2ad344ff-04c6-4a5f-b919-e9348b606396" />

---

Step 3 - Go to DRG >> open DRG >> Attachments >> DRG route table >> Get all route rules

<img width="1149" height="495" alt="image" src="https://github.com/user-attachments/assets/64d270a4-f71b-4625-b2e7-a600c541d3d3" />

As we can see in above snap, next hope is there which is responsible for receiving traffic from Azure

---

Step 4 - We will now ping the Azure VM to bastion server and before that will update the necessary security rules.

<img width="495" height="126" alt="image" src="https://github.com/user-attachments/assets/fa20a193-2668-474a-b51b-d0a842d2e14a" />

As we can see we have logged in to private vm of Azure. Now we will ping the private vm of OCI.


