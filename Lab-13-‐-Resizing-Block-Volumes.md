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

