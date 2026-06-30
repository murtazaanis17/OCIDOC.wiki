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

<img width="400" height="145" alt="image" src="https://github.com/user-attachments/assets/25014170-afae-47fe-9c33-eb5f9d8fff86" />



2. Now, all the important codes (Main, privkey, provider) that are the base of creating different instances will be moved into the Instance_Module 

