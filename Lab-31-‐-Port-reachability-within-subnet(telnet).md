## How to create SL

1. Go to VCN and click on security list

<img width="1541" height="726" alt="image" src="https://github.com/user-attachments/assets/1866a754-2ffb-4bb7-9d7b-3f9edb2a7b7e" />


2. Click on 'create security list' and give the name of SL

<img width="1627" height="681" alt="image" src="https://github.com/user-attachments/assets/1874144b-9fa6-4d99-bafa-cd57488eda1b" />

<img width="1191" height="292" alt="image" src="https://github.com/user-attachments/assets/a00354f4-6c55-4b2a-818c-b948a1c229fa" />


3. A custom SL has been created

<img width="1224" height="760" alt="image" src="https://github.com/user-attachments/assets/200a6c40-b786-4032-be3b-4a20bd33bf69" />


**Now add custom SL and remove default SL from public subnet**


1. Go to the VCN and click on subnet


<img width="1366" height="687" alt="image" src="https://github.com/user-attachments/assets/f4264924-ba6c-49c8-939b-b28eddb05927" />


2. Click on public subnet and go to security

<img width="1399" height="441" alt="image" src="https://github.com/user-attachments/assets/839a062f-db14-45dd-90ca-0a38bee0a6f4" />


3. Click on Add security list

<img width="1428" height="463" alt="image" src="https://github.com/user-attachments/assets/418f5838-41b8-4da5-809b-b02e73b0ac3c" />


4. Select the custom SL from the dropdown and hit add security list

<img width="1879" height="772" alt="image" src="https://github.com/user-attachments/assets/8bbf8ce9-ce88-4acf-aee3-62aeddb58f6b" />

5. Custom SL has been added to the public subnet

<img width="1318" height="659" alt="image" src="https://github.com/user-attachments/assets/9ac45d22-2748-408b-98b3-55149a8a6ab1" />


6. Now remove the default SL

<img width="1565" height="569" alt="image" src="https://github.com/user-attachments/assets/bcd696c0-95db-4283-b32a-dbf9160d132b" />

Default SL has been removed

<img width="1323" height="642" alt="image" src="https://github.com/user-attachments/assets/8eebbfbe-44a2-4ad4-ad59-3b81a8c4d568" />


7. Now we will check if server is reachable

<img width="675" height="348" alt="image" src="https://github.com/user-attachments/assets/ccbae63a-3335-4360-bd62-4aab8e3a636a" />


8. As we can see, we are getting fatal error - connection timed out

<img width="1091" height="609" alt="image" src="https://github.com/user-attachments/assets/81a2cb06-4843-4c61-8e8d-aed6a695c3cc" />


Now we will add the ingress rule. We need to add a rule for incoming traffic.

9. Go to the custom SL and add ingress rule

<img width="1484" height="774" alt="image" src="https://github.com/user-attachments/assets/6b8dff0a-48ca-40c6-a3c5-89593a8da888" />


10. Click on Add ingress rule

<img width="1625" height="638" alt="image" src="https://github.com/user-attachments/assets/712bdaa5-afc5-4e46-b5f5-a729cba87b76" />


11. Source CIDR will be the IP address of network from which we need to allow login to server

<img width="720" height="452" alt="image" src="https://github.com/user-attachments/assets/6f147674-883e-4967-978c-9e452700409e" />


12. Select TCP protocol and Port will be 22 as we are using SSH connection

<img width="1851" height="599" alt="image" src="https://github.com/user-attachments/assets/afd71cdf-6de5-475b-bb2d-4423afafe084" />


13. Click on add rule and then try to login to server via puTTy

<img width="1523" height="446" alt="image" src="https://github.com/user-attachments/assets/655c25e4-5964-4894-a8dc-33da7dbdd3e3" />


14. open putty and login

<img width="818" height="355" alt="image" src="https://github.com/user-attachments/assets/201b366a-6eb0-4556-8f0b-57ab1a30df78" />


As we see that server now can be accessed.

## Ping command

1. Try to ping google.com, as we can see, it is not responding because there is no egress rule written in our custom SL

<img width="813" height="234" alt="image" src="https://github.com/user-attachments/assets/c537c06a-18c1-43f0-95c8-cc2f32c238b1" />


2. Go to the custom SL and add egress rule

<img width="1668" height="537" alt="image" src="https://github.com/user-attachments/assets/6752b7b7-6c2f-4235-a246-4966419af1b2" />


3. As soon as we added egress rule, ping started responding

<img width="825" height="484" alt="image" src="https://github.com/user-attachments/assets/b27bac15-c22c-4216-a68e-a4507d2bb7e9" />

4. Now try to run telnet

<img width="813" height="166" alt="image" src="https://github.com/user-attachments/assets/a8444ecd-4208-4daa-8eb5-c3dd9c1fad4e" />


5. First install the telnet

<img width="821" height="165" alt="image" src="https://github.com/user-attachments/assets/e969a500-4165-4444-a1c1-2668c12990d1" />


6. Since there is no egress rule with TCP protocol, this telnet command is unable to download files

<img width="1524" height="411" alt="image" src="https://github.com/user-attachments/assets/c411f9a0-c4a1-4ff7-a256-3be4855d9274" />

7. Now try the telnet command again

<img width="826" height="197" alt="image" src="https://github.com/user-attachments/assets/48dce2db-5c15-425a-aaa3-6df0c0d4ab5b" />

