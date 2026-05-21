## Follow the below steps

1. Go to the instance, i.e. bastion_server and then storage

<img width="1537" height="724" alt="image" src="https://github.com/user-attachments/assets/94e87098-2143-421d-a1d7-928f1020806e" />


2. Click on the boot volume

<img width="1543" height="738" alt="image" src="https://github.com/user-attachments/assets/74542901-8a89-4d43-bf16-246b947afbf0" />


3. Scroll down and look for encryption key

<img width="1059" height="612" alt="image" src="https://github.com/user-attachments/assets/f4ad35ab-f8f5-49d8-80e1-95c83b0def0c" />


4. As we can see it is oracle managed key, so we will assign it to the key that we have created. Click on assign

<img width="1525" height="501" alt="image" src="https://github.com/user-attachments/assets/fb276c94-79b6-44ed-909a-cc13c3e639ab" />


5. Select the vault and the key in the drop down and click on assign but as we see that there is an error

<img width="1567" height="770" alt="image" src="https://github.com/user-attachments/assets/a9b13f35-05bf-4ded-b380-ce41d72edd2e" />


We need to add the policy statement for this first

6. Go to the policies

<img width="1402" height="553" alt="image" src="https://github.com/user-attachments/assets/159e7830-665c-4b81-badf-6b882608c033" />


7. Click on create policy, give a name, description and policy statement

<img width="1573" height="570" alt="image" src="https://github.com/user-attachments/assets/897714c6-b810-4608-84f1-846612d92cd2" />


8. Now the policy has been added

<img width="1579" height="539" alt="image" src="https://github.com/user-attachments/assets/2f762e1a-9df6-41fc-b461-0fd336372d51" />


9. We will go to the instance >> storage >> boot volume and click on assign key

<img width="1493" height="767" alt="image" src="https://github.com/user-attachments/assets/91e94c9d-6b7a-4056-a205-49148c423d51" />


10. Click on assign and wait for couple of minutes

<img width="895" height="793" alt="image" src="https://github.com/user-attachments/assets/19465b48-b778-4553-a52c-486f38f6b090" />


As we can see, the encryption key has been changed to test_vault_key