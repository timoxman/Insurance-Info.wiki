Each of the modules should be independent of each other utilising some ideas from [Microservices](https://en.wikipedia.org/wiki/Microservices)

Client - CRM system for managing clients in the system, these maybe individuals or companies. Clients could be the insured, a service provider, a third party in a claim. Or broker(maybe separate type for these)
A client would have a role(s), the role would determine some features of that type of client eg. the data capture.
The Client could have a user account attached to it, this would allow that client to log in, they would be limited to be able to view only data associated to the client record. eg. Quotes where they were the insured, or Quotes where they were the broker.

Workflow - This module would control activities required to run insurance business. Activities could be created. They would normally be linked to a quote, policy or claim or to a piece of incoming paper (or both). The creation of an activty could be triggered by the action of a user, or an automated task (maybe the completion of another activity). The activty would be scheduled to be actioned by an individual or a team between a set of dates. (process this after this date and before this date)

Administration. - Company Configuration, Product Configuration, scheme configuration, custom list configuration, field configuration, User Admin, Security Role, User Role

Quotation - 
Woudl include functions to create, copy and search for quotes.


### Policy - Where the risk is stored, contains information to allow rating and manage the risk

### Claims - Store claims against policy