## Step 1: Increase size in console

1. Go to the Block Volumes, click on the 3 dots and select the edit option

<img width="1532" height="780" alt="image" src="https://github.com/user-attachments/assets/4223f8fa-0071-4240-aa62-3fff8b91e5c4" />

2. Update the size as 60 GB and then click on Update

<img width="1508" height="804" alt="image" src="https://github.com/user-attachments/assets/3d4077e5-5acf-44cd-aa16-351016b9b36a" />

3. After clicking update, copy the given command.

sudo dd iflag=direct if=/dev/oracleoci/oraclevd<paste device suffix here> of=/dev/null count=1
echo "1" | sudo tee /sys/class/block/`readlink /dev/oracleoci/oraclevd<paste device suffix here> | cut -d'/' -f 2`/device/rescan

<img width="1381" height="726" alt="image" src="https://github.com/user-attachments/assets/134a2dad-81c5-46fd-82b2-917a380b7358" />


## Step 2: Increase Disk Size

"Next, we will receive a rescan command that needs to be run in PuTTY to increase the size of the block volume.

1. Before running this command, we will check the size of block volume

<img width="651" height="423" alt="image" src="https://github.com/user-attachments/assets/8dc56f29-189e-4385-96dc-9cb29a23a570" />


2. We also check the current size of the specific disk we want to increase

```
lsblk -ap /dev/sdb | head -2
```

<img width="815" height="363" alt="image" src="https://github.com/user-attachments/assets/1ff9a620-94df-4c49-bc5d-584ec31ddba9" />


3. Now, Edit the copied rescan command according to the current requirement (i.e., which disk we want to upgrade)







```
sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1
```

```
echo "1" | sudo tee /sys/class/block/sdb/device/rescan
```

<img width="811" height="275" alt="image" src="https://github.com/user-attachments/assets/0d0ac2aa-c3c3-4cc2-8fe9-ab0b5d060169" />


4. Then run lsblk command to check disk size has increased or not


<img width="812" height="325" alt="image" src="https://github.com/user-attachments/assets/de234dfa-57a7-4a0c-adf2-d681fea631ec" />


## Step 3: Verify whether the partition exists


```
sudo parted /dev/sdb print
```

<img width="811" height="258" alt="image" src="https://github.com/user-attachments/assets/83ef5750-2478-4d7f-9fbc-d96d10b8142c" />


## Step 4: Increase the partition to new size

```
sudo growpart /dev/sdb 1
```

<img width="817" height="112" alt="image" src="https://github.com/user-attachments/assets/0cd3adff-6e67-4388-88b4-7baeadfd93ba" />


Again run the partition command and check the size of part



<img width="818" height="220" alt="image" src="https://github.com/user-attachments/assets/82b3f9ee-45be-410b-b62e-3481991fb84a" />


Now size of the partition is increased

As we can see, the size has increased

<img width="818" height="238" alt="image" src="https://github.com/user-attachments/assets/1f5f22c5-3907-4394-81c7-cfda58cc9237" />


Now, run the command to display detailed information about a specific logical volume (lv_u01) in a volume group (vg_u01)

```
lvdisplay -am /dev/mapper/vg_u01-lv_u01
```


<img width="843" height="557" alt="image" src="https://github.com/user-attachments/assets/deb64ee9-1a23-472a-aab3-54148e97d324" />


The logical volume is still the same as before; it has not increased yet

Next, we resize the Physical Volume


```
pvresize /dev/sdb1
```

```
pvdisplay /dev/sdb1
```

<img width="845" height="382" alt="image" src="https://github.com/user-attachments/assets/8d3854a1-d6e0-455d-96b0-ac4f0c5451b9" />


we can check volume group allocated PE also

```
vgdisplay vg_u01
```

<img width="846" height="481" alt="image" src="https://github.com/user-attachments/assets/974cf9fc-9a16-4f2f-b78b-780622f130a7" />


As we can see below, Logical volume is still not increased

<img width="843" height="300" alt="image" src="https://github.com/user-attachments/assets/120c12f3-51c3-4be7-87f1-cb975c47df45" />


.

<img width="836" height="276" alt="image" src="https://github.com/user-attachments/assets/22a071c6-5387-4026-be2e-ae65e9d89bda" />


Now, we Extend the Logical volume

```
lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01
```

<img width="841" height="389" alt="image" src="https://github.com/user-attachments/assets/9859585e-daa7-4991-a7d8-9346cea77574" />


But df –h still shows the old value


<img width="827" height="305" alt="image" src="https://github.com/user-attachments/assets/4bb569c5-d260-4765-a8ad-d59a63e7da80" />


The last step is to resize the file system to extended 10 gb with right file format

```
resize2fs /dev/mapper/vg_u01-lv_u01
```

<img width="844" height="183" alt="image" src="https://github.com/user-attachments/assets/b71720ee-2cfe-4634-9ff8-231a3dcf96c8" />


Finally, as shown in the screen below, running df -h confirms that the logical volume has been extended to the required size


<img width="840" height="306" alt="image" src="https://github.com/user-attachments/assets/f3ce2e5e-9d80-4fd0-b3fd-992c1d5ba381" />






