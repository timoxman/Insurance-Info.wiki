The system is made up of several modules, each module controls the functions available to manipulate a particular entity, and the way that entity interacts with other entities within the system.

* Each module should have some independence in its design - allow them to be designed and built separately, 
  * This would limit the overhead of the design work up front and allow us to get on with the development of something.
  * Allow multiple streams of work. (some things need to be built in the correct order)
* Although independent they also will be closely linked to each other.
* For the initial delivery it is considered that not all of the modules need to be built, the detail of modules required are detailed in the above page.


### Client
The CRM system for managing clients in the system, these clients maybe individuals or companies. Clients could be the insured, a service provider, a third party in a claim. Or broker (maybe separate type of entity for these)
A client would have a role(s), the role would determine some features of that type of client eg. the data capture/validation. The Client could have a user account attached to it, this would allow that client to log in, they would be limited to be able to view only data associated to the client record. eg. Quotes where they were the insured, or Quotes where they were the broker.
Functions include create clients, amend clients, save chronological notes about clients, send emails 
Loading a list of users - allow FCA check, pool check. (reload clients, reconcile differences), interface with a external source of client data eg. Salesforce CRM may provide a master set of client data.

### Workflow
This module would control activities required to run insurance business. Activities could be created. They would normally be linked (indexed) to a quote, policy or claim or to a piece of incoming paper (or both a quote and a piece of paper). The creation of an activity could be triggered by the action of a user, or an automated task (maybe the completion of another activity). The activity would be scheduled to be actioned by an individual or a team between a set of dates. (process this after this date and before this date)
Functions include: list your activities to complete, view activity, action activity, create activity.

### Administration.
A key attribute of the system is the need for it to be configurable & flexible, the listed configuration would allow he system to work differently for different companies or products or schemes etc. Company Configuration (A user would belong to 1 or more company to allow data segregation), Product Configuration, Coverage Configuration, (eg. GIP,Life, DISP) scheme configuration (allow different rates), custom list configuration (dependent on company, active from to), field configuration (for a different company, scheme have different validation rules), User Admin (create users), Security Role (allows you to do something within a particular company), Client Role (eg.group risk policyholder, broker)

### User.
Access to the system should be controlled by Username(email) Password entry. Integration with AD. Users have roles allowing them to have access to different functionality and view different types of data(security), Users belong to companies and are attached to clients controlling the data that they can see (Data segregation) Administration function controls the creation of user accounts.

### Quotation.
flow of data capture screens depending on Product, further defined by Coverage and scheme. Ability attach a broker and client (insured), ability to load a set of members, Pass data to rating engine (Excel sheet?), generate referrals, terms adn condifitions and premium.
Would include functions to create, copy and search for quotes. List quotes (filter) save chronological notes about quote (look like text messages), send emails.
Part of quote creation is loading a list of member data from spreadsheet, reconcile on further loads of data. (see seperate function)
Quote would have status ( incomplete, complete, no quote, on risk) 

### Rating
take as input a set of data and return a rate and premium (set of) and a set of referrals (set of things to consider before moving forward.

### Member Upload and cleansing. (EB Only)
Ability to upload a spreadsheet of member data of multiple formats, module should identify header and from past experience map given columns to a set of standard columns to allow the data to be uploaded into system in a standard format. Ability to add default data if a column of data is not provided. Allow data to be mapped from one value to another (again learning from experience eg. Y-> Yes or M-> Male)

### Reporting
report on workflow and quotes completed. Ability to extract data into a SQLserver external database. Requirements will grow as further sections of the system are built.

### Documentation Creation
Produce xml to interface into a DPS (Document Production System) to create outgoing communications: letters, quotation documents, emails etc.

### Document Management solution
Build something intergrated?
or
interface to existing or way to store letters/documents (either documents produced or documents received) inside system.

## not required for day 1 - below:

### (future enhancement) Policy
Where the risk is stored, contains information to allow rating and manage changes to the risk over time. Functions include MTA (mid term adjustments), Back dated MTA - slotting an MTA into a timeline prior to an MTA which has already been processed. Renewals - Policies normally last for 1 year, at the end of this year a Renewal Quote should be produced specifying terms if they wish for cover to continue (RGE: Rate guarantee expiry after 2 years - different renewal process every 2 years) The Renewal itself should record a subsequent period of insurance. There should be control over whether the financial impacts of the change should be accounted for at that point or subsequently.

### (future enhancement) Billing, Collections and finance
Accounts, payments (via DC), receipts (individual, DD(create schedule, set up collect payments), credit control(payment matching), interface to Accounting software (payment requests: out, payments acknowledgements - in, Premium Receipts (bank statement) - in, Technical Recording GL (General Ledger).

### (future enhancement) Medical Underwriting (EB only)
Ability to identify member (specific type of client or another entity) that they need to be medically underwritten, record that documents need to be requested and received (eg. medical reports) about member, and once received a decision about the medical state of the member should be recorded and the impact this has on the cover they receive.

### (future enhancement) Claims
Record claims against policy, may be able to notify a claim without a policy(?)
Make single/multiple/reoccurring payments on a claim
Record a status of a claim: Notified, Pre-validation, open, accepted for payment, closed

### (future enhancement) Bordeaux Management (non EB)
A different bit of functionality solving a bit of a different problem.
See: https://github.com/timoxman/Insurance-Info/wiki/BdxMgmnt

### (optional future enhancement) Complaints
Ability to record a complaint which has been received by a client, maybe associated to a policy. Record progress of resolving the complaint and notify when dealing in future with client that a complaint was previously raised.
