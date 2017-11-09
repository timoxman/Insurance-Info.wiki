****New****
* GLA - rated by benefit (benefit * rate = premium), u/w by benefit (FCL is expressed as a limit of benefit)
* GIP - Now (rate by Benefit)
  * Quotation: rated by Benefit now, when we present to a broker, we convert to a rate by Salary
  * In Phoenix: Costed by Salary (salary * rate = premium)
  * U/W by Salary (this detrimentally impacts low earners and puts them disproportionately above FCL)
* In the future Rated by Salary
  * GIP - Future (rate by salary)
  * Costed by Salary
  * U/w by Benefit





General Things to think about.
* Quote and buy, or buy only
* multi section/Item/Insured Object
* Store data GDPR compliant
* dates to store against transaction
  * Transaction date - when the date change made
  * Effective date - date when the change was effective (used in claim validation)
  * Billing Date - date at which you calculate amount of premium due. (used to calculate amount of premium due)
  * Costing Date - date at which premium due becomes due. (used to calculate accounts records)


Templated sections/products (should be versioned)
* Motor
* Fleet
* Combined commercial
* Travel
* Household

#### Quote (QT)
* Ability to generate new quote, 
  * validation (customer not reached maximum cover), 
  * rating / interface to spreadsheet.
  * store data entry: quote status, generate quote number
* search for quote
* copy quote
* Ability to Interface to thunderhead to generate documentation.


#### New business (NB)
* Enter customer data - client, policy and billing data (validation of bank account information (bank Val?))
  * Receive data from other sources eg. aggregators
* IPT calculations at section/transactional level

* Ability to add subjectivities (things that need to be fulfilled in order for policy to go on risk) to policy - from a list select subjectivities to be added or a piece of free text to be added. Add workflow to subjectivities so you can report to see what subjectivities are outstanding and need to be chased.
* Ability  to save half finished quote.. for completion later, produce MI, chase leads

#### Mid Term adjustments
* out of step MTAs
* MTA's can rate on rates at NB or on rates effective at effective date of MTA
* Ability to amend customers address, name, sex. No rate change
* Ability to Add addition cover - dealt with by new business process
* Ability to change rating factors - rating to be applied, new pro-rata rate generated.
* Ability to change cover type (level term, increasing) - rate changes applied

#### Cancellations
* Ability to set policy status to canceled, store reason code.
* Ability to process commission clawbacks

#### Renewals

**Renewal invite**
Occurs every other year
Same rate,new premium

**Renewal quote**
Rate guarantee Expiry after 2 years
New quote is created to generate new rate and new premium.



#### Lapse

#### Reinstatement
* Functionality to cope with cancelation in error and reinstatements