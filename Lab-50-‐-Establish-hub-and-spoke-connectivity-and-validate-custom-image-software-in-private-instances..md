**Objective -** In this lab we are going to provision an instance under a private subnet, which will have a custom image and then establish the connectivity between hub and spoke instances with the help of DRG (Dynamic Routing Gateway).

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


## 








