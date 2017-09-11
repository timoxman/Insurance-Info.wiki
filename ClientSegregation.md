## Client Segregation
Client Segregation is the ability to control what data a user sees within the system. This is controlled by two attributes of the User.
* Company and Subcompany the User belongs to.
* The client role of the client record that the user is attached to.
  * Policyholder / Broker/ User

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