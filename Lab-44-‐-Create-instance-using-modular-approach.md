## What is modular approach

A modular approach to create an instance means breaking the instance creation process into smaller, reusable modules instead of configuring everything in one place. This approach is widely used in cloud environments like Oracle Cloud Infrastructure (OCI), especially when using Infrastructure as Code (IaC) tools such as Terraform.

**Traditional (Monolithic) Approach**

Everything is defined in a single file:

Create VCN
   ↓
Create Subnet
   ↓
Create Security List
   ↓
Create NSG
   ↓
Create Instance
   ↓
Attach Boot Volume

**Problems:**

* Large code files
* Difficult to maintain
* Hard to reuse
* Changes can impact unrelated resources


**Modular Approach**

Each resource is created as a separate module.

Project
│
├── Network Module
│      ├── VCN
│      ├── Subnet
│      ├── Route Table
│      └── Security List
│
├── Compute Module
│      ├── Instance
│      ├── Boot Volume
│      └── VNIC
│
├── Storage Module
│      ├── Block Volume
│      └── Object Storage
│
├── IAM Module
│      ├── Groups
│      ├── Policies
│      └── Users
│
└── Root Module
       Calls all modules

Each module works independently.