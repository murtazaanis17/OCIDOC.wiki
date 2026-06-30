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

Now we are going to first create a few folders to keep the code easily manageable and clean. This will help us working on different directory any time with less confusion.

## Create Instance Module

1. First create a folder named Instance module

<img width="400" height="145" alt="image" src="https://github.com/user-attachments/assets/25014170-afae-47fe-9c33-eb5f9d8fff86" />
