## Collecting all details of VCN

<img width="1531" height="764" alt="image" src="https://github.com/user-attachments/assets/c19798cb-f627-49d5-8b38-dd7945e559de" />

.

<img width="1588" height="612" alt="image" src="https://github.com/user-attachments/assets/16ebce0d-9265-4449-a1a1-71aecad7ab8e" />

.

<img width="1532" height="489" alt="image" src="https://github.com/user-attachments/assets/fd1e82d8-d367-4b99-a966-867765d59f98" />

.

<img width="1519" height="660" alt="image" src="https://github.com/user-attachments/assets/f0825621-6946-46c7-a477-7685816e86cf" />

.
<img width="1372" height="814" alt="image" src="https://github.com/user-attachments/assets/c437f7bb-db21-4d3b-ba81-b35e0cb9e7af" />

.
.
<img width="1589" height="612" alt="image" src="https://github.com/user-attachments/assets/3f9260f0-431a-4acb-af06-71e5f1abab4c" />

.
<img width="1528" height="560" alt="image" src="https://github.com/user-attachments/assets/1b5b4bcd-5921-4e9d-9200-9cd8b94ac623" />

.
<img width="1343" height="608" alt="image" src="https://github.com/user-attachments/assets/a3005ab3-9f10-4d6f-887b-18fc3c4c8700" />

.
.
<img width="1442" height="822" alt="image" src="https://github.com/user-attachments/assets/124ea0af-02d6-4888-91c7-f26c3322f810" />

.
.
<img width="1574" height="557" alt="image" src="https://github.com/user-attachments/assets/fec9379e-0781-4abb-b8b7-881ad5790189" />

.
.
<img width="1520" height="758" alt="image" src="https://github.com/user-attachments/assets/c32da66b-c134-43ff-9ed1-f2f843c358a3" />

.

## Start Deleting now

1. Delete the instance associated with the VCN

<img width="1516" height="744" alt="image" src="https://github.com/user-attachments/assets/5bf21892-a0c8-4001-86fa-31451c59b7ee" />

.

<img width="1559" height="351" alt="image" src="https://github.com/user-attachments/assets/f89d39ef-9486-4108-b673-f35df2815d6e" />

.
.

2. Now Delete services associated with VCN, first security list

<img width="750" height="302" alt="image" src="https://github.com/user-attachments/assets/8d5d3ad9-574e-42ff-97f3-eb6e4af80176" />


Since SL is in use so we will remove it from use first, we added the default SL so that we can remove custom SL

<img width="1346" height="429" alt="image" src="https://github.com/user-attachments/assets/7f4bf869-b961-4818-ba66-2d088a4b12c1" />

.

<img width="761" height="268" alt="image" src="https://github.com/user-attachments/assets/52f960a1-99e8-405a-8333-1023e1392623" />

.
.
<img width="773" height="277" alt="image" src="https://github.com/user-attachments/assets/d7ac9186-05ef-47a0-85b4-d8aa1adfbc6e" />

.
<img width="751" height="299" alt="image" src="https://github.com/user-attachments/assets/5387f1ed-a54e-4d85-8862-bcb3e04f2fc8" />

.
Private subnet SL is also in use so follow the same troubleshooting

Private and custom SL have been deleted

<img width="1513" height="444" alt="image" src="https://github.com/user-attachments/assets/a5f0c317-8f93-4dea-8d48-be01f82db8e8" />

.
.
3. Now we will delete the route rules first, then route table

<img width="751" height="285" alt="image" src="https://github.com/user-attachments/assets/332c6d56-e195-4a2e-b75a-f167d2d0fb99" />

.
<img width="760" height="280" alt="image" src="https://github.com/user-attachments/assets/0e103ab4-8f5d-418d-8f44-48a65be2b9f9" />

.
.
Private and custom route tables have been deleted


<img width="1509" height="451" alt="image" src="https://github.com/user-attachments/assets/1c178cf4-2ca3-48d4-a6a9-560d4dc052c9" />

4. Now we will delete the gateways

<img width="753" height="260" alt="image" src="https://github.com/user-attachments/assets/beb214fd-ee56-40ab-8741-97454edfdccf" />

.
.
<img width="1198" height="753" alt="image" src="https://github.com/user-attachments/assets/6ba1e8b7-3d2b-4e0c-b086-70e144f3b93b" />

All gateways have been terminated

5. Next terminate the subnets

<img width="746" height="264" alt="image" src="https://github.com/user-attachments/assets/bec60eb2-1a83-4412-949a-49e07d1f8866" />

.
<img width="757" height="267" alt="image" src="https://github.com/user-attachments/assets/697faeb1-3786-4b16-9a10-5e548edeeea5" />


6. Now we will attempt to delete VCN

<img width="1471" height="774" alt="image" src="https://github.com/user-attachments/assets/a7547e9d-357f-4c3a-b69d-da9b07ebd067" />

<img width="1470" height="751" alt="image" src="https://github.com/user-attachments/assets/d57e65e3-d4a7-46d1-8181-772303ee6fa1" />

7. VCN has been deleted successfully!

<img width="1566" height="644" alt="image" src="https://github.com/user-attachments/assets/5fa30e7a-211b-407f-a5d1-7461d2a1fafb" />

