## Introduction

This lab demonstrates the deployment of an application on Oracle Cloud Infrastructure (OCI), starting with a simple single-tier architecture and gradually extending it into a three-tier architecture using a Hub-and-Spoke network design.

The lab will be completed in two phases.

**Phase 1 – Single-Tier Application:**

A basic application will be deployed on a compute instance located in the public subnet of the Hub VCN. The instance will be accessible from the internet through an Internet Gateway. This phase will help validate the application installation, web server configuration, networking, routing, and security rules before moving the application to a private architecture.

**Phase 2 – Three-Tier Application:**

The architecture will be extended into a three-tier setup consisting of Web, Application, and Database tiers. The application server will be deployed in the private subnet of the Spoke VCN, so it will not be directly accessible from the internet. The Hub-and-Spoke connectivity will be used to establish communication between the required components while controlling traffic through route tables and security rules.

**Objective:** The main objective of this lab is to understand how an application can be moved from a simple publicly accessible deployment to a more secure and scalable multi-tier architecture where backend resources remain private.

# Phase 1 - Single-Tier Application

## Steps to set up Single-Tier Application

1. Provision an instance and login to the server

<img width="655" height="170" alt="image" src="https://github.com/user-attachments/assets/a46daf74-bec3-4e39-a5b2-99083143ae6b" />

2. First we need to ensure that apache software is installed.

<img width="657" height="366" alt="image" src="https://github.com/user-attachments/assets/e7fb4c8f-da71-4573-b934-12301ae1686f" />

3. Next, go to the location where application code will be added and then paste the code

<img width="659" height="145" alt="image" src="https://github.com/user-attachments/assets/51b2bbfb-4184-45c7-972e-968265396a9a" />

4. Now we will have to use the public ip of instance to open the application on browser

<img width="1138" height="593" alt="image" src="https://github.com/user-attachments/assets/209e2e63-7999-4b5a-8043-fd6f0a27be24" />

5. Since there is an error reaching the site. we will troubleshoot the problem

i) ensure internet gateway is there and added in the route table of public subnet (Already present)
ii) Add the port 80 to the ingress of SL of public subnet (Added the rule)
iii) Check the OS level firewall status as well (Disabled the OS firewall)

6. Now again we will try to open it

<img width="1526" height="725" alt="image" src="https://github.com/user-attachments/assets/c8a01b17-88d8-4022-9a9c-cde515d55bee" />

**As we can we are successfully able to setup and run the single tier application**

# Phase 2 - Three tier application


Structure should be like this

<img width="1292" height="722" alt="image" src="https://github.com/user-attachments/assets/bec5da08-28b1-4ba7-97b0-77dce1f45ee3" />

Follow the below steps

## Subnet creation

1. Private subnet

a) custom SL of pvt subnet

<img width="815" height="600" alt="image" src="https://github.com/user-attachments/assets/fda64bfd-06bd-4346-a91c-221fd3d4fc31" />

b) custom RT of pvt subnet

<img width="849" height="598" alt="image" src="https://github.com/user-attachments/assets/7d456331-f781-43e0-9f65-325c2c755cbb" />

c) Snap of private subnet

<img width="797" height="565" alt="image" src="https://github.com/user-attachments/assets/e356beaa-4f7a-4259-9354-d68651f8783e" />

.

2. Public subnet

a) custom SL of pub subnet

<img width="634" height="446" alt="image" src="https://github.com/user-attachments/assets/e128039e-60de-4d60-8dcc-4d02f5fa3176" />

b) custom RT of pub subnet

<img width="685" height="415" alt="image" src="https://github.com/user-attachments/assets/bc7d62ad-a2cc-4552-ba46-6ea7eb7ea231" />

c) Snap of public subnet

<img width="1204" height="534" alt="image" src="https://github.com/user-attachments/assets/d3ad9810-d8a6-49fa-819c-f67dc263424f" />

.

3. Database Subnet

a) custom SL of DB subnet

<img width="906" height="611" alt="image" src="https://github.com/user-attachments/assets/0d994ab2-ded5-4639-98b5-2d90cd2a87ef" />

b) custom RT of DB subnet

<img width="1009" height="604" alt="image" src="https://github.com/user-attachments/assets/31265306-4c0b-4697-9018-1234a9eeca0a" />

c) Snap of DB subnet

