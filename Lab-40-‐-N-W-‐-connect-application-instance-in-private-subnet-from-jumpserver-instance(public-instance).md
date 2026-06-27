Here in this lab, we are going to create an instance using a private subnet, then we will log in to that subnet from the jump server.

## Create private subnet

1. Go to Networking >> VCN >> hub_network >> subnets >> create subnet

<img width="980" height="567" alt="image" src="https://github.com/user-attachments/assets/cde1f94d-c370-4487-b897-c9e6fa7c9081" />

2. Give name, IPV4 CIDR block, keep default rt, select custom sl and hit create

<img width="1072" height="604" alt="image" src="https://github.com/user-attachments/assets/338582e2-7671-430b-a972-598313c659d5" />

**Private subnet has been created**

## Create instance under pvt subnet

1. Go to compute >> instances >> create instance

<img width="897" height="509" alt="image" src="https://github.com/user-attachments/assets/35e01cdc-f969-4e65-86cc-7f6d20c33242" />


2. 