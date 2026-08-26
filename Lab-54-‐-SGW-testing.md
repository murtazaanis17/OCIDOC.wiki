## What is Service Gateway

- A Service Gateway (SGW) in Oracle Cloud Infrastructure (OCI) is a virtual router component that enables private access from resources inside your Virtual Cloud Network (VCN) to supported public Oracle services without exposing the traffic to the public internet.

## Accessing the object storage using NAT gateway

1. As you can see in the below screen, the object has been uploaded successfully using over private network with the help of NAT gateway.

<img width="704" height="164" alt="image" src="https://github.com/user-attachments/assets/9a5f23dd-44cb-4905-8734-caab8c9dd2c8" />

2. Now if we delete the NAT then will this work? 

<img width="996" height="319" alt="image" src="https://github.com/user-attachments/assets/7a1867dd-12ee-4433-b134-76f770c93f92" />

3. As we can see the command line is not responding as soon as we removed NAT gateway

<img width="708" height="76" alt="image" src="https://github.com/user-attachments/assets/b3b65237-286e-44bb-89f5-f31357647f78" />

Now we will configure Service Gateway to access the oracle service network (OSN)

## Configure SGW

1. Go to VCN >> apple_network >> Gateways >> Create Service Gateway

<img width="1207" height="350" alt="image" src="https://github.com/user-attachments/assets/3743370e-b0f4-4d15-a254-c37726f679bf" />

2. Give the name and select service as All FRA services in OSN (FRA is region name)

<img width="1504" height="621" alt="image" src="https://github.com/user-attachments/assets/5145b831-09f7-4a03-b549-5ee1f0805556" />

3. Service gateway has been created.

<img width="1202" height="334" alt="image" src="https://github.com/user-attachments/assets/2a6e65c4-a939-499b-a643-083b077a2d43" />

4. Next we will add the route rule. Go to VCN >> apple_network >> Routing >> apple route table >> route rules >> Add route rule

<img width="1497" height="605" alt="image" src="https://github.com/user-attachments/assets/bb6aabb1-9711-4293-87dd-501f8ccb313f" />

5. Now we will try to upload the object 

<img width="709" height="163" alt="image" src="https://github.com/user-attachments/assets/99d30624-c4f0-40c5-b78f-72d9f924bac5" />

As we can see, object has been uploaded.



