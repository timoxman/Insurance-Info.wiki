## Introduction

Everyone using the system will log on to the system first as a 'User'. A User is made up of a user record attached to a client record with a Client Role of type User/Broker/Policyholder. 

#### Roles Based Security
Each user has a set of security roles attached to it (0,1 or many), these Security roles grant the user the ability to carry out a particular set of actions available within the system. 

User Security: [Security](https://github.com/timoxman/Insurance-Info/wiki/Security) 

#### Client Segregation
Each user will be attached to a company and (maybe) a sub-company. The company the user belongs to control what data the user can see. (A user can only see other data within the same company and Subcompany) If they do not have a Subcompany set they can see all data for all Subcompanies below that company. 

Users can be grouped within one of three groups: (defined by the Client Role)
* User ( employees of the insurance company) - can see all data within their Company/SubCompany
* Broker (this is the intermediary between the insurance company and policyholder, the broker may have 0,1 or many Policyholders with the Insurance company) - can see only the data for policyholders they insure and related data.
* Policyholder - The company we are insuring - can only see their own data - a single client record and the quotes, policies, accounts and claims attached to that client.

In time (Future enhancement) different screens will be available depending on your Client role. eg. The screen that is displayed to user with the role of 'User' maybe more complex than the screen dispayed to the user with the role of 'Broker' (they need to see less)

**Summary** - What they can see will be defined by their company and Client role, the actions that they can perform will be defined by their security roles.



### User Access
* Pre-defined users have access to system, only if you have already been granted access to the system can you add a further user to the system
* Password expires after 30 days.
* When Password entered need to monitor strength of password entered, ensure it passes threshold.
* On session inactivity - the system should automatically log out after a period of time
* (Future enhancement) Ability to interface User accounts with Active Directory account -negates the need to log in with username and password. 

### Home Page - User Functionality (Process)
* From Home page User can
  * View: Username (email address)
  * Action: Log out
  * Action: View own User record (including security roles)
  * Action: Change Password

## Screens

### Logging On Screen
* Security controls access to the system
* Enter Username(email address) and password to enter the system
* Remember Username and password - checkbox
* Forgotten Password Link.
  * Emails a one time link to the user, link expires after 24hrs.
* Standard log on functionality
* Action: Log on, Forgotten Password.

### Forgotten Password Link / User Password Expired / Change Password Screen
* Screen access gained either via one time link emailed to a forgetful user or on logging in once user password record has expired.
* Allows user to enter and reenter a new password
  * strength of password described.
* Page thanks them for entering the password again, takes user to home page to allow them to process in system

### User Create (Process & Screens)
* Allow user to search for an existing client, or enter a new client.
* Client selected or client created gains a role of 'User'
  * Client has a company of the user creating the client
  * Client has a subcCompany - if the user creating the client has no SubCompany any SubCompany below the company can be selected, otherwise the SubCompany is entered with the same value as the SubCompany of the user creating the client record.
* User information captured: (other info captured as part of client record)
  * User Company - matches client.company
  * User SubCompany - matches client.subcompany
  * Password
    * strength of password described.
  * Active User - Yes/No
  * Security Roles
  * team - (captured for MI purposes)
  * LastUpdated - Date/Time
  * CreatedBy - UserID


### User List Screen (and search)
* A table of users is displayed (paginated)
* List can be sorted or filtered to allow you to search for a user.
* Actions on each user: View User, Amend User

### User View Screen
* Screen allows you to view user
* Action on screen: Back to list of users, Amend User

### User Amend Screen
* Screen allows user to amend user record and associated client record.
* password is not displayed but can be re-entered.
* Actions on screen: cancel updates, save update (validates info, saves new version of client and updated version of User)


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



