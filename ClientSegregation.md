## Client Segregation
Client Segregation is the ability to control what data a user sees within the system. This is controlled by two attributes of the User.
* Company and Subcompany the User belongs to.
* The client role of the client record that the user is attached to.
  * Policyholder / Broker/ User


#### Company/SubCompany - client logical data segregation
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
    * She can see clients with a Company = 2 and a Subcompany = 1 and clients with a Company = 2 and a Subcompany = 2 (or any other Subcompany)
    * She can create a user with a Company = 2 and she can choose which SubCompany to add the user to (if she decides to restrict to 1 sub company, or not complete allowing that user also to see all subcompanies below company = 2) 


### Company Configuration Table (administration company)
Data segregation is required within the system and should be built from the beginning. Users will be belong to one or more companies and will only be able to see other data which belongs to that company.
**Columns**
* CompanyID (not 0)
* Company Name 
* Currency

### SubCompany Configuration Table
Additional data segregation achieved by having a SubCompany table
* SubCompanyID (not 0)
* CompanyID
* Sub Company Name 