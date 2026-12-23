## What is File Storage?

OCI File Storage is a managed network file system. You create a file system, and many servers can mount it at the same time over NFS version 3. They all see the same folders and files.

Think of it as a shared office cupboard. Each server has its own desk (boot volume), but common documents go into the cupboard that everyone can open.

You don't provision a size in advance. The file system grows and shrinks with your data (up to 8 exabytes), and you pay for what you use.

## Why do we need it?

Suppose an application runs on two servers behind a load balancer. A user uploads a document and the request lands on server 1. The next request lands on server 2. If the document sits on server 1's local disk, server 2 can't find it.

With File Storage, both servers read and write the same location, so it no longer matters which server answers

## File vs Block vs Object storage

<img width="649" height="335" alt="image" src="https://github.com/user-attachments/assets/03fcc33f-7216-493e-9c8e-195d9ef9ba46" />

