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
<img width="627" height="77" alt="image" src="https://github.com/user-attachments/assets/7ae86764-db5c-4d81-b465-91c1fa90ae2a" />

4. It says connection refused so next we will check the allowed ports in the SL

<img width="1349" height="825" alt="image" src="https://github.com/user-attachments/assets/9c936aea-b59d-4f45-af4b-83894c351b60" />


5. Now, port 80 is allowed in egress rule for destination so we will again check the telnet

<img width="615" height="81" alt="image" src="https://github.com/user-attachments/assets/333d0663-b9c9-4a20-9f4c-12dec27f4c96" />


6. Again, the same error, now we will check the server-level firewall status and allowed ports

<img width="798" height="388" alt="image" src="https://github.com/user-attachments/assets/816e7be3-f2ff-4d4b-84ba-1464c16b12b9" />


7. As we can see the firewall is active and port 80 is also allowed

<img width="700" height="83" alt="image" src="https://github.com/user-attachments/assets/e4fe0a53-9182-48a5-b6bf-95347a9d0cc1" />


Still unable to connect to port 80

Since the connection is refusing, it means no application is running on the server, so we'll start the application on the server.

1. execute this command

```
netstat -plan | grep -i 22
netstat -plan | grep -i 80
```

<img width="837" height="588" alt="image" src="https://github.com/user-attachments/assets/5d9f8d4a-6da1-444c-9efc-e07bd4be99a0" />

<img width="1101" height="354" alt="image" src="https://github.com/user-attachments/assets/10e34c5c-9597-4550-b21a-070f1fefd1c1" />


2. Now we will install httpd

```
yum install httpd
```

<img width="815" height="494" alt="image" src="https://github.com/user-attachments/assets/73fb2d6f-efe4-41c2-a1e4-937bad866481" />


3. httpd has been installed so now we will check the status first

<img width="816" height="147" alt="image" src="https://github.com/user-attachments/assets/4ec7a626-971d-4521-8e2f-b89209d56345" />

4. As we can see, httpd is dead, let's start it

<img width="811" height="471" alt="image" src="https://github.com/user-attachments/assets/8c75ae0f-fe63-4ccd-b05a-b7e31bb71908" />

<img width="867" height="554" alt="image" src="https://github.com/user-attachments/assets/0d849bdb-fd06-4966-a7af-34cd338a0994" />

5. As we can see that this application is listening on port 80, now telnet on port 80

<img width="723" height="115" alt="image" src="https://github.com/user-attachments/assets/f0c1db56-7684-410f-ae42-f4081325536f" />


As we see, it has able to connect on port 80 successfully!