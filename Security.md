## Roles based security.
* Each user has a set of security roles attached to it (0,1 or many), these Security roles grant the user the ability to carry out a particular set of actions available within the system.

* Each user has 1 or many security roles, a security role defines a set of actions a user with that role can carry out within the system.
** security roles are made up of a combination of actions (eg. view client or amend client)
* A user may have multiple Security Roles, access is cumulative, therefore if they have a security role of 'Claims user' which allows them to create a claim and they have a security role of 'General Admin' which allows them create a client then that user will be able to create a claim and also create a client.
* Each user has a set of financial limits and percentage limits to define the limits of their authority.
** Levels required to be defined
** Levels will be stored on the User record.

* The security limits define the roles and responsibilities of different users.
** Allows Compliance - limiting screens to different user groups (The action of view claim may be restricted to only some people)


