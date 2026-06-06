Two servers in the same subnet facing PORT reachability issue. Follow the steps below to troubleshoot.


## Troubleshooting steps

1. check ping command

```
ping 10.0.0.6
```

<img width="580" height="519" alt="image" src="https://github.com/user-attachments/assets/b24fff83-8d66-42a9-bec1-a4d5d97bd354" />


2. run telnet command if it is able to reach to the port 443

```
telnet 10.0.0.6 443
```

<img width="815" height="159" alt="image" src="https://github.com/user-attachments/assets/7e088fb3-e568-4de9-a23a-e1bcc8f3491b" />

It is not working, so we will keep troubleshooting

3. Check server side firewall status

```
systemctl status firewalld
```

<img width="799" height="300" alt="image" src="https://github.com/user-attachments/assets/827a4cdd-9a64-4f60-bf22-d2add59361f0" />

As we can see, firewall is enabled and running

We can disable and make it inactive using this command.

```
systemctl stop firewalld
```
<img width="814" height="364" alt="image" src="https://github.com/user-attachments/assets/3b7928dc-2364-4101-a983-bb061e10a80f" />

In this state, if reboot is done, so firewall will become active again so we need to disable it as well

```
systemctl disable firewalld
```

<img width="822" height="328" alt="image" src="https://github.com/user-attachments/assets/aa00ddc6-0838-436d-9d90-28c9fcfca19e" />


We will not be able to check allowed ports if it is disabled

<img width="812" height="105" alt="image" src="https://github.com/user-attachments/assets/45e83836-dfd9-45da-8b48-08ab53c21a51" />


So we need to start the firewall by this command

```
systemctl start firewalld
```

<img width="820" height="340" alt="image" src="https://github.com/user-attachments/assets/d9a8ad51-3bfc-494b-afa2-2bcda8bc81c1" />


4. Check allowed ports

```
firewall-cmd --list-ports
```

<img width="840" height="154" alt="image" src="https://github.com/user-attachments/assets/ce7a1d58-ab65-47f5-8403-7d10803fbe59" />

No port is allowed

5. Add the port on which we want to establish a connection

```
firewall-cmd --permanent --zone=public --add-port=443/tcp
```

<img width="817" height="209" alt="image" src="https://github.com/user-attachments/assets/7f303dea-4d57-421c-bd03-96d8cd9124b0" />


We have added the port but it is still not visible so we have to restart the firewall

```
systemctl restart firewalld
```

<img width="827" height="163" alt="image" src="https://github.com/user-attachments/assets/094c9c8c-be90-43ea-9172-1eb808641650" />


6. Now we will try telnet again

<img width="809" height="88" alt="image" src="https://github.com/user-attachments/assets/b9f06fc4-b69e-47a5-b907-da0e96a7c940" />


Since we re getting "Connection refused", that's actually a very useful result.

* Network connectivity is working.
* Routing is working.
* OCI Security Lists/NSGs are likely allowing the traffic.
* The target server is reachable.

❌ The target server is not accepting connections on port 443.

