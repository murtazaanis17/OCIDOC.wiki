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


