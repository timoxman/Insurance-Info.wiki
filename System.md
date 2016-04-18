#####CRUD
The application is a simple CRUD application, Clients, Quotes, Policies and Claims (all entities) can be created, viewed and amended and associated to each other to allow the insurer/MGA to manage the portfolio of risks.

#####U-update?
Actually by CRUD I mean CRD, as records will generally not be updated, instead when something changes a new record is created and the old record is left in place this allows you to see how something has changed over time. Each record will have effective dates to show when that record contains valid data and when an alternative row should be considered

#####D-delete?
Actually I mean CR, because rows will not be deleted they will still exist but just marked as Deleted or no longer in force.

#####Our users
The system should use a secure log on. Three groups of users will be added:
* Insurance company employees - make amendments
* Broker employees - to request policy changes to their clients policies/notify claims
* Policyholders - to request changes to their policies/notify claims

#####Reporting
Its key that information entered into the system can be got back out and reported on. This will occur in two main ways.. Firstly some simple live reports should be available directly from the system. And secondly the system should migrate its database to a separate store nightly to generate daily MI(management information) reports.

#####Configuration
The key to the system is configuration. One system is to be built which will be able to fulfill the requirements of several different Insurance companies. This is achieved by having a configurable system. An insurance company will choose what sort of policy they wish to sell. To do this they will choose a 'base product' then configure it to match their business. Once this is complete they will be able to sell policies against that product 