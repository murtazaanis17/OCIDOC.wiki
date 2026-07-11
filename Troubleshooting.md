## Problem 1 -  
I am facing this below error while creating child service compartments

<img width="1197" height="245" alt="image" src="https://github.com/user-attachments/assets/5206cd02-216b-403b-9777-c32301e0a2b0" />

### Solution -

Now I tried to get error cleared from AI and I came to know that path was not properly defined

I changed path from "/home/Murtazaani/compartment_module" to "/home/Murtazaani/compartment_code/compartment_module"

<img width="941" height="300" alt="image" src="https://github.com/user-attachments/assets/60d70fbf-22c9-4b86-9051-bab3b8cf20db" />

<img width="993" height="487" alt="image" src="https://github.com/user-attachments/assets/224d863f-ea98-4485-aa24-bdeeb4d1815a" />

It was successfully resolved.


## Problem 2 -

While running the advanced module code, facing this error

<img width="1191" height="277" alt="image" src="https://github.com/user-attachments/assets/e43c2b4f-6eb0-4994-8bb5-f9033d1603e9" />

### Solution -

Here I will try to move the provider block from child module to root module

<img width="1264" height="461" alt="image" src="https://github.com/user-attachments/assets/019d4302-9fcd-4749-94e4-6ab9bd050912" />


I moved provider block from instance module folder to dev folder

<img width="1054" height="593" alt="image" src="https://github.com/user-attachments/assets/a123c5f6-18fb-435d-bbdd-3b1e8f4f55cd" />

Terraform has been initialized
but now it is showing error that variables are not declared

<img width="1187" height="273" alt="image" src="https://github.com/user-attachments/assets/6a0751a8-362f-4f8a-9707-b6714833fb4d" />

So We are adding the display name should come from each instance's configuration:

<img width="880" height="236" alt="image" src="https://github.com/user-attachments/assets/02c56051-75b2-4002-9f86-6ac3d02954c5" />

After this change, the code has run successfully

<img width="1082" height="544" alt="image" src="https://github.com/user-attachments/assets/80defe85-51a8-44e1-ae4f-a0a32e615969" />



