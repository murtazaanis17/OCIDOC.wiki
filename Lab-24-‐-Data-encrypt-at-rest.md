## What is Data encryption at rest

Data encryption at rest means protecting stored data by converting it into unreadable encrypted text while it is saved on disks, databases, block volumes, or storage systems.

If someone gains unauthorised access to the storage, they cannot read the data without the encryption key.

In Oracle Cloud Infrastructure, encryption at rest is commonly used for:

OCI Object Storage
Block Volumes
Databases
File Storage
Boot Volumes

## Example

Without encryption:

```
CustomerPassword123
```

With encryption:

```
X7s@9K!mP#2zL
```

Only systems with the correct encryption key can convert it back to readable data.

## Why Encryption at Rest is Important

| Benefit                      | Description                                             |
| ---------------------------- | ------------------------------------------------------- |
| Data protection              | Prevents unauthorized reading of stored data            |
| Compliance                   | Helps meet security standards like GDPR, HIPAA, PCI-DSS |
| Protection from stolen disks | Data remains unreadable                                 |
| Cloud security               | Adds an extra layer of protection                       |


## Types of Encryption at Rest in OCI

1. Oracle-Managed Keys

OCI automatically manages encryption keys.

Advantages:

Easy to use
No key management effort


2. Customer-Managed Keys (Vault/KMS)

You manage keys using OCI Vault.

Advantages:

More control
Key rotation
Security compliance
Ability to disable/revoke keys

This is the method you were configuring for Object Storage.

<img width="941" height="623" alt="image" src="https://github.com/user-attachments/assets/3e8e6c64-00cd-4ca6-8d86-032902f419bd" />
