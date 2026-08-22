Objective - This lab demonstrates how to establish outbound internet reachability for a private instance.

1. Here we have logged in to the bastion server and we are going to jump into the private instance "apple_pvt_instance"

<img width="819" height="516" alt="image" src="https://github.com/user-attachments/assets/0a07b000-7c68-4dc1-a152-fb97bc852cbc" />

2. Now we will try to ping and telnet

<img width="811" height="161" alt="image" src="https://github.com/user-attachments/assets/2e9d6ca7-2677-408a-880e-8f11445e7ebe" />

3. Since it is not working, we will start troubleshooting. we will look for egress >> gateway >> route table

<img width="1530" height="508" alt="image" src="https://github.com/user-attachments/assets/19f4cca8-4ea4-44c3-9abc-aa4c6a2dd72c" />

SL is fine, but the ping is not responding, so we will look for the gateway.

<img width="680" height="823" alt="image" src="https://github.com/user-attachments/assets/7f38244c-2452-4aef-8408-0fe41d835e0a" />

4. As we checked there are no other gateway available other than DRG.

## What is NAT gateway

- A NAT (Network Address Translation) Gateway is a managed cloud service that allows backend resources in a private network to connect outbound to the internet while completely blocking unsolicited incoming connections from the outside world.


## Configuration of NAT Gateway

1. Go to VCN > apple_network >> Gateways >> Create NAT Gateway >> Give name >> Select ephemeral IP >> create NAT gateway

<img width="1520" height="435" alt="image" src="https://github.com/user-attachments/assets/5c990f10-75b6-4c8b-b6fd-de4e357585f0" />

2. Go to Subnets >> apple_private_subnet >> apple_pvtsubnet_rt >> add route rule

<img width="1597" height="598" alt="image" src="https://github.com/user-attachments/assets/4307b1f9-f10e-4a92-9fd1-56d5e122d36c" />

3. Hit Add route rule

<img width="1511" height="657" alt="image" src="https://github.com/user-attachments/assets/7336a3df-d28f-44a1-a2ca-e92c47d77ec8" />

As we can see, the NAT gateway rule has been added.

Now we will try to install telnet

<img width="819" height="94" alt="image" src="https://github.com/user-attachments/assets/b762287a-d27d-4e9c-bb1d-7f9527a77176" />

As we can see, the packets have started downloading

<img width="820" height="255" alt="image" src="https://github.com/user-attachments/assets/e1432164-bc1d-48de-b48d-93aa53f95ee9" />

As telnet has been downloaded. The connectivity has been installed. Now we can download other security software as well.

<img width="820" height="508" alt="image" src="https://github.com/user-attachments/assets/56255a1c-9e7b-47a5-9234-a2bad23ad32e" />



