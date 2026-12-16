# Day #76 task: Jenkins Project Security

The xFusionCorp Industries has recruited some new developers. There are already some existing jobs on Jenkins and two of these new developers need permissions to access those jobs. The development team has already shared those requirements with the DevOps team, so as per details mentioned below grant required permissions to the developers.
Click on the Jenkins button on the top bar to access the Jenkins UI. Login using username admin and password Adm!n321.

1. There is an existing Jenkins job named Packages, there are also two existing Jenkins users named sam with password sam@pass12345 and rohan with password rohan@pass12345.

2. Grant permissions to these users to access Packages job as per details mentioned below:
  a.) Make sure to select Inherit permissions from parent ACL under inheritance strategy for granting permissions to these users.
  b.) Grant mentioned permissions to sam user : build, configure and read.
  c.) Grant mentioned permissions to rohan user : build, cancel, configure, read, update and tag.


Note:

Please do not modify/alter any other existing job configuration.

You might need to install some plugins and restart Jenkins service. So, we recommend clicking on Restart Jenkins when installation is complete and no jobs are running on plugin installation/update page i.e update centre. Also Jenkins UI sometimes gets stuck when Jenkins service restarts in the back end. In this case, please make sure to refresh the UI page.


For these kind of scenarios requiring changes to be done in a web UI, please take screenshots so that you can share it with us for review in case your task is marked incomplete. You may also consider using a screen recording software such as loom.com to record and share your work.

## step1: Analyse the problem statement
***Project Summary***
This article documents the configuration process to grant fine-grained, job-specific permissions to new developers, sam and rohan, on the Packages job within the xFusionCorp Industries Jenkins instance. The task utilized the Project-based Matrix Authorization Strategy to ensure the Principle of Least Privilege.

***Prerequisites***
Users: admin, sam, rohan exist in the Jenkins Security Realm.
Job: Packages job exists.

- login to jenkins
  <img width="717" height="210" alt="image" src="https://github.com/user-attachments/assets/3369c243-e34a-4b3e-a90f-3956413adae0" />
  <img width="1323" height="572" alt="image" src="https://github.com/user-attachments/assets/dccd273f-793c-4b0b-93b0-50efdc14d6e1" />


- Global Security Configuration (The Parent ACL)
   Plugin: Matrix Authorization Strategy Plugin installed and Jenkins restarted.

  <img width="1358" height="597" alt="image" src="https://github.com/user-attachments/assets/01f3a46e-b585-46c8-949d-e0d559189974" />

- validation
  <img width="1341" height="415" alt="image" src="https://github.com/user-attachments/assets/e3cb083e-3ad7-43e3-bb58-cdc838e957ae" />

## step2: Activate Authorization Strategy
- Log in as admin (Adm!n321).
- Navigate to Manage Jenkins then Configure Global Security.
- Under the Authorization section, select Project-based Matrix Authorization Strategy.

- Check mentioned user are there or not
  <img width="1361" height="577" alt="image" src="https://github.com/user-attachments/assets/ffed7566-6c44-42fe-83dc-00f66d9a26e3" />

- Grant Global Read Access
  The Overall/Read permission is the minimum requirement for any user to successfully log in and see the Jenkins dashboard.
  
<img width="1348" height="547" alt="image" src="https://github.com/user-attachments/assets/25284eb3-a532-44da-8e2a-37f6e46048ed" />

- In the Global permission matrix:
  - Add user sam
  - Add user rohan

 <img width="1292" height="220" alt="image" src="https://github.com/user-attachments/assets/8e2d6ea9-12b2-429e-8835-05db76e5b972" />

- give the permission as mentioned in problem statement

   <img width="1329" height="568" alt="image" src="https://github.com/user-attachments/assets/5a7f06b3-132b-48ad-a3ba-7893ad79eee8" />

   <img width="1295" height="557" alt="image" src="https://github.com/user-attachments/assets/b1f72429-5c22-4e34-8e40-93eef1034e14" />

  



- For both sam and rohan, check only the box for Overall then Read.

- Click Save.

This configuration ensures the users can log in, thus resolving the "missing the Overall/Read permission" error.

## step3: Packages Job Configuration (The Child ACL)
 - This stage applies the specific job-level permissions as required by the development team.

    - Navigate to the Jenkins dashboard and open the Packages job.
    - Click Configure in the left sidebar.
    - Scroll to the Authorization section and check the box for "Enable project-based security."
  
      <img width="917" height="439" alt="image" src="https://github.com/user-attachments/assets/a1780d23-6b63-430b-a15d-af820ff8432a" />
     
      <img width="1290" height="593" alt="image" src="https://github.com/user-attachments/assets/9e7dab6c-452f-453c-bc29-23430e637f38" />

      <img width="1338" height="611" alt="image" src="https://github.com/user-attachments/assets/0ea2eca3-127b-4693-834e-2c0538fe7bbc" />

      <img width="1322" height="556" alt="image" src="https://github.com/user-attachments/assets/a240be46-efbc-48fe-ad78-00d13b3c059d" />


## step4: Verification and Conclusion

- The configuration is now complete and verified:

- sam can log in and perform read, build, and configure actions on the Packages job.
  <img width="1359" height="441" alt="image" src="https://github.com/user-attachments/assets/40155a9d-ed88-4ec2-a729-533d380da001" />

  <img width="1078" height="416" alt="image" src="https://github.com/user-attachments/assets/6f04042e-b00e-4791-b841-d096b191d6e9" />

  <img width="1260" height="564" alt="image" src="https://github.com/user-attachments/assets/de215a79-5e24-4008-a1f0-950603b0e167" />


  


  
