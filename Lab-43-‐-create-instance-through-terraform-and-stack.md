In this lab, we will see how to create an instance on the backend using Terraform. This process improves efficiency, allowing n instances to be created in seconds.

## How to create a stack

1. Go to compute >> Instances >> create instance >> give name and other details

<img width="1164" height="544" alt="image" src="https://github.com/user-attachments/assets/d9c0e6b9-fa2b-47db-94e9-bf73b17c390d" />


2. Now after selecting everything we will not hit create, instead, click on save as stack

<img width="1485" height="687" alt="image" src="https://github.com/user-attachments/assets/4abb62d0-99d6-4260-8580-6aadd0359076" />


3. Now just the next two times 

<img width="1052" height="628" alt="image" src="https://github.com/user-attachments/assets/94b785c4-f9b6-42b5-bc4b-0936a50ef4e0" />


4. In review section, click on create

<img width="1077" height="624" alt="image" src="https://github.com/user-attachments/assets/53738b24-d43a-4143-b43d-d87536780944" />


<img width="1033" height="518" alt="image" src="https://github.com/user-attachments/assets/efa43d8f-23f8-41d9-a1b4-eb5fb9024557" />


5. Here we can see terraform configuration and will download it.

<img width="1088" height="476" alt="image" src="https://github.com/user-attachments/assets/69950628-5ab6-42f3-a604-6541c56bb544" />


The file has been downloaded

<img width="984" height="140" alt="image" src="https://github.com/user-attachments/assets/4fce791f-b550-47d8-8863-765329fa6e78" />


We will use this script to create instance

6. On top right hand corner, click on developers tools >> code editor

<img width="472" height="209" alt="image" src="https://github.com/user-attachments/assets/5ee47703-d734-4f67-9d66-a7fff8bb6dd6" />

<img width="1254" height="642" alt="image" src="https://github.com/user-attachments/assets/58fc2aa3-7865-4ba4-b542-722941094876" />


7. Now click on new file and give name instance.tf

<img width="413" height="168" alt="image" src="https://github.com/user-attachments/assets/ca4fac7d-bb65-4073-a0b3-e240ae3ead7c" />


8. paste the terraform script into this file

<img width="1185" height="519" alt="image" src="https://github.com/user-attachments/assets/4c400b03-3e6f-47fa-8257-2389c2f94b13" />

9. Now, in order to get the script working out, we have to give authentication as well. We will add a little code here



