**Objective -** In this lab we are going to provision an instance under a private subnet, which will have a custom image and then establish the connectivity between hub bastion server and spoke VM using DRG (Dynamic Routing Gateway).

## Create an instance with a custom image

<img width="1553" height="608" alt="image" src="https://github.com/user-attachments/assets/7d4bf0c1-c32a-4e2f-bcc7-bcf744bd68e2" />

As we can see, a private subnet VM has been created which has custom image that will be validated once we will establish the connectivity.

## Create DRG

1. Go to the Navigation menu >> Networking >> Dynamic routing gateway >> Create dynamic routing gateway

<img width="1792" height="727" alt="image" src="https://github.com/user-attachments/assets/5cf3d0bd-56b5-4b66-ad20-c79da30ed0ca" />

2. Give a name to the DRG and select the right compartment where you want to provision this service and hit create

<img width="1586" height="480" alt="image" src="https://github.com/user-attachments/assets/8b7c4373-936f-460d-9566-de10b71f8bd1" />

## Create DRG attachments

1. Now we will create attachments with hub vcn and spoke vcn. Go to Hub VCN >> Gateways >> Create DRG attachments

<img width="1898" height="780" alt="image" src="https://github.com/user-attachments/assets/e855ae16-ff22-41f2-9166-d865869247a2" />

.

<img width="1531" height="783" alt="image" src="https://github.com/user-attachments/assets/16bbab10-6291-4858-a3c0-2a509fbbf5fc" />

2. Spoke VCN attachment. Go to spoke vcn >> Gateways >> Create DRG attachments

<img width="1882" height="768" alt="image" src="https://github.com/user-attachments/assets/ec5c7b04-68ff-46fa-bfe6-433a9ac53f97" />

.

<img width="1543" height="767" alt="image" src="https://github.com/user-attachments/assets/71fd9a85-c4e3-4e0d-9a26-f1444d1b4d85" />


## Create route table rules

1. First we will create a route rule under the public subnet of bastion server. Go to vcn >> hub vcn >> subnets >> public subnet >> hub route table >> route rules >> add route rules

<img width="1868" height="782" alt="image" src="https://github.com/user-attachments/assets/0763de50-4b9d-40c4-b876-93b57bc25fe9" />

.

<img width="1545" height="771" alt="image" src="https://github.com/user-attachments/assets/91b6136e-f355-43a6-bd8f-c5c0fe337d42" />


2. Next, we will add the reverse routing as well and create a route rule in spoke app subnet to route the traffic towards hub public subnet.
Go to vcn >> spoke vcn >> subnets >> app private subnet >> app route table >> route rules >> add route rules


<img width="1856" height="763" alt="image" src="https://github.com/user-attachments/assets/eb8f5f87-fcaa-4a2f-98a1-f593a67c72b4" />

.

<img width="1533" height="709" alt="image" src="https://github.com/user-attachments/assets/2c6512b7-9bd2-4e75-aa69-c26e22728b18" />


## Add security list rules

1. First we need to allow outgoing traffic towards spoke private subnet.

<img width="1524" height="519" alt="image" src="https://github.com/user-attachments/assets/d5e3669c-cccd-4bc5-ba8a-6490a42ceb77" />

2. now we need to allow incoming traffic into the spoke private subnet.

<img width="1528" height="779" alt="image" src="https://github.com/user-attachments/assets/61e264a4-1da3-4d4e-9d56-9c4f7ac874aa" />

## Validate connectivity

1. Login to bastion server and then try to ping spoke_vm 

<img width="821" height="278" alt="image" src="https://github.com/user-attachments/assets/408e4ec6-bbe0-4824-8945-89ab4f9f2306" />

2. Now we will try to telnet spoke_vm

<img width="823" height="180" alt="image" src="https://github.com/user-attachments/assets/f8f6b3c3-e6a8-418b-b08a-adabdeb10a85" />

Ping and telnet both are working.

## Login to spoke_vm using jump/bastion server

<img width="822" height="262" alt="image" src="https://github.com/user-attachments/assets/0e2a6117-f0c8-4125-9b92-58cb058ee907" />

We have logged in to the spoke vm and now we will verify if the security software are present or not


<img width="835" height="233" alt="image" src="https://github.com/user-attachments/assets/cc171f11-5139-4d99-b7bf-dc0f49c2751a" />

As we checked, this vm is provisioned using a hardened image.





