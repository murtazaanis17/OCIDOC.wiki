Objective  - In this lab, We are going to troubleshoot OPC key lost issue with the help of console connection troubleshooting.

## What is a Console Connection?

A Console Connection provides out-of-band access to an OCI Compute instance.

Instead of:

Laptop → Internet → VCN → SSH → VM

you get:
```
Laptop
   |
   | Console Connection
   v
OCI Console Infrastructure
   |
   v
Instance Console
   |
   v
VM
```
It allows you to interact with the instance's console even when normal SSH access isn't working.

**Important distinction**

A Console Connection does not mean:

"OCI gives me the lost SSH private key."

Instead, it gives you another way to get into the machine so that you can fix the SSH problem.

## Our lab scenario

We'll intentionally simulate:

"The SSH private key used to access the OCI instance has been lost."

Our recovery objective will be:
```
Lost SSH Private Key
        ↓
Cannot SSH to VM
        ↓
Create Console Connection
        ↓
Access VM console
        ↓
Create/recover SSH access
        ↓
Install new public key
        ↓
Test normal SSH
```
---
## Practical Lab Step by Step

Step 1 - Go to Compute instance >> OS management >> Create local connection >> Generate a new SSH key pair

<img width="1223" height="330" alt="image" src="https://github.com/user-attachments/assets/b279412d-e317-4a70-9d46-d5741caf1c83" />

<img width="257" height="158" alt="image" src="https://github.com/user-attachments/assets/7f6b0046-236b-4517-a5fa-9e01ed7aa683" />


Step 2 - Connect to the serial console, click on launch cloud shell connection

<img width="1249" height="378" alt="image" src="https://github.com/user-attachments/assets/b73b12ec-e3e1-438d-8460-74e68167c1bd" />

Step 3 - Reboot the instance

Go to Instance page >> Actions >> Reboot

<img width="1223" height="259" alt="image" src="https://github.com/user-attachments/assets/2a6a9ba9-53ab-470b-82a8-ca75f62011e2" />

Step 4 - Interrupt the GRUB boot process

This is the important part. During reboot, you need to get to the GRUB menu. Depending on timing, press: Esc repeatedly






