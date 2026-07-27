# QA Portfolio – Parking Violation Portal

## Overview

End-to-end Quality Assurance project demonstrating manual testing, API testing, test planning, and defect reporting for a Parking Violation Management System.

The testing was performed based on the provided functional specification using Postman

--------------------------------------------------------------------------------------

## Repository Contents

Test Plan.md -> Testing objective, scope testing, risk management, deliverable, test summary and recommendation
Bug Report.md -> List of issues that occurs during testing
Potsman qa-assignment.postman_collection.json -> Postman collection contains API test scenarios
Postman qa-assignment.postman_environment.json -> Environment variables used by the Postman collection

--------------------------------------------------------------------------------------

## How to Run the Postman Collection

### Prerequisites

- Docker
- Postman

### Start the application

```bash
docker compose up
```

API Base URL

```
http://localhost:8090
```

### Import into Postman

Import the following files:

- Parking Violation qa-assignment.postman_collection.json
- Parking Violation qa-assignment.postman_environment.json

### Execute the tests

1. Select the imported environment.
2. Run the requests manually or use the Collection Runner.
3. Ensure the API server is running before executing the collection.

--------------------------------------------------------------------------------------

## Summary

- Functional API testing completed.
- Two issues identified.
- Release Recommendation: Not ready for release
