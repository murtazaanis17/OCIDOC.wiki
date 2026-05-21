## Follow the steps below

1. Go to the storage and select buckets

<img width="1804" height="470" alt="image" src="https://github.com/user-attachments/assets/bafbde0d-af5b-4cb1-9349-6a8b595183d9" />


2. Select the bucket that was created

<img width="1515" height="469" alt="image" src="https://github.com/user-attachments/assets/f2aa0cb5-a004-46fc-b194-7541bd3d962d" />

3. Enter into test bucket 

<img width="1542" height="740" alt="image" src="https://github.com/user-attachments/assets/1db4e56f-354a-4fdd-be95-efbf55730746" />


4. Assign the encryption key

<img width="1513" height="752" alt="image" src="https://github.com/user-attachments/assets/292e8e68-9e9a-4c77-bcf5-0893e746e4fb" />


<img width="1509" height="749" alt="image" src="https://github.com/user-attachments/assets/186fd3f5-3ac4-4ce5-8911-2fd2e965ba8c" />


As we see the error, so let's add the policy statement first

5. Go to the policies and add this statement

```
Allow service objectstorage-us-ashburn-1 to use keys in compartment Hub_Compute_and_Storage_Compartment
```

<img width="1549" height="683" alt="image" src="https://github.com/user-attachments/assets/16f7e376-e88e-49a6-9c2a-258335d983f8" />


6. Now go to our bucket and assign the vault and key

<img width="1584" height="748" alt="image" src="https://github.com/user-attachments/assets/7043e603-78ff-4897-9b79-5e76c98d7eb2" />

The object storage is now secured using a custom-managed key