## Step 1: Convert file in zip


1. Login to server using puTTY and first create a directory scripts

2. In below screen, we want to upload scripts file to bucket. so, first we have to convert this file in .tar format


<img width="562" height="527" alt="image" src="https://github.com/user-attachments/assets/9cddd232-1063-4055-91bc-9e4cd7253d24" />


3. In the screen below, you will find four tar files, which serve as backups for the scripts.


<img width="741" height="342" alt="image" src="https://github.com/user-attachments/assets/6c71911c-f76d-426d-ba51-f576d7f0da93" />

<img width="664" height="516" alt="image" src="https://github.com/user-attachments/assets/ee182878-34b4-47d2-a0db-5c25e4f9621c" />


4. Run this command to send file to bucket.

```
oci os object put -bn Test-bucket --file scripts07052026.tar
```

However, we can observe an error indicating that the OCI command is not found.

<img width="967" height="114" alt="image" src="https://github.com/user-attachments/assets/0803c208-83fb-44aa-b9e9-059b9a51f3ec" />


## Step 2: Download OCI CLI package


1. Run below command to download OCI cli package

```
sudo dnf install python3
```

<img width="958" height="681" alt="image" src="https://github.com/user-attachments/assets/cf2392fd-deed-4ec1-8049-2d8dc04279df" />


2. Install pip (Python package installer)

```
sudo dnf install python3-pip
```

write y to begin the installation

<img width="955" height="679" alt="image" src="https://github.com/user-attachments/assets/bfbd4806-2c19-488d-86ef-f91c7c88db8d" />


3. Install OCI CLI using pip:

```
python3 -m pip install oci-cli --upgrade
```

<img width="963" height="684" alt="image" src="https://github.com/user-attachments/assets/0a9ebd72-0112-4c2e-9db0-8574b5f48654" />

The OCI cli package has been successfully downloaded.

4. Verify the installation
```
oci --version
```

<img width="408" height="109" alt="image" src="https://github.com/user-attachments/assets/0ffb75c7-83eb-4894-83c4-edcb4d26ee63" />


Again Run below command to send file in bucket

```
oci os object put -bn Test-bucket --file scripts07052026.tar
```

Say no to creating through browser.

We will create through CLI.

Always enter default location to save the config file

Enter user's OCID

<img width="953" height="462" alt="image" src="https://github.com/user-attachments/assets/b14231e6-4c10-4a39-8bcb-66804012ceeb" />


Go to the userid and click on it

<img width="441" height="402" alt="image" src="https://github.com/user-attachments/assets/880799f5-6f7c-48c0-8375-f2b5af09bca8" />


Then copy the OCID

<img width="1314" height="772" alt="image" src="https://github.com/user-attachments/assets/0428468a-297c-46eb-bdb1-a831594a9d4b" />


Paste it in the server

<img width="1037" height="82" alt="image" src="https://github.com/user-attachments/assets/4a488485-86c8-4ed4-9e45-42bf9610b4b4" />


Next copy the tenancy OCID and paste it

<img width="1507" height="696" alt="image" src="https://github.com/user-attachments/assets/8ce7621c-df08-40b4-8506-7b66e7ebf7b9" />


<img width="1047" height="470" alt="image" src="https://github.com/user-attachments/assets/59ad514f-f871-4771-aa59-cd2aac8791c3" />


Next Enter region's name

<img width="1053" height="377" alt="image" src="https://github.com/user-attachments/assets/50e03e87-3edc-4a64-b302-a3a1c4ba6e7c" />

Select default now and for password, enter N/A

<img width="1064" height="442" alt="image" src="https://github.com/user-attachments/assets/57814493-e4b6-47f4-9b49-2cac6c13fd57" />

<img width="1064" height="442" alt="image" src="https://github.com/user-attachments/assets/2af672b6-6b1e-4cda-83ee-3e9abfb78c8e" />
