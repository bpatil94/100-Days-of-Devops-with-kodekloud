# Day #74 task: Jenkins Database Backup Job





## Step1: Log in to Jenkins UI and create the job.


## Step-2: Setup Passwordless connection between the Jenkins and stapp01 server.

## Step-3: Setup Passwordless connection between the stapp01 and the storage server.

## Step-3: Configure the database-backup job with the 10 minutes schedule and the shell command to take backup from stapp01 and move it to storage server.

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


***Now, you can wait for an additional 10 minutes to verify if the cron job is also working as expected and just wait for the job to get triggered.


