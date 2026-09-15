# Dynamic Group

## What is a Dynamic Group?

A Dynamic Group in Oracle Cloud Infrastructure (OCI) is an IAM feature used to group OCI resources instead of human users.

Resources such as Compute instances can become members of a Dynamic Group automatically when they satisfy the matching rules defined for that group.

Dynamic Groups are commonly used with resource principals or instance principals so that OCI resources can authenticate and access other OCI services without requiring a user's credentials or API private key to be stored on the resource.

## Why do we need Dynamic Groups?

Normally, OCI users are placed into IAM groups and permissions are assigned through IAM policies:

User → IAM Group → IAM Policy → OCI Resource

However, sometimes an OCI resource itself needs to communicate with another OCI service.

For example:

Compute Instance → Object Storage

An application running on a Compute instance may need to upload or download objects from an Object Storage bucket.

Instead of storing a user's OCI credentials on the instance, we can use:

<img width="137" height="188" alt="image" src="https://github.com/user-attachments/assets/80458186-8db2-40f0-becc-c161ccf66b2b" />

This provides a more secure and manageable method of resource-to-resource access.

## Dynamic Group vs IAM Group

<img width="666" height="244" alt="image" src="https://github.com/user-attachments/assets/8b0851fe-b9e9-4b54-8a18-4a31f10b57ba" />

## How does a Dynamic Group work

<img width="1290" height="722" alt="image" src="https://github.com/user-attachments/assets/76d0da3c-2fdb-4a6c-97a1-27bad1896308" />

# How to configure Dynamic Group

## How to Create Dynamic Group 

1. Go to Profile >> Identity domain : Default >> Dynamic groups >> Create dynamic group

<img width="1223" height="598" alt="image" src="https://github.com/user-attachments/assets/5b0a6a7f-f5c1-44d8-aa57-b2cf91e1093a" />

2. Give name and description of dynamic group then create matching rule

<img width="1521" height="551" alt="image" src="https://github.com/user-attachments/assets/d160c2f4-a730-4f93-abfa-86b92df04e75" />

<img width="1464" height="499" alt="image" src="https://github.com/user-attachments/assets/2fe9b4d4-9d1d-4e9f-997b-191890d88011" />

3. Click on Create

<img width="1226" height="422" alt="image" src="https://github.com/user-attachments/assets/2c2f77d0-99f0-48f3-8506-b48649221202" />

## Add IAM Policy

1. Go to Identity & Security >> Policies >> Create policy

<img width="1130" height="518" alt="image" src="https://github.com/user-attachments/assets/18fb280e-2250-4a05-9edc-d2cd3cbbae10" />

2. Give the policy statement and hit create

<img width="1242" height="531" alt="image" src="https://github.com/user-attachments/assets/269b7307-7221-4b5c-b987-e65b7ba4dd82" />

## Testing Instance Principal Authentication

1. Login to the apple instance using puTTY - First hub server then jump to spoke server

<img width="621" height="208" alt="image" src="https://github.com/user-attachments/assets/34175c84-af3b-42ac-8882-dc4465c366fe" />

2. Install the OCI CLI first

```
bash -c "$(curl -L https://raw.githubusercontent.com/oracle/oci-cli/master/scripts/install/install.sh)"
```
Keep all the selection default while installation

<img width="654" height="410" alt="image" src="https://github.com/user-attachments/assets/70bdf3c2-a74c-4043-b0e7-bbecaa60f994" />

3. Now will test instance principal authentication

```
oci os ns get --auth instance_principal
```

<img width="660" height="97" alt="image" src="https://github.com/user-attachments/assets/b71d0580-aca9-4c7c-9123-d9c965436bfe" />

it proves that the Compute instance can authenticate to OCI using its Instance Principal.

## Test Object Storage access

1. Next we will try to look for existing files in our object storage

```
oci os object list --bucket-name "test_bucket" --auth instance_principal --region us-ashburn-1
```

<img width="648" height="321" alt="image" src="https://github.com/user-attachments/assets/431c0822-75bb-43f3-b330-ec4538d18a63" />

2. As we can see that output confirms that the Compute instance successfully accessed the private Object Storage bucket using Instance Principal authentication.

**What we have successfully demonstrated**

<img width="397" height="315" alt="image" src="https://github.com/user-attachments/assets/99061925-38c2-4ae2-90b0-abf8facff4c8" />

**One more useful test**

3. we can now test actual object download, not just listing objects.

The object name contains spaces, so we'll use quotes.

Run:

```
oci os object get \
  --bucket-name "test_bucket" \
  --name "ChatGPT Image Sep 13, 2026, 06_54_34 AM.png" \
  --file /tmp/test_download.png \
  --auth instance_principal \
  --region us-ashburn-1
```

<img width="604" height="138" alt="image" src="https://github.com/user-attachments/assets/9928983a-08ae-4b1f-940a-01e48ee609ac" />


next, check

```
ls -lh /tmp/test_download.png
```

<img width="642" height="165" alt="image" src="https://github.com/user-attachments/assets/4fb6ac91-47f6-4137-b6c4-295272a217ea" />

we've demonstrated that the instance can actually read/download an object from a private Object Storage bucket using Instance Principal through a Dynamic Group.