In this lab, we are going to use advance approach to create an instance or any service where we do not need to create a different module each time.
We will make create one more variable file which will define the variables written under module.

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
