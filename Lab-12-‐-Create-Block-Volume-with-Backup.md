## Step 1 : Create Block volumes in OCI

1. Go to the navigation menu and click on Block Volumes under the Storage section

<img width="1173" height="849" alt="image" src="https://github.com/user-attachments/assets/fed7d8d3-3618-4bbc-a71a-9a85533c5000" />


2. Apply the right filter i.e. Hub_compute_and_storage_compartment

<img width="1157" height="554" alt="image" src="https://github.com/user-attachments/assets/d1cf4c2b-4cbb-4a5d-a7fb-46f9b702de99" />


3. Fill all the required fields to create Block volume

(a) Enter Block Volume name

(b) Select compartment

(c) select Availability domain (AD must be same as instance)

(d) enter volume size

<img width="1126" height="758" alt="image" src="https://github.com/user-attachments/assets/9383b3a3-8093-4e0b-9388-30f7e7d092fc" />


4. Select the right policy. Selecting the backup policy is very important.

<img width="1885" height="862" alt="image" src="https://github.com/user-attachments/assets/ec190899-7c80-40c0-9ebd-48c750488449" />


5. Next, select the Encrypt using oracle-managed keys and then hit "Create block volume"

<img width="1886" height="799" alt="image" src="https://github.com/user-attachments/assets/7633665e-428b-4d4b-87e1-430a27e40086" />


<img width="1546" height="799" alt="image" src="https://github.com/user-attachments/assets/2ea6db55-0351-44f4-8162-9102e452b936" />

<img width="1556" height="634" alt="image" src="https://github.com/user-attachments/assets/13eaefc4-530f-4bbd-ace1-07837a1e0704" />

Now the block volume has been created.

## Step 2 : Attach Block volumes in OCI


1. Click on Attach to instance

<img width="1536" height="797" alt="image" src="https://github.com/user-attachments/assets/b3d56460-071f-4198-b549-59ec6b4d58e4" />


2. Attachment type should be iSCSI, and Access type Read/Write

<img width="1484" height="607" alt="image" src="https://github.com/user-attachments/assets/c2577b8e-2c93-4131-a976-ef6b4563873e" />

3. Select the instance in which this block volume needs to be attached. Then hit Attach

<img width="1509" height="803" alt="image" src="https://github.com/user-attachments/assets/37305660-0190-4db0-be8d-689c421c2d8b" />

<img width="1559" height="689" alt="image" src="https://github.com/user-attachments/assets/513c9acd-b891-473d-9e71-6693b6c8cdab" />


Now, Will login into putty and check the block volume

<img width="824" height="518" alt="image" src="https://github.com/user-attachments/assets/7d93b04e-67fe-439d-9e23-3dd320853ec8" />

<img width="817" height="517" alt="image" src="https://github.com/user-attachments/assets/07fe9757-58af-4045-b1eb-25dedfb6e6d5" />

## Step 3 : Attach Block Volume via Putty

1. Run lsblk command to check the existing volumes in the server

```
lsblk
```

<img width="821" height="517" alt="image" src="https://github.com/user-attachments/assets/9d89eae9-d490-496c-8e2d-5a7548527377" />

2. To attach new volume,open that particular attached BV in OCI

Go to three dots

select iSCSI commands & information

<img width="1554" height="792" alt="image" src="https://github.com/user-attachments/assets/04af3c63-1d71-48d3-930f-d83d4e69b428" />

<img width="1492" height="778" alt="image" src="https://github.com/user-attachments/assets/ff03487e-eeae-4d10-a26a-4480f1fa3ad7" />

Run this commands
```
sudo iscsiadm -m node -o new -T iqn.2015-12.com.oracleiaas:91dfede4-6f88-4a5e-bdc4-de6296621cde -p 169.254.2.2:3260
sudo iscsiadm -m node -o update -T iqn.2015-12.com.oracleiaas:91dfede4-6f88-4a5e-bdc4-de6296621cde -n node.startup -v automatic
sudo iscsiadm -m node -T iqn.2015-12.com.oracleiaas:91dfede4-6f88-4a5e-bdc4-de6296621cde -p 169.254.2.2:3260 -l
```