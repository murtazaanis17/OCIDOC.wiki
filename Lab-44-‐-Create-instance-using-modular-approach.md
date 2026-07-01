## What is modular approach

A modular approach to create an instance means breaking the instance creation process into smaller, reusable modules instead of configuring everything in one place. This approach is widely used in cloud environments like Oracle Cloud Infrastructure (OCI), especially when using Infrastructure as Code (IaC) tools such as Terraform.

**Traditional (Monolithic) Approach**

Everything is defined in a single file:

<img width="149" height="228" alt="image" src="https://github.com/user-attachments/assets/1403ee3e-9ee2-4331-8060-8f439408e2be" />



**Problems:**

* Large code files
* Difficult to maintain
* Hard to reuse
* Changes can impact unrelated resources


**Modular Approach**

Each resource is created as a separate module.

<img width="201" height="495" alt="image" src="https://github.com/user-attachments/assets/0725bf85-6b32-4dc0-b147-aee8ce47a740" />

Each module works independently.


Now we are going to first create a few folders to keep the code easily manageable and clean. This will help us working on different directory any time with less confusion. This is how we are creating modular approach.

## Create provider file

1. Create provider.tf and move the provider section into it

<img width="389" height="145" alt="image" src="https://github.com/user-attachments/assets/b88ddda7-e2f0-490f-96f1-71b0eabe3f8f" />

<img width="1132" height="230" alt="image" src="https://github.com/user-attachments/assets/df6ff32c-7bed-4221-91f9-242001ebf2df" />

2. Now we will run the code and see if its still reading it or not

<img width="596" height="304" alt="image" src="https://github.com/user-attachments/assets/eba82721-49e9-4107-b49f-0f754ac72208" />

Yes, as we can see it is still able to plan to create an instance.


## Create Instance Module

1. First, create two folders named Instance module and Dev which is env

<img width="237" height="69" alt="image" src="https://github.com/user-attachments/assets/71426b97-4fc2-4012-a0b7-a3f9c6b3e5bf" />

2. Move all the files into dev

<img width="239" height="139" alt="image" src="https://github.com/user-attachments/assets/fe8928ac-12aa-4a8f-9095-115ca1c2f2ab" />

3. create a file named main.tf under instance module folder and paste the entire code of instance.tf here

<img width="793" height="504" alt="image" src="https://github.com/user-attachments/assets/f0a4d9f2-ff7b-4aee-8e3f-1eb137417707" />

4. Now we will move, all those codes that are base to create each instance, into the instance module folder like provider and privkey

<img width="1115" height="300" alt="image" src="https://github.com/user-attachments/assets/956309ba-faab-49db-a8f0-c938fee08ea7" />

5. We need to update path of privkey in provider file when key location is changed.

<img width="1135" height="240" alt="image" src="https://github.com/user-attachments/assets/11bcca0e-e670-4314-964f-c47e7386c9fa" />


6. Now we will write those parameters in the instance file which we need to change.

<img width="496" height="190" alt="image" src="https://github.com/user-attachments/assets/94c87e75-5dbe-4135-a546-8c4e0e1af663" />

7. Next, we will work on this and make it error free. now in the main.tf file we will make this parameter as variables

<img width="536" height="495" alt="image" src="https://github.com/user-attachments/assets/593cf81e-e6d2-4054-95f4-6ad18cf0f518" />

8. Since the variables are not defined anywhere so we will create a file under instance module named variables.tf

<img width="396" height="151" alt="image" src="https://github.com/user-attachments/assets/9c62fa76-e7ed-4f2a-9b24-f7ed63a6d3d2" />

.

<img width="521" height="386" alt="image" src="https://github.com/user-attachments/assets/46477a51-c6b8-4950-b2b8-1d9fc145ab93" />

9. Now in the instance file we can see there are many errors so we will work on removing these erros

<img width="679" height="189" alt="image" src="https://github.com/user-attachments/assets/35f073f9-546d-46c2-b3a7-ac512f633904" />

.

<img width="780" height="273" alt="image" src="https://github.com/user-attachments/assets/d206b828-3864-4afe-86a3-a4fce825cff4" />


Now all the errors of instance file have gone.

10. Lets run the init plan and apply command to create the instance.

```
terraform init
terraform plan
terraform apply
```

<img width="689" height="488" alt="image" src="https://github.com/user-attachments/assets/b0147a05-e891-4634-b53c-ec26a652519f" />

.

<img width="864" height="472" alt="image" src="https://github.com/user-attachments/assets/fe2dc490-e9fc-47d8-b82b-bb17e9226f5a" />


Now we will see in the console

<img width="1233" height="429" alt="image" src="https://github.com/user-attachments/assets/68bbc1cb-beab-4f95-9f9a-4c07947d1828" />


11. Now try to make some changes from the backend. We will change the memory.

<img width="464" height="193" alt="image" src="https://github.com/user-attachments/assets/e2c06d3b-b2e2-4477-8a78-952637af6405" />

Run the plan command

<img width="645" height="486" alt="image" src="https://github.com/user-attachments/assets/527361ba-e29d-4f4a-b18c-3f4cf88908a2" />

<img width="654" height="508" alt="image" src="https://github.com/user-attachments/assets/311ad5cd-eabc-4fab-935e-374d459bff03" />

12. The changes have been done. we will go to console and verify it

<img width="448" height="326" alt="image" src="https://github.com/user-attachments/assets/f68e54b0-8619-48d7-a7e9-7b777468dbd7" />

13. Now we can destroy this.

```
terraform destroy
```
<img width="1236" height="358" alt="image" src="https://github.com/user-attachments/assets/b3e69c45-b4bb-47df-ab28-fa35e638b2d1" />


## Create instance in test env

1. We will create one more folder and paste the instance code there with a different module name and display name.

<img width="1236" height="474" alt="image" src="https://github.com/user-attachments/assets/83f9d5ac-2df2-4189-be05-b751ad2c0a2e" />

.

<img width="1224" height="484" alt="image" src="https://github.com/user-attachments/assets/fc3707c9-f678-4548-b9ec-fb971c3a6751" />

As we can see, test instance has been created and this time have created under private subnet.