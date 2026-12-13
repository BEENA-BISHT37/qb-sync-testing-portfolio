# Salesforce ↔ QuickBooks Online Integration Testing Portfolio

**QA Portfolio | Functional Testing | Integration Testing | API Testing | Regression Testing**

This repository demonstrates my QA approach for a Salesforce CRM ↔ QuickBooks Online (QBO) integration. It contains sample test scenarios, a lightweight test strategy, API validation examples, and defect-report examples.

> **Portfolio disclaimer:** This is an independently prepared, sanitized demonstration portfolio. It does not contain HIC Global Solutions source code, customer information, credentials, production data, private screenshots, proprietary configuration, or actual client defects. Product and workflow names are used only to describe the type of integration-testing experience demonstrated. All sample records, IDs, payloads, and defects are fictional.

## About me

I am a Salesforce QA Engineer with hands-on experience testing bidirectional CRM-to-accounting synchronization. My testing focus includes data mapping, parent-child relationships, synchronization modes, API validation, access control, duplicate prevention, and troubleshooting integration failures.

**Core areas**
- Functional, integration, regression, smoke, negative, and end-to-end testing
- Salesforce and QuickBooks Online data consistency
- Salesforce Flows, validation rules, triggers, permission sets, and field-level access
- Postman-based REST API testing and JSON response validation
- Defect reproduction, evidence collection, and root-cause investigation
- Selenium WebDriver with Java and TestNG — currently learning

## Portfolio contents

| Folder / file | What it demonstrates |
|---|---|
| `test-strategy/test-strategy.md` | Scope, test approach, risks, entry/exit criteria |
| `test-cases/integration-test-cases.csv` | Sample executable-style test scenarios |
| `test-cases/test-data-and-coverage.md` | Test data approach and coverage matrix |
| `bug-reports/sample-bug-reports.md` | Clear defect reports with expected/actual results |
| `api-testing/postman-examples.md` | REST API request and response validation examples |
| `api-testing/sample-qbo-query.postman_collection.json` | Importable Postman collection using placeholders |
| `templates/test-execution-template.csv` | Reusable execution tracker |
| `templates/bug-report-template.md` | Reusable defect template |

## Example integration flow

```mermaid
flowchart LR
    A[Salesforce record] --> B[Mapping and validation]
    B --> C[Integration request]
    C --> D[QuickBooks Online]
    D --> E[Response and external ID]
    E --> F[Salesforce sync status]
    F --> G[QA verifies data and relationships]
```

## Sample test coverage

- Salesforce Account ↔ QBO Customer creation and update
- Invoice and Invoice Line Item synchronization
- Parent-child relationship integrity
- Standard and custom field mapping
- Real-time, manual, historical, and scheduled synchronization
- Duplicate prevention and re-sync behavior
- Multi-company routing
- Permission and field-level security
- API response, error, and retry validation
- Regression after configuration or package changes

## How I approach a test

1. Understand the requirement and identify source and destination objects.
2. Review field mappings, required fields, relationships, and user permissions.
3. Prepare positive, negative, boundary, and duplicate-data scenarios.
4. Execute the workflow and capture source/destination record details.
5. Validate field values, record relationships, IDs, status, and API response.
6. Investigate failures using available logs and reproducible evidence.
7. Log defects with steps, expected result, actual result, severity, and attachments.
8. Re-test fixes and run impacted regression scenarios.

## Tools and technologies

- Salesforce CRM
- QuickBooks Online (QBO)
- Postman
- REST API / JSON
- SOQL fundamentals
- ClickUp
- Selenium WebDriver, Java, TestNG (learning)

## Important

The examples in this repository are illustrative. They are not official product documentation, a certification of product behavior, or a claim that every listed scenario was executed in a production customer environment. Adapt the scenarios to the requirements and supported behavior of the system under test.

## Contact

**Beena Bisht**  
Salesforce QA Engineer  
Noida, India  
Email: beenabisht2003@gmail.com  
LinkedIn: https://www.linkedin.com/in/beena-bisht-ab74b225a