<img width="938" height="621" alt="image" src="https://github.com/user-attachments/assets/5aace449-4f7b-4d02-b3cc-4c2ccb2c05e1" />

## Prepare the server to host application

1. Login to the bastion server >> jump to private server >> run the httpd software >> insert the application code

<img width="662" height="266" alt="image" src="https://github.com/user-attachments/assets/238d431d-ffef-4462-be0c-f3ee2e22d1d5" />

.

<img width="653" height="404" alt="image" src="https://github.com/user-attachments/assets/d4cb4f54-1683-4c98-ad80-a22a8bb3fad3" />

.

<img width="656" height="154" alt="image" src="https://github.com/user-attachments/assets/3bdefc6c-0924-458e-b9fe-26996e283ab0" />


## Setup the 3rd tier - Load Balancer

1. Go to Networking >> Loan Balancer >> Create load balancer

<img width="1033" height="440" alt="image" src="https://github.com/user-attachments/assets/c9e1974c-80df-4104-94ab-4fdc830601d2" />

Enter the information below

LB name - itsm_lb

Choose visibility type - Public

Assign a public IP address - Ephemeral

<img width="1359" height="579" alt="image" src="https://github.com/user-attachments/assets/9ac750a1-f9be-4257-8404-49fc7215dfa8" />

.

Choose Networking - vcn = apple network, 

subnet = apple pub subnet

<img width="1106" height="509" alt="image" src="https://github.com/user-attachments/assets/349ad473-b340-4dbf-872a-26bdf56d1aa5" />

.


Bandwidth = min 10 and max 100

<img width="1120" height="561" alt="image" src="https://github.com/user-attachments/assets/ce8c3f5c-b875-410d-a705-174c3ddaf8ee" />

.

**Click on Next - Choose backends**

Specify a load balancing policy - Weighted round robin

Select backend servers - apple private instance

<img width="1219" height="614" alt="image" src="https://github.com/user-attachments/assets/6e3fe870-5d23-4a68-9a00-9d5b13265290" />

.

Specify health check policy -  protocol = tcp and rest as it is

<img width="1126" height="442" alt="image" src="https://github.com/user-attachments/assets/6e2d34b5-65a3-4d72-8d26-1e550af5f6ee" />

.


Backend set - give it a name = apple_app_backend_set

Security List - configure manually

Session persistence - disable for now

<img width="952" height="596" alt="image" src="https://github.com/user-attachments/assets/fc262c2f-d7ff-4a22-9ce3-e7f5694e9670" />

.

**Click on Next - Listener**

Give the name of listener

Advanced SSL - as it is

Timeout - as it is

<img width="931" height="430" alt="image" src="https://github.com/user-attachments/assets/f7e30772-b73f-48a9-b0a5-4ac4ee5cb072" />

<img width="970" height="577" alt="image" src="https://github.com/user-attachments/assets/c3b52ee5-a01e-47d4-b219-c6aae0864f53" />

**Click on Next - Manage logging**

Error logs - enable

Access logs - enable

Request ID - as it is

<img width="846" height="514" alt="image" src="https://github.com/user-attachments/assets/498dec7a-2687-4139-8e5b-955fdcd07f79" />

<img width="985" height="598" alt="image" src="https://github.com/user-attachments/assets/894ac2f6-1c9e-4bf3-ba41-6b245e04599a" />

Review and submit

<img width="1231" height="627" alt="image" src="https://github.com/user-attachments/assets/f72806bb-7031-4968-917e-d7e44c481ba4" />

As we see the health status shows critical so we will start troubleshooting

i) we need to check the public subnet gateway - IG is missing so we added the route rule 
ii) Now check the public subnet SL - Ingress is missing so we added the open source CIDR, TCP and Port 80

Try to load the website

<img width="1274" height="400" alt="image" src="https://github.com/user-attachments/assets/d12c806d-cf94-415d-9fda-57403a058d95" />

Now again we need to troubleshoot

iii) We need to add egress rule in pub subnet (traffic towards the pvt subnet)
iv) We need to add ingress rule in pvt subnet (traffic coming from pub subnet)
v) we also need to check OS firewall - disable it

As we can see, LB health is ok

<img width="1216" height="593" alt="image" src="https://github.com/user-attachments/assets/cda54805-cdf2-4b72-8450-14d453ca995e" />

<img width="1235" height="646" alt="image" src="https://github.com/user-attachments/assets/7d8c9be9-590c-4c55-9280-23eeef753262" />




