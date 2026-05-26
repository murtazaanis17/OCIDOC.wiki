## What is Tag

- In Oracle Cloud Infrastructure (OCI), a Tag is a label or metadata that you attach to cloud resources to organize, track, automate, and manage them easily.

Think of tags like name stickers placed on resources.

**Important Benefit:** Cost Tracking

Companies often use tags to see:

Which department is spending money
Which project uses the most resources

**Types of Tags in OCI**

OCI mainly has 2 types:

| Type           | Description                                  |
| -------------- | -------------------------------------------- |
| Defined Tags   | Predefined and controlled by admins          |
| Free-form Tags | Simple key-value tags without strict control |


## How to create Tag

1. Go to the Navigation menu >> Governance & Administration >> Tag Namespace

<img width="1318" height="715" alt="image" src="https://github.com/user-attachments/assets/622843dc-7bb0-4638-a289-a251a1ae5b01" />


2. Click on Tag Namespace and select the compartment as Root compartment (We need to place the tag on the very top of every app and service for governance)


<img width="1566" height="480" alt="image" src="https://github.com/user-attachments/assets/af41efa3-1a49-4b62-839d-9b27da7d95dd" />


3. Click on Create tag namespace and fill in the required details

<img width="1883" height="770" alt="image" src="https://github.com/user-attachments/assets/bbdd838f-06df-4944-896c-d16a72ae1f52" />


4. Hit create, and the tag namespace has been created

<img width="1304" height="521" alt="image" src="https://github.com/user-attachments/assets/c5fd9e83-e6d3-4653-b569-48f72bb50191" />


5. Click on Flip_tags and enter the create tag key definition

<img width="1113" height="790" alt="image" src="https://github.com/user-attachments/assets/907a7542-97a1-4d7b-8d88-0069189d58ed" />


6. Enter tag key, description, enable cost-tracking and tag value type 

<img width="1723" height="508" alt="image" src="https://github.com/user-attachments/assets/adef9426-48e8-42f4-a8bc-9833e9c11d7c" />

.

<img width="1892" height="503" alt="image" src="https://github.com/user-attachments/assets/315992e5-6c68-42e4-9281-17dd0bbfcbc4" />


7. Create one more tag key

<img width="1875" height="769" alt="image" src="https://github.com/user-attachments/assets/14285f3d-29df-4b32-9994-8a54e0870310" />

<img width="1465" height="357" alt="image" src="https://github.com/user-attachments/assets/967f6651-59b7-4d45-8a09-3f1a4e417339" />


## How to apply tags

1. Go to the instances and enter into the instance then look for tags

<img width="1336" height="528" alt="image" src="https://github.com/user-attachments/assets/990a7bf6-9aad-4c6d-9caf-2685ad5ad0da" />


2. Click on tags and then click on add

<img width="1532" height="626" alt="image" src="https://github.com/user-attachments/assets/ebc3e023-aa53-4760-9141-de06a3e93372" />


3. Select the namespace which you have created, tag key and value

<img width="1489" height="761" alt="image" src="https://github.com/user-attachments/assets/4329fc89-f8df-4598-9b6f-3b95dc19691a" />


4. Click on add tags

<img width="1513" height="674" alt="image" src="https://github.com/user-attachments/assets/518b76be-3c9b-4d5e-805e-16ad3a889474" />


Now you can see that this instance has been tagged under the prod team and with the owner's name darsh. So in future, if we need cost tracking of services that are created under owner Darsh, we can filter out easily.


5. We can add these tags under any service, lets add it in block volume

<img width="1565" height="714" alt="image" src="https://github.com/user-attachments/assets/928eeb6e-962e-475e-a0e5-9c99acda1721" />


<img width="1286" height="672" alt="image" src="https://github.com/user-attachments/assets/a0e98d39-bbed-4b36-a5f3-52b02406d3e6" />
