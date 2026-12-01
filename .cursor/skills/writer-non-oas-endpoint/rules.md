# Non-OAS API Endpoint Page — Rules for Cursor Agent

These rules define the exact structure and formatting for every Non-OAS API Endpoint documentation page. Apply them in full whenever a new Non OAS endpoint page is created from a JIRA requirement.

---

## Frontmatter

- Always include an `updatedAt` field in ISO 8601 format.

```yaml
---
updatedAt: {{YYYY-MM-DDTHH:MM:SS.000Z}}
---
```

---

## Page Title

- Write the title in natural, action-oriented language. Example: `Check the Mandate Status`, `Create a Payment Link`, `Verify Transaction Status`
- Do NOT include the word "API" in the title
- **Page slug** (URL path): derived from the title by keeping only the main keywords, lowercased, joined by hyphens. Remove articles (a, an, the), prepositions (of, for, in), conjunctions (and, or). Example: "Check the Mandate Status" → `check-mandate-status`; "Create a Payment Link" → `create-payment-link`; "Get Transaction Details by Merchant ID" → `get-transaction-details-by-id`
- Slug must NOT contain underscores

---

## Subtitle

- Appears immediately after the ReadMe title, as a regular paragraph — no heading
- Must describe the endpoint's purpose and value, mentioning the payment methods and use cases relevant to the endpoint
- Optimize for SEO: include relevant technical keywords (feature names, payment methods, action verbs)
- Keep it to 1–2 sentences

---

## Page Overview

- No heading before this section
- Begin with a sentence: "Use this endpoint to [action] [feature/object]." — be specific
- If the endpoint supports multiple payment methods or use cases, follow the sentence with a bulleted list:

```
Use this endpoint to check the mandate status of the following payment methods:

* Cards
* NetBanking
* UPI
```

- Do NOT add more context unless explicitly mentioned in the requirements

---

## Method and Endpoint Cards

- Place the `<Cards>` component immediately after the overview section — no heading
- Do NOT include emojis inside the cards
- Use exactly two cards:

```mdx
<Cards>
  <Card title="Method">
    POST
  </Card>

  <Card title="Endpoint">
    /merchant/postservice.php
  </Card>
</Cards>
```

- `Method` card: HTTP method in uppercase (GET, POST, PUT, PATCH, DELETE) as specified in the requirements
- `Endpoint` card: the path only (e.g., `/merchant/postservice.php`), not the full URL

---

## Horizontal Dividers

- Add `***` immediately after the `<Cards>` component
- Add `***` after the Environment table
- Add `***` after the Sample Request `<Tabs>` component
- Add `***` after the Sample Response `<Tabs>` component

---

## Environment Section

- Use heading 2: `## Environment`
- Immediately follow with a two-column table with a header row middle-aligned
- Both columns are left-aligned (`:---`)
- Row 1: `Test Environment` | URL in backtick format
- Row 2: `Production Environment` | URL in backtick format
- URLs must be wrapped in backticks (`` `url` ``) — do NOT make them hyperlinks

```markdown
## Environment

| **Environment**        | **URL**                                                      |
| :--------------------- | :----------------------------------------------------------- |
| Test Environment       | `https://test.payu.in/merchant/postservice.php?form=2`       |
| Production Environment | `https://info.payu.in/merchant/postservice.php?form=2`       |
```

---

## Sample Request Section

- Heading: `## Sample Request`
- Immediately follow with a `<Tabs>` component containing exactly **two tabs**:
  - Tab 1: `Request Payload`
  - Tab 2: `Parameters and Description`

---

### Tab 1: Request Payload

- Tab title must be exactly: `Request Payload`
- Include code samples in this exact order: cURL, Java, Python, PHP, JavaScript, C#, Ruby
- Use these language identifiers in the code fences: `curl`, `java`, `python`, `php`, `javascript`, `csharp`, `ruby`
- Each code sample must be production-ready, correctly indented, and use realistic dummy/placeholder values — never real credentials
- For form-encoded requests (PayU's `postservice.php` endpoints): use `--form` flags in cURL
- For JSON body requests: use `--data-raw` with `Content-Type: application/json` header in cURL
- **Single payment method / single request shape:** provide one full set of code samples (cURL through Ruby) in the order above
- **Multiple payment methods with different request bodies:** provide a complete, separate set of all 7 code samples for each payment method. Title each code block with the payment method name, e.g.:

```
```curl Cards
...
```
```java Cards
...
```
...continue through Ruby for Cards...

```curl NetBanking
...
```
```java NetBanking
...
```
...continue through Ruby for NetBanking...
```

- Code block titles follow the format: `LanguageId PaymentMethodName` (e.g., `curl Cards`, `java NetBanking`, `python UPI`)

---

### Tab 2: Parameters and Description

- Tab title must be exactly: `Parameters and Description`

**`<RequiredStar>` custom component — mandatory usage:**

The `<RequiredStar>` component is a custom Mintlify component that renders a visual indicator for mandatory parameters. It MUST be used for every mandatory request parameter — do not substitute it with an asterisk (`*`), bold text, or any other marker.

- Format: `<RequiredStar param="parameterName" />`
- Replaces the plain parameter name in column 1 of the parameter table
- Used ONLY in request parameter tables (never in response parameter tables)
- The Callout at the top of Tab 2 explains its meaning to readers — always include it

**Always start with this Callout:**

```mdx
<Callout icon="fad fa-table" theme="success">
  ### **Mandatory Parameters**

  Parameters marked with <RequiredStar /> are mandatory.
</Callout>
```

**Main parameters table rules:**

- Two columns: `**Parameter**` and `**Description**`
- Both columns left-aligned (`:---`)
- Mandatory parameters: use `<RequiredStar param="paramName" />` in column 1
- Optional parameters: use `` `paramName` `` (backtick inline code) in column 1
- Data type appears at the start of the description in backtick code format
- Supported data types: `varchar`, `string`, `integer`, `float`, `boolean`, `date`, `JSON`, `array`, `array of string`, `array of integer`, `array of objects`
- End each description with a period

**Hash parameter — special rule:**

The hash parameter description must always include the hash formula. Example:

```markdown
| <RequiredStar param="hash" /> | `varchar` SHA-512 hash string generated by encrypting request parameters to prevent tampering. Calculated using: `hash = sha512(key|command|var1|SALT)` |
```

**Parameters with enumerated values (possible values):**

Use the ReadMe CMS's bulleted style inside the table cell to list values. When values differ by payment method, label each group:

```markdown
| <RequiredStar param="command" /> | `varchar` The API command. Possible values: 
- **For Cards:** `check_mandate_status`
- **For NetBanking:** `NB_mandate_status`
- **For UPI:** `upi_mandate_status` |
```

**Object parameters (1 level deep):**

In the main table, describe the object as `JSON` type with an anchor link to the sub-section:

```markdown
| `var1` | `JSON` The variable payload. Parameter descriptions are explained in the [`var1` Object Parameters](https://docs.payu.in/reference/{page-slug}#var1-object-parameters) section. |
```

Immediately after the main table, add a `### \`paramName\` Object` sub-section with a table following the same format as the main table:

```markdown
### `var1` Object

| **Parameter**                        | **Description**                                        |
| :----------------------------------- | :----------------------------------------------------- |
| <RequiredStar param="authPayuId" />  | `string` The registration transaction ID.              |
| `endDate`                            | `date` The end date of the mandate. For example, `2025-11-15`. |
```

**Objects within objects (2+ levels deep):**

If a parameter inside an object is itself an object, follow the same pattern recursively:

1. In the parent object's table, link to the child sub-section
2. Add a new `###` sub-section for the child object immediately after the parent's table
3. Use dot notation in the heading: `### \`parentObject.nestedObject\` Object`

```markdown
### `var1` Object

| **Parameter**                      | **Description**                                                                                                                              |
| :--------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------- |
| <RequiredStar param="address" />   | `JSON` Address details. Parameter descriptions are explained in the [`address` Object Parameters](https://docs.payu.in/reference/{page-slug}#address-object-parameters) section.       |
| `amount`                           | `integer` The billing amount in INR.                                                                                                         |

### `address` Object

| **Parameter**                   | **Description**              |
| :------------------------------ | :--------------------------- |
| <RequiredStar param="city" />   | `string` The city name.      |
| <RequiredStar param="pincode" />| `string` The 6-digit PIN code. |
| `state`                         | `string` The state name.     |
```

**Multiple top-level objects:**

If there are multiple separate object-type parameters (not just `var1`), each gets its own `###` sub-section in the order they appear in the main table.

**Array of primitive parameters:**

Describe inline as `array of string` / `array of integer`. No sub-section needed.

```markdown
| `txnIds` | `array of string` List of transaction IDs to query. |
```

**Array of objects parameters:**

In the main table, use `array of objects` type with a link to the sub-section:

```markdown
| `items` | `array of objects` List of line items. Parameter descriptions are explained in the [`items` Object Parameters](https://docs.payu.in/reference/{page-slug}#items-object-parameters) section. |
```

Add a `### \`items\` Object` sub-section showing the structure of a single item in the array.

**Array of objects where each item contains a nested object:**

Follow the same recursive pattern — the item object's table links to a further sub-section for the nested object.

---

## Sample Response Section

- Heading: `## Sample Response`
- Immediately follow with a `<Tabs>` component containing exactly **two tabs**:
  - Tab 1: `Response Payload`
  - Tab 2: `Parameters and Description`

---

### Tab 1: Response Payload

- Tab title must be exactly: `Response Payload`

**Single response format** (one payment method / one scenario):

```
```json Success Response
{
  "status": "active",
  ...
}
```
```json Error Response
{
  "status": "failed",
  ...
}
```
```

**Multiple response variants** (multiple payment methods or scenario types): use separate code blocks per method — success first, then error:

```
```json Cards - Success Response
{ ... }
```
```json Cards - Error Response
{ ... }
```
```json NetBanking - Success Response
{ ... }
```
```json NetBanking - Error Response
{ ... }
```
```

- Code block title format: `Success Response` / `Error Response` for single method; `PaymentMethod - Success Response` / `PaymentMethod - Error Response` for multiple methods
- Include one error response sample per method — if no error sample is provided in the requirements for a particular method, omit that error block
- JSON must be valid, pretty-printed (2-space indent), and use realistic dummy values

---

### Tab 2: Parameters and Description

- Tab title must be exactly: `Parameters and Description`
- Same two-column table format as the request parameters table, but:
  - No `<Callout>` component
  - No `<RequiredStar>` — all parameters use `` `paramName` `` in column 1
  - No data type prefix in the description (describe the value directly)

**Method-specific possible values:**

When a response field has different possible values per payment method:

```markdown
| `status` | The mandate status. Possible values: <ul><li>**For Cards**: <code>active</code>, <code>cancelled</code>, <code>failed</code>, <code>expired</code>, <code>paused</code></li><li>**For NetBanking**: <code>SUCCESS</code>, <code>FAILED</code>, <code>CANCEL_INITIATED</code></li><li>**For UPI**: <code>active</code>, <code>cancelled</code>, <code>failed</code></li></ul> |
```

**Nested objects in response:**

Same `###` sub-section pattern as in request parameters, but without `<RequiredStar>`:

```markdown
### `mandateDetails` Object

| **Parameter**           | **Description**                              |
| :---------------------- | :------------------------------------------- |
| `startDate`             | The mandate start date.                      |
| `endDate`               | The mandate end date.                        |
```

**Array of objects in response:**

Describe as `array of objects` and add a `###` sub-section for the object structure. No sub-section for array of primitives.

**Objects within objects in response:**

Follow the same recursive `###` sub-section pattern, using dot notation for headings when needed.

---

## Errors Section

- Heading: `## Errors`
- Always add a brief introductory sentence before the first accordion or category heading

**Single category** (errors not divided by payment method or type):

```markdown
## Errors

Below are the failure scenarios.

<Accordion title="Human-Readable Error Title" icon="fa-bug">
  ```json Error Response
  { ... }
  ```

  **Reason:** Explanation of why this error occurs.

  **Recommended Fix:** What the developer should do to resolve this.
</Accordion>
```

**Multiple categories by payment method:**

```markdown
## Errors

Below are the failure scenarios divided as per payment methods.

### Cards

Below are the errors associated with Cards.

<Accordion title="Mandate is Cancelled" icon="fa-bug">
  ...
</Accordion>

### NetBanking

Below are the errors associated with NetBanking.

<Accordion title="Invalid Mandate ID" icon="fa-bug">
  ...
</Accordion>
```

**Multiple categories by error type:**

```markdown
## Errors

Below are the failure scenarios divided by error type.

### Authentication Errors

Below are the authentication-related errors.

<Accordion title="Invalid Hash" icon="fa-bug">
  ...
</Accordion>

### Request Errors

Below are the request validation errors.

<Accordion title="Missing Mandatory Parameter" icon="fa-bug">
  ...
</Accordion>
```

**Accordion content rules:**

- Always use `icon="fa-bug"`
- Each accordion must contain exactly three elements in this order:
  1. JSON code block titled `Error Response`
  2. `**Reason:**` paragraph explaining why this error occurs
  3. `**Recommended Fix:**` paragraph with the developer action
- Error JSON must be a complete, realistic response payload — not a partial snippet
- Error accordion title: human-readable description of the scenario (not error codes), e.g., "Mandate is Cancelled", "Invalid Merchant Key", "Transaction Not Found"
- If the error response contains a nested object, show the full nested JSON expanded

**Errors section is optional:** If no error scenarios are provided in the requirements, wait and ask for it.

---

## Global Formatting Rules

- Component names are PascalCase: `Cards`, `Card`, `Tabs`, `Tab`, `Accordion`, `Callout`, `RequiredStar`
- All component attribute values use double quotes
- Horizontal rules (`***`) appear only between major sections — after Cards, after Environment table, after Sample Request tabs, after Sample Response tabs — never within a section
- Anchor links in table descriptions always use full absolute URLs: `https://docs.payu.in/reference/{page-slug}#{anchor}`. The anchor is derived from the heading in lowercase with hyphens: the heading `### \`var1\` Object` generates the anchor `var1-object-parameters`, making the full link `https://docs.payu.in/reference/{page-slug}#var1-object-parameters`. Replace `{page-slug}` with the actual page slug
- Do NOT add redundant introductory text — every sentence must add information
- Do NOT add a "Related pages," "See also," or "Next steps" section unless explicitly required by the JIRA ticket
- The only H1 is the page title. H2 for major sections (`Sample Request`, `Sample Response`, `Errors`, `Environment` if used as heading). H3 only for object/array sub-sections inside tabs and for error categories
- All code blocks must use real (but non-sensitive) example values — never `YOUR_VALUE_HERE` as the final content in published code
