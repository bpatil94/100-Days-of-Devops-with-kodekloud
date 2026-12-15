# Day #75 task: Jenkins Slave Nodes

The Nautilus DevOps team has installed and configured new Jenkins server in Stratos DC which they will use for CI/CD and for some automation tasks. There is a requirement to add all app servers as slave nodes in Jenkins so that they can perform tasks on these servers using Jenkins. Find below more details and accomplish the task accordingly.

Click on the Jenkins button on the top bar to access the Jenkins UI. Login using username admin and password Adm!n321. 

1. Add all app servers as SSH build agent/slave nodes in Jenkins. Slave node name for app server 1, app server 2 and app server 3 must be App_server_1, App_server_2, App_server_3 respectively.

2. Add labels as below:

App_server_1 : stapp01

App_server_2 : stapp02

App_server_3 : stapp03 

3. Remote root directory for App_server_1 must be /home/tony/jenkins, for App_server_2 must be /home/steve/jenkins and for App_server_3 must be /home/banner/jenkins.

4. Make sure slave nodes are online and working properly.

Note: 
1. You might need to install some plugins and restart Jenkins service. So, we recommend clicking on Restart Jenkins when installation is complete and no jobs are running on plugin installation/update page i.e update centre. Also, Jenkins UI sometimes gets stuck when Jenkins service restarts in the back end. In this case, please make sure to refresh the UI page. 

2. For these kind of scenarios requiring changes to be done in a web UI, please take screenshots so that you can share it with us for review in case your task is marked incomplete. You may also consider using a screen recording software such as loom.com to record and share your work.






## Step-1: Log in to Jenkins UI and install the necessary plugins.
- log to jenkins
<img width="1245" height="340" alt="image" src="https://github.com/user-attachments/assets/f1213770-b92d-481e-8e70-743e7006ca09" />
<img width="1328" height="580" alt="image" src="https://github.com/user-attachments/assets/323cb49a-6c24-4b9e-82ca-459317b94325" />
- We need to install the SSH build agent plugin to ssh into the node. So, let’s get started with that first.
  
- Jenkins--> Manage Jenkins--> Plugin  ( check for SSH build agent plugin, install it and restart Jenkins )

<img width="1366" height="395" alt="image" src="https://github.com/user-attachments/assets/608f7343-a330-44f9-9444-3cdf73acf1b5" />

- Validate if the plugin is succesfully installed.
  <img width="1129" height="297" alt="image" src="https://github.com/user-attachments/assets/3d64c487-9108-4000-a856-3df85cf8e570" />


  
## Step-2: Create the agent.
- For now, I’ll go ahead with one node(stapp01).
- Node details:-
   - Agent Name: App_server_1
   - Label: App_server_1 : stapp01
   - Remote Root Directory: /home/tony/jenkins
- Settings--> manage-jenkins--> nodes-->new node --> Enter the name of the node as given in the problem statement

  <img width="946" height="439" alt="image" src="https://github.com/user-attachments/assets/203c824c-4e7b-4f1b-a488-7eba72390ec5" />
  <img width="1073" height="542" alt="image" src="https://github.com/user-attachments/assets/cd34b200-94d3-41d5-ad32-0c6d433b439e" />
  <img width="1252" height="478" alt="image" src="https://github.com/user-attachments/assets/70bba32c-5806-4043-9704-4d938f7c72e6" />
  <img width="1218" height="430" alt="image" src="https://github.com/user-attachments/assets/e40f888a-b9fa-4009-9e5a-166d7f53a342" />

- Now, let’s create new credentials, so that Jenkins can use the credentials to ssh into the node.

  <img width="876" height="461" alt="image" src="https://github.com/user-attachments/assets/91ba12f2-8bc2-4e49-9b51-28bf73d20e48" />

- Ensure you select ‘Non verifying Verification Strategy’ for Host Key verification strategy. Why, you may ask?

  --> This option disables strict SSH host key checking, allowing Jenkins to connect to new agents without manual trust setup. It is useful in lab or dynamic environments (such as the kodekloud labs)       where managing known hosts is not practical. Now, save the configuration and check the logs, if the node is online and running successfully.

  <img width="1128" height="465" alt="image" src="https://github.com/user-attachments/assets/8add9d01-c895-4828-a788-288bff01480c" />



<img width="691" height="365" alt="image" src="https://github.com/user-attachments/assets/47ec4fba-3d0f-4869-9529-ef65cd6b2695" />



<img width="1102" height="377" alt="image" src="https://github.com/user-attachments/assets/1115e170-46d3-4135-a703-773c77ab9dcc" />


<img width="1282" height="485" alt="image" src="https://github.com/user-attachments/assets/2320c1df-951e-4747-8505-368c67f86084" />



 - to solve the issue,  you need to upgrade the java version to 17. * . * (stable version). In stapp01.

   





  
## Step-3: Verify the status of the node.

<img width="1306" height="489" alt="image" src="https://github.com/user-attachments/assets/0fc69e99-93f0-4e56-8ad3-b4bb5e667ec6" />


- repeate the process for other two slaves( stapp02 and stapp03 )

  **for stapp02**
  - <img width="965" height="482" alt="image" src="https://github.com/user-attachments/assets/4df2c205-0d64-4cbd-8b26-99bb1ce8668b" />

  <img width="1098" height="541" alt="image" src="https://github.com/user-attachments/assets/8d11346a-e3a6-4225-af13-19e8a3994203" />

  <img width="1321" height="502" alt="image" src="https://github.com/user-attachments/assets/d9bafe75-1e08-403b-9d73-b9d9b747b6e1" />

  <img width="1348" height="583" alt="image" src="https://github.com/user-attachments/assets/844cb99c-9ac8-49d3-9efb-240b2046325f" />



    **for stapp03**

  <img width="894" height="417" alt="image" src="https://github.com/user-attachments/assets/0e1849e9-ef84-4849-9dc6-f97906ab55d0" />

  <img width="1205" height="598" alt="image" src="https://github.com/user-attachments/assets/069bde24-5525-46ca-9a64-e73462ec3b3a" />

  <img width="1257" height="608" alt="image" src="https://github.com/user-attachments/assets/16c45368-4c68-4c52-a05a-cf7a12817256" />

  <img width="1297" height="568" alt="image" src="https://github.com/user-attachments/assets/d6ac0b24-9f2d-4547-9265-8e60781244c9" />

- finally All three agents are online and successfully connected.

  <img width="1355" height="658" alt="image" src="https://github.com/user-attachments/assets/94654d14-50cb-4f06-bf13-74328e1239a6" />


  





