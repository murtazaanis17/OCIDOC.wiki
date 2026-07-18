## What is Github Repo

A GitHub repository (often called a repo) is a storage space on GitHub where you keep all the files for a project, along with the complete history of changes made to those files. It is the basic unit for storing and collaborating on software projects.

Think of it like a project folder in the cloud that also keeps track of every change.

A repository can contain:

📄 Source code (Python, Java, C++, etc.)
📚 Documentation (such as a README.md file)
🖼️ Images and other project files
📝 Issue tracking for bugs and feature requests
🌿 Branches for developing new features
🔄 Pull requests for reviewing and merging changes
📜 A complete version history of the project

## How to create repo for code

1. visit the github website and log in with your gmail

<img width="1511" height="708" alt="image" src="https://github.com/user-attachments/assets/5c64e296-d536-4726-846d-021550e1eb26" />


2. Click on New tab

<img width="617" height="362" alt="image" src="https://github.com/user-attachments/assets/dae11900-c2cc-4413-91e0-82e0dd259d70" />

3. Now enter all the details, repo name, description, visibility, and add readme. and hit create repository

<img width="830" height="718" alt="image" src="https://github.com/user-attachments/assets/894722a4-8cf2-48b3-adea-75a3b4a69b1a" />

.

<img width="1055" height="572" alt="image" src="https://github.com/user-attachments/assets/bf92de77-e680-4f61-9d36-7d7039569633" />

4. Next click on code section and copy the https link

<img width="1047" height="594" alt="image" src="https://github.com/user-attachments/assets/ff7f5c1c-6ee8-4cdb-93af-de374271261b" />

5. Now we will clone this repo using git clone command

```
git clone https://github.com/murtazaanis17/oci_codes_terraform.git
```
<img width="869" height="199" alt="image" src="https://github.com/user-attachments/assets/8b3b8ca2-d3c1-499a-8e69-b961d0346fff" />

6. Now we will stage the folder by add command and before that we will initialise git

```
git init
```

```
git add .
```

<img width="961" height="518" alt="image" src="https://github.com/user-attachments/assets/cde661cf-4312-468d-b1b6-b96b2262f333" />

7. next run the git status command

```
git status
```
<img width="1052" height="342" alt="image" src="https://github.com/user-attachments/assets/e4d5bd88-acc8-4890-8842-8d1de5e2e9ad" />


8. Next we will add origin which is the https link by this command

```
git remote add origin https://github.com/murtazaanis17/oci_codes_terraform.git
```

<img width="1077" height="345" alt="image" src="https://github.com/user-attachments/assets/c406a6b8-5024-49c3-b495-ad3f4d59d062" />


9. Now we have to initialise commit

```
git commit -m "initial commit"
```

<img width="985" height="338" alt="image" src="https://github.com/user-attachments/assets/fc9ed839-0236-4fce-989e-7deb98a709a4" />


10. Now we will give the name and email id and then run commit command again

<img width="939" height="269" alt="image" src="https://github.com/user-attachments/assets/ded43345-597e-4769-95c8-78a94ae07e76" />


11. Now we will try to push the code 

```
git push -u origin master
```
<img width="1024" height="508" alt="image" src="https://github.com/user-attachments/assets/7e9aee04-8ec4-4e3a-b9da-47034fd368c7" />

12. as we try to push, it is asking for authentication. Authenticate with git username and a token

<img width="784" height="377" alt="image" src="https://github.com/user-attachments/assets/3599b0e3-4262-4f51-9925-4668ba8769d1" />


13. as we can see that all codes have been pushed.

<img width="913" height="469" alt="image" src="https://github.com/user-attachments/assets/f24168d9-c7a2-4162-9703-d33754c7694b" />

