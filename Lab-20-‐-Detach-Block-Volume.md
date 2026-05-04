## Step 1: Run commands in puTTY

Before detaching the Block volume, Please use the steps below to confirm the block volume data on the new instance.

1. Add a test file in the mounted folder /u01

2. Display the total size of the current directory in a human-readable format

<img width="488" height="101" alt="image" src="https://github.com/user-attachments/assets/7f8d0dee-ccd6-49c0-ad7e-8140f84eaac1" />


Run below commands before unmounting block volume

```
lsblk
```
```
df -h
```

<img width="574" height="242" alt="image" src="https://github.com/user-attachments/assets/e86396e7-5533-479a-a0e2-50949bcd8880" />

.

<img width="790" height="283" alt="image" src="https://github.com/user-attachments/assets/af92d38d-05ef-41c2-8412-fa1fcb7d4c70" />


Now unmount block volume that is currently mounted at the /u01 directory

```
umount /u01
```
<img width="411" height="63" alt="image" src="https://github.com/user-attachments/assets/76092e09-c53c-46df-bb02-2b8f5f8699e6" />


Again, run the commands to check volume is unmounted or not?

<img width="564" height="239" alt="image" src="https://github.com/user-attachments/assets/a7986013-4c41-45f2-a75c-3899fcf8d9eb" />
.

<img width="782" height="271" alt="image" src="https://github.com/user-attachments/assets/f2ccc54d-a245-4744-b478-eb790a2c945b" />


Since the mounted folder is not visible, but the volume is still present, we will execute the iSCSI detach command in PuTTY.

Open that particular attached BV in OCI Go to three dots,

Select iSCSI commands & information and copy the disconnect command.


<img width="1164" height="651" alt="image" src="https://github.com/user-attachments/assets/5487bf88-8aff-4337-b22f-d9fdd1619c25" />


Run the iSCSI detach command in putty



```
sudo iscsiadm -m node -T iqn.2015-12.com.oracleiaas:91dfede4-6f88-4a5e-bdc4-de6296621cde -p 169.254.2.2:3260 -u
sudo iscsiadm -m node -o delete -T iqn.2015-12.com.oracleiaas:91dfede4-6f88-4a5e-bdc4-de6296621cde -p 169.254.2.2:3260
```

<img width="820" height="231" alt="image" src="https://github.com/user-attachments/assets/a88cf530-1eda-4bf0-9c04-b1a794c77c8a" />


And again run lsblk command to check


<img width="611" height="188" alt="image" src="https://github.com/user-attachments/assets/745efcf4-effa-4872-88b1-aa3c1415ba33" />


So, now the block volume is not showing.

Before detaching the volume in OCI, we'll remove the last line from the fstab file that was added during mounting.


<img width="823" height="498" alt="image" src="https://github.com/user-attachments/assets/7c4a70c4-3357-4c89-847b-41f2aa18a036" />


## Step 2: Now detach BV using console

Finally, we will detach block volume in OCI


<img width="1560" height="591" alt="image" src="https://github.com/user-attachments/assets/5a89f1e0-c817-488c-a1b8-3338ab3a1af2" />


After completing all the steps mentioned in the warning, hit 'detach volume'


<img width="1567" height="758" alt="image" src="https://github.com/user-attachments/assets/ca954018-1b19-4cb8-b17d-684256d5b8fe" />

As we can see, block volume has been detached.
