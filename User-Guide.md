# Welcome to the DISCO Dashboard User Guide!

Here you can find a brief user manual for the dashboard.

## Step 0: Registration.

#### If you are entering to the website for the first time, then it's time to register!

1. Follow the registration link.

2. Choose your user type and fill the registration form.

3. If fields are filled correctly, then welcome to the DISCO Dashboard!

## Step 1: Login.

#### Simply enter your email and password, and hit "Enter" or click "Login" button.

## Step 2: What's next? (for professors)

From this point you are able to:
* Deploy/delete a cluster (at least one infrastructure required). 
* Add/remove account from a cloud infrastructure (currently, only OpenStack is supported).
* Create/delete groups with a specific description.
* Create/delete tasks for a specific group. 
* Add/remove students to a group.
* Assign a cluster to a group.

#### How do I add/remove an infrastructure?
1. Go to 'Infrastructures'. 
2. Click on 'Add' or '+' button.
3. Fill account credentials. *Dashboard will not store your password. We need it to get data such as images, flavors, and keypairs available.*
4. Done. You should see a new panel with your credentials on 'Infrastructures' page.
5. To remove, just click 'Remove' button of chosen infrastructure. *Be sure that no cluster is deployed on this infrastructure*

#### How do I deploy/delete cluster?
0. Be sure that you've already added at least one infrastructure where cluster can be deployed.
1. Go to 'Clusters'.
2. Click on 'Deploy' or '+' button.
3. Fill all cluster parameters as you need, and choose frameworks that you want to have there. Then click 'Deploy'.
4. Wait until it deploys and status of the cluster will be 'READY'.
5. When it's 'READY', cluster is ready to operate. You can click on frameworks' links to get access to the frameworks.
6. To delete the cluster, put its infrastructure password, and click to 'Delete' button.

#### How do I create/delete groups?
1. Go to 'Groups'.
2. Click on 'Create' or '+' button.
3. Fill the fields and click 'Create'.
4. Done.
5. To delete the group, click 'Delete' button.

#### How do I assign/deassign a cluster to the group?
0. Be sure that you've already created a group.
1. Go to 'Clusters'.
2. Just under the cluster name you can select a group to assign.
3. Then click on 'Assign' button. Now chosen cluster should be assigned to a group.
4. To deassign the cluster, click on 'x' button near the assigned group's name. 

#### How do I add/remove task in the group?
1. Go to 'Groups'.
2. In the chosen group, click 'New task'.
3. Name the task and upload a file in 'doc' or 'pdf' format with a task description.
4. Now, you should be able to see the uploaded file when you click on 'Show' link of added task.
5. To remove the task, click on 'Delete' link of chosen task.

#### How do I add/remove students to the group?
1. Go to 'Groups'.
2. In the chosen group, you can input student's email to the specified field.
3. Then click to the '+' button. *Be sure that student has already registered himself/herself using this email*
4. To remove student from a group, click on 'x' button near the student, in the students list.


## Step 2: What's next? (for students)

**At first the main page will be empty. **


**When student is added to one or more groups, groups will be displayed on this page.**

1. Group name
2. Group description
3. Group tasks with link to show the task (given by professor, supposed to be done by students)
4. Group clusters with links to the frameworks (where students can do their tasks)