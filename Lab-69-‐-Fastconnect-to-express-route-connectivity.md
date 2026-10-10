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

Step 1 - 