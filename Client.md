Client segregation - between different trading entities
Lock clients for edit.

### Create client
* Company/Individual
* Title, Name, address*, telephone*
* ClientRole (controls data capture) - some added automatically
* status eg
** Attributes: VIP, bad payer, staff
* relationships between clients - intercompany relationships, add individual contacts to companies
* Add Notes (see notes section below) 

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