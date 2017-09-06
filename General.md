This page contains some general things about the system which don't fit anywhere else.

## Extra Notes - shouldn't be here:

* Group quotes by engagements
* Have a push to portal flag


## Date and Time
* The date and time that the system uses should be taken from the system and not from the hardware so that it can be moved.
* For testing purposes it is important that we can move the time about, progress the time forward by days and years, so that we can trigger processes that occur after a year such as a renewal.
* The date and time of the system should be displayed on the screen at all times.


## Company/SubCompany - client logical data segregation
* Most tables contain a Company and SubCompany, these fields allow control of data segregation.
  * Data Segregation -  what data can be seen by who.
* Data segregation is controlled from a user record
  * The user has a company and Subcompany
  * This controls the data this user can see when they are logged in.
* **Examples**
  * Consider User Fred, belongs to Company 2 and SubCompany 3
    * He can only see clients which also have a Company = 2 and SubCompany = 3
    * He can only create users with a Company = 2 and a SubCompany = 3 (Assuming he has correct security role to create users)
  * Consider User Sarah belongs to Company 2 and SubCompany = 0
    * She can see clients with a Company = 2 and a Subcompany = 1 and clients with a Company = 2 and a Subcompany = 2 (or any other subcompany)
    * She can create a user with a Company = 2 and she can choose which SubCompany to add the user to (if she decides to restrict to 1 sub company, or not complete allowing that user also to see all subcompanies below company = 2) 
