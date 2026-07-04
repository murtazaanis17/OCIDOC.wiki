## How to create a compartment

1. First, we will create the compartment module folder to keep the path clean.

<img width="355" height="94" alt="image" src="https://github.com/user-attachments/assets/a079baa6-c392-4f93-a76d-0851951dd528" />

2. Now, create the main file where the compartment code will be

<img width="787" height="221" alt="image" src="https://github.com/user-attachments/assets/4ab6425f-cbd9-44eb-ae6e-35981877c4f0" />


3. Next, we will define the variables


<img width="465" height="318" alt="image" src="https://github.com/user-attachments/assets/4fb9b383-916f-40e7-bc0b-6a2d8e17db1b" />


4. Now we will add the provider file as it is and private key as well.

<img width="987" height="368" alt="image" src="https://github.com/user-attachments/assets/317ce7c9-f432-4ad0-b6c3-f13e7833ea67" />

<img width="931" height="523" alt="image" src="https://github.com/user-attachments/assets/2052070a-ad6b-406b-ac15-4828ca0d8297" />


5. Now we will create compartment file where the module will be written

<img width="1350" height="315" alt="image" src="https://github.com/user-attachments/assets/877bed87-78b9-4850-b603-5ae6615504a4" />

6. Now we will run the terraform init, plan, apply

<img width="1076" height="502" alt="image" src="https://github.com/user-attachments/assets/3a68f00c-7c45-4c7c-9c73-b75e88d33f47" />

<img width="992" height="496" alt="image" src="https://github.com/user-attachments/assets/976da824-2136-45b8-8546-48deb95e3288" />

7. Go to console and verify this

<img width="1233" height="530" alt="image" src="https://github.com/user-attachments/assets/231e2afb-f039-4289-8f2f-401e4f62f077" />

## Create service compartment

1. Now we will add another module where we will create 2 compartments for services

<img width="251" height="399" alt="image" src="https://github.com/user-attachments/assets/f44c6ec0-3fd0-4392-88a6-f27bce03f803" />

<img width="996" height="297" alt="image" src="https://github.com/user-attachments/assets/fe2c8433-84c0-469e-8c15-9468f07fd11f" />

2. We will add one more compartment code in the same module file so both will get created at the same time

<img width="1017" height="291" alt="image" src="https://github.com/user-attachments/assets/ddafb531-c5f8-4fc7-90a2-cec1547e0918" />


3. run terraform init, plan, apply

```
terraform init
```

```
terraform plan
```

```
terraform apply
```

<img width="937" height="490" alt="image" src="https://github.com/user-attachments/assets/acdebd81-a476-4f6f-8724-307bf4968281" />


<img width="927" height="497" alt="image" src="https://github.com/user-attachments/assets/cb47a440-437f-458a-b258-0b666731c608" />

4. Let's check in the console

<img width="1229" height="450" alt="image" src="https://github.com/user-attachments/assets/8561dbd1-3a1c-463a-8a25-caa2bd993174" />

