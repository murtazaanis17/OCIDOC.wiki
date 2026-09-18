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

2.1 Check whether OCI CLI is configured. Go to OCI Code Editor and run these commands

```
oci --version
```
```
oci iam region-subscription list
```

<img width="651" height="214" alt="image" src="https://github.com/user-attachments/assets/45bbc0e1-6cfe-4d25-9c70-7196a83a2c15" />

2.2 Test Terraform → OCI

Create provider.tf file and put this in it:

```
provider "oci" {
  region = "us-ashburn-1"
}
```

<img width="456" height="132" alt="image" src="https://github.com/user-attachments/assets/82ee4253-5e5d-4346-85c3-e0f056e0f9f8" />

then run 'terraform init'

<img width="691" height="196" alt="image" src="https://github.com/user-attachments/assets/cf86bdbb-7115-4d7c-a23b-8bb99be1b12a" />

Now run

```
terraform validate
```

<img width="462" height="87" alt="image" src="https://github.com/user-attachments/assets/04f57a91-f3f8-4cfc-b4fb-9aadb3c8352a" />

We have successfully established:

<img width="308" height="189" alt="image" src="https://github.com/user-attachments/assets/3c1d71f3-9606-463f-b728-842536f10f43" />


## Stage 3 — Configure OCI Object Storage as Remote State

3.1 We'll create a separate file: backend.tf 

Put this in it:

```
terraform {
  backend "oci" {
    namespace   = "id1jq1p13vli"
    bucket_name = "terraform_bucket"
    key         = "terraform.tfstate"
  }
}
```

Now run terraform init

<img width="455" height="173" alt="image" src="https://github.com/user-attachments/assets/9e37ea30-2b75-4ab0-86e0-4c5fb8be72d8" />

3.2 First upgrade Terraform

Run below commands

```
mkdir -p ~/bin
```
```
cd /tmp
```
```
wget https://releases.hashicorp.com/terraform/1.16.3/terraform_1.16.3_linux_arm64.zip
```

```
unzip terraform_1.16.3_linux_arm64.zip
```
```
mv terraform ~/bin/terraform
```
```
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc
```
```
source ~/.bashrc
```

```
which terraform
```
```
terraform version
```

<img width="458" height="94" alt="image" src="https://github.com/user-attachments/assets/2139d577-8715-45cc-8702-f8ce0bed5da6" />


Now our environment is ready for the actual remote-state configuration.

3.3 Edit the backend.tf file and put this new details into it

```
terraform {
  backend "oci" {
    namespace         = "id1jq1p13vli"
    bucket            = "terraform_bucket"
    key               = "terraform.tfstate"
    region            = "us-ashburn-1"
    tenancy_ocid      = "YOUR_TENANCY_OCID"
    auth              = "InstancePrincipal"
  }
}
```

3.4 Initialize the backend

run terraform init -reconfigure


<img width="679" height="198" alt="image" src="https://github.com/user-attachments/assets/bf1eef98-46db-4ead-b905-2212e3c00adb" />

Our OCI remote Terraform backend is now working.

## Stage 4 — Create a resource (instance) using terraform

We'll do this:

**OCI Console**
→ prepare the instance details/stack

**Terraform**
→ provision/manage the instance

**OCI Object Storage**
→ store terraform.tfstate remotely

**Verification**
→ prove the state exists remotely and inspect what Terraform actually stores. 

4.1 Prepare the instance in OCI Console

Go to Compute → Instances → Create Instance.

<img width="1048" height="512" alt="image" src="https://github.com/user-attachments/assets/f81f8d9b-7497-4ba9-8564-fcebdf8ad500" />

4.2 upload the main.tf file in cloud editor and prepare the variable.tf, terraform.tfvars, and update provider.tf

<img width="788" height="380" alt="image" src="https://github.com/user-attachments/assets/7366b2c5-68f9-4965-86fe-213f62c97512" />

Our Terraform configuration is valid, and we have:

backend.tf → OCI Object Storage remote backend

provider.tf → OCI provider using Instance Principal

variables.tf → reusable variables

terraform.tfvars → actual environment values

main.tf → variable-based OCI Compute instance

4.3 Now run terraform plan and then terraform apply

The Terraform plan is successful.

<img width="803" height="229" alt="image" src="https://github.com/user-attachments/assets/99cb49f1-feaa-43d3-9bc9-1c1a44d2fe90" />

**Terraform is ready to create the Compute instance while using the remote OCI Object Storage backend for state.**

<img width="1181" height="378" alt="image" src="https://github.com/user-attachments/assets/17a81479-b37e-490c-85f1-757b9d2c84e5" />

## Stage 5 — Verify the remote state

5.1 run this command

```
oci os object list \
  --bucket-name terraform_bucket \
  --namespace-name id1jq1p13vli
```

<img width="530" height="293" alt="image" src="https://github.com/user-attachments/assets/c3a42d39-b878-454a-8930-5c8e980f842d" />

5.2 The output confirms that OCI Object Storage now contains terraform.tfstate

<img width="1194" height="381" alt="image" src="https://github.com/user-attachments/assets/7cdbec0f-4d22-4046-bf93-5bf659ebf163" />

5.3 Our architecture is now:

<img width="350" height="270" alt="image" src="https://github.com/user-attachments/assets/66c91a93-0c2f-442b-a7d3-05300c1c4345" />
