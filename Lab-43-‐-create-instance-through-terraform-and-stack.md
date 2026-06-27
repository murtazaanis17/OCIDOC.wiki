In this lab, we will see how to create an instance on the backend using Terraform. This process improves efficiency, allowing n instances to be created in seconds.

# Method 1 - Using code editor

## How to create a stack

1. Go to compute >> Instances >> create instance >> give name and other details

<img width="1164" height="544" alt="image" src="https://github.com/user-attachments/assets/d9c0e6b9-fa2b-47db-94e9-bf73b17c390d" />


2. Now after selecting everything we will not hit create, instead, click on save as stack

<img width="1485" height="687" alt="image" src="https://github.com/user-attachments/assets/4abb62d0-99d6-4260-8580-6aadd0359076" />


3. Now just the next two times 

<img width="1052" height="628" alt="image" src="https://github.com/user-attachments/assets/94b785c4-f9b6-42b5-bc4b-0936a50ef4e0" />


4. In review section, click on create

<img width="1077" height="624" alt="image" src="https://github.com/user-attachments/assets/53738b24-d43a-4143-b43d-d87536780944" />


<img width="1033" height="518" alt="image" src="https://github.com/user-attachments/assets/efa43d8f-23f8-41d9-a1b4-eb5fb9024557" />


5. Here we can see terraform configuration and will download it.

<img width="1088" height="476" alt="image" src="https://github.com/user-attachments/assets/69950628-5ab6-42f3-a604-6541c56bb544" />


The file has been downloaded

<img width="984" height="140" alt="image" src="https://github.com/user-attachments/assets/4fce791f-b550-47d8-8863-765329fa6e78" />


We will use this script to create an instance

## How to use stack in code editor

1. On the top right-hand corner, click on developers tools >> code editor

<img width="472" height="209" alt="image" src="https://github.com/user-attachments/assets/5ee47703-d734-4f67-9d66-a7fff8bb6dd6" />

<img width="1254" height="642" alt="image" src="https://github.com/user-attachments/assets/58fc2aa3-7865-4ba4-b542-722941094876" />


2. Now click on new file and give name instance.tf

<img width="413" height="168" alt="image" src="https://github.com/user-attachments/assets/ca4fac7d-bb65-4073-a0b3-e240ae3ead7c" />


3. Paste the terraform script into this file

<img width="1185" height="519" alt="image" src="https://github.com/user-attachments/assets/4c400b03-3e6f-47fa-8257-2389c2f94b13" />

Now, in order to get the script working out, we have to give authentication as well. We will add a little code here. Before that we have to generate and configure API signing key

## Generate API keys

1. On top right hand corner click on profile icon >> user settings >> Tokens and keys >> Add API key

<img width="1217" height="562" alt="image" src="https://github.com/user-attachments/assets/c453e0c8-b47f-4fdc-8166-7b5e43f9ffca" />


2. Generate the private and public keys, download it 

<img width="1237" height="656" alt="image" src="https://github.com/user-attachments/assets/2914b64b-d364-4981-80d6-90b54c3910a1" />


3. Now click on add to upload public key to OCI

<img width="1207" height="476" alt="image" src="https://github.com/user-attachments/assets/c0fd43fc-59ea-4aa8-8e5c-6078eb9ba374" />

This Configuration file preview has fingerprint, user, tenancy, region and key file path

## Steps to create instance 

1. Create the private key file in a code editor

<img width="955" height="523" alt="image" src="https://github.com/user-attachments/assets/2b191ba4-e27d-44b0-b443-b84474d0f792" />


2. Now we will add this code or authentication details to the script

```
provider "oci" {
  auth             = "APIKey"
  tenancy_ocid     = "ocid1.tenancy.oc1...."
  user_ocid        = "ocid1.user.oc1...."
  fingerprint      = "xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx"
  private_key_path = "~/.oci/oci_api_key.pem"
  region           = "us-phoenix-1"
}
```
<img width="910" height="179" alt="image" src="https://github.com/user-attachments/assets/2e29ac4e-3bcd-475b-b4a5-9ede201ea370" />


3. Now we will open the terminal and run the commands to create an instance. First, we will initialize the terraform.

<img width="770" height="351" alt="image" src="https://github.com/user-attachments/assets/35139e33-69b0-4ffc-8554-43c8c36bcd3a" />

```
terraform init
```
<img width="725" height="190" alt="image" src="https://github.com/user-attachments/assets/7cfd98e9-900f-427f-912d-6fcfee6b80ac" />

4. Next we will plan our execution with this command. Always review what it is adding and what it is destroying

```
terraform plan
```

<img width="1177" height="354" alt="image" src="https://github.com/user-attachments/assets/15da9e61-0a75-4885-82ec-829e7581cc83" />

5. Now execute the apply command to create instance

```
terraform apply
```

<img width="816" height="328" alt="image" src="https://github.com/user-attachments/assets/cccb51fb-fc83-4e3c-8521-f86a90de9ffd" />

6. It has been applied successfully! Now we will check in the console if the instance has been created.

<img width="1226" height="429" alt="image" src="https://github.com/user-attachments/assets/4dabbbd1-5353-42f7-b79a-0f23f96d869e" />


7. If you want to terminate the instance, we will run this command

```
terraform destroy
```

8. Confirm the destroy plan and reply with yes

<img width="754" height="318" alt="image" src="https://github.com/user-attachments/assets/dba35376-ef94-4c50-8b42-34058eba8cfe" />

.

<img width="591" height="317" alt="image" src="https://github.com/user-attachments/assets/ecea3e6a-61ec-40ce-852d-29391fe5b898" />

9. Verify the termination of instance in the console.

<img width="1220" height="257" alt="image" src="https://github.com/user-attachments/assets/9a5854c9-580c-44ff-bbc7-6d44ce56d3e9" />


# Method 2 - Using console

1. Go to stacks >> terraform instance >> Action >> Plan

<img width="1239" height="544" alt="image" src="https://github.com/user-attachments/assets/10296926-bcca-4558-afac-8c1b3aa84ff8" />


2. Here check the logs and confirm the job with apply command

<img width="1230" height="415" alt="image" src="https://github.com/user-attachments/assets/2a95bbcf-7ae7-4060-8a72-9f1385847d35" />

3. Click on action then apply

<img width="1282" height="584" alt="image" src="https://github.com/user-attachments/assets/ca66fdfe-5cb4-40dd-8eb2-e46e8f7bb61c" />

4. We can go to instances and verify the status of the instance

<img width="1210" height="390" alt="image" src="https://github.com/user-attachments/assets/ef87c41c-56c2-4e14-a42c-b90c585435ed" />

**As we can see, it has started provisioning**

5. Now, if we need to terminate this instance, we will go to stacks that we have created and click on destroy from action tab

<img width="1236" height="472" alt="image" src="https://github.com/user-attachments/assets/3f5b0a81-e0cb-4f77-9697-9937ec4c4bf4" />

<img width="1247" height="420" alt="image" src="https://github.com/user-attachments/assets/4b81603d-9b13-4cdb-845f-59b99e1fa662" />

6. Check the instance status now

<img width="1254" height="376" alt="image" src="https://github.com/user-attachments/assets/a5591eb3-934d-4543-aade-45c696625851" />
