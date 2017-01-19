# Welcome to the DISCO Dashboard User Guide!

Here you can find a brief user manual for the dashboard.

## Step 0: Registration.

#### If you are entering to the website for the first time, then it's time to register!

1. Follow the registration link.
[[images/Step0_1.jpg]]
2. Choose your user type and fill the registration form.
[[images/Step0_2.jpg]]
3. If fields are filled correctly, then welcome to the DISCO Dashboard!
[[images/Step0_3.jpg]]


## Step 1: Login.

#### Simply enter your email and password, and hit "Enter" or click "Login" button.
[[images/Step1.jpg]]


## Step 2: What's next? (for professors)

#### From this point you are able to:
* Deploy/delete a cluster (at least one infrastructure required). 
* Add account from a cloud infrastructure (currently, only OpenStack is supported).
* Create/delete groups with a specific description.
* Create/delete tasks for a specific group. 
* Add/remove students to a group.
* Assign a cluster to a group.


#### How do I add an infrastructure?
1. Go to 'Infrastructures'. 
2. Click on 'Add' or '+' button.
[[images/inf1.jpg]]
3. Fill account credentials. *(Dashboard will not store your password. We need it to get data such as images, flavors, and keypairs)*
4. Click to 'Add' button. If everything was filled correctly, you will be reloaded to the 'Infrastructures' page. 
[[images/inf3.jpg]]
5. Done. You should see a new panel with your credentials on 'Infrastructures' page.
[[images/inf5.jpg]]

#### How do I deploy/delete cluster?
0. Be sure that you've already added at least one infrastructure where cluster can be deployed.
1. Go to 'Clusters'.
2. Click on 'Deploy' or '+' button.
[[images/clus1.jpg]]
3. Choose infrastructure.
[[images/clus3.jpg]]
4. Fill all cluster parameters as you need.  
[[images/clus4.jpg]]
5. Choose frameworks that you want to have there.
[[images/clus5.jpg]]
6. Enter the password of the chosen infrastructure. Then click 'Create'. 
[[images/clus6.jpg]]
7. Wait until it deploys and status of the cluster will be 'READY'.
[[images/clus7.jpg]]
8. When it's 'READY', cluster is ready to operate. You can click on frameworks' links to get access to the frameworks.
[[images/clus8.jpg]]
9. To delete the cluster, put its infrastructure password, and click to 'Delete' button.
[[images/clus9.jpg]]

#### How do I create/delete groups?
1. Go to 'Groups'.
2. Click on 'Create' or '+' button.
[[images/grp1.jpg]]
3. Fill the fields and click 'Create'.
[[images/grp3.jpg]]
4. Done. You should see a new groups in 'Groups' page.
[[images/grp4.jpg]]
5. To delete the group, click 'Delete' button.
[[images/grp5.jpg]]

#### How do I assign/deassign a cluster to the group?
0. Be sure that you've already created a group.
1. Go to 'Clusters'.
2. Just under the cluster name you can select a group to assign.
3. Then click on 'Assign' button. Now chosen cluster should be assigned to a group.
[[images/cl-as-1.jpg]]
4. To deassign the cluster, click on 'x' button near the assigned group's name. 
[[images/cl-as-4.jpg]]

#### How do I add/remove task in the group?
1. Go to 'Groups'.
2. In the chosen group, click 'New task'.
[[images/task1.jpg]]
3. Name the task and upload a file in 'doc' or 'pdf' format with a task description.
4. Click 'Save' and a new task should appear in the task list.
[[images/task3.jpg]]
5. Now, you should be able to see the uploaded file when you click on 'Show' link of added task.
6. To remove the task, click on 'Delete' link of chosen task.
[[images/task5.jpg]]

#### How do I add/remove students to the group?
1. Go to 'Groups'.
2. In the chosen group, you can input student's email to the specified field.
3. Then click to the '+' button. *Be sure that student has already registered himself/herself using this email*
[[images/stud1.jpg]]
4. To remove student from a group, click on 'x' button near the student, in the students list.
[[images/stud4.jpg]]


## Step 2: What's next? (for students)

**At first the main page will be empty.**
[[images/std_view1.jpg]]

**When student is added to one or more groups, groups will be displayed on this page.**

1. Group name.

2. Group description.

3. Group tasks with link to show the task (given by professor, supposed to be done by students).

4. Group clusters with links to the frameworks (where students can do their tasks). 

[[images/std_view2.jpg]]