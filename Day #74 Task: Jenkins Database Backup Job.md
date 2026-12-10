# Day #74 task: Jenkins Database Backup Job
There is a requirement to create a Jenkins job to automate the database backup. Below you can find more details to accomplish this task:

Click on the Jenkins button on the top bar to access the Jenkins UI. Login using username admin and password Adm!n321.

1. Create a Jenkins job named database-backup.


2. Configure it to take a database dump of the kodekloud_db01 database present on the App server (stapp01) in Stratos Datacenter, the database user is kodekloud_roy and password is asdfgdsd.


3. The dump should be named in db_$(date +%F).sql format, where date +%F is the current date.

4. Copy the db_$(date +%F).sql dump to the Storage server (ststor01) under location /home/natasha/db_backups.


5. Further, schedule this job to run periodically at */10 * * * * (please use this exact schedule format).


Note:
You might need to install some plugins and restart Jenkins service. So, we recommend clicking on Restart Jenkins when installation is complete and no jobs are running on plugin installation/update page i.e update centre. Also, Jenkins UI sometimes gets stuck when Jenkins service restarts in the back end. In this case please make sure to refresh the UI page.

Please make sure to define you cron expression like this */10 * * * * (this is just an example to run job every 10 minutes). 

For these kind of scenarios requiring changes to be done in a web UI, please take screenshots so that you can share it with us for review in case your task is marked incomplete. You may also consider using a screen recording software such as loom.com to record and share your work.

- Infrastructure details: https://kodekloudhub.github.io/kodekloud-engineer/docs/projects/nautilus#infrastructure-details



## Step1: Log in to Jenkins UI and create the job.
<img width="758" height="207" alt="image" src="https://github.com/user-attachments/assets/d937e085-1bcb-4598-afbf-4dea92e228b4" />
<img width="1329" height="544" alt="image" src="https://github.com/user-attachments/assets/17b54ba6-2d92-4c2d-8a5d-c22f83d948c1" />
<img width="1356" height="506" alt="image" src="https://github.com/user-attachments/assets/96b6d702-1d60-40f6-a1e3-b8a3a4c018f1" />
<img width="1213" height="458" alt="image" src="https://github.com/user-attachments/assets/50dd7cbf-145d-49a5-a0a2-f9d3ca5b1306" />

- check the paths and directories of mentioned things ( kodekloud_db01 in stapp01 and /home/natasga/db_backups.)
- - -  in stapp01
```
find / -name "kodekloud_db01"
```
- - -  in ststor01
```
ls -l /home/natasha/db_backups
```

  <img width="526" height="105" alt="image" src="https://github.com/user-attachments/assets/db3ae8b4-8790-43fd-b2a0-08beebaaf901" />

  <img width="644" height="290" alt="image" src="https://github.com/user-attachments/assets/16b21fc3-b3df-4489-8746-8cbe64fd7f1d" />




## Step-2: Setup Passwordless connection between the Jenkins and stapp01 server. And check it too.

<img width="679" height="521" alt="image" src="https://github.com/user-attachments/assets/5d936d71-6a8a-411a-a937-eac83bcb5bf6" />

- For generating keys
```
ssh-keygen -t rsa -b 4096
```
<img width="699" height="368" alt="image" src="https://github.com/user-attachments/assets/6627198d-d12e-46e9-9966-d69c3e788788" />
 

- For copying and checking ssh connection

```
ssh-copy-id tony@stapp01
```
<img width="897" height="260" alt="image" src="https://github.com/user-attachments/assets/360aad2d-9a0b-4fd6-b490-436fe084a72d" />

```
ssh tony@stapp01
```
<img width="411" height="74" alt="image" src="https://github.com/user-attachments/assets/5b8710ad-73c3-419b-aa9a-f93107a0359f" />



## Step-3: Setup Passwordless connection between the stapp01 and the storage server.

- For generating keys
```
ssh-keygen -t rsa -b 4096
```
<img width="565" height="353" alt="image" src="https://github.com/user-attachments/assets/f47918cd-6092-4695-8740-5a81da545e12" />

- For copying and checking ssh connection

```
ssh-copy-id natasha@ststor01
```
<img width="846" height="252" alt="image" src="https://github.com/user-attachments/assets/d3cabe07-ad42-4fa9-adae-77d8633a512b" />

```
ssh natasha@ststor01
```
<img width="442" height="83" alt="image" src="https://github.com/user-attachments/assets/7ab93380-c72c-4ebd-ab51-ab36b9d0868e" />


## Step-3: Configure the database-backup job with the 10 minutes schedule and the shell command to take backup from stapp01 and move it to storage server.

<img width="1223" height="558" alt="image" src="https://github.com/user-attachments/assets/051aa934-ed61-4fb5-b82c-09553c5aa12c" />

<img width="1220" height="506" alt="image" src="https://github.com/user-attachments/assets/85e51fc2-22af-4bc8-8f5a-235d6c7055b2" />

***Shell command to take the backup and copy between the servers.***
--> Shell command to take the backup of the database from the stapp01 server and copy between the servers.
--> And, do make sure you use the '\' while naming the copy, so that it actually creates the backup file name in that format.
```
ssh tony@stapp01 "
  mysqldump -u kodekloud_roy -pasdfgdsd kodekloud_db01 > /tmp/db_\$(date +%F).sql &&
  scp /tmp/db_\$(date +%F).sql natasha@ststor01:/home/natasha/db_backups/
"
```

## Step-4: Run the job and validate if the backup actually got created.

<img width="1017" height="320" alt="image" src="https://github.com/user-attachments/assets/e9759842-d367-44f5-895e-7c357c292fc5" />

- check in stapp01
  
  <img width="676" height="184" alt="image" src="https://github.com/user-attachments/assets/a2be5ffb-5570-436a-9fc1-37adbf32dcd1" />

- check in ststor01

  <img width="611" height="452" alt="image" src="https://github.com/user-attachments/assets/3654a063-2066-4b3e-9d9f-6674c893159d" />

  <img width="620" height="370" alt="image" src="https://github.com/user-attachments/assets/533820a1-8f55-4253-a49c-0952b6b46fc6" />



***Now, you can wait for an additional 10 minutes to verify if the cron job is also working as expected and just wait for the job to get triggered.


