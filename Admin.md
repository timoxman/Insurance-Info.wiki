## Introduction

Administration. - a key attribute of the system is the need for it to be flexible and configurable, the administration module of the system allows this to be possible. The flexibility of the system is controlled by a number of configuration tables. When set up the listed configuration would allow the client and quote parts of the system to work differently for different companies or products or schemes etc. providing the required flexibility.

In terms of functionality this part of the system is very simple. This part of the system allows a set of tables to be edited. The tables are independent of each other (except where stated). The clever part is how these tables are used in the rest of the system to control how the system works.
Each table below should be available from its own sub menu option, below the Administration menu.

## The tables:
Listed here are just the generic Administration Tables, admin tables relating to particular modules are contained within those subsystems

### Environment Configuration Table

**Columns**
* ID = 1
* Environment Name - name of the environment eg. Test, Live
* Date and Time - the system should run from the date provided here, if blank use the system date
* Logo - gif file uploaded - displayed on top left of main screen
* Background Colour - allow configuration (entered via RGB, Hex value)
* Button Colour - allow configuration (entered via RGB, Hex value)
* Other colours - not sure what other colours are required. (entered via RGB, Hex value)

**Special Processing**
* Only one record is allowed to be created on this table. (error message displayed if create 

or

* Company 
* SubCompany
* Field Name eg. Colour
* Field Value eg. HexValue
(allow many rows on table)

### Error Message Table 
So that the error message text is flexible the error messages will be stored on a table. When displayed to the screen both an error number and a message will be displayed.
**Columns**
* ID
* Company
* Message Text
* Error/Warning

### Custom List Configuration Table
Where drop down lists exist in the system they will mostly be controlled by what is found in this table. The table will allow us to build up a list of list items which are then available in drop down fields
* ListItemID
* Company
* SubCompany
* ListID
* Scheme/Product (different product, scheme can have the same list but have different values)
* Value
* ActiveFrom
* ActiveTo (blank if valid for ever)

### Field Configuration Table
* ID - The ID of the row (value generated)
* FieldID - the ID of the field provided by developers to reference where table appears on which screen.
* FieldName
* SortID - numeric value details in which order the rows should be read in
* ActiveFrom
* ActiveTo
* CompanyID
* Field Label (how is the table described on the screen)
* Tool Tip (multi line text box) (information provided when clicking help)
* Hidden - boolean (is the table hidden from the user?)
* Default - default value
* Mandatory - boolean value
* CustomListID - if the field is a drop down list the reference of the CustomListID which will contain the drop down values.
* Cross validation/complex validation - how? store bit of code against record..

### Table Configuration Table
The rows on the table will be created 
* ID - The ID of the row
* TableID - the ID of the table provided by developers to reference where table appears on which screen.
* Table Name
* SortID - numeric value details in which order the rows should be read in
* ActiveFrom - date when row becomes valid
* ActiveTo - date when row becomes invalid
* CompanyID
* Table Label (how is the table described on the screen)
* Tool Tip (multi line text box) (information provided when clicking help)
* Hidden - boolean (is the table hidden from the user)
* Create available - boolean (can a row be created)
* Delete available - boolean (can a row be deleted)
* Restore available - boolean (once a row is deleted is it able to be restored)

### Data Dictionary Table Table
The system should be self documenting - through this wiki away when its built
* TableID
* Table Name

### Data Dictionary Field Table
* FieldID
* Field Name
* TableID
* Description
* CustomListID
* Personal/Sensitive - flag P/S/neither
* Subsystem Owner eg. User/Client/Policy etc..


## Client Segregation
Client segregation is mainly controlled by the Company and Subcompany the User belongs to.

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


## Product Tables

[Product Builder](https://github.com/timoxman/Insurance-Info/wiki/ProductBuilder) - Product definitions stored here

### Product Configuration Table (ewg. Life, Health)

### Coverage Configuration Table (eg. GIP,Life, DISP) 

### Scheme Configuration Table(allow different rates), 



## User Tables

### Security Role 
Defines a role, which contains a collection of actions a user can do. 
See User section for details [User](https://github.com/timoxman/Insurance-Info/wiki/User) 



## Client Tables

### Client Role (eg.group risk policyholder, broker)



