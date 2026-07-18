In this lab, we are going to create a VCN for our spoke application, which we have already created using a Terraform modular approach.

Now here as well, we will be using Terraform to create VCN first and then the required subnets.

## Create VCN stack

1. Go to OCI console and navigate to Networking >> Create VCN >> Enter name, compartment and CIDR block and hit save as stack

<img width="1515" height="620" alt="image" src="https://github.com/user-attachments/assets/cafbbe08-1ed4-4266-9e65-da20f919bc3a" />


2. Next we will download the stack file and use this code to create our vcn using terraform

<img width="1458" height="730" alt="image" src="https://github.com/user-attachments/assets/7b6eb588-edb9-4719-ad57-7a399921b7eb" />

## Create VCN using terraform

1. open code editor and create these files main.tf, provider block, variables, and prepare a vcn module

<img width="1230" height="395" alt="image" src="https://github.com/user-attachments/assets/4eec31c8-fe5d-478b-a958-ec170869bbd9" />

.

<img width="859" height="452" alt="image" src="https://github.com/user-attachments/assets/01076413-42ad-4b37-97be-fb37824f13fd" />

.

<img width="1222" height="463" alt="image" src="https://github.com/user-attachments/assets/e037ae7c-5340-4512-b1e2-4a19fc1d77e9" />

.

<img width="898" height="460" alt="image" src="https://github.com/user-attachments/assets/4cef7cba-c8c2-4d12-ac51-a2da66cb2c7d" />


2. Now we will run this code and see if we are able to create vcn or not

<img width="1203" height="509" alt="image" src="https://github.com/user-attachments/assets/3b6ab26b-583f-4a98-8956-39ac421fdde2" />

3. As we can see the code is ready to create vcn, will apply it

<img width="1199" height="548" alt="image" src="https://github.com/user-attachments/assets/80cb7218-db32-4448-911e-84ca225a0bc8" />

<img width="1285" height="488" alt="image" src="https://github.com/user-attachments/assets/ba1c4827-0b4e-4a15-8865-df609a933b11" />

VCN has been created successfully



