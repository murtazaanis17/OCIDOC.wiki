Since the VCN which was created by OCI has been destroyed. Now we will create our own VCN. Follow the below steps

## Create VCN

1. Go to Networking >> VCN >> Create VCN

<img width="1551" height="628" alt="image" src="https://github.com/user-attachments/assets/413fd6da-21b9-475e-ad3a-f889ec3f46dd" />


2. Give name of VCN, IPv4 CIDR block then hit create VCN

<img width="1873" height="782" alt="image" src="https://github.com/user-attachments/assets/86323ebc-a027-49a3-ae10-f695876a86a4" />

3. As we can see, Hub_network VCN is created.

<img width="1510" height="767" alt="image" src="https://github.com/user-attachments/assets/8db558fd-6537-478c-b776-61418fcee68d" />

Now We will add all the services into VCN that are required to run the server.

## Create Gateway, RT & SL

4. Create a custom internet gateway

<img width="1866" height="759" alt="image" src="https://github.com/user-attachments/assets/25e298a1-ace3-430c-9a9d-1bdd0ea8f12a" />

.

<img width="1151" height="486" alt="image" src="https://github.com/user-attachments/assets/8bd85423-97cf-45ad-b038-73eb285f6607" />


5. Create a custom route table

<img width="1827" height="758" alt="image" src="https://github.com/user-attachments/assets/a5a76c47-dfd9-4d39-a21b-152b8c37068a" />
.

<img width="1250" height="471" alt="image" src="https://github.com/user-attachments/assets/5182c64e-5bf6-412c-bb92-e0b7e715c2b1" />

6. Create a custom SL

<img width="1212" height="521" alt="image" src="https://github.com/user-attachments/assets/9c55e0cc-5ca6-4d35-80e9-b8620f387836" />


## Create public subnet


7. Go to subnets and create subnet

<img width="1177" height="657" alt="image" src="https://github.com/user-attachments/assets/ed40675a-cbd6-4cfa-81fa-41ee6ea601d2" />


8. Enter Subnet name, subnet type, IPv4 CIDR, select custom route table, subnet access, select custom SL and hit create

<img width="1612" height="580" alt="image" src="https://github.com/user-attachments/assets/8378a8f6-3617-4bad-bdff-f267ca3f04ad" />

.

<img width="1595" height="577" alt="image" src="https://github.com/user-attachments/assets/9a26b101-2989-4cb2-8f4b-937d0226a4c0" />

.

<img width="1848" height="648" alt="image" src="https://github.com/user-attachments/assets/16b54ea7-0050-4fa7-8959-98b5ad2850b0" />


6. Public subnet has been created

<img width="1412" height="586" alt="image" src="https://github.com/user-attachments/assets/094ad1bf-8555-4318-a906-fc26eb7ade5d" />

Now we will add a rule to the custom route table

7. Go to routing >> custom route table >> route rules >> add route rule

<img width="1283" height="591" alt="image" src="https://github.com/user-attachments/assets/153e6a8d-d95f-4b68-859d-ac5f8f568183" />

8. Give target type, CIDR block, target IG and create rule

<img width="1858" height="662" alt="image" src="https://github.com/user-attachments/assets/bbbebb69-0fa3-4891-bc41-5fe08c67cbd4" />
.
<img width="1324" height="674" alt="image" src="https://github.com/user-attachments/assets/f5617104-a2d3-400a-acc8-e444a40ed52a" />

Now we will have to add the security rules so that traffic from source can reach to the server.

**We will create an instance and then test the VCN**


9. Go to navigation menu >> compute >> instance >> Create instance

<img width="966" height="580" alt="image" src="https://github.com/user-attachments/assets/76b325a8-6dd1-491b-ab9a-d8fb1a8d8890" />

.

<img width="1501" height="340" alt="image" src="https://github.com/user-attachments/assets/823a4547-ea21-44d7-bd17-6443b4dce4be" />


10. Now we will go to the puTTY and try to log in to the server but before that we need to add ingress rule to allow the incoming traffic

<img width="1402" height="374" alt="image" src="https://github.com/user-attachments/assets/0e4b7b0f-4da7-4b27-a5c1-43e6090c553f" />


11. we have added ingress rule. Now try to login

<img width="825" height="296" alt="image" src="https://github.com/user-attachments/assets/4dff4f4d-be04-4d35-b972-4fffa2530531" />


**We have successfully created new VCN and then instance and able to login to the server as well.**

