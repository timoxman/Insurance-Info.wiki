A bunch of system principles

### CRUD
The application to be built is a simple CRUD application, Clients, Quotes, Policies and Claims (all entities) can be created, viewed and amended and associated to each other to allow the insurer/MGA to manage the portfolio of risks they insure.

#### U-update?
Actually by CRUD I mean CRD, as records will generally not be updated, instead when something changes a new record is created and the old record is left in place this allows you to see how an entity has changed over time (Historical versions). Each record describing the entity will have effective dates to show during what period of time that record contains valid data for and when an alternative row should be considered.

This is important for things like claims validation. We need to see the policy records that were in force at the time the claim occurred to see if cover was in place at that time. We may be notified of the claim much later - so the system needs to 'remember' what was covered in the past.

#### D-delete?
Actually I mean CR, because rows of data will not be deleted they will still exist but just marked as Deleted or no longer in force. When some records are deleted they should be able to be restored. (un-deleting the entity)

Need to have lots of audibility of what's going on, who's doing what. Again to know what was valid in the past we need to retain all of the information in the system. We may report on this in the future to analysis trends in the data.

### Our users
The system should use a secure log on. Three groups of users will be added:
* Insurance company employees - make amendments
* Broker employees - to request policy changes to their clients policies/notify claims
* Policyholders - to request changes to their policies/notify claims

Think of this as a triangle of users all looking at the same information in a slightly different way, depending on the type of user they will be able to see different data and be able to perform different actions on that data.

Data should be able to be logically segregated, so that people can't view data not relevant to them. For example broker1 may have 5 policies and broker2 have 3 polices. When broker 1 logs into the system they should only be able to see there 5 policies. Imagine Broker1 and Broker2 are owned by Broker3. A user from broker3 should be able to log on and see all 8 polices.

### Reporting
It's key that information entered into the system can be got back out and reported on. This will occur in two main ways.. * Firstly some simple live reports should be available directly from the system. Reports generated directly from the system maybe tabular (and able to be downloaded into Excel) or graphical. 
* Secondly the system should migrate (ETL process) its database to a separate store nightly to generate daily/monthly MI(management information) reports.

### Configuration & Flexibility.
The key to the system is configuration. One solution/system is to be built which will be able to fulfill the requirements of several different Insurance companies, to achieve this it must be flexible. Flexible, to allow it to cope with several different types of insurance cover and to allow the same system to be sold to several different insurance companies who are all going to have differing requirements. The only difference between the two systems that are sold would be the configuration between the two implementations.

This should be achieved by having a configurable system. Rules stored in the database would control how the system performs and the features that are available. An administration section of the application would be built to control the entry of these rules onto these tables. A very limited number of users would have access to this configuration functionality.
* Product configuration: An insurance company will choose what sort of policy they wish to sell. To do this they will choose a 'base product' then configure it to match their business. Once this is complete they will be able to sell policies against that product. Over time the insurance company may wish to change the sort of products they want to sell, to amend the product (data capture, rates/calculations etc) they do not want come back to the developers all the time and instead need to be able to change the 'configuration' of the system themselves. The product configuration (the updating of these tables would be controlled by a 'Product Builder'
* User configuration : Function to control the users, who has access to the system and the functions they could perform within the system. 
* Workflow Configuration - Processes in the system would trigger the creation of pieces of work which could be handed round many people before they are complete over many stages. Configuration would control what sorts of pieces of work could be created, depending on the type of work created the 'path' round members of the organisation would be defined within the configuration.

The amount of flexibility and configurability built in to the system has to be balanced with the complexity and cost to built such a flexible system. To build a highly configurable system would cost millions, would contain functionality that would never be used, increase the costs of each implementation (as each config setting would have to be set as part of the implementation phase), and not utilise the development techniques available which allow us to code great fitting bespoke functionality for each implementation as we proceed.

**A balance has to be found.**