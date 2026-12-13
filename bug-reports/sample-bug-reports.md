# Sample Defect Reports

> These are fictional examples to demonstrate defect-writing style. They are not claims about actual product defects.

## BUG-DEMO-001 — Repeated sync creates a duplicate customer

**Module:** Customer Synchronization  
**Severity:** High (illustrative)  
**Priority:** High (illustrative)  
**Environment:** Salesforce sandbox + QBO sandbox

### Preconditions
- A demo Salesforce Account is connected to a QBO Customer.
- Initial synchronization completed successfully.

### Steps to reproduce
1. Open `PORTFOLIO_Customer_001` in Salesforce.
2. Trigger synchronization again without changing the record's identity.
3. Search QBO for the customer using the unique demo name.
4. Compare destination record count and identifiers.

### Expected result
The existing linked QBO Customer is updated or recognized. A second customer is not created.

### Actual result
In this fictional example, a second QBO Customer is created.

### Evidence to attach
- Sanitized Salesforce record details
- Sanitized QBO search result
- Sync request / response correlation reference
- Relevant log excerpt with credentials and personal data removed

### Retest
Not executed — sample template only.

---

## BUG-DEMO-002 — Invoice line item is linked to the wrong parent

**Module:** Invoice / Invoice Line Item Synchronization  
**Severity:** High (illustrative)  
**Priority:** High (illustrative)  
**Environment:** Salesforce sandbox + QBO sandbox

### Preconditions
- Two demo invoices and their line items exist.
- Product and customer references are valid.

### Steps to reproduce
1. Create `PORTFOLIO_Invoice_001` with two line items.
2. Create `PORTFOLIO_Invoice_002` with one line item.
3. Sync both invoices.
4. Open each destination invoice and inspect its line items.

### Expected result
Each line item is associated with its own parent invoice, and quantities and amounts match the source.

### Actual result
In this fictional example, one line item appears under the other invoice.

### Evidence to attach
- Source invoice and line-item references
- Destination invoice and line-item references
- Sanitized API response
- Sync logs / correlation ID

### Retest
Not executed — sample template only.
