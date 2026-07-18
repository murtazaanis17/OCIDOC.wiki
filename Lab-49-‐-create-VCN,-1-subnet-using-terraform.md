In this lab, we are going to create a VCN for our spoke application, which we have already created using a Terraform modular approach.

Now here as well, we will be using Terraform to create VCN first and then the required subnets.

## Create VCN stack

1. Go to OCI console and navigate to Networking >> Create VCN >> Enter name, compartment and CIDR block and hit save as stack

<img width="1515" height="620" alt="image" src="https://github.com/user-attachments/assets/cafbbe08-1ed4-4266-9e65-da20f919bc3a" />


2. Next we will download the stack file and use this code to create our vcn using terraform

<img width="1458" height="730" alt="image" src="https://github.com/user-attachments/assets/7b6eb588-edb9-4719-ad57-7a399921b7eb" />

