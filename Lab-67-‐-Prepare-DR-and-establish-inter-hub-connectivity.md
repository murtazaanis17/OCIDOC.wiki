## What is DR (Disaster Recovery)

- Disaster Recovery (DR) is the process of protecting applications, infrastructure and data against major failures and ensuring that the workload can be restored or operated from a secondary location when the primary environment becomes unavailable.

The main objective of DR is to minimize:

* RTO — Recovery Time Objective: How quickly the application needs to be restored.
* RPO — Recovery Point Objective: How much data loss, measured in time, is acceptable.

For example:

If an application has an RTO of 30 minutes, the business expects the application to be recovered within 30 minutes after a disaster.

If an application has an RPO of 5 minutes, the business can tolerate losing at most approximately 5 minutes of data.

---

## Explain HA vs DR

This is very important for interviews.

### High Availability — HA

HA protects against failures within a region.

Example:

```
OCI Region
│
├── Availability Domain
│   ├── Fault Domain 1
│   ├── Fault Domain 2
│   └── Fault Domain 3
│
└── Application remains available
```

### Disaster Recovery — DR

DR protects against a larger-scale failure, including a regional outage.

```
Primary Region                 DR Region
     │                              │
     │                              │
     ▼                              ▼
   Compute  ─────── DR ────────>  Compute
   Storage  ─────── DR ────────>  Storage
   Network  ─────── DR ────────>  Network
```

Oracle specifically recommends cross-region DR when protection against a region-wide outage is required.

---

## Hot vs Cold DR

**Cold DR**

In a cold DR environment, the secondary environment is not actively running the complete application.

You maintain things such as:

* Network configuration
* Replicated/backup storage
* Application configuration
* Images/backups
* Terraform/IaC
* Required DNS/configuration

When disaster occurs:

```
PRIMARY
Application Running
       │
       │ Disaster
       ▼
DR REGION
Create/Start Compute
Attach Storage
Start Application
       │
       ▼
Application Available
```

**Advantages**

* Lower cost
* Fewer resources running continuously

**Disadvantages**

* Higher RTO
* Recovery requires more steps

**Hot DR**

In a hot DR environment, the secondary environment is already running and synchronized as much as possible.

```
PRIMARY REGION                 DR REGION
     │                              │
     │   Continuous replication    │
     ├─────────────────────────────►│
     │                              │
 Application                    Application
   RUNNING                         RUNNING
```

During disaster:
```
Primary
  X
  │
  │ Failover
  ▼
DR Region
  │
  ▼
Traffic redirected
```
This provides much faster recovery, but costs more because resources are continuously running. Oracle describes warm standby and active/active as higher-cost DR strategies with progressively lower RTO/RPO targets.

---

## Practical Lab — Step-by-Step

**Target architecture:-**
```
PRIMARY — Ashburn                         DR — Phoenix
──────────────────                        ──────────────────

Compartment                               Compartment
     │                                         │
     ├── VCN                                   ├── VCN
     │    │                                    │
     │    └── Public Subnet                    └── Public Subnet
     │             │                                    │
     │          Compute VM                         DR VM
     │             │
     │          Application
     │
     ├── Object Storage ────────────────► DR Object Storage
     │
     └── Load Balancer                         DR Load Balancer
```

Full Stack DR supports Compute, Block Volume groups, Object Storage and Load Balancers as DR resources.

---

### STEP 1 — Switch to your DR region

In OCI Console, change the region from: US East (Ashburn) to US West (Phoenix)

<img width="1264" height="484" alt="image" src="https://github.com/user-attachments/assets/47cecd74-edf1-4d5c-8859-a23e875bde36" />
<img width="228" height="257" alt="image" src="https://github.com/user-attachments/assets/5316889f-f3b2-4e2e-9298-71372ae69598" />

### STEP 2 — Create DR compartment

We will not be creating any new compartment here. We will use the same tenancy compartment structure as primary.

### STEP 3 — Create Network architecture

Go to: Networking >> Virtual Cloud Networks >> Create VCN

We will be creating the same hub and spoke architecture in DR region

1. DR hub VCN created with CIDR - 10.0.2.0/24
2. DR hub public subnet created with CIDR - 10.0.2.0/25 with IG, custom RT and SL

3. DR spoke VCN created with CIDR - 10.0.3.0/24
4. DR spoke private subnet created with CIDR - 10.0.3.0/25 with custom RT and SL
5. DR spoke public subnet created with CIDR - 10.0.3.128/26 with custom RT and SL

Next we will create DRG and attach the HUB n SPOKE

1. DR hub DRG is created in hub compartment.
2. DR hub vcn attachment is created and attached in DR hub public subnet rt
3. DR spoke vcn attachment is created and attached in DR spoke private subnet rt

Now we need to create loan balancer as well but before that we will provision instance first.

