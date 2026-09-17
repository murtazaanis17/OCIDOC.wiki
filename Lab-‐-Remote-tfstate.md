## What is Terraform state?

When you create OCI resources using Terraform, Terraform maintains a file such as: **terraform.tfstate**

It records information Terraform needs to understand what it has already created.

For example:

Terraform Code
     >>
Creates OCI VCN
     >>
Creates Subnet
     >>
Creates Compute Instance
     >>
terraform.tfstate

The state may contain resource IDs, attributes, configuration-related information, and potentially sensitive values.

That's why you should not commit terraform.tfstate to GitHub.

## What is Remote State?

- Instead of keeping the terraform.tfstate file with all other code files, You store the state in a remote backend.

A very relevant architecture is:

<img width="328" height="408" alt="image" src="https://github.com/user-attachments/assets/8bd35290-0970-4956-9c46-727c1a4e4462" />

OCI Object Storage can be used as the remote location for Terraform state.

## Why do we need this?

- Imagine you're working in a team. Each developer will have their own terraform.tfstate file. Now Terraform doesn't have one common source of truth.

But with remote state, Everyone works against the same state.

# Configure Remote tfstate

**Objective **- The objective of this lab is to configure a remote Terraform backend using OCI Object Storage. By migrating the local terraform.tfstate file to a centralized remote location, you will ensure state consistency and enable multiple developers to work collaboratively on the same infrastructure code.

## Stage 1 — Prepare the new compartment & Bucket

<img width="1202" height="418" alt="image" src="https://github.com/user-attachments/assets/f8e677e6-d0ab-4ab2-b7a1-7e37a71780e3" />

.

<img width="1231" height="192" alt="image" src="https://github.com/user-attachments/assets/71ce947d-5c1c-4299-bda4-e1f7d313e5c2" />

## Stage 2 — Configure OCI Authentication

2.1 Check whether OCI CLI is configured, Go to OCI Code Editor and run these commands

```
oci --version
```
```
oci iam region-subscription list
```

<img width="651" height="214" alt="image" src="https://github.com/user-attachments/assets/45bbc0e1-6cfe-4d25-9c70-7196a83a2c15" />



