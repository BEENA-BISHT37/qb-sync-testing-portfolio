# Test Data and Coverage Notes

## Safe sample data

Use fictional values only in a public portfolio or demo environment.

| Entity | Example |
|---|---|
| Salesforce Account | `PORTFOLIO_Customer_001` |
| QBO Customer | `PORTFOLIO_Customer_001` |
| Salesforce Contact | `PORTFOLIO_Contact_001` |
| Salesforce Invoice | `PORTFOLIO_Invoice_001` |
| Invoice Line Item | `PORTFOLIO_Line_001` |
| Product / Item | `PORTFOLIO_Service_001` |
| External reference | `DEMO-EXT-001` |

Never publish real customer names, email addresses, company IDs, realm IDs, access tokens, refresh tokens, internal record IDs, or screenshots containing confidential information.

## Coverage matrix

| Area | Positive | Negative | Boundary / edge |
|---|---:|---:|---:|
| Customer sync | Create / update | Missing required name | Long name / special characters |
| Contact sync | Create / update | Invalid parent reference | Optional fields blank |
| Invoice sync | Valid invoice | Missing customer / item | Zero and decimal amounts |
| Field mapping | Correct mapped values | Wrong or unavailable field | Null / empty / long text |
| Parent-child | Correct line-to-invoice link | Missing parent | Multiple line items |
| Duplicate prevention | Repeated sync | Conflicting identifiers | Re-sync after permitted ID changes |
| Multi-company | Correct destination | Wrong / unavailable company | Multiple connected companies |
| Permissions | Authorized user action | Read-only user attempts edit | Field-level access differences |
| API | Valid request | Invalid query / authorization | Empty result / pagination |

## Test execution notes

- Use a unique prefix such as `PORTFOLIO_` for all records.
- Keep a record of the source record, destination record, sync direction, and test result.
- Do not assume a feature is supported in both directions; verify the documented product behavior first.
- Record expected behavior from an approved requirement, not from assumptions.