<img width="414" height="406" alt="image" src="https://github.com/user-attachments/assets/c7aad185-f2b8-466e-96f6-a3465db1a6dc" />

---

### STEP 4 — Resource Creation

1. DR bastion server has been created under public subnet using custom image

<img width="1121" height="110" alt="image" src="https://github.com/user-attachments/assets/66276c1a-35ea-48ed-899d-98619e8df550" />

2. DR spoke instance has been created under private subnet using custom image

<img width="1126" height="108" alt="image" src="https://github.com/user-attachments/assets/b864a396-da02-4d45-a709-b8b424b37b03" />

---

### Step 5 - Establish hub and spoke connectivity

As we can see, So far our network architecture and hub and spoke connectivity is working.

<img width="654" height="173" alt="image" src="https://github.com/user-attachments/assets/9fb9472d-2cff-4dbd-a6ef-400b7c9951b2" />

---

### Step 6 - Push the code and create load balancer

1. Code has been added in the pvt instance and load balancer has been created.

<img width="1178" height="470" alt="image" src="https://github.com/user-attachments/assets/f8e2b29e-5457-4eb0-9ba6-c913f6cee734" />

2. As we can see the DR setup is up and running on its own.

<img width="791" height="504" alt="image" src="https://github.com/user-attachments/assets/5ef2d763-8976-40c1-b9c3-ce1a76705593" />

---
### Step 7 - Configure data replication

Configure Block Volume for the application VM if it has persistent block storage. Since we do not have such block storage we will skip this step.

---

### Step 8 - Create Primary DR Protection Group

1. Go to Primary region (Ashburn) >> Menu >> Migration & Recovery >> Disaster Recovery >> Create DR protection group

2. Give name, compartment, select the bucket, role unconfigured

<img width="1005" height="646" alt="image" src="https://github.com/user-attachments/assets/eec2451b-4d3f-464f-ba05-ba30dff37ba4" />

---

### Step 9 - Create Standby DR Protection Group

1. Go to DR region (Phoenix) >> Menu >> Migration & Recovery >> Disaster Recovery >> Create DR protection group

<img width="978" height="640" alt="image" src="https://github.com/user-attachments/assets/7fec5f00-acd0-4c32-9806-2c5e5f35326a" />

---

### Step 10 - Associate primary and standby DRPG

1. Go back to the Primary DRPG >> Choose Associate the DRPG role.

<img width="1194" height="621" alt="image" src="https://github.com/user-attachments/assets/6fa2f7f3-05bd-4824-a457-56ca3558deec" />

<img width="1025" height="326" alt="image" src="https://github.com/user-attachments/assets/7b133c68-5c18-4578-b966-a63c83e011c3" />

2. After association, OCI automatically establishes the opposite Standby relationship for the peer.

<img width="1246" height="527" alt="image" src="https://github.com/user-attachments/assets/9f730fec-f4c6-44f5-863a-9f9347e7196c" />

---

### Step 11 - Add members to Primary DRPG

1. Go to Primary DRPG >> Members >> Manage members >> Add member

<img width="1189" height="610" alt="image" src="https://github.com/user-attachments/assets/ef97163b-8934-4b83-81e0-b5c3ba14813b" />

2. Next add member and select load balancer in resource type

<img width="868" height="416" alt="image" src="https://github.com/user-attachments/assets/1393a136-3d40-4d56-b70b-4f3d55bef3ca" />

---

### Step 12 -Add members to Standby DRPG

1. Go to Standby DRPG >> Members >> Manage members >> Add member

Add VM and load balancer

<img width="1203" height="334" alt="image" src="https://github.com/user-attachments/assets/58a04e4f-b607-4496-9ca5-168d87caaaab" />

---
### Step 13 - Configure Load Balancer mapping

1. Go to Primary DRPG >> manage members, click on load balancer and add the backend set and same process in DR region as well.

<img width="852" height="355" alt="image" src="https://github.com/user-attachments/assets/e9fbbd1b-e523-4c13-9802-61a98cc0d18b" />

---

### Step 14 - Create a DR Plan

Go to the Standby DR Protection Group >> Plans >> Create Plan

<img width="1178" height="160" alt="image" src="https://github.com/user-attachments/assets/381cda13-dca0-4df2-a81f-f0fd1513dac3" />

Full Stack DR automatically generates the recovery workflow/plan groups.

### Step 15 - Run Prechecks

<img width="1232" height="631" alt="image" src="https://github.com/user-attachments/assets/99cd9cdd-854d-4797-b5df-1d40a1dd073c" />

Full Stack DR performs checks for the DRPG, Compute, storage replication and other resources before plan execution.

### Step 16 - Run DR Drill

We have created DR drill plan and executed the drill plan

<img width="1188" height="575" alt="image" src="https://github.com/user-attachments/assets/fa04a92a-1fee-4c30-8d3f-74a393412a8c" />

