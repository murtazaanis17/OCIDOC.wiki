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


## Upload objects in bucket

1. Go to objects and click on upload objects

<img width="1479" height="669" alt="image" src="https://github.com/user-attachments/assets/10c13e64-8870-44b9-9d46-5c4a86444a01" />


2. Select the file here and click on next

<img width="1861" height="755" alt="image" src="https://github.com/user-attachments/assets/6bca5b89-e564-40b0-9975-0e31b7e81056" />


3. Now click on upload objects

<img width="1821" height="772" alt="image" src="https://github.com/user-attachments/assets/e5eaf57e-2a84-4171-84fe-d82a74649df4" />

4. We can see that object has been uploaded.

<img width="1514" height="617" alt="image" src="https://github.com/user-attachments/assets/e8a92387-fdff-463a-9289-fa1726c2d335" />


## Create Pre-Authenticated request

- pre-authenticated request (PAR) for a bucket in Oracle Cloud Infrastructure (OCI), you're basically giving someone a special link that lets them interact with that bucket — without needing to log in.


1. Go to management and click on Create pre-authenticated request

<img width="1162" height="676" alt="image" src="https://github.com/user-attachments/assets/4b0024b1-8ecf-435c-ae34-73c55d5736aa" />


2. Give the name, select the target as object, paste the name of object as it is uploaded. 

<img width="1633" height="638" alt="image" src="https://github.com/user-attachments/assets/c67292bf-45a9-43d5-b8c0-2c64c0013bb5" />


3. select the access type and duration for which the data can be accessed.

<img width="1072" height="452" alt="image" src="https://github.com/user-attachments/assets/528b8809-d8f5-4b24-b746-d1b21e0bccd6" />


4. click on create pre-authenticated request and copy the URL

<img width="1531" height="793" alt="image" src="https://github.com/user-attachments/assets/fa2b001e-7091-48e1-82c6-fbe2da19388c" />


5. Share the URL with the person who requested for it. They will have the access until the set timeline and access level.


<img width="1759" height="929" alt="image" src="https://github.com/user-attachments/assets/9129ed4a-6533-4462-83a3-9624a34e8ba2" />


## Lifecycle Rule


1. Go to Policies, under Lifecycle policy rules, click on create rule

<img width="1262" height="572" alt="image" src="https://github.com/user-attachments/assets/6f49b385-03cd-44e3-bb47-4c5613911219" />


2. Give the name, select target as object, then lifecycle action as 'move to archive' and number of days.

<img width="1461" height="632" alt="image" src="https://github.com/user-attachments/assets/1121ecc8-d3a3-4e12-ae49-9532d5f662bd" />


3. In Advance policy, click on add statement

<img width="1269" height="647" alt="image" src="https://github.com/user-attachments/assets/c03f6d24-6a42-44a7-9d61-20186439efb0" />


<img width="1654" height="649" alt="image" src="https://github.com/user-attachments/assets/bd6282d5-5ed6-4e8b-b863-cda75486b323" />


4. click on create rule

<img width="1547" height="516" alt="image" src="https://github.com/user-attachments/assets/18c34843-a19e-4b66-912c-ac0b33c1e7c3" />


## Create Retention rule

A retention rule in an OCI bucket is like putting a “do not delete or change” sticker on your files — for a set amount of time.

During that time, nobody can delete or change those files — not even admins.
You can choose between: (a) Time-bound rules (e.g. keep for 90 days) (b) Indefinite rules (keep forever until you remove the rule) And if you lock the rule, it becomes permanent — even Oracle Support can’t undo it. So it’s powerful, but you’ve got to use it carefully.


1. click on create rule under Retention rules section

 
<img width="1534" height="485" alt="image" src="https://github.com/user-attachments/assets/c0390a84-caed-4f2b-a39c-9056e5eba1d9" />


2. Give the name, select retention rule type, and duration

<img width="1430" height="681" alt="image" src="https://github.com/user-attachments/assets/3e21b507-87df-4c3f-8ea2-02eaa36d973e" />

3. Click on create rule

<img width="1555" height="481" alt="image" src="https://github.com/user-attachments/assets/d56249dc-447d-4e7b-81ae-99637254686d" />



