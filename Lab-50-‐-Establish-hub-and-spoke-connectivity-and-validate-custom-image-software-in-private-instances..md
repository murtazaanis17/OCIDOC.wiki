**Objective -** In this lab we are going to provision an instance under a private subnet, which will have a custom image and then establish the connectivity between hub and spoke instances with the help of DRG (Dynamic Routing Gateway).

## Create an instance with a custom image

<img width="1553" height="608" alt="image" src="https://github.com/user-attachments/assets/7d4bf0c1-c32a-4e2f-bcc7-bcf744bd68e2" />

As we can see, a private subnet VM has been created which has custom image that will be validated once we will establish the connectivity.

## Create DRG

1. Go to the Navigation menu >> Networking >> Dynamic routing gateway >> Create dynamic routing gateway

<img width="1792" height="727" alt="image" src="https://github.com/user-attachments/assets/5cf3d0bd-56b5-4b66-ad20-c79da30ed0ca" />

2. Give a name to the DRG and select the right compartment where you want to provision this service.

