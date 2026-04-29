## Step 1: Increase size in console

1. Go to the Block Volumes, click on the 3 dots and select the edit option

<img width="1532" height="780" alt="image" src="https://github.com/user-attachments/assets/4223f8fa-0071-4240-aa62-3fff8b91e5c4" />

2. Update the size as 60 GB and then click on Update

<img width="1508" height="804" alt="image" src="https://github.com/user-attachments/assets/3d4077e5-5acf-44cd-aa16-351016b9b36a" />

3. After clicking update, copy the given command.

sudo dd iflag=direct if=/dev/oracleoci/oraclevd<paste device suffix here> of=/dev/null count=1
echo "1" | sudo tee /sys/class/block/`readlink /dev/oracleoci/oraclevd<paste device suffix here> | cut -d'/' -f 2`/device/rescan

<img width="1381" height="726" alt="image" src="https://github.com/user-attachments/assets/134a2dad-81c5-46fd-82b2-917a380b7358" />

