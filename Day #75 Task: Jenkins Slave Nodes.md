# Day #75 task: Jenkins Slave Nodes



## Step-1: Log in to Jenkins UI and install the necessary plugins.
- We need to install the SSH build agent plugin to ssh into the node. So, let’s get started with that first.
- Jenkins--> Manage Jenkins--> Plugin  ( check for SSH build agent plugin, install it and restart Jenkins )

- Validate if the plugin is succesfully installed.

  
## Step-2: Create the agent.
- For now, I’ll go ahead with one node(stapp01).
- Node details:-
   - Agent Name: App_server_1
   - Label: App_server_1 : stapp01
   - Remote Root Directory: /home/tony/jenkins
- Settings--> nodes--> create new node --> Enter the name of the node as given in the problem statement


- Now, let’s create new credentials, so that Jenkins can use the credentials to ssh into the node.

  
## Step-3: Verify the status of the node.
