In this lab, we will troubleshoot the complete connectivity issue between two servers. We will establish the response on a particular port.

As we can see, we have two servers in running status.

<img width="1517" height="520" alt="image" src="https://github.com/user-attachments/assets/e34474bb-daf5-435a-b86c-8b1dc973c83c" />


1. Login both the servers using puTTY.

<img width="1667" height="518" alt="image" src="https://github.com/user-attachments/assets/e4183aa1-6349-4c7c-b8a3-76066afcc1f6" />


2. ping the bastion server from bastion source server

```
ping 10.0.0.6
```

<img width="697" height="270" alt="image" src="https://github.com/user-attachments/assets/4d1e9af7-82cb-44a4-aa0f-26663a00bdf1" />


3. Next we will telnet on port 80 

```
telnet 10.0.0.6 80
```




