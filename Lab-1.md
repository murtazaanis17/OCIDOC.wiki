# Compartment

A compartment is a logical a seperation of services where the admin can either give access or restrict the users from accessing the data and services available within the compartment at any level.

The compartment created under the root compartment is called a child compartment.

There is a hierarchy we need to follow while creating compartments.

Tenancy (root) --> App Compartment --> Services

Below are the steps for creating a compartment.

Step 1 - Login into OCI account.

<img width="1911" height="809" alt="image" src="https://github.com/user-attachments/assets/dc69928b-c731-44ef-b54e-77fed2ac530d" />


Step 2 - In the top left-hand corner, click on menu and look for Identity & Security

<img width="1672" height="798" alt="image" src="https://github.com/user-attachments/assets/5d014124-1490-459d-b8d6-02a3b96017b8" />


Step 3 - Click on Compartments

<img width="1325" height="797" alt="image" src="https://github.com/user-attachments/assets/7af2968a-89c2-4e59-960c-1dba05a8ee57" />


Step 4 - Click on root with whatever tenancy name given, in my case, it's 'uniqueme16'

<img width="1917" height="528" alt="image" src="https://github.com/user-attachments/assets/a3e4d1b0-ff18-46a3-8c23-c80d9ee992ac" />


Step 5 - Click on 'create compartment' under the child compartment section

<img width="1900" height="785" alt="image" src="https://github.com/user-attachments/assets/d709a1c2-1df0-4bb2-9e48-febc58b6e09a" />


Step 6 - Enter the name, description, and parent compartment then hit Create Compartment.

<img width="1883" height="855" alt="image" src="https://github.com/user-attachments/assets/d4b727ff-364b-4b72-945b-3c7ddf5418eb" />


When we have created the child compartment, we will start creating the service level compartments

Step 7 - Click on the Child compartment, i.e. 'Myntra' and create the services.

<img width="1900" height="845" alt="image" src="https://github.com/user-attachments/assets/910ab786-be42-4259-adb0-a59651e1fb9c" />


Step 8 - Give the name of the service, description, and parent. Hit the create compartment.

<img width="1913" height="846" alt="image" src="https://github.com/user-attachments/assets/ab413c62-4052-4964-bc1b-58df8ad42ddd" />


Step 9 - Create one more service, and then it can be seen under the child compartment we created, i.e. 'myntra'

<img width="1876" height="861" alt="image" src="https://github.com/user-attachments/assets/aec17e4c-b0c8-4133-b7a7-643b2ab60632" />
