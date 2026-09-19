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

Step 1 - Go to 