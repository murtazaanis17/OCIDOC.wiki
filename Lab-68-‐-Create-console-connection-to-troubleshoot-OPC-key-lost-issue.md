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

This is the important part. During reboot, you need to get to the GRUB menu. Depending on timing, press: Esc repeatedly and then press 'e'

<img width="733" height="344" alt="image" src="https://github.com/user-attachments/assets/53f9b677-9e9f-43db-99db-7377c12d076f" />

Step 5 - Boot into the maintenance shell

<img width="528" height="354" alt="image" src="https://github.com/user-attachments/assets/6c9647e2-6d11-46d4-813a-961ce63e0a26" />

Step 6 - Remount root as read/write

```
/bin/mount -o remount,rw /
```
```
cd ~opc/.ssh
```
```
ls -la
```
<img width="402" height="162" alt="image" src="https://github.com/user-attachments/assets/074e0d54-f2d9-4b4a-a4a7-bc0fd2715ebf" />

Step 7 - Backup the existing key file

```
mv authorized_keys authorized_keys.old
```
Step 7 — Add your NEW public key

```
echo 'ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC/EszHErm2Fx6ys/107cgwZNwFP5C0SPQvcyZR5JQRbOEzceFMXXTEJLJV86bHQ8u6cC+m+QC2/3nUQbVWj8Nc1lItrhRSg5BazmyEPPCPDt3kY2axL3AcrMbI6HJw91zmPSsN47fQKU1JVYGO4+WlyS1qi5eo0m9ey+0rhIP20g50ZWhEQMUo6oMVQPVYGMZa57pIwjN6EkodAB5ZeWSYsSpPrGCSH6OHgWWL2tuBwAiLCKnklyNVGgohMZ/ZFjK1MB+Z263UCxWfxY8RmIEvQuu9GY9okKZvkhMNpXbbRu1KOEZ0s3xRdmYuaJgRqq2Eu17RKQQKhkUD/AfNgool ssh-key-2026-04-22' >> authorized_keys
```
```
cat authorized_keys
```
You should see your new key.

<img width="225" height="86" alt="image" src="https://github.com/user-attachments/assets/88eb4903-d896-4834-a94b-e0d81efdcf3e" />

Step 8 - Reboot

```
/usr/sbin/reboot -f
```
The VM will reboot normally.


Step 10 — Test the NEW SSH private key

Go to puTTY and try to login with new pair of key

<img width="587" height="146" alt="image" src="https://github.com/user-attachments/assets/03e38d68-ba88-4805-993a-3afa3c8f6678" />

The key interview explanation

If they ask:

"You lost the private key of an OCI Linux instance. How would you recover access?"

Say:

"If I don't have the original private key, I can use an OCI Instance Console Connection to get out-of-band access to the instance. For Oracle Linux, I can interrupt the GRUB boot process and enter maintenance mode using rd.break. From the maintenance shell, I load the SELinux policy, remount the root filesystem as read-write, navigate to /home/opc/.ssh, back up the existing authorized_keys, and add a new public SSH key. After rebooting the instance, I can connect using the corresponding new private key."