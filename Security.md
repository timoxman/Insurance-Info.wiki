## Roles based security.
The roles based security of the system will control the permissions of the [user] (https://github.com/timoxman/Insurance-Info/wiki/User) 
* Each user has a set of security roles attached to it (0,1 or many), these Security roles grant the user the ability to carry out a particular set of actions available within the system.

* Each user has 1 or many security roles, a security role defines a set of actions a user with that role can carry out within the system.
** security roles are made up of a combination of actions (eg. view client or amend client)
* A user may have multiple Security Roles, access is cumulative, therefore if they have a security role of 'Claims user' which allows them to create a claim and they have a security role of 'General Admin' which allows them create a client then that user will be able to create a claim and also create a client.
* Each user has a set of financial limits and percentage limits to define the limits of their authority.
** Levels required to be defined
** Levels will be stored on the User record.

* The security limits define the roles and responsibilities of different users.
** Allows Compliance - limiting screens to different user groups (The action of view claim may be restricted to only some people)

## Admin tables
Admin tables to control configurable functions within User subsystem

### Security Role (Table)
Security Roles define what actions a user can carry out, this maybe the ability to create, amend, delete or view an entity or carry out a process eg. Create Quote, copy quote etc. 
* Company
* SubCompany
* RoleID - eg. 1
* Role Name - eg. UserAdmin

### Security Role Action (table)
A linking table, linking actions (view, amend, delete client) to a Security roles.
* Company
* SubCompany
* RoleActionID
* RoleID  - eg. 1 
* ActionID  - eg. 32

### Action Table
A table listing all of the actions available to be created
* ActionID - eg. 32
* ActionName - eg. Amend Client
* Action Description eg. Ability to amend a client, triggered from screen xyz.

- The example records show how a person with a security role of UserAdmin can carry out action eg. 32 - Amend Client.

