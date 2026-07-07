Test Plan
---------------------------------------------------------------------------------
Objective
Validate all feature in Parking Violation Portal to make sure ready to release

Scope
- Authentication
- Violations
- Rule Versions
- Invoices
- Transactions
- Audit
Not covered
- Security testing
- Performance testing

Approach
- API testing
- Functional testing
- Regression testing
- Authorization testing
-----------------------------------------------------------------------------------
Risk Management

Authentication	| Risk: Unauthorized access			| Priority: High
Violations 	| Risk: No data changes				| Priority: Medium 
Rule Versions	| Risk: History data changes			| Priority: Medium
Invoices	| Risk: Duplicate payment			| Priority: High
Transactions	| Risk: No data changes				| Priority: Low
Audit		| Risk: Missing audit event after actions	| Priority: Medium
-----------------------------------------------------------------------------------
Deliverables
- Postman Collection
- Bug report
- Test Plan
-----------------------------------------------------------------------------------
Test Summary

Total test cases: 29 test cases
Passed: 27 test cases
Failed: 2 test cases

Recommendation
Not ready for release

Reason
Needs to be fixed the issues immediately as it is related to members, which can cause members to pay for something they did not do or pay double
-----------------------------------------------------------------------------------
