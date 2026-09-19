**Lab Objective**

- Configure OCI Cloud Guard for Security Posture Management, create a monitored target, review detector rules, identify a security problem, and process the problem using an appropriate remediation action.

## What is OCI Cloud Guard?

- OCI Cloud Guard is a cloud-native security service that continuously monitors OCI resources and activities to identify security weaknesses, misconfigurations, and potentially risky activity.

It provides a centralized view of the security posture of OCI resources and can recommend or automate corrective actions.

## What is Security Posture Management?

Security Posture Management focuses on continuously checking the cloud environment against security best practices and identifying configurations that could introduce risk.

For example:

* Publicly accessible resource
* Weak IAM configuration
* Missing MFA
* Insecure network configuration
* Risky user activity

Cloud Guard can detect these conditions and generate security problems.

## Important Cloud Guard Components

**1. Target**

A Target defines the scope of resources that Cloud Guard monitors.

For example:

```
Root Compartment
      |
      +-- Production
      |
      +-- Development
      |
      +-- Security
```
You can configure Cloud Guard to monitor the root compartment and its child compartments or a more limited scope.

**2. Detector Recipe**

A detector recipe contains rules that Cloud Guard uses to identify security problems.

There are Oracle-managed and user-managed recipes.

Examples include rules for:

* Public resources
* IAM/MFA issues
* Network configuration
* Object Storage exposure
* Suspicious activity

**3. Problem**

When a detector identifies a security issue, Cloud Guard creates a Problem.

Example:

```
Detector Rule
     ↓
Public Object Storage Bucket detected
     ↓
Cloud Guard Problem
     ↓
Risk information + affected resource
```

**4. Responder Recipe**

A responder defines what action Cloud Guard can take when a problem is detected.

Responses can include:

* Notification
* Corrective/remediation action
* Automatic response
* User-confirmed response

Oracle notes that responder activity is logged as OCI Audit events.

## Practical Lab Steps

### Enable Cloud Guard

Step 1 - Go to Menu >> Identity & Security >> Cloud Guard >> Enable Cloud Guard

<img width="1245" height="609" alt="image" src="https://github.com/user-attachments/assets/635089e2-04a9-42fd-ae36-2483fbe30246" />

Step 2 - Click on enable guard and then create all recommended policies

<img width="1518" height="501" alt="image" src="https://github.com/user-attachments/assets/abcab9a2-5848-469b-8f0a-a96327bc87b0" />

Step 3 - Click on Create policy and then click on Next

<img width="949" height="621" alt="image" src="https://github.com/user-attachments/assets/d8d64602-c72d-409b-afca-b2f5bd4dd9f2" />

Step 4 - Select region, all compartments and hit enable

<img width="1108" height="628" alt="image" src="https://github.com/user-attachments/assets/c1086663-30ee-4202-bd9a-9d670c0e0efa" />

<img width="1392" height="551" alt="image" src="https://github.com/user-attachments/assets/9010e4de-4c96-4201-9c2f-8af3464f1e6b" />

### Create Target

Step 1 - Go to Identity & Security >> Cloud Guard >> Configuration >> Targets >> Create Target

<img width="1044" height="458" alt="image" src="https://github.com/user-attachments/assets/50a5c947-c87f-48df-abdf-d07a299633b2" />

Step 2 - Give a name, description and compartments

<img width="1461" height="619" alt="image" src="https://github.com/user-attachments/assets/1f10ca2b-8dde-40d4-8659-177fa01d0481" />

Step 3 - Click next and select configuration as OCI configuration detector recipes then hit Create

<img width="1502" height="606" alt="image" src="https://github.com/user-attachments/assets/54a68e4c-caf6-46ae-81f6-d72e2ac82e9f" />

<img width="1217" height="613" alt="image" src="https://github.com/user-attachments/assets/35378aba-17ef-4a95-87bb-d2a8410bc418" />

As we can see, target has been created.

### Check Problem

Step 1 - Go to Menu >> Identity & Security >> Cloud Guard >> Alerts >> Problems

<img width="1178" height="482" alt="image" src="https://github.com/user-attachments/assets/c74ea193-f2fe-4f1f-b731-38c9c1c542ca" />

**Observation:** After creating the Cloud Guard target and attaching the required detector recipes, no problems were initially displayed. This does not indicate a configuration failure. Cloud Guard requires time to evaluate the monitored resources, and problems appear only when a detector rule identifies a deviation in the target scope.


