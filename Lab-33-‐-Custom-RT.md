## What is route table

- In Oracle Cloud Infrastructure (OCI), a route table is a virtual network component containing a set of route rules that determine where network traffic leaving a resource is directed. Each rule maps a destination CIDR block (IP address range) to a specific network target or gateway.

## Create custom RT


1. Go to VCN >> Routing >> click on create route table

<img width="1550" height="756" alt="image" src="https://github.com/user-attachments/assets/04e80058-35e2-43fa-8162-04adc90184ed" />


2. Give the name and select the right compartment. hit create

<img width="1850" height="770" alt="image" src="https://github.com/user-attachments/assets/ed0f6f4a-47b6-4595-bb16-e2e3ad4f3f64" />


3. Now, create the rule in the new route table, and click on Add route rules

<img width="1525" height="729" alt="image" src="https://github.com/user-attachments/assets/2cdc368f-25d3-46fd-951b-22f98a1a62b2" />


4. Select the Target type, Destination CIDR, compartment and target internet gateway, then hit add route rules

<img width="1894" height="725" alt="image" src="https://github.com/user-attachments/assets/67830ae1-41a6-474b-a7b7-7ba2ef42d81e" />

5. The route rule has been added in the custom route table

<img width="1545" height="665" alt="image" src="https://github.com/user-attachments/assets/a6bff9a4-94e7-41dc-85ed-70b517c9b68b" />


6. Now go to subnets >> public subnet 

<img width="1523" height="690" alt="image" src="https://github.com/user-attachments/assets/34dc1a3e-75c9-4fcc-a725-7c1651b1d96a" />


7. After entering public subnet, click on Action at the top right-hand side and click on edit

<img width="1518" height="625" alt="image" src="https://github.com/user-attachments/assets/def69942-a4ba-42a9-a6ef-ea91574c253f" />


8. Here, change the route table to a custom one and save changes

<img width="1496" height="784" alt="image" src="https://github.com/user-attachments/assets/cd672882-4e0a-47ed-b560-7bac2aab0fb1" />


9. We can see the route table has been updated

<img width="1464" height="777" alt="image" src="https://github.com/user-attachments/assets/c127dd45-9319-4d75-b3e6-fdd106e8b956" />
