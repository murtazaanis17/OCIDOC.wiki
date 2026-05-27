## How to create SL

1. Go to VCN and click on security list

<img width="1541" height="726" alt="image" src="https://github.com/user-attachments/assets/1866a754-2ffb-4bb7-9d7b-3f9edb2a7b7e" />


2. Click on 'create security list' and give the name of SL

<img width="1627" height="681" alt="image" src="https://github.com/user-attachments/assets/1874144b-9fa6-4d99-bafa-cd57488eda1b" />

<img width="1191" height="292" alt="image" src="https://github.com/user-attachments/assets/a00354f4-6c55-4b2a-818c-b948a1c229fa" />


3. A customer SL has been created

<img width="1224" height="760" alt="image" src="https://github.com/user-attachments/assets/200a6c40-b786-4032-be3b-4a20bd33bf69" />


**Now add customer SL and remove default SL from public subnet**


1. Go to the VCN and click on subnet


<img width="1366" height="687" alt="image" src="https://github.com/user-attachments/assets/f4264924-ba6c-49c8-939b-b28eddb05927" />


2. Click on public subnet and go to security

<img width="1399" height="441" alt="image" src="https://github.com/user-attachments/assets/839a062f-db14-45dd-90ca-0a38bee0a6f4" />


3. Click on Add security list

<img width="1428" height="463" alt="image" src="https://github.com/user-attachments/assets/418f5838-41b8-4da5-809b-b02e73b0ac3c" />


4. Select the customer SL from the dropdown and hit add security list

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
