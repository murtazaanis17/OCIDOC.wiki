# IAM Policy

There are 4 levels of accesses

1. Inspect - This access is used for inspection purposes, especially for cloud auditors.

2. Read - The user can read the files and enter the services, but can not make any modifications.

3. Use - These users can make modifications or edit things, but can not create or delete.

4. Manage - In this level, the user can make modifications, create or delete services. This is the highest level of access.


## How to create policy

We can leverage AI to get policy statement.

Open VS Code and give the prompt 'Policy statement for inspect level access in OCI'

<img width="1434" height="699" alt="image" src="https://github.com/user-attachments/assets/3c261ff6-bedd-4a92-ba21-7793e908ace6" />

The syntax for sharing the access is **"Allow group (group name) to (verb) (resource) in (compartment name) where (condition)"**


Below are the steps to give access-

Step 1: Go to Identity & Security and look for 'Policies'

<img width="827" height="800" alt="image" src="https://github.com/user-attachments/assets/d1f2d843-3e50-4a1a-bfb5-e8525a5afc81" />



Step 2: On the Policies page, change the filter and select the compartment for which to share the access, then click Create policy

<img width="1727" height="706" alt="image" src="https://github.com/user-attachments/assets/cb3df864-8e75-4cb7-952d-52edef5af29d" />



Step 3: Give the policy name and description, then click on 'show manual editor'

<img width="1880" height="819" alt="image" src="https://github.com/user-attachments/assets/44bb2ec3-5199-45cf-8d62-bfe183c76185" />



Step 4: Now, here we will write the policy statement "Allow group Abc_network_group to inspect instance-family in compartment Myntra_network_compartment" then hit Create

<img width="1592" height="749" alt="image" src="https://github.com/user-attachments/assets/4ba33df0-4e76-4fda-bf60-edfdf6388117" />


Step 5: To change the access level, click on statements, then click on 'Edit policy statement'

<img width="1571" height="691" alt="image" src="https://github.com/user-attachments/assets/4a787621-e670-487e-b909-afa1b34d3c6e" />



Step 6: Now, change the access level name from inspect to read and hit Save Changes

<img width="1540" height="805" alt="image" src="https://github.com/user-attachments/assets/4169ec2b-d235-433f-9e59-6007a9514546" />

