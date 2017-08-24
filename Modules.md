The system is made up of several modules, each module controls the functions available to manipulate a particular entity, and the way that entity interacts with other entities within the system.

* Each module should have some independence in its design - allow them to be designed and built separately, 
  * This would limit the overhead of the design work up front and allow us to get on with the development of something.
  * Allow multiple streams of work. (some things need to be built in the correct order)
* Although independent they also will be closely linked to each other.
* For the initial delivery it is considered that not all of the modules need to be built, the detail of modules required are detailed in the above page.


### Client
CRM system for managing clients in the system, these clients maybe individuals or companies. Clients could be the insured, a service provider, a third party in a claim. Or broker(maybe separate type of entity for these)
A client would have a role(s), the role would determine some features of that type of client eg. the data capture/validation. The Client could have a user account attached to it, this would allow that client to log in, they would be limited to be able to view only data associated to the client record. eg. Quotes where they were the insured, or Quotes where they were the broker.
Functions include create clients, amend clients, save chronological notes about clients, send emails 
Loading a list of users - allow FCA check, pool check. (reload clients, reconcile differences)

### Workflow
This module would control activities required to run insurance business. Activities could be created. They would normally be linked to a quote, policy or claim or to a piece of incoming paper (or both). The creation of an activty could be triggered by the action of a user, or an automated task (maybe the completion of another activity). The activity would be scheduled to be actioned by an individual or a team between a set of dates. (process this after this date and before this date)
Functions include: list your activities to complete, view activity, action activity, create activity.

### Administration.
A key attribute of the system is the need for it to be configurable & flexible, the listed configuration would allow he system to work differently for different companies or products or schemes etc. Company Configuration (A user would belong to 1 or more company allow data segregation), Product Configuration, Coverage Configuration, (eg. GIP,Life, DISP) scheme configuration (allow different rates), custom list configuration (dependant on company, active from to), field configuration (for a different company, scheme have different validation rules), User Admin (create users), Security Role (allows you to do something within a particular company), Client Role (eg.group risk policyholder, broker)

### Quotation
flow of data capture screens depending on Product, further defined by Coverage and scheme. Ability attach a broker and client (insured), ability to load a set of members, Pass data to rating engine (Excel sheet?), generate referrals, terms and premium.
Would include functions to create, copy and search for quotes. List quotes (filter) save chronological notes about quote (look like text messgaes), send emails
Part of quote creation is loading a list of member data from spreadsheet, reconcile on further loads of data.
Quote would have status ( incomplete, complete, no quote, on risk) 

### Reporting
report on workflow and quotes completed

###Documentation
produce xml to create letters

### Document Management solution
Build something intergrated?
or
interface to existing or way to store letters inside system

## not required - below:

### (future enhancement) Policy
Where the risk is stored, contains information to allow rating and manage the risk

### (future enhancement) Billing and finance
Accounts, payments (via DC), receipts (individual, DD(create schedule, set up collect payments), credit control(payment matching), interface to Accounting software.

### (future enhancement) Claims
Record claims against policy, may not require policy(?)