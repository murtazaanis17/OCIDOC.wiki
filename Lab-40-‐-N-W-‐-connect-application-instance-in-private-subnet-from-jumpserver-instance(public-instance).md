Here in this lab, we are going to create an instance using a private subnet, then we will log in to that subnet from the jump server.

## Create private subnet

1. Go to Networking >> VCN >> hub_network >> subnets >> create subnet

<img width="980" height="567" alt="image" src="https://github.com/user-attachments/assets/cde1f94d-c370-4487-b897-c9e6fa7c9081" />

2. Give name, IPV4 CIDR block, keep default rt, select custom sl and hit create

<img width="1072" height="604" alt="image" src="https://github.com/user-attachments/assets/338582e2-7671-430b-a972-598313c659d5" />

**Private subnet has been created**

## Create instance under pvt subnet

1. Go to compute >> instances >> create instance

<img width="897" height="509" alt="image" src="https://github.com/user-attachments/assets/35e01cdc-f969-4e65-86cc-7f6d20c33242" />


2. Give name of the instance and select the subnet as private, and then hit create

<img width="1236" height="468" alt="image" src="https://github.com/user-attachments/assets/d4c51f24-8b92-4c52-b2ef-a34c53957f83" />

**Instance has been created under private subnet as we can see only private IP is visible.**

## Connect instance using jumpserver

1. Log in to the bastion server using puTTY

<img width="657" height="195" alt="image" src="https://github.com/user-attachments/assets/8cfeaa62-2caa-4e63-9e9f-9930eb63c9ef" />


2. Now we will ping the private IP of the new instance

```
ping 10.0.0.205
```

<img width="657" height="272" alt="image" src="https://github.com/user-attachments/assets/4b6e3279-a168-454f-b9a8-b56aa4d10ab4" />


3. Since it is not pinging so we have to update the SL. go to public subnet SL and add egress rule

<img width="1245" height="617" alt="image" src="https://github.com/user-attachments/assets/296775b3-d2fa-4ec4-8d83-341743802fa1" />

Now we can see, ping has started.

<img width="619" height="225" alt="image" src="https://github.com/user-attachments/assets/c33f2748-9357-4852-b0eb-8f5fe7c4784b" />

4. Now do the telnet 

```
telnet 10.0.0.205 22
```

<img width="499" height="129" alt="image" src="https://github.com/user-attachments/assets/89bf0256-a0a9-430e-a6f7-7b8dbd3a58e1" />


5. next, we will create a directory

```
mkdir keys
```

<img width="549" height="133" alt="image" src="https://github.com/user-attachments/assets/b331a216-7c0f-4fbd-a6a1-ac018b25b7b1" />

6. now go inside directory and here we will add the private key in pem format

```
cd keys
```

<img width="572" height="153" alt="image" src="https://github.com/user-attachments/assets/8c4db359-f025-4f0a-9cda-bd4e55c4e5df" />

7. now we will change the permission for the keys

```
chmod 600 privkey.pem
```
<img width="465" height="130" alt="image" src="https://github.com/user-attachments/assets/c5e29b57-b250-4828-a4de-adc598b7ed86" />

8. now we will login to the app server instance with this command

```
ssh -i /root/keys/privkey.pem opc@10.0.0.205
```

<img width="650" height="206" alt="image" src="https://github.com/user-attachments/assets/2ddb191a-cf4a-460a-8728-1539830a8e94" />


**As we can see we used bastion server as jump server and logged in to private instance**