Bug Parking Violation
-----------------------------------------------------------------------------------
Title
Repeat multiplier counts paid violations

Environment
Parking Violation Portal

Preconditions
Officer already login
Member already paid all invoices for plate B 1234 ABC
Status for all invoices are Paid

Steps
1. Office login to Parking Violation Portal
2. Make sure all invoices for plate B 1234 ABC are paid
3. Submit new violation using plate B 1234 ABC

Expected Result
Repeat Multiplier = 1.0
Final Amount = 
Base Amount × Time Multiplier × 1.0
Because there's no unpaid violation

Actual Result
Repeat Multiplier = 2.0
Final amount = Base Amount x Time Multiplier x Repeat Multiplier
Even though all previous invoices have been paid

Reference
SPEC.md
repeat_multiplier (prior unpaid violations on the same plate in the last 90 days)

Priority
Medium because it concerns business logic

-----------------------------------------------------------------------------------
Title
Duplicate payment is accepted

Environment
Parking Violation Portal

Preconditions
Member already login
Member already paid on invoice
Status for the paid invoice is paid

Steps
1. Member login to Parking Violation Portal
2. Member pay one of the invoice by click Pay button
3. Write down the invoice id
4. Go to Postman and go to request pay invoice success (duplicate)
5. Change the url to invoice id that previously paid that send the request

Expected Result
There will be conflict on the Test Result with status code 409

Actual Result
Test Result give failed result because status code 200 not 409

Reference
SPEC.md
If the invoice is already `paid`, return 409 Conflict

Priority
Hight because it concern payment that can make member pay double