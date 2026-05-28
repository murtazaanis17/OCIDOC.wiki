In this lab, we will connect two instances over a private network


1. Let's create one more temporary test instance

<img width="1529" height="547" alt="image" src="https://github.com/user-attachments/assets/2fb036ec-b0dd-415a-9db4-712297f1a763" />

2. Run the ping command for new instance private ip

<img width="814" height="80" alt="image" src="https://github.com/user-attachments/assets/f4326362-393e-454f-aa2d-e7bfb8d30a61" />

3. Since ping command is not responding, we will add the ingress rule first

<img width="1546" height="538" alt="image" src="https://github.com/user-attachments/assets/efd41c84-f083-47fb-a052-c5343ea62375" />

We also need a egress rule because outgoing traffic need to be allowed

<img width="1520" height="464" alt="image" src="https://github.com/user-attachments/assets/ad7215c9-84ed-4eb6-93f8-10687ee03632" />

.

<img width="796" height="507" alt="image" src="https://github.com/user-attachments/assets/712568fc-298c-4df6-861b-b9c4ce475359" />


4. Now, let's run the telnet command

<img width="819" height="97" alt="image" src="https://github.com/user-attachments/assets/041de3f3-5fea-49c8-8698-fcdd71afe076" />


5. Let's add ingress and egress rule

<img width="1574" height="837" alt="image" src="https://github.com/user-attachments/assets/e06afa3e-7837-4cd4-aeba-55f5af52b9d6" />


6. Run telnet again

<img width="820" height="124" alt="image" src="https://github.com/user-attachments/assets/f48080a8-840e-425e-8aeb-bf2b6698d168" />

