## Recreate security list

Follow the below steps

1. Navigate to Networking --> VCN --> Hub Network

<img width="1830" height="794" alt="image" src="https://github.com/user-attachments/assets/7f4b0662-fc56-49b0-8b9f-9969946142cf" />


2. Under Hub network, click on subnets and go to the 'public subnet-HUB_NETWORK'

<img width="1699" height="821" alt="image" src="https://github.com/user-attachments/assets/902c271e-1087-4041-9126-1af699e22282" />


3. Click on Security, This Security list is equivalent to Firewall

<img width="1857" height="778" alt="image" src="https://github.com/user-attachments/assets/20f61a8d-1ed7-4357-b35c-c02981e08bf5" />


4. Under the security list, click on security rules

<img width="1915" height="934" alt="image" src="https://github.com/user-attachments/assets/da78adef-f407-4fa7-8c37-16ba3f7645a4" />

<img width="1870" height="861" alt="image" src="https://github.com/user-attachments/assets/1051df40-37b5-421d-87b2-670f1336e471" />

Ingress Rule is incoming traffic to your network that has certain rules mandatorily.

Egress rule is outgoing traffic from your network, which is lenient in nature.

5. To be able to log in to PuTTY, this rule is necessary to be added

<img width="1566" height="573" alt="image" src="https://github.com/user-attachments/assets/d5511768-7f02-4cec-926a-163e4ac9d697" />


6. As you can see the rule is so I can log in to the server

<img width="826" height="241" alt="image" src="https://github.com/user-attachments/assets/cd624e4a-3ab1-4b5d-a098-bb85f7d0de4d" />


7. Now let's delete this rule and then try to login

<img width="1569" height="609" alt="image" src="https://github.com/user-attachments/assets/a8383274-55dd-446d-99e9-9d0ee3234475" />


<img width="1557" height="730" alt="image" src="https://github.com/user-attachments/assets/2993ca3f-cb63-4515-8d8f-0403dc068845" />


8. Try to log in to puTTY, We can see after 15-20 sec, it gives the error

<img width="976" height="524" alt="image" src="https://github.com/user-attachments/assets/40fa9fca-ad3a-42d6-ab51-7ddda40632cb" />


9. Now, let's add back the rule

<img width="1916" height="676" alt="image" src="https://github.com/user-attachments/assets/e76ddf2b-4170-4ee3-b1dd-03de2b650b5e" />


<img width="1578" height="675" alt="image" src="https://github.com/user-attachments/assets/a58f469f-aca0-41db-9fa9-2b7522f2c443" />


10. Now let's try to log in again and it worked.

<img width="828" height="232" alt="image" src="https://github.com/user-attachments/assets/09f2b056-0b32-4283-8f3c-dbea8d21428a" />



## Recreate route and gateways

1. Go to the public subnet and on the details page, you will find route table

<img width="1461" height="874" alt="image" src="https://github.com/user-attachments/assets/cbe5eacb-5941-4ce9-88dc-a0ca34baf18a" />


2. Click on route table and go to the route rules

<img width="1582" height="673" alt="image" src="https://github.com/user-attachments/assets/a678e728-c4a4-4418-a547-4a99dd43e6e2" />


3. If we delete this rule, we will not be able to log in, let's delete it and then try to log in

<img width="1409" height="667" alt="image" src="https://github.com/user-attachments/assets/bc8e1473-1dfb-4144-bf9c-7c323b6c8e8f" />


<img width="1569" height="702" alt="image" src="https://github.com/user-attachments/assets/695dbb02-afe9-4421-8634-ffa8e7e607b8" />


<img width="981" height="506" alt="image" src="https://github.com/user-attachments/assets/a46d5cd6-2d5b-46b6-a31f-feb846a8d868" />


4. go to the gateway. There is an internet gateway

<img width="1541" height="646" alt="image" src="https://github.com/user-attachments/assets/0251d889-f340-44e2-922b-0fd58285d296" />

5. Delete the internet gateway

<img width="1538" height="570" alt="image" src="https://github.com/user-attachments/assets/c3850340-fca9-4667-9b44-e3a6da4bb744" />

<img width="1552" height="415" alt="image" src="https://github.com/user-attachments/assets/35343a1a-da7a-464d-bda9-f0863708b614" />


6. Now try to create route rule 

<img width="1765" height="674" alt="image" src="https://github.com/user-attachments/assets/db5ac907-bbdc-43d4-9890-77106b4164c0" />

We are not able to create route rule

7. Let's add the internet gateway back

<img width="1499" height="490" alt="image" src="https://github.com/user-attachments/assets/a094d13f-ac99-44e5-946d-902888318bc3" />


8. Now create the route rule again

<img width="1850" height="758" alt="image" src="https://github.com/user-attachments/assets/fc131ef0-5e99-42e9-9591-b336bdd022fc" />

<img width="1554" height="527" alt="image" src="https://github.com/user-attachments/assets/e001b089-9182-48e0-b8be-4522eb1bc956" />


9. Let's try to log in to puTTY

<img width="828" height="302" alt="image" src="https://github.com/user-attachments/assets/70908e1f-4b50-4b15-98d2-4e20d74f4456" />


We are able to log in.