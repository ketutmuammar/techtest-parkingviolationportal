Test cases scenario



AUTHENTICATION

|ID|Scenario|Test Data|Result|
|-|-|-|-|
|AUTH-01|Officer success login|Email: officer1@portal.test<br />Password: password|Officer success login and will redirect to Violation and Rule versions page|
|AUTH-02|Officer success logout|Click logout button|Officer success logout and will redirect to login page|
|AUTH-03|Officer failed to login|Email: officer10@portal.test<br />Password: password1|Error alert will appear and Officer remains on the login page|
|AUTH-04|Officer leaves all the fields blank|Email: <br />Password:|Alert will displayed indicating that fields are required and Officer remains on the login page|
|AUTH-05|Officer leave Email field blank and fill Password field|Email: <br />Password: password|Alert will displayed indicating that Email field is required and Officer remains on the login page|
|AUTH-06|Officer leave Password field blank and fill Email field|Email: officer1@portal.test<br />Password:|Alert will displayed indicating that Password field is required and Officer remains on the login page|
|AUTH-07|Member success login|Email: member1@portal.test<br />Password: password|Member success login and will redirect to Invoices and Transaction History page|
|AUTH-08|Member success logout|Click logout button|Member success logout and will redirect to login page|
|AUTH-09|Member failed to login|Email: member10@portal.test<br />Password: password1|Error alert will appear and Member remains on the login page|
|AUTH-10|Member leaves all the fields blank|Email: <br />Password:|Alert will displayed indicating that fields are required and Member remains on the login page|
|AUTH-11|Member leave Email field blank and fill Password field|Email: <br />Password: password|Alert will displayed indicating that Email field is required and Member remains on the login page|
|AUTH-12|Member leave Password field blank and fill Email field|Email: member1@portal.test<br />Password:|Alert will displayed indicating that Password field is required and Member remains on the login page|



VIOLATIONS

|ID|Scenario|Test Data|Result|
|-|-|-|-|
|VIO-01|Officer Record violation|Plate number: B 1234 ABC - member1@portal.test<br />Violation type: expired\_meter<br />Location: Jl. Sudirman No. 1<br />Occurred at: 07/07/2026 00:06|Record violation will be recorded and success alert will appear|
|VIO-02|Officer Record violation without filling Location|Plate number: B 1234 ABC - member1@portal.test<br />Violation type: expired\_meter<br />Location: <br />Occurred at: 07/07/2026 00:06|Record violation will be recorded and success alert will appear|
|VIO-03|Officer Record violation without filling Occurred at|Plate number: B 1234 ABC - member1@portal.test<br />Violation type: expired\_meter<br />Location: Jl. Sudirman No. 1<br />Occurred at: dd/mm/yyyy --:--|Record violation will not recorded and error alert will appear|
|VIO-04|Officer Record violation with past date|Plate number: B 1234 ABC - member1@portal.test<br />Violation type: expired\_meter<br />Location: Jl. Sudirman No. 1<br />Occurred at: 07/07/2000 00:06|Record violation will not recorded and error alert will appear|



RULE VERSIONS

|ID|Scenario|Test Data|Result|
|-|-|-|-|
|RV-01|Officer filled all the fields and publish|Base amount (IDR)<br />Expired Meter: 50000<br />No Parking Zone: 150000<br />Blocking Hydrant: 250000<br />Disabled Spot: 500000<br /><br />Time Multiplier<br />Day (06:00 - 22:00): 1<br />Night (22:00 - 06:00) 1,5<br /><br />Repeat Multiplier<br />No prior violations: 1<br />1 prior unpaid: 1,5<br />2+ prior unpaid: 2<br /><br />Effective from<br />07/07/2026 00:26|Rule version will be recorded and success alert will appear|
|RV-02|Officer filled all the fields with 0 and filled Effective from with valid date|Base amount (IDR)<br />Expired Meter: 0<br />No Parking Zone: 0<br />Blocking Hydrant: 0<br />Disabled Spot: 0<br /><br />Time Multiplier<br />Day (06:00 - 22:00): 0<br />Night (22:00 - 06:00) 0<br /><br />Repeat Multiplier<br />No prior violations: 0<br />1 prior unpaid: 0<br />2+ prior unpaid: 0<br /><br />Effective from<br />07/07/2026 00:26|Rule version will be recorded and success alert will appear|
|RV-03|Officer filled all the fields but empty Effective from with valid date|Base amount (IDR)<br />Expired Meter: 50000<br />No Parking Zone: 150000<br />Blocking Hydrant: 250000<br />Disabled Spot: 500000<br /><br />Time Multiplier<br />Day (06:00 - 22:00): 1<br />Night (22:00 - 06:00) 1,5<br /><br />Repeat Multiplier<br />No prior violations: 1<br />1 prior unpaid: 1,5<br />2+ prior unpaid: 2<br /><br />Effective from<br />mm/dd/yyyy --:--|Rule version will not recorded and error alert will appear|
|RV-04|Officer filled all the fields but filled Effective from with past date|Base amount (IDR)<br />Expired Meter: 50000<br />No Parking Zone: 150000<br />Blocking Hydrant: 250000<br />Disabled Spot: 500000<br /><br />Time Multiplier<br />Day (06:00 - 22:00): 1<br />Night (22:00 - 06:00) 1,5<br /><br />Repeat Multiplier<br />No prior violations: 1<br />1 prior unpaid: 1,5<br />2+ prior unpaid: 2<br /><br />Effective from<br />07/07/2000 00:26|Rule version will not recorded and error alert will appear|



INVOICES

|ID|Scenario|Test Data|Result|
|-|-|-|-|
|Invo-01|Member pay the invoice|Click Pay button|Success alert will appear, button Pay and Simulate Fail will disappear|
|Invo-02|Member simulate fail|Click Simulate fail button|Failed alert will appear, button Pay and Simulate Fail will remain on the invoice|



