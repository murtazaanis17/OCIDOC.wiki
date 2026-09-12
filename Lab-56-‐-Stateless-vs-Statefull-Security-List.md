# Stateful vs Stateless Rules in OCI

## What is a Stateful Rule?

A stateful rule keeps track of the connection.

When traffic is allowed in one direction, OCI automatically permits the response/return traffic for that connection. You do not need to create a separate rule for the return traffic.

For example, suppose you have a web server:

Client → Web Server

<img width="239" height="125" alt="image" src="https://github.com/user-attachments/assets/f1cf4803-2e01-4d44-b83f-83af0e6e8c7c" />

You create an ingress rule:

<img width="191" height="94" alt="image" src="https://github.com/user-attachments/assets/c6424eab-b450-4359-98aa-981efe890de0" />

The flow becomes:

<img width="317" height="172" alt="image" src="https://github.com/user-attachments/assets/20a51708-dca7-4b01-bbbd-17282d8d3f1b" />

Because the rule is stateful, OCI remembers that the client initiated an allowed connection.

Therefore:

* Request traffic → checked against the security rule
* Connection → tracked by OCI
* Response traffic → automatically allowed

You don't need to explicitly allow the response traffic just because the server responds using an ephemeral destination port.

## What is a Stateless Rule?

A stateless rule does not track the connection.

OCI treats traffic in each direction independently. Therefore, you need appropriate rules for both directions.

Consider the same example:

<img width="323" height="176" alt="image" src="https://github.com/user-attachments/assets/49ea7d82-bfcb-4209-a62b-44ffa2fec6f7" />

If the ingress rule allowing TCP 443 is stateless, OCI does not remember the connection.

So you generally need:

<img width="184" height="129" alt="image" src="https://github.com/user-attachments/assets/265fb947-7190-418a-9d1d-967f887ea135" />

And an appropriate corresponding egress rule for the return path, for example:

<img width="282" height="148" alt="image" src="https://github.com/user-attachments/assets/4fa5e9d1-b3bf-495a-a718-0f39b7b7b8e6" />

The exact return rule depends on the traffic flow and ports involved.

**Key idea**

<img width="383" height="391" alt="image" src="https://github.com/user-attachments/assets/db9a17cc-d68e-493e-b35c-261983a54f2a" />

.

<img width="727" height="397" alt="image" src="https://github.com/user-attachments/assets/933b8491-94f8-48c9-955f-3d4d241f5b92" />


# Stateful vs Stateless rule testing

**Objective -** In this lab we are going to ping spoke instance from bastion server an will test the stateful and stateless security rule one by one.

## Stateful Security Rule

1. Login to bastion server

<img width="652" height="194" alt="image" src="https://github.com/user-attachments/assets/ceda24e4-234c-4873-80d0-d6de06b10724" />

2. Now to ping the spoke instance, we need one egress rule in hub subnet to allow outgoing traffic towards spoke subnet. and one another rule in spoke subnet to allow incoming traffic from hub subnet

<img width="1223" height="338" alt="image" src="https://github.com/user-attachments/assets/847fca3f-7ebe-4c35-a3e1-f64c3be7908b" />

<img width="1270" height="498" alt="image" src="https://github.com/user-attachments/assets/852a0240-1d02-476f-a8a9-317318ce11a3" />

3. Now will ping the spoke instance

```
ping 10.0.1.33
```

<img width="649" height="104" alt="image" src="https://github.com/user-attachments/assets/6888cd8e-3237-42e9-ad70-b71eeead2b14" />

As we can see with the stateful rules we were able to ping the spoke instance.

## Stateless Security Rule

1. We will add the stateless ingress rule in spoke private subnet and will try to ping 

<img width="1194" height="502" alt="image" src="https://github.com/user-attachments/assets/e7c4e3a1-b694-4342-88cb-b73c4857c3b3" />

<img width="650" height="160" alt="image" src="https://github.com/user-attachments/assets/7dc2e79e-8ca6-4f11-83b5-5f6b141fc4e1" />

2. As we can see, ping is not working anymore

Now we will add the egress rule as well with this values

<img width="1500" height="515" alt="image" src="https://github.com/user-attachments/assets/1b286a96-e6da-47f2-93be-b1c598ad0d35" />

3. Now try to ping the spoke instance

<img width="566" height="146" alt="image" src="https://github.com/user-attachments/assets/9ca16ed1-7407-4d1e-912b-fd889875dc84" />

As we can see, As soon as the return stateless rule is added. Ping has started working.


