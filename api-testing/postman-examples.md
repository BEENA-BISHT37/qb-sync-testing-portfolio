# Postman API Testing Examples

These examples are learning/demo material. Use a sandbox company and your own authorized credentials. Never commit tokens, client secrets, refresh tokens, or real company identifiers.

## 1. Example environment variables

Create a Postman environment with:

| Variable | Example / value |
|---|---|
| `baseUrl` | `https://sandbox-quickbooks.api.intuit.com` |
| `realmId` | `{{YOUR_SANDBOX_REALM_ID}}` |
| `accessToken` | Set securely in local Postman; do not export |
| `minorVersion` | Your currently supported API minor version |

## 2. Example QBO customer query

**Method:** GET

**URL:**
```text
{{baseUrl}}/v3/company/{{realmId}}/query?query=SELECT%20*%20FROM%20Customer%20MAXRESULTS%2010&minorversion={{minorVersion}}
```

**Authorization:** Bearer Token — `{{accessToken}}`

**Example Postman tests:**
```javascript
pm.test("HTTP response is successful", function () {
    pm.expect(pm.response.code).to.be.oneOf([200]);
});

pm.test("Response is valid JSON", function () {
    pm.response.to.be.json;
});

pm.test("QueryResponse exists", function () {
    const body = pm.response.json();
    pm.expect(body).to.have.property("QueryResponse");
});
```

## 3. Example validation checklist

- Confirm HTTP status code.
- Confirm response content type and valid JSON.
- Confirm the expected top-level object exists.
- Validate entity identifiers and display names.
- Validate pagination / result count when applicable.
- Verify error payloads for invalid queries or missing authorization.
- Compare API data with the corresponding Salesforce record.
- Avoid logging authorization headers or sensitive response data in shared reports.

## 4. API testing cautions

- QBO API fields and query support depend on the entity and API version.
- Use official Intuit documentation to confirm supported query syntax and fields.
- Do not assume an empty result means the API failed; validate the query, company context, and returned `QueryResponse`.
- Keep all credentials in a local, unshared Postman environment.
