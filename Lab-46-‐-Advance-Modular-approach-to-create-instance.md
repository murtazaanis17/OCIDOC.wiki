In this lab, we are going to use advance approach to create an instance or any service where we do not need to create a different module each time.
We will create one more variable file, which will define the variables written under the module.

1. We will create two more files under dev folder.

<img width="1109" height="532" alt="image" src="https://github.com/user-attachments/assets/b75e484a-fe74-4625-a4e3-cb21f0c031b0" />


2. Now in the instance tfvar file, we will add parameters which gets used to create new instance and edit instance

<img width="880" height="296" alt="image" src="https://github.com/user-attachments/assets/fb00984e-63c9-4e8d-afe9-2c4cdc3155f7" />

3. In the module code, now instead of  hardcoded values, we will make them variables

<img width="969" height="370" alt="image" src="https://github.com/user-attachments/assets/77365354-dd5a-472e-b443-b0a87896585e" />

4. Next, we will define this variable in a new variable file, which was created in the first step

<img width="843" height="492" alt="image" src="https://github.com/user-attachments/assets/0f3f8a2a-e78d-477e-8bff-944ba96e3928" />

5. Now we will use a new variable which will have multiple sub variables of different type

<img width="779" height="384" alt="image" src="https://github.com/user-attachments/assets/3226ae1e-1e98-43b7-8c3e-44c0c477b07e" />

6. here we will use for each function to call all the parameters each time to create multiple instances.

<img width="941" height="274" alt="image" src="https://github.com/user-attachments/assets/2f5100da-6e54-47a6-a84d-1e2e13861bf8" />

7. Since there was error of provider block location so i moved the provider block from instance module folder to dev folder

<img width="243" height="389" alt="image" src="https://github.com/user-attachments/assets/993524f8-f478-403f-9bb4-27055f898135" />

8. Now while running the init, it worked but when I plan it said variables are not declared so after troubleshooting I made these changed in instance.tf file

<img width="1032" height="220" alt="image" src="https://github.com/user-attachments/assets/a9f3dc43-e821-4194-86ed-1785137cb6a7" />

9. After this change, the code has run successfully

<img width="1445" height="500" alt="image" src="https://github.com/user-attachments/assets/1c4ee809-b40a-4259-a762-6a6647e40155" />

The instances have been created

<img width="1258" height="412" alt="image" src="https://github.com/user-attachments/assets/b7b998db-e807-4ebe-8b55-9a8205aa404c" />

By "terraform destroy" command, you can terminate the instances.

<img width="1284" height="513" alt="image" src="https://github.com/user-attachments/assets/94841bb3-a5bc-43bd-adbe-c23ff986876d" />
