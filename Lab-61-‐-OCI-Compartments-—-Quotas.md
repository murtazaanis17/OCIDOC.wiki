## OCI Compartment Quotas

### Overview

OCI Compartment Quotas provide a way for administrators to control the amount of specific OCI resources that a compartment can consume.

A quota acts as a compartment-level governance mechanism. It allows an organization to define resource consumption boundaries for different environments such as Development, Testing, and Production.

For example, an administrator can configure a Compute quota for a Development compartment so that it can consume up to a specified number of Compute OCPUs.

### Why Quotas Are Used

Compartment quotas are useful for:

* Controlling resource consumption.
* Preventing a single compartment from consuming excessive resources.
* Establishing resource boundaries between teams and environments.
* Supporting cloud governance and organizational policies.
* Managing resource allocation across Development, Testing, and Production environments.

### Quota and Service Limit

A service limit represents the broader limit available to a tenancy for a particular OCI service or resource.

A compartment quota provides an additional governance boundary for a specific compartment.

For example:

Tenancy Service Limit = 100 OCPUs

Development Quota = 4 OCPUs

Testing Quota = 8 OCPUs

Production Quota = 32 OCPUs

The quota does not increase the tenancy's service limit. Instead, it controls the permitted consumption within the compartment.

### Quota and IAM Policy

IAM policies and quotas solve different problems.

IAM policies determine who is authorized to perform an operation, while quotas determine how much of a resource a compartment can consume.

For example, a user may have permission to create Compute instances in a compartment, but the operation can still be prevented if the applicable compartment quota has been exhausted.

### Quota Policy Actions

OCI quota policies use statements to define resource consumption rules.

Common quota actions include:

* `set` — defines a quota value.
* `zero` — prevents consumption of a specified quota-controlled resource.
* `unset` — removes a previously configured quota rule.

Example:

`set compute quota standard-e4-core-count to 4 in compartment DEV`

This conceptually establishes a Compute OCPU quota for the DEV compartment.

### Important Point

A quota should not be confused with a resource reservation.

A quota establishes a maximum permitted consumption boundary; it does not mean that the configured quantity of resources has been physically reserved exclusively for the compartment.

### Summary

OCI Compartment Quotas are primarily used for cloud governance and resource consumption control. They allow administrators to establish compartment-level limits while IAM policies control authorization and service limits define the broader capacity available to the tenancy.

## Practical Lab — Create an OCI Compartment Quota

**Lab Objective** - Create a compartment quota that limits Compute OCPU consumption in a Development compartment.

**Architecture**

<img width="294" height="150" alt="image" src="https://github.com/user-attachments/assets/45209b70-b483-4206-9e45-55f98fef6ed4" />

Step 1 - Go to Menu >> Governance & Administration >> Quota policies >> Create Quota

Give it a name and description, select compartment and enter policy

<img width="898" height="589" alt="image" src="https://github.com/user-attachments/assets/98178d3c-aaad-4bbd-bebf-ba46b032bd3c" />

```
set compute-core quota standard-e5-core-count to 10 in compartment apple_compute_and_storage_compartment
```
Step 2 - hit create

<img width="1202" height="462" alt="image" src="https://github.com/user-attachments/assets/270c323c-1f86-4cce-bd94-12d6d67c1c59" />

Step 3 - Now comes the most useful part of the lab, we will test if the policy is working or not

As we have selected apple compute and storage compartment with maximum 10 OCPUs 

<img width="1240" height="330" alt="image" src="https://github.com/user-attachments/assets/71d99505-6a6d-4841-95ee-3644eb8c274f" />

As we see in the above snap, 2 OCPUs are already in use and we are left with 8 OCUPs

Lets try to exceed the set limit

<img width="1511" height="678" alt="image" src="https://github.com/user-attachments/assets/6c68c5a2-0ec3-435e-9ac7-e90ef921c37d" />

.

<img width="1505" height="542" alt="image" src="https://github.com/user-attachments/assets/0caec0c7-8ae9-40ad-8c8b-8ef39a566a09" />

As we see in above snap, we are getting - API Error
The following compartment quotas were exceeded

### Important Observation — Availability Domain Scope

During testing, it was observed that the OCI Compute quota is **scoped to the Availability Domain (AD)**.

The configured quota was:

```text
Quota: 10 OCPUs
Resource: E5 Compute
Scope: Availability Domain
```

The compartment had existing E5 Compute resources consuming **2 OCPUs in AD-2**. A new **9-OCPU** E5 instance was then created in **AD-1**, and the instance was successfully provisioned.

This occurred because the quota is evaluated **separately for each Availability Domain**.

```text
Compartment
│
├── AD-1
│     ├── Used: 9 OCPUs
│     └── Quota: 10 OCPUs
│
└── AD-2
      ├── Used: 2 OCPUs
      └── Quota: 10 OCPUs
```

Therefore, the 2 OCPUs consumed in AD-2 did not reduce the available quota in AD-1.

The same behavior was verified in reverse: when attempting to create a 9-OCPU E5 instance in AD-2, the operation was rejected because the existing 2 OCPUs plus the requested 9 OCPUs would exceed the 10-OCPU quota applicable to AD-2.

### Key Learning

> **OCI Compute quotas with Availability Domain scope are evaluated independently for each AD. The quota should therefore not be interpreted as a single 10-OCPU limit shared across all Availability Domains.**

This distinction is important when designing OCI resource-governance policies across multiple Availability Domains.
