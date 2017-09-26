####Interfaces
* Ability to Interface to SAP general ledger (GL)
  * output file - chart of accounts, particular codes required for each transaction type
* ability to record payments to be sent out (paid by DC) - file out
* ability to confirm payments have been paid - file in
* ability to record receipts in.. (bank statement)

####DD and BACS collections
* Ability to create file of required dd payments.
* Ability to process file of dd payments (scheduled task, interface to dd collection software) 
  * Variety of providers of software to do this e.g... Albany BACS..
* BACS fails/amdendments
  * Ability to handle BACS rejections (ARRADs file), auto re submissions, letter generation, auto policy cancellation. (Non payment actions)
  * Ability to process dd amendments (ADDACs file) eg. Account switches.

####Card payments
* Ability to interface to Datacash or similar(credit card payment provider, deals with tokenisation of credit card payments, means we don't have to store cc numbers)

####Commission payments
* Ability to calculate commission payments
* Ability to create commission statements (in Excel?)
* Ability to pay commission via direct credits.

####Disbursement processing (premium refunds) 
* Data entry of disbursement required
* 2 level authorisation of payment
* Direct credit process to pay customer

####CREDIT CONTROL
money in, receipt for money in is recorded - automated from load of bank statement.
 , premium required = matching...=> credit control