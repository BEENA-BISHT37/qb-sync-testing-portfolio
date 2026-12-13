# Test Strategy: Salesforce ↔ QuickBooks Online Integration

## 1. Objective

Verify that business records and related data are transferred accurately and reliably between Salesforce and QuickBooks Online, in both directions where supported.

## 2. Scope

### In scope
- Customer / Account synchronization
- Contact synchronization
- Invoice and Invoice Line Item synchronization
- Item / Product references
- Field mapping and required-field validation
- Parent-child relationships
- Manual, real-time, historical, and scheduled sync
- External ID and duplicate-prevention behavior
- Multi-company routing (where enabled)
- Permission sets and field-level security
- API request/response validation
- Error handling, retry, and regression testing

### Out of scope
- Financial or accounting advice
- Validation of QBO calculations beyond documented integration requirements
- Load, penetration, and security testing unless separately planned
- Testing unsupported QBO API operations

## 3. Test types

| Test type | Purpose |
|---|---|
| Functional | Confirm each feature behaves as specified |
| Integration | Verify data transfer between Salesforce and QBO |
| Regression | Ensure existing behavior remains stable after changes |
| Negative | Verify invalid or incomplete data is handled safely |
| Boundary | Check limits, lengths, precision, and empty values |
| API | Validate endpoint, parameters, status, headers, and JSON |
| Security / access | Verify users can access only permitted functions and fields |
| End-to-end | Validate the complete business workflow across systems |

## 4. Test approach

1. Review requirements, supported objects, mapping configuration, and known limitations.
2. Identify source and destination fields, required values, transformations, and relationships.
3. Prepare controlled test records with unique names and traceable test IDs.
4. Execute sync from Salesforce to QBO and QBO to Salesforce where supported.
5. Compare source and destination values field by field.
6. Verify external identifiers, internal references, parent-child links, and sync status.
7. Inspect API responses and available application logs for failures.
8. Record evidence and report reproducible defects.
9. Re-test fixes and execute impacted regression tests.

## 5. Key risks and checks

| Risk | QA check |
|---|---|
| Duplicate records | Repeat sync and re-sync after permitted ID/state changes; verify matching behavior |
| Incorrect mapping | Compare every configured source/destination field |
| Broken relationship | Confirm child record references the correct parent |
| Wrong company | Verify destination company / realm for each transaction |
| Missing required field | Test blank, null, and invalid required values |
| Permission failure | Execute with admin, business, and read-only roles |
| API throttling or transient failure | Verify documented retry and final status behavior |
| Custom field mismatch | Check type, availability, mapping, and re-sync requirements |
| Precision / formatting | Validate dates, decimals, currency, and text formatting |

## 6. Entry criteria

- Test environment is available.
- Test users and required permissions are configured.
- Salesforce and QBO test companies are connected.
- Requirements and supported sync direction are understood.
- Mapping configuration is available.
- Test data can be created without affecting real customer data.

## 7. Exit criteria

- Planned critical and high-priority scenarios are executed.
- No unresolved release-blocking defects remain, or risks are formally accepted.
- Failed tests have linked defect records.
- Fixes have been re-tested.
- Regression results and evidence are recorded.
- Known limitations are documented.

## 8. Evidence checklist

- Salesforce record name and test identifier
- QBO destination record name and test identifier
- Relevant field values before and after sync
- Sync status / timestamp
- Sanitized API request and response, if relevant
- Screenshot or log excerpt with secrets and personal data removed
- Defect ID and retest result
