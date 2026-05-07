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


Open .oci folder

view config file using cat command

Ensure that all the details are accurate and match what you initially entered while creating the configuration file.

<img width="807" height="158" alt="image" src="https://github.com/user-attachments/assets/4f0060ee-55a5-4f53-9bb0-04f3b0ef1be5" />

.

<img width="1047" height="167" alt="image" src="https://github.com/user-attachments/assets/abeacb0f-ee2d-42f9-b9fc-4138742ed0c5" />

Use the cat command to view the API public key and copy it into Notepad for later use.


<img width="932" height="326" alt="image" src="https://github.com/user-attachments/assets/f4e9a2c7-0dfa-4e1b-b739-1f4303542f1d" />


## Step 3: Setting Up API Key for OCI User


1. Navigate to the user section within the default domain under Identity & Security

<img width="1587" height="773" alt="image" src="https://github.com/user-attachments/assets/135c147d-df0b-4a53-ab5f-e339d5839560" />


<img width="1047" height="701" alt="image" src="https://github.com/user-attachments/assets/3bd5b680-1bd1-40ba-89d4-766d9f238339" />


2. paste the public key under add API section

<img width="1538" height="802" alt="image" src="https://github.com/user-attachments/assets/8ed3fec5-d367-4832-95ca-bf2195776911" />


3. Now you can match the configuration file preview, verify the generated unique combination

<img width="1490" height="598" alt="image" src="https://github.com/user-attachments/assets/ffe29992-9974-4130-ba5f-0636a5c0d00b" />


The bucket is now successfully linked to the instance, allowing us to transfer the backup from the instance to the bucket.

Run the command below to transfer the file to the bucket 

<img width="1052" height="439" alt="image" src="https://github.com/user-attachments/assets/a839caf5-a7bd-447e-a161-e4982ea33e5d" />


As we can see object has been uploaded successfully


<img width="806" height="160" alt="image" src="https://github.com/user-attachments/assets/28c25b6f-6974-4d04-8de6-5a63d1b3efea" />

<img width="1546" height="766" alt="image" src="https://github.com/user-attachments/assets/c4cfc9e8-027a-420d-8ebc-42ca72b2d38f" />

