The Client module deals with the management of clients. Within the system a client is defined as any legal entity in system. This might be the policyholder, the insurance broker, a user. The Client module can be thought of as the CRM (customer relationship management) module of the solution.

####Client Role
An important concept of a client is its client role, a client can have 1 or many client roles. The client role will control the data that is captured for a particular client, and the validation applied. E.g. For a broker we might capture bank account details so that we can pay them commission, for a user we might hold their first name and surname.
Client roles should be cumulative.. i.e. A client can have more than one role e.g. A user and a policyholder. This would be a policyholder who has access to the system.

####Client Segregation
When dealing with client records we need to remember the concepts of Client segregation. Depending on the company/subcompany that the user belongs to  the user they may be restricted as to the clients that they can list/View/Amend within the system.

### Client List
List existing clients within the system
Standard List functionality should be available, Eg. Clients displayed in Paginated list, Sort the Clients, filter the clients
Perform actions against a single Client. eg. View Client/Amend Client
Select multiple Clients and perform an action against all of them. eg. Merge Clients
Columns of data to display: Client Name, Client Role(s)

### Client Create
This process will be a standalone process within the client module, but also exist has a subset of a larger process eg. user creation, policy creation (a policy is attached to a client)
**Process for Client Create** - enter initial data, use data entered to search for existing client (stop duplicate clients being created), decide to create new client, enter client role, data entry screen displayed, action to validate and save once complete.
* add audit record.
data to store:
* Company Name
* Title
* Surname
* forename
* Address (repeating group - more than 1 address can be captured)
  * Address type
  * street
  * town
  * city
  * postcode
* telephone (repeating group - more than 1 telephone number can be captured)
  * Telephone Type
  * Telephone number
  * Telephone notes
* ClientRole (controls data capture) - some added automatically
* status eg
** Attributes: VIP, bad payer, staff
* relationships between clients - intercompany relationships, add individual contacts to companies
* Add Notes (see notes section below) 
* lock user
* lock date

#### Perform aml check - workflow..?
* interface into 3rd party solution (Factiva, Dun & BradSheet)
* Return a set of data which is stored

### Client Amend 
* Keep history
* Write Audit record

### Client View
* Ability to view all of a customers quotes and policies in one place
  * (Customer record stored, and then additional records for each piece of cover, new versions of cover record written for each amendment)
* Ability to interface to Thunderhead/Inspire (see [Documentation](https://github.com/timoxman/Insurance-Info/wiki/documentation) section) to retrieve prior documentation.

### Add Notes
* Standard [Notes](https://github.com/timoxman/Insurance-Info/wiki/Notes) functionality allows notes to be created and attached to Clients.
* View of Notes should include all notes from Client, Quotes, Policies and Claims.

### Other Functionality 
* Merge clients (Future functionality)
* Send email to client  (Future functionality)
* Self employed (combination of individual and company)

### Client relationships - join two clients together
* parent child relationships
* (future functionality) view graphically