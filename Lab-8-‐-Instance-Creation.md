## What is instance

- In cloud computing, an instance is a virtual server that runs on a cloud provider's physical hardware. It is actually a Virtual Machine (VM) created through a process called virtualisation.

## Steps to create Instance

Step 1: After login go to the navigation menu, select Compute and click on Instances

<img width="1247" height="803" alt="image" src="https://github.com/user-attachments/assets/37246004-c17c-4eb4-907d-ae359b75db1c" />



Step 2: Apply filter of Hub network compartment and click on Create Instance

<img width="1219" height="633" alt="image" src="https://github.com/user-attachments/assets/3b9a9a07-b242-43a9-bfb5-3214140f3b64" />


Step 3: Enter Basic information (Name of instance and compartment) and choose the AD.

<img width="1520" height="749" alt="image" src="https://github.com/user-attachments/assets/ec554984-04c2-405f-b4ed-b3e39bf1add2" />


Step 4: Click on Advance option and choose the capacity type as per the business requirement

<img width="789" height="644" alt="image" src="https://github.com/user-attachments/assets/13edb889-d01d-4252-91ef-fc5ae032a077" />

<img width="1671" height="771" alt="image" src="https://github.com/user-attachments/assets/c5087030-52a2-449c-8949-e31a2a4c6cb2" />


Step 5: Next, select the Image (OS, Oracle Linux is free) and Shape (number of CPUs, amount of memory, and other resources allocated to a newly created instance)

<img width="1520" height="808" alt="image" src="https://github.com/user-attachments/assets/61a9963d-72c8-4a2f-b2d8-ad2edd01d814" />

<img width="1530" height="801" alt="image" src="https://github.com/user-attachments/assets/8339b753-ac59-4795-b5fb-dcc885b9d23d" />

<img width="1503" height="789" alt="image" src="https://github.com/user-attachments/assets/ff43e444-05be-4288-a746-5a333f6ba77f" />

<img width="1889" height="804" alt="image" src="https://github.com/user-attachments/assets/661ee9fa-d29f-4ac0-9516-1e9c98ca1d51" />


Step 6: Next, Go to Security, no changes in it, click on Next

<img width="1893" height="787" alt="image" src="https://github.com/user-attachments/assets/cd1bbfc3-fa6b-4b11-89cc-d38629cf48c7" />


Step 7: Next, go to Networking, select vcn compartment, select the subnet compartment and go with the public network

<img width="1872" height="789" alt="image" src="https://github.com/user-attachments/assets/7fc6ed7e-4fe9-435c-9122-cf69d73600e7" />


Step 8: Let the private IP address be assigned automatically

<img width="1717" height="722" alt="image" src="https://github.com/user-attachments/assets/9d27f4c5-48a3-4edc-9f87-bf8a8fcd9e2a" />


Step 9: Next, Add SSH keys, download the Private and Public Key

<img width="1871" height="773" alt="image" src="https://github.com/user-attachments/assets/ba6dda93-6d79-4d49-b19a-0824acf9fcb7" />

<img width="1862" height="870" alt="image" src="https://github.com/user-attachments/assets/ccccb829-a011-4d6d-835d-c49b70c9aac4" />




Step 10: Next go on Storage, select the boot volume as 100 GB

<img width="1864" height="788" alt="image" src="https://github.com/user-attachments/assets/f51dc8e8-702a-4b8a-8c38-7038ece4e4f5" />


Step 11: Check the estimated cost

<img width="1867" height="857" alt="image" src="https://github.com/user-attachments/assets/96b1c349-5bc7-415b-8f5d-0eda1e7cebef" />



Step 12: Next, review all the sections we filled so far and hit "Create"

<img width="1864" height="805" alt="image" src="https://github.com/user-attachments/assets/b7579172-be99-45b8-85d0-d7a985f5ee26" />

<img width="1589" height="785" alt="image" src="https://github.com/user-attachments/assets/d906ecef-e8f8-460d-9427-06419e825965" />


Now we can check the instance in the compartment we created and which public and private IP is assigned.

<img width="1868" height="770" alt="image" src="https://github.com/user-attachments/assets/415a5c1c-86f8-457c-907d-36f7249634f7" />


Step 13: Next, download the PuTTY Gen and convert the private key

<img width="801" height="579" alt="image" src="https://github.com/user-attachments/assets/497625b5-4f3d-499c-bd74-3e76b202b527" />

<img width="806" height="584" alt="image" src="https://github.com/user-attachments/assets/405bc252-296c-4514-bbf7-cde8448ffec4" />

Next we will use the PuTTY software to connect our machine to the server

<img width="596" height="542" alt="image" src="https://github.com/user-attachments/assets/56be29a0-f4ab-4f3f-a6dc-2134ba1b12d8" />

<img width="598" height="540" alt="image" src="https://github.com/user-attachments/assets/0a4a0403-2be5-490b-8f72-91e15ec3b38d" />

<img width="813" height="589" alt="image" src="https://github.com/user-attachments/assets/5b3c3772-f4c8-4948-9bb6-49a42732205a" />

<img width="823" height="525" alt="image" src="https://github.com/user-attachments/assets/e149087d-d5b9-4418-a140-6a5722561c9a" />

<img width="825" height="519" alt="image" src="https://github.com/user-attachments/assets/b7f48450-0884-420e-ae7b-2aa8b4e2cd4c" />

<img width="822" height="516" alt="image" src="https://github.com/user-attachments/assets/c6c75500-ff24-46b0-a80e-59dd6842c927" />
