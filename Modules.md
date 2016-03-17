Each of the modules should be independent of each other utilising some ideas from [Microservices](https://en.wikipedia.org/wiki/Microservices)

Client - CRM system for managing clients in the system, these maybe individuals or companies. Clients could be the insured, a service provider, a third party in a claim. Or broker(maybe separate type for these)
A client would have a role(s), the role would determine some features of that type of client eg. the data capture.
The Client could have a user account attached to it, this would allow that client to log in, they would be limited to be able to view only data associated to the client record. eg. Quotes where they were the insured, or Quotes where they were the broker.
Functions include create clients, amend clients, save chronological notes about clients, send emails 

Workflow - This module would control activities required to run insurance business. Activities could be created. They would normally be linked to a quote, policy or claim or to a piece of incoming paper (or both). The creation of an activty could be triggered by the action of a user, or an automated task (maybe the completion of another activity). The activty would be scheduled to be actioned by an individual or a team between a set of dates. (process this after this date and before this date)

Administration. - a key attribute of the system is the need for it to be flexible, the listed configuration would allow he system to work differently for different companies or products or schemes etc. Company Configuration (A user would belong to 1 or more company allow data segregation), Product Configuration, Coverage Configuration, (eg. GIP,Life, DISP) scheme configuration (allow different rates), custom list configuration, field configuration (for a different company, scheme have different validation rules), User Admin (create users), Security Role, Client Role

Quotation - flow of data capture screens depending on Product, further defined by Coverage and scheme. Ability attach a broker and client (insured), ability to load a set of members, Pass data to rating engine (Excel sheet), generate referals, terms and premium.
Would include functions to create, copy and search for quotes. save chronological notes about quote, send emails 

Reporting - report on workflow and quotes completed

Documentation- produce xml to create letters

Document Management solution - interface to existing or way to store letters inside system

not requried - below

Policy - Where the risk is stored, contains information to allow rating and manage the risk

Billing and finance

Claims - Store claims against policy