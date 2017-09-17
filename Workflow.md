The workflow section of the application allows users to record pieces of work 'tasks' that need actioning within the system. 
* These tasks are usually are linked to another entity such as a client or policy or claim. eg. phone the client to tell them their policy is up for renewal. 
* The task may be required to be carried out now, or at sometime in the future. The call may need to be made to the client today, or in two weeks time. If the action is to be carried out in the future then the workflow system is acting as a diary to carry out the action. 
* To carry out the task the user may require further pieces of information or an attachment to carry out the task. eg. respond to this email. 
* The task may involve several sequential or parallel(future?) (task) steps, phone the client and then follow up with a letter
* Each task step may be assigned to an individual user to carry out or a group of users. 
* An instance of a task may be created by:
  * manually - a letter is received triggering a user to create a manual task to respond to this 
  * it maybe triggered by another process completing. eg. Once a client record is created a task is created to phone the client to welcome them.
  * it may be triggered by a timed event - on the first of the month, all claimants need to be paid.

A key element of the system is the way in which flexible workflow is embedded within it. An administration user can define a new workflow task that needs to occur set this up within the system by amending the administration tables. From then on a user can go into the system and create an instance of this task. This can be tracked through its life time. 

### User Screens
**Workflow Task List** - list the workflow tasks (in a table), which have a step that is either assigned to the user or the team(s) the user belongs to. Actions: - View Workflow Item, Select workflow - locks task takes user to Workflow edit screen, Complete Step, Complete Task.

**Workflow Task Edit** - View the task, the step that it is in, summary information about entity its attached too.

**Workflow Task View**

**Workflow Task Create** - select workflow task, attach document/email (drag and drop), attach entity - search and select. (may have entity already selected depending on when you come to this screen)

### Customer Tables
Attributes of task:
TaskID, Date Created, Created By, Date completed, Task type ID, Description. Task Status(started, in progress, complete), deadline, priority, stepID, date to action (diary date)
Link to : client, quote, policy, MUW, claim, attachment(email & Attachment, word doc)
AssignedTo userID or teamID

### Tables

Workflow tasks - instance of the Workflow Type, the piece of work to be done.. 

Workflow type - Definition of particular activity, contains at least one step

Workflow status - status of a workflow task, for each process defines the available statuses

Workflow steps - transitions in a workflow process, user (screen needed to carry out task, who can do task) or automated(do something, validate something)

Workflow rules - a step may trigger a rule, this runs a piece of code to decide next status

Workflow actions - a step may trigger an action, actions trigger a user action to be performed, e.g. Quote 
updated or another workflow task to be generated.

Workflow step - decision, note. Shows transition

Each instance of a task has a dynamic list of information stored about the task, picked up from system.

On the fly send a process off to another person for comment and then bring it back to the standard process.


The completion of an action. E.g. View quote, bind quote may trigger a workflow action
