## 1. What is DNS

DNS (Domain Name System) converts a human-readable name into an IP address.

Instead of an application or user remembering:

10.0.1.25

they can use:

app.example.com

DNS resolves:

app.example.com
       ->
    DNS lookup
       ->
10.0.1.25

This is especially useful in cloud environments because applications should generally depend on DNS names rather than hard-coded IP addresses.

## 2. DNS in a 3-tier application

Consider a standard OCI 3-tier architecture:

<img width="318" height="631" alt="image" src="https://github.com/user-attachments/assets/454c6553-1711-4f64-8396-1b441918a629" />

There are actually two different DNS requirements here.

The external user needs to reach:

www.example.com

But your internal application servers might need to resolve:

app.internal.example.com
db.internal.example.com

This is where Public DNS Zones and Private DNS Zones become important.

## 3. What is a DNS Zone?

A DNS zone is a container that holds DNS records for a particular DNS namespace.

Suppose you own:

example.com

You can have DNS records such as:

www.example.com       -> Public Load Balancer IP

api.example.com       -> Public endpoint

The zone contains records that tell DNS how those names should resolve.

For example:

Zone: example.com

Records:

www.example.com   ->   A    ->   129.x.x.x

api.example.com   ->   A    ->  129.x.x.x

## 4. Public DNS Zone

A Public DNS Zone contains DNS records that can be resolved through the public DNS system.

For example:

www.example.com
        ->
Public DNS
        ->
Public Load Balancer IP
        ->
OCI Application

Suppose your OCI Load Balancer has:

Public IP: 129.146.10.20

You could create:

Zone:
example.com

Record:

Name: www

Type: A

Address: 129.146.10.20

Now:

www.example.com
        ->
129.146.10.20

Users on the internet can resolve the DNS name.

**Typical 3-tier use**

<img width="196" height="366" alt="image" src="https://github.com/user-attachments/assets/79a89662-11b4-41bb-af51-c9f84662bf9b" />

Notice something important:

We normally don't expose the application and database tiers through public DNS just because they need names.

Those are internal components.

That's where Private DNS comes in.

## 5. Private DNS Zone

A Private DNS Zone provides DNS resolution within authorized private networks, such as VCNs associated with the appropriate private DNS view.

For example:

app.internal.example.com
        ->
10.0.1.20


db.internal.example.com
        ->
10.0.1.30

These records are intended for your private environment rather than general internet resolution.

Architecture:

<img width="298" height="255" alt="image" src="https://github.com/user-attachments/assets/db3f995a-7e88-4c6e-b084-800f307bb390" />

Your internal resources can use DNS names rather than remembering private IP addresses.

For example:

<img width="296" height="214" alt="image" src="https://github.com/user-attachments/assets/0ba4b992-a8d0-44e2-9615-bc671c2adfc9" />

# DNS Configuration Lab

Below is a demonstration of how DNS setup is done for any application or website

1. As we can see that our itsm tool is running on load balancer's public ip. 

<img width="1079" height="647" alt="image" src="https://github.com/user-attachments/assets/4d7f8bf8-325f-4a1b-b4e5-a7aabf21abbb" />

2. First go to godaddy or any other DNS management vendor and buy a domain name




