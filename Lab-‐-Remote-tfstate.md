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