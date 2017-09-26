We have a specific current opportunity to build a system for a particular type of insurance company selling 'Employee Benefits', an initial delivery would be a solution to fulfill part of the requirements of the insurance company with the opportunity to expand in the future. The details of this opportunity are provided below:

### An Insurance company pays for death in service benefits.
If you work for a larger company eg. Microsoft, as well as getting paid a salary for your work you'll get other employee benefits, things like life insurance. This might be described on your contract that if while employed by Microsoft and you die, you will get a death in service benefit of say 4 times your salary. This money would be paid to your estate on your death. Microsoft doesn't pay this death in service benefit themselves, instead they will take out a 'group life' employee benefits insurance policy with an insurance company to cover the liability in case anyone dies.
### Chain of parties pass information: Company > Broker > Insurance company
Microsoft will go to an insurance broker with a description and details of their organisation including a list of employees or members which they wish to be covered by the policy or scheme. The member data list will include such things as each members salary, date of birth, job role and location.
The broker will distribute the information to 'the market'. This is a list of insurers who would be able to determine the risk from the information provided and provide a quote or quotes back to the broker. Each Insurance company will consider the information provided, may ask for further details, from this they will consider the risk, they may decide to 'no quote' because they do not have the appetite for that sort of organisation or they may decide to provide a quote. The quote would include many details including the premium the insurance company would want to collect as well as the terms and conditions of the policy (a draft contract).
### The Opportunity - build a system
* This opportunity is about building a piece of software to help an insurance company produce these group life quotes for brokers. The system would be web based but be run from the desktop computers of employees of the insurance company while at work.
* The system would have to deal with an element of workflow to manage the requests for quotes coming in from brokers. Each quote would have a deadline of when it was to be produced and would require input from several members of staff to generate, check and authorise the quote before its returned. These processes should be managed by an integrated workflow. * The system would need to store information about the company wanting the quote (client record) and details of the cover they required (the quotation). On collecting information pre-set calculations (dependent on the type insurance cover required) would be performed to calculate the premium due and any terms and conditions imposed. (Eg. For all members over this salary, they would require a medical before being covered to their full specified amount)
* On generation of the quote the system should interface to a document production system(dps) (via the generation of XML) to produce a quote documentation pack which is returned to the broker detailing all these conditions.
* The system should integrate with a document management solution (dms) via API's this would store incoming emails from brokers and responses passed back to them. (better to store in system?)

### The future.
Just dream for a minute...
* The system could be expanded in the future, if a broker accepts a quote, the quote is turned into a policy, it needs to be administered, accounts created, premium collected, changes to the member list administered. Claims have to be recorded and paid if required. The system could be expanded to handle these additional business processes.
* The system could be expanded so that brokers and the insured companies could also log on to the system, they would be able to view elements of the system and perform some self service, producing quotes for themselves, uploading member data.
* The system could also be expanded in the future to deal with products outside the EB domain, eg commercial insurance, motor trade etc..

### The products
The current requirements the system must support the following Products/Coverages/cover options
* GLA - Life, pays a benefit which is a multiple of salary on death
* GLA Flex  - pays additional multiple on death (add on to GLA)
* DISP - pays a pension to dependents (wife, children) on death (paid for by an annuity, purchased with a multiple of salary)   
* GIP - pays a % of salary if off sick for a period of time.
* GIP Flex
* GIP Capital options - option on GIP to pay a lump sum after a period of being off sick
* GIP Fixed Term -  pays a % of salary if off sick for a limited period of time.

### The companies

The EB market in the UK is quite limited, there are only about 13 providers of EB products. The providers are:
* Canada Life
* Met Life
* Aviva
* L&G
* Unium
* Zurich
* Generali - https://www.generali.co.uk/What-we-do/Employee-Benefits.html
* RAM - http://www.ram-ltd.co.uk/current-activities/intermediary-based/our-products.html
* Optimal - http://www.optimalprotection.co.uk/
* Lutine - http://www.lutine.co.uk/

### Future of employee Benefits

An article written [here](https://github.com/timoxman/Insurance-Info/wiki/johnRichie)