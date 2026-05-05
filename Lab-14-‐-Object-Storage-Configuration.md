## What is OCI Object Storage

OCI object storage is a highly scalable, durable, and low-cost storage service designed to store large volumes of unstructured data (such as videos, logs, and backups) in a flat, non-hierarchical structure.

## Core Components 

1. Objects: The basic unit of storage, consisting of the data itself, its metadata (descriptive information), and a unique identifier.

2. Buckets: Logical containers used to organize and group objects within a region.

3. Namespace: A top-level container assigned to each tenancy that spans all compartments within a region, ensuring unique bucket names within that namespace

## Key Features

**Scalability & Durability:** Offers virtually unlimited capacity and "11 nines" (99.999999999%) of data durability by redundantly storing objects across multiple servers and domains.

**Storage Tiers:**

1. Standard (Hot): For data requiring frequent and immediate access.
2. Archive (Cold): A cost-effective option for rarely accessed data that must be preserved long-term.

**Accessibility:** Accessible via the OCI Console, CLI, SDKs, and REST APIs.

**Security:** Data is encrypted by default both at rest and in transit, with fine-grained access control managed through IAM policies.

**Advanced Management:** Supports lifecycle management (automated archiving/deletion), object versioning (protection against accidental overwrites), and pre-authenticated requests (sharing data without user credentials).


## Steps to configure object storage

1. Click on the Burger Menu on the left side, select storage, then go to the object storage & archive storage

<img width="1762" height="589" alt="image" src="https://github.com/user-attachments/assets/1419032c-aa63-451b-b5c9-87473a729778" />

<img width="1387" height="543" alt="image" src="https://github.com/user-attachments/assets/bc1cb7c3-0f96-4e7b-afa7-a2bac2688043" />


2. Click on Create Bucket, fill in all the details required to create a bucket

<img width="1166" height="702" alt="image" src="https://github.com/user-attachments/assets/159aa687-e1a3-48a3-8bfb-306633982f7e" />


3. Next, enable auto tiering and select Encrypt using Oracle managed keys.

<img width="1309" height="767" alt="image" src="https://github.com/user-attachments/assets/9e55c8f3-24ae-4d64-84d1-1c83c75ae38e" />


4. Hit the create bucket

<img width="1257" height="558" alt="image" src="https://github.com/user-attachments/assets/d47e506d-441e-4c48-a2c3-af15bae49d4e" />

<img width="1565" height="785" alt="image" src="https://github.com/user-attachments/assets/6c7eb318-f4ae-4e40-b558-e54f369bdc47" />


Next we will upload the object.

1. Go to objects and click on upload objects

<img width="1479" height="669" alt="image" src="https://github.com/user-attachments/assets/10c13e64-8870-44b9-9d46-5c4a86444a01" />


2. Select the file here and click on next

<img width="1861" height="755" alt="image" src="https://github.com/user-attachments/assets/6bca5b89-e564-40b0-9975-0e31b7e81056" />


3. Now click on upload objects

<img width="1821" height="772" alt="image" src="https://github.com/user-attachments/assets/e5eaf57e-2a84-4171-84fe-d82a74649df4" />
