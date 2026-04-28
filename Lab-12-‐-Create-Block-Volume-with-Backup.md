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

<img width="817" height="517" alt="image" src="https://github.com/user-attachments/assets/f63d9e91-798a-427d-bf1d-eb01ce469215" />

After this

Again, run the lsblk command to check whether new volume has been created or not

<img width="825" height="524" alt="image" src="https://github.com/user-attachments/assets/1ec5c440-5d43-4fbd-ab0f-9c76a1e93503" />

we can check , one new volume is created

We can run df –h command to check if this volume is showing or not

```
df -h
```

<img width="824" height="269" alt="image" src="https://github.com/user-attachments/assets/8b8211b9-7221-4d0d-aeea-dffa51e74aae" />


It is still not showing, so now we have to mount this volume to be ready to be used.

## Step 4 : Mounting Block Volumes for Immediate Use


            +---------------------------+
            |     Raw Block Device      |
            |   (/dev/sdb, /dev/nvme1)  |
            +-------------+-------------+
                          |
                          v
            +---------------------------+
            |     PV – Physical Volume  |
            |  (LVM metadata + PEs)     |
            +-------------+-------------+
                          |
                          v
            +---------------------------+
            |     VG – Volume Group     |
            |  (Storage pool of PVs)    |
            +-------------+-------------+
                          |
                          v
            +---------------------------+
            |     LV – Logical Volume   |
            | (Flexible virtual disk)   |
            +-------------+-------------+
                          |
                          v
            +---------------------------+
            |   Filesystem (ext4/xfs)   |
            | (Organizes files/dirs)    |
            +-------------+-------------+
                          |
                          v
            +---------------------------+
            |        Mount Point        |
            |   (/data, /mnt/backup)    |
            +---------------------------+

1. Create a new partition

Format the Disk

Run fdisk/dev/sdb command, and type m for help

<img width="826" height="210" alt="image" src="https://github.com/user-attachments/assets/0aa00098-d8fe-49d9-b543-187d22986306" />

.

<img width="824" height="513" alt="image" src="https://github.com/user-attachments/assets/83c9844f-34e6-4319-841f-52b103750285" />

Type “n” to create a new partition

select default and type "w"

<img width="823" height="522" alt="image" src="https://github.com/user-attachments/assets/29010e32-2c95-463a-b161-aa59637db00d" />

2. Create a Physical Volume

<img width="823" height="112" alt="image" src="https://github.com/user-attachments/assets/a776e30e-bccd-42a1-bcff-c34786054224" />

To display the physical volume created,
```
pvdisplay /dev/sdb1
```

<img width="840" height="289" alt="image" src="https://github.com/user-attachments/assets/2bf26633-f5ff-4e2b-b20a-5895b2dc867b" />

3. Create a Volume Group
```
vgcreate vg_u01 /dev/sdb1
```

<img width="821" height="106" alt="image" src="https://github.com/user-attachments/assets/80ce7717-fd3d-4abd-a382-d542b7249419" />

Run “vgdisplay vg_u01” to display the volume group created and to see the Number of Physical Extent

<img width="828" height="521" alt="image" src="https://github.com/user-attachments/assets/bbb56a15-785d-4ede-88d6-9a426d7be510" />


4. Create a logical volume and map it to our volume group

```
lvcreate -l 12799 -n lv_u01 vg_u01
```

<img width="831" height="114" alt="image" src="https://github.com/user-attachments/assets/2c8ef7ab-2b2e-4818-9960-c26b7110aeb1" />


The number 12799 represents the extent size in the volume group vg_u01. Each extent is typically 4MB, so this would create a logical volume of approximately 51.2GB (12799 extents * 4MB per extent).

to check the size of created lv run lsblk

<img width="814" height="254" alt="image" src="https://github.com/user-attachments/assets/eddd1da2-9321-41fd-9f68-dca24f2ec7f7" />

```
ls -l /dev/mapper/vg_u01-lv_u01
```

<img width="828" height="85" alt="image" src="https://github.com/user-attachments/assets/8df50080-6b20-475c-af31-ecf1cee92905" />


Logical volume is created inside our volume group.

5. Format this logical volume using a file system

```
mkfs.ext4 /dev/mapper/vg_u01-lv_u01
```
<img width="817" height="311" alt="image" src="https://github.com/user-attachments/assets/604026a5-7bb6-4ba9-ba81-76a13d306b0f" />


Create a Directory and mount the logical volume “mkdir /u01”

and mount ext4 file system

```
mkdir /u01
```

```
mount –t ext4 /dev/mapper/vg_u01-lv_u01 /u01
```

<img width="819" height="520" alt="image" src="https://github.com/user-attachments/assets/295de32e-e092-48dc-9e8a-4218dcce5736" />

.


<img width="826" height="312" alt="image" src="https://github.com/user-attachments/assets/420b6a20-7682-4652-8636-295d3546dbe9" />

Now we can see the logical volume is mounted.

6. Mount this volume permanently in /etc/fstab, or else after server reboot, this volume will be removed.

```
vi /etc/fstab
```

/dev/mapper/vg_u01-lv_u01  /u01  ext4  defaults,_netdev,nofail 0 2

<img width="813" height="519" alt="image" src="https://github.com/user-attachments/assets/2991780e-b064-4d61-bc9f-b144d751f6f6" />


Next, reboot the server and check if the mounted volume is there or not

<img width="1525" height="791" alt="image" src="https://github.com/user-attachments/assets/97c474fa-9b34-4515-aaa8-7636d633679c" />


<img width="809" height="408" alt="image" src="https://github.com/user-attachments/assets/f49ac635-4c6a-41fe-82d1-a7355147f42e" />

