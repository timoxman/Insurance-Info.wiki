Within the system the entity of client is definfied, this captures a record of any legal entity in the system, this maybe a policyholder, the client record associated to a user, or a broker. An important concept of a client is its client role, a client can have 1 or many client roles. The client role will control the data that is captured for a particular client. E.g. For a broker we might capture bank account details so that we can pay them commission, for a user we might hold their first name and surname.
Client roles should be cumulative.. i.e. A client can have more than one role e.g. A user and a policyholder. This would be a policyholder who has access to the system.

When dealing with client records we need to remember the concepts of Client segregation - depending on the company/subcompany of the user they may be restricted as to the clients that they can see within the system.between different trading entities


### Client create
**Process** - search for existing client (stop duplicate clients being created), decide to create new client, enter client role, data entry screen displayed, action to validate and save once complete.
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

### Amend Client
* Keep history

### View
* Ability to view all of a customers quotes and policies in one place
  * (Customer record stored, and then additional records for each piece of cover, new versions of cover record written for each amendment)
* Ability to interface to Thunderhead/Inspire (see [Documentation](https://github.com/timoxman/Insurance-Info/wiki/documentation) section) to retrieve prior documentation.

### Add Notes
* Standard [Notes](https://github.com/timoxman/Insurance-Info/wiki/Notes) functionality allows notes to be created and attached to Clients.
* View of Notes should include all notes from Client, Quotes, Policies and Claims.

### Other (Future functionality)
* Merge clients
* Self employed (combination of individual and company)

### Client relationships - join two clients together
* parent child relationships
* (future functionality) view graphically