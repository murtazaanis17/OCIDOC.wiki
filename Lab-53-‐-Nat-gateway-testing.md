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

1. 