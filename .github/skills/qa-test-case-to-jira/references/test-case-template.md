# Test case template

Use this layout for every case, in the Markdown deliverable and as the base of each Jira description. Keep every field, in this order, so cases look the same from one run to the next. Write `None` for a field that doesn't apply rather than dropping it.

```markdown
### TC-001 — <Title: what is verified, and under which condition>

- **Priority:** High | Medium | Low — <reason in a few words>
- **Type:** Positive | Negative | Boundary | Calculation | State/flow | End-to-end | UI checklist | Exploratory
- **Status:** Ready | Ready – verify | Needs data | Blocked: clarification
- **Certainty:** Confirmed | Assumption | Unknown — <which part, if mixed>
- **Source:** Requirements: REQ-…, REQ-… | Screenshots: <exact filename(s)> | Known defect: <ID or None>
- **Preconditions:** <environment, user state, cart or data contents before step 1>
- **Test data:**
  - <field>: `<value>` (from spec | tester-chosen | placeholder: how to obtain)
- **Steps:**
  1. <one user action, with the exact control label and the value used>
  2. …
- **Expected result:**
  - After step N: <observable result, with exact text in quotes>
  - Final: <overall outcome>
- **Notes:** <what to do if the actual result differs, open questions; or None>
```

Rules for the fields:

- `Source` keeps requirement IDs and screenshot filenames apart. "The cart screenshot" is not a reference; the filename is.
- Put a case's data in `Test data`, not buried in the steps, so the Jira reader sees it at a glance.
- For flows over about five steps, replace `Steps` and `Expected result` with a table:

  | #   | Step | Expected |
  | --- | ---- | -------- |
  | 1   | …    | …        |

## Worked example

```markdown
### TC-024 — Place an order as a guest with valid billing details

- **Priority:** High — creates the order, the core purchase flow
- **Type:** End-to-end
- **Status:** Ready
- **Certainty:** Confirmed — happy path observed; field list observed
- **Source:** Requirements: REQ-PLC-001, REQ-PAY-001, REQ-REC-001, REQ-REC-002 | Screenshots: <filename of checkout screenshot>, <filename of order-received screenshot> | Known defect: None
- **Preconditions:** Guest (not logged in). Cart is empty. Demo environment only.
- **Test data:**
  - Product: "Midnight Bloom Crochet Dress" × 1, $35.00 (from spec)
  - First name `Anna`, Last name `Tran`, Country `United States (US)`, Street address `123 Main Street`, Town / City `San Francisco`, State `California`, ZIP Code `94105`, Phone `4155550123`, Email `anna.tran@example.com` (tester-chosen)
- **Steps:**
  1. Open the Shop page and click "Midnight Bloom Crochet Dress".
  2. Leave the quantity at 1 and click "Add to cart".
  3. Click the cart icon, then click "Proceed to checkout".
  4. In Billing details, enter the values from Test data in each field.
  5. Confirm "Cash on Delivery (COD)" is the selected payment method.
  6. Click "Place order".
- **Expected result:**
  - After step 3: the Checkout page shows "Midnight Bloom Crochet Dress × 1" under "Your order".
  - After step 6: the browser opens the Order received page showing "Thank you. Your order has been received."
  - Final: the order overview shows an Order number, today's Date, Total `$35.00` and Payment method "Cash on Delivery (COD)".
- **Notes:** If the order total differs from the cart page total, record both values and raise them with QA.
```
