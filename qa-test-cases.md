# Checkout Manual Test Cases

**Status:** Final — QA-approved; 41 Jira Tasks published and read-back verified  
**Application:** ACTP Clothes Shop (AGEST) — https://actp1.csc.edu.vn/  
**Jira publication:** Project `APS`; issue type `Task`; 41 executable cases published using summary `TC-### | <title>`, labels `test-case` and `checkout`, and case priority. Each created issue was read back and verified. Seven `Blocked: clarification` cases were not published.

## Sources and scope

- Requirements: [`inputs/checkout-requirements.md`](./inputs/checkout-requirements.md), Checkout Requirement Specification v1.1.
- Screenshots: all 13 files in `inputs/screenshots/` were opened and reviewed. Filenames are cited on cases below. Screenshots support only the visible elements and states.
- Test design and field layout: QA Test Case to Jira skill reference guide and template.

In scope: Add to cart, mini cart, Cart, Checkout including login/coupons/billing, order summary and payment, Place order, and Order received. The requirements exclude product search/sorting, My account management, admin order management, email notifications, real payment gateways, performance, and load testing. The training site states that no orders are fulfilled and resets weekly; use only the demo environment and synthetic data.

### Screenshot inventory

| Filename | Observed view |
|---|---|
| `Screenshot 2026-11-26 205924.png` | Home / latest products |
| `Screenshot 2026-11-26 205948.png` | Shop |
| `Screenshot 2026-11-26 210009.png` | Product detail |
| `Screenshot 2026-11-26 210056.png` | Mini cart; $35.00 item with $30.00 subtotal |
| `Screenshot 2026-11-26 210231.png` | Cart |
| `Screenshot 2026-11-26 210416.png` | Invalid cart coupon |
| `Screenshot 2026-11-26 210643.png` | Update-cart error |
| `Screenshot 2026-11-26 210750.png` | Empty cart |
| `Screenshot 2026-11-26 211045.png` | Checkout |
| `Screenshot 2026-11-26 211139.png` | Checkout validation error |
| `Screenshot 2026-11-26 211351.png` | Login panel |
| `Screenshot 2026-11-26 211417.png` | Checkout coupon panel |
| `Screenshot 2026-11-26 211539.png` | Order received |

### Certainty and status

- **Confirmed:** stated as observed in the requirements or reliably visible in a reviewed screenshot.
- **Assumption:** the source marks expected behavior as an agreed assumption; execute and report any deviation for QA/spec review.
- **Unknown:** behavior or acceptance criteria are not supplied, conflict, or require clarification. Exploratory cases record actual behavior and are not pass/fail.
- **Ready:** confirmed expected result and defined test data.
- **Ready – verify:** executable expected behavior relies on an agreed assumption, or has an assumption explicitly noted.
- **Needs data:** execution needs an environment-dependent value such as a valid coupon or existing account.
- **Blocked: clarification:** no safe, judgeable expected result or suitable verification access is defined.

`Ready`, `Ready – verify`, and `Needs data` count as executable for coverage and are proposed for Jira publication after approval. Known defects are tested against the required expected behavior, never treated as the expected outcome.

## Test cases

### TC-001 — Product detail displays product information and default quantity

- **Priority:** Medium — entry point to checkout
- **Type:** UI checklist
- **Status:** Ready
- **Certainty:** Confirmed
- **Source:** Requirements: REQ-ATC-001 | Screenshots: `Screenshot 2026-11-26 210009.png` | Known defect: None
- **Preconditions:** Guest; open the product detail page for Midnight Bloom Crochet Dress.
- **Test data:** Product: `Midnight Bloom Crochet Dress` (from spec).
- **Steps:**
  1. Open the product detail page.
  2. Locate the product title.
  3. Locate the price.
  4. Locate the description and category.
  5. Locate the quantity input and Add to cart button.
- **Expected result:**
  - After steps 2–5: the page displays the product name, price, description, category, quantity input, and Add to cart button.
  - After step 5: quantity defaults to `1`.
  - Final: each listed element is present and readable.
- **Notes:** None

### TC-002 — Sale product shows regular and sale prices

- **Priority:** Medium — price presentation
- **Type:** UI checklist
- **Status:** Ready
- **Certainty:** Confirmed
- **Source:** Requirements: REQ-ATC-004 | Screenshots: `Screenshot 2026-11-26 205948.png` | Known defect: None
- **Preconditions:** Guest; open the Bold Statement Graphic Tee product detail page.
- **Test data:** Regular price `$18.00`; sale price `$15.00` (from spec).
- **Steps:**
  1. Locate the product's displayed prices.
- **Expected result:**
  - After step 1: `$18.00` is struck through and `$15.00` is displayed as the sale price.
- **Notes:** This checks price presentation only. Cart pricing is covered separately.

### TC-003 — Set quantity before adding a product

- **Priority:** High — cart quantity affects order value
- **Type:** State/flow
- **Status:** Ready – verify
- **Certainty:** Assumption — quantity 2 is a tester-selected positive value; allowed bounds and stock behavior are unspecified.
- **Source:** Requirements: REQ-ATC-002 | Screenshots: `Screenshot 2026-11-26 210009.png`, `Screenshot 2026-11-26 210231.png` | Known defect: None
- **Preconditions:** Guest; empty cart; Midnight Bloom Crochet Dress is available.
- **Test data:**
  - Product: `Midnight Bloom Crochet Dress` × `2`, `$35.00` each (from spec; quantity tester-chosen).
- **Steps:**
  1. Open Midnight Bloom Crochet Dress.
  2. Replace the quantity value with `2`.
  3. Click Add to cart.
  4. Open the Cart page.
- **Expected result:**
  - After step 2: quantity input displays `2`.
  - After step 4: the cart row shows quantity `2`; line subtotal is `$70.00`.
  - Final: if quantity 2 is rejected, record the actual behavior and flag the assumed positive-range expectation for QA; do not infer a maximum.
- **Notes:** Quantity limits and stock behavior remain open questions.

### TC-004 — Cart badge displays one item after adding one unit

- **Priority:** Medium — cart state feedback
- **Type:** State/flow
- **Status:** Ready
- **Certainty:** Confirmed for one product at quantity 1
- **Source:** Requirements: REQ-ATC-003, happy-path step 3 | Screenshots: `Screenshot 2026-11-26 205948.png`, `Screenshot 2026-11-26 210009.png` | Known defect: None
- **Preconditions:** Guest; empty cart; product detail page open; quantity is `1`.
- **Test data:** Midnight Bloom Crochet Dress × `1` (from spec).
- **Steps:**
  1. Click Add to cart.
  2. Read the cart icon badge.
- **Expected result:**
  - After step 2: the badge displays `1`.
- **Notes:** Badge semantics for multiple lines or quantities are unspecified; see TC-005.

### TC-005 — Explore cart badge count with multiple lines and quantities

- **Priority:** Low — unresolved badge semantics
- **Type:** Exploratory
- **Status:** Blocked: clarification
- **Certainty:** Unknown — REQ-ATC-003 does not say whether the badge counts lines or total units.
- **Source:** Requirements: REQ-ATC-003 | Screenshots: None | Known defect: None
- **Preconditions:** Guest; empty cart; both products available.
- **Test data:** Midnight Bloom Crochet Dress × `2`; Floral Elegance Sun Hat × `1`.
- **Steps:**
  1. Add two Midnight Bloom Crochet Dresses.
  2. Add one Floral Elegance Sun Hat.
  3. Record the badge value.
- **Expected result:**
  - After step 3: record actual badge value; no pass/fail value is specified.
- **Notes:** Clarify whether the badge counts cart lines or total units.

### TC-006 — Mini cart shows item details, subtotal, and controls

- **Priority:** Medium — mini-cart checkout entry
- **Type:** UI checklist
- **Status:** Ready
- **Certainty:** Confirmed
- **Source:** Requirements: REQ-ATC-005 | Screenshots: `Screenshot 2026-11-26 210056.png` | Known defect: None
- **Preconditions:** Guest; cart contains Midnight Bloom Crochet Dress × 1.
- **Test data:** Product: `Midnight Bloom Crochet Dress` × `1`, `$35.00` (from spec).
- **Steps:**
  1. Hover over the cart icon.
  2. Locate the product image and name.
  3. Locate the quantity × unit-price text.
  4. Locate the remove (×) control.
  5. Locate Subtotal, View cart, and Checkout.
- **Expected result:**
  - After steps 2–5: the mini cart shows the image, name, `1 × $35.00`, remove control, Subtotal, View cart, and Checkout.
- **Notes:** Subtotal arithmetic is checked separately in TC-009.

### TC-007 — Cart icon and View cart navigate to Cart

- **Priority:** Medium — cart navigation
- **Type:** State/flow
- **Status:** Ready
- **Certainty:** Confirmed
- **Source:** Requirements: REQ-ATC-005, OBS-03 | Screenshots: `Screenshot 2026-11-26 210056.png`, `Screenshot 2026-11-26 210231.png` | Known defect: None
- **Preconditions:** Guest; cart contains one item.
- **Test data:** None
- **Steps:**
  1. Click the cart icon in the header.
  2. Return to a page with the cart icon.
  3. Hover over the cart icon.
  4. Click View cart.
- **Expected result:**
  - After steps 1 and 4: the browser displays the Cart page.
- **Notes:** Reset or navigate back between the two independent route checks if necessary.

### TC-008 — Mini-cart Checkout control opens Checkout

- **Priority:** High — core checkout entry
- **Type:** State/flow
- **Status:** Ready
- **Certainty:** Confirmed
- **Source:** Requirements: REQ-ATC-005, OBS-03 | Screenshots: `Screenshot 2026-11-26 210056.png`, `Screenshot 2026-11-26 211045.png` | Known defect: None
- **Preconditions:** Guest; cart contains one item.
- **Test data:** None
- **Steps:**
  1. Hover over the cart icon.
  2. Click Checkout in the mini cart.
- **Expected result:**
  - After step 2: the browser displays `/checkout/`.
- **Notes:** None

### TC-009 — Mini-cart subtotal equals its line-item sum (OBS-01)

- **Priority:** High — money calculation; known price inconsistency
- **Type:** Calculation
- **Status:** Ready – verify
- **Certainty:** Assumption — equality is required; the source records a contrary observed value.
- **Source:** Requirements: REQ-ATC-006 | Screenshots: `Screenshot 2026-11-26 210056.png`, `Screenshot 2026-11-26 210231.png` | Known defect: OBS-01
- **Preconditions:** Guest; empty cart before setup.
- **Test data:** Midnight Bloom Crochet Dress × `1`; unit price `$35.00` (from spec).
- **Steps:**
  1. Add Midnight Bloom Crochet Dress × 1 to the cart.
  2. Hover over the cart icon.
  3. Record the displayed quantity, unit price, and Subtotal.
  4. Open Cart and record its line subtotal.
- **Expected result:**
  - After step 3: mini-cart Subtotal equals `1 × $35.00 = $35.00`.
  - After step 4: Cart line subtotal is `$35.00`.
  - Final: both subtotal values agree. If `$30.00` appears in the mini cart, record OBS-01 as reproduced.
- **Notes:** Do not accept the known incorrect `$30.00` as expected behavior.

### TC-010 — Cart row displays item information and editable quantity

- **Priority:** Medium — cart contents
- **Type:** UI checklist
- **Status:** Ready
- **Certainty:** Confirmed
- **Source:** Requirements: REQ-CART-001 | Screenshots: `Screenshot 2026-11-26 210231.png` | Known defect: None
- **Preconditions:** Guest; Cart contains one product.
- **Test data:** Midnight Bloom Crochet Dress × `1` (from spec).
- **Steps:**
  1. Open Cart.
  2. Locate the product row.
  3. Check each row control and column.
- **Expected result:**
  - After step 3: row contains remove (×), thumbnail, linked product name, Price, editable Quantity, and Subtotal.
- **Notes:** None

### TC-011 — Removing the last cart item reaches the empty state

- **Priority:** High — cart state transition
- **Type:** State/flow
- **Status:** Ready – verify
- **Certainty:** Assumption — removal behavior is expected but not confirmed in the source.
- **Source:** Requirements: REQ-CART-002, REQ-CART-009 | Screenshots: `Screenshot 2026-11-26 210231.png`, `Screenshot 2026-11-26 210750.png` | Known defect: None
- **Preconditions:** Guest; cart contains exactly one item.
- **Test data:** Midnight Bloom Crochet Dress × `1`.
- **Steps:**
  1. Open Cart.
  2. Click the remove (×) control for the item.
  3. Read the cart icon badge.
- **Expected result:**
  - After step 2: the item is removed and the empty-cart state appears.
  - After step 3: badge displays `0`.
  - Final: the empty-cart state shows `Your cart is currently empty.` and Return to shop.
- **Notes:** If removal does not produce this state, record actual behavior for QA; the expected result is an agreed assumption.

### TC-012 — Update cart applies a changed quantity (OBS-02)

- **Priority:** High — cart quantity affects order value; known defect
- **Type:** Calculation
- **Status:** Ready
- **Certainty:** Confirmed required behavior; the source records a contrary observed result.
- **Source:** Requirements: REQ-CART-003 | Screenshots: `Screenshot 2026-11-26 210231.png`, `Screenshot 2026-11-26 210643.png` | Known defect: OBS-02
- **Preconditions:** Guest; cart contains one Midnight Bloom Crochet Dress at quantity `1`.
- **Test data:** Set quantity to `2`; unit price `$35.00` (from spec).
- **Steps:**
  1. Open Cart.
  2. Replace the Quantity value with `2`.
  3. Click Update cart.
  4. Record the displayed quantity, line Subtotal, and Total.
- **Expected result:**
  - After step 4: quantity is `2`; line Subtotal and Total are recalculated to `$70.00` (no coupon, shipping, or tax).
  - Final: if the technical-difficulties notice appears and quantity remains `1`, record OBS-02 as reproduced; do not mark the behavior as passing.
- **Notes:** Quantity `2` is a tester-chosen value, not a claim about the maximum.

### TC-013 — Invalid coupon on Cart shows exact error and preserves totals

- **Priority:** Medium — coupon rejection and money
- **Type:** Negative
- **Status:** Ready
- **Certainty:** Confirmed
- **Source:** Requirements: REQ-CART-004, REQ-CART-005 | Screenshots: `Screenshot 2026-11-26 210231.png`, `Screenshot 2026-11-26 210416.png` | Known defect: None
- **Preconditions:** Guest; Cart contains one item; record current Subtotal and Total.
- **Test data:** Coupon code `123` (confirmed invalid).
- **Steps:**
  1. Enter `123` in Coupon code.
  2. Click Apply coupon.
  3. Compare the displayed notice and totals with the recorded values.
- **Expected result:**
  - After step 2: notice reads `Coupon "123" does not exist!`.
  - After step 3: Subtotal and Total are unchanged.
- **Notes:** None

### TC-014 — Apply a valid coupon on Cart

- **Priority:** High — discount calculation
- **Type:** Calculation
- **Status:** Needs data
- **Certainty:** Assumption — success and discount behavior are assumed; coupon rules are not supplied.
- **Source:** Requirements: REQ-CART-006 | Screenshots: `Screenshot 2026-11-26 210231.png` | Known defect: None
- **Preconditions:** Guest; Cart contains an eligible item; an approved valid test coupon and its expected discount are available.
- **Test data:**
  - Coupon: `<VALID_COUPON>` (placeholder: obtain a currently valid demo coupon and documented rule from the test owner).
- **Steps:**
  1. Record the Cart Subtotal and Total.
  2. Enter the approved coupon code.
  3. Click Apply coupon.
  4. Compare the confirmation, coupon row, discount, and Total with the coupon rule.
- **Expected result:**
  - After step 3: notice reads `Coupon code applied successfully.` and a coupon discount row appears.
  - After step 4: Total is reduced by the documented discount amount.
- **Notes:** Do not invent coupon value, eligibility, stacking, expiry, or discount rules.

### TC-015 — Cart totals show Subtotal and Total without fee rows

- **Priority:** Medium — checkout amount transparency
- **Type:** UI checklist
- **Status:** Ready
- **Certainty:** Confirmed for the observed scenario
- **Source:** Requirements: REQ-CART-007, REQ-ORD-002 | Screenshots: `Screenshot 2026-11-26 210231.png` | Known defect: None
- **Preconditions:** Guest; cart contains an item; no coupon.
- **Test data:** Midnight Bloom Crochet Dress × `1`.
- **Steps:**
  1. Open Cart.
  2. Locate Cart totals.
- **Expected result:**
  - After step 2: Subtotal and Total appear; no shipping or tax row appears in this scenario.
- **Notes:** Whether other countries or configurations calculate shipping/tax remains open.

### TC-016 — Proceed to checkout from Cart

- **Priority:** High — core checkout entry
- **Type:** State/flow
- **Status:** Ready
- **Certainty:** Confirmed
- **Source:** Requirements: REQ-CART-008, happy-path step 5 | Screenshots: `Screenshot 2026-11-26 210231.png`, `Screenshot 2026-11-26 211045.png` | Known defect: None
- **Preconditions:** Guest; Cart contains an item.
- **Test data:** None
- **Steps:**
  1. Open Cart.
  2. Click Proceed to checkout.
- **Expected result:**
  - After step 2: browser navigates to `/checkout/`.
- **Notes:** None

### TC-017 — Empty Cart shows message, badge, and Return to shop

- **Priority:** Medium — empty-state recovery
- **Type:** State/flow
- **Status:** Ready
- **Certainty:** Confirmed
- **Source:** Requirements: REQ-CART-009 | Screenshots: `Screenshot 2026-11-26 210750.png` | Known defect: None
- **Preconditions:** Guest; cart is empty.
- **Test data:** None
- **Steps:**
  1. Open Cart.
  2. Read the empty-state message.
  3. Read the cart badge.
  4. Locate the available button.
- **Expected result:**
  - After step 2: message reads `Your cart is currently empty.`
  - After step 3: badge displays `0`.
  - After step 4: Return to shop button is displayed.
- **Notes:** Navigation result after clicking Return to shop is not specified; exploratory observation only if that additional behavior is checked.

### TC-018 — Direct Checkout with empty Cart does not permit an order

- **Priority:** High — prevents an invalid order
- **Type:** Negative
- **Status:** Ready – verify
- **Certainty:** Assumption — redirect or empty-cart message is acceptable per source; exact behavior is TBD.
- **Source:** Requirements: REQ-CHK-003 | Screenshots: `Screenshot 2026-11-26 210750.png`, `Screenshot 2026-11-26 211045.png` | Known defect: None
- **Preconditions:** Guest; empty Cart.
- **Test data:** None
- **Steps:**
  1. Enter `/checkout/` directly in the browser.
  2. Record the page state or redirect.
  3. If an order form is displayed, click Place order without adding an item.
- **Expected result:**
  - After steps 1–3: site redirects to Cart or displays an empty-cart message, and no order can be placed.
- **Notes:** Confirm which empty-cart presentation is authoritative if product behavior differs.

### TC-019 — Checkout title, sections, and required/optional markers

- **Priority:** Medium — form clarity
- **Type:** UI checklist
- **Status:** Ready
- **Certainty:** Confirmed
- **Source:** Requirements: REQ-CHK-001, REQ-CHK-002, REQ-BIL-008 | Screenshots: `Screenshot 2026-11-26 211045.png` | Known defect: None
- **Preconditions:** Guest; cart contains an item; Checkout is open.
- **Test data:** None
- **Steps:**
  1. Locate the page title.
  2. Locate Billing details and Your order.
  3. Review required and optional billing labels.
  4. Review the checkout for Ship to a different address and a Terms & Conditions checkbox.
- **Expected result:**
  - After step 1: title is CHECKOUT.
  - After step 2: Billing details and Your order sections are present.
  - After step 3: required fields have a red asterisk; optional fields are labelled `(optional)`.
  - After step 4: no Ship to a different address option or Terms & Conditions checkbox is present in the observed checkout.
- **Notes:** This records only the observed UI; no behavior is inferred for absent controls.

### TC-020 — Returning-customer banner expands its login panel

- **Priority:** Medium — returning-customer path
- **Type:** State/flow
- **Status:** Ready
- **Certainty:** Confirmed
- **Source:** Requirements: REQ-LOGIN-001 | Screenshots: `Screenshot 2026-11-26 211045.png`, `Screenshot 2026-11-26 211351.png` | Known defect: None
- **Preconditions:** Guest; Checkout open with an item in Cart.
- **Test data:** None
- **Steps:**
  1. Click `Click here to login` in the Returning customer? banner.
  2. Read the expanded panel text.
- **Expected result:**
  - After step 2: panel text reads `If you have shopped with us before, please enter your details below. If you are a new customer, please proceed to the Billing section.`
- **Notes:** None

### TC-021 — Login panel displays required controls and defaults

- **Priority:** Medium — login usability
- **Type:** UI checklist
- **Status:** Ready
- **Certainty:** Confirmed
- **Source:** Requirements: REQ-LOGIN-002 | Screenshots: `Screenshot 2026-11-26 211351.png` | Known defect: None
- **Preconditions:** Checkout login panel is expanded.
- **Test data:** None
- **Steps:**
  1. Locate Username or email and Password fields.
  2. Locate the password visibility eye icon.
  3. Locate Remember me and check its initial state.
  4. Locate Login and Lost your password? controls.
- **Expected result:**
  - After step 1: both fields are displayed and marked required.
  - After step 2: eye icon is present.
  - After step 3: Remember me is unchecked by default.
  - After step 4: Login button and Lost your password? link are present.
- **Notes:** The requirement specifies the icon's presence, not its toggle behavior; no toggle behavior is asserted.

### TC-022 — Valid login retains Cart and prefills saved billing details

- **Priority:** High — returning customer checkout
- **Type:** State/flow
- **Status:** Needs data
- **Certainty:** Assumption — retention and prefill are not confirmed.
- **Source:** Requirements: REQ-LOGIN-003 | Screenshots: `Screenshot 2026-11-26 211351.png` | Known defect: None
- **Preconditions:** Guest at Checkout with one item; a QA-approved registered account has known saved billing details.
- **Test data:**
  - Username/email and password: `<TEST_ACCOUNT>` (placeholder: request a non-production account and credentials from the test owner).
- **Steps:**
  1. Expand the login panel.
  2. Enter the approved account username/email.
  3. Enter its password.
  4. Click Login.
  5. Compare the Cart and billing fields with the pre-login state and saved profile.
- **Expected result:**
  - After step 4: user remains on Checkout, Cart is retained, and saved billing fields are prefilled.
- **Notes:** Record actual behavior; report a deviation for QA/spec review.

### TC-023 — Empty and invalid login credentials show an error without losing Cart

- **Priority:** Medium — login error handling
- **Type:** Negative
- **Status:** Ready – verify
- **Certainty:** Assumption — error notice and Cart retention are expected; exact wording is unspecified.
- **Source:** Requirements: REQ-LOGIN-004 | Screenshots: `Screenshot 2026-11-26 211351.png` | Known defect: None
- **Preconditions:** Guest; Checkout has an item; login panel expanded.
- **Test data:** Invalid username/email `not-a-user@example.com` and password `wrong-password` (tester-chosen).
- **Steps:**
  1. Leave both login fields empty.
  2. Click Login.
  3. Record the notice and Cart state.
  4. Enter the invalid username/email.
  5. Enter the invalid password.
  6. Click Login.
  7. Record the notice, page, and Cart state.
- **Expected result:**
  - After steps 2–3 and 6–7: an error notice is shown, user remains on Checkout, and Cart remains intact.
  - Final: exact notice wording is recorded but not treated as an acceptance string.
- **Notes:** Empty and invalid credential checks are separate submissions within this case.

### TC-024 — Checkout coupon banner expands the coupon panel

- **Priority:** Medium — coupon entry availability
- **Type:** UI checklist
- **Status:** Ready
- **Certainty:** Confirmed
- **Source:** Requirements: REQ-CPN-001 | Screenshots: `Screenshot 2026-11-26 211045.png`, `Screenshot 2026-11-26 211417.png` | Known defect: None
- **Preconditions:** Guest; Checkout open with one item.
- **Test data:** None
- **Steps:**
  1. Click `Click here to enter your code` in the Have a coupon? banner.
  2. Read the panel instruction.
  3. Locate Coupon code and Apply coupon.
- **Expected result:**
  - After step 2: instruction reads `If you have a coupon code, please apply it below.`
  - After step 3: Coupon code field and Apply coupon button are displayed.
- **Notes:** None

### TC-025 — Invalid coupon on Checkout leaves order summary unchanged

- **Priority:** Medium — coupon rejection and order value
- **Type:** Negative
- **Status:** Ready – verify
- **Certainty:** Assumption — Cart-page wording and unchanged summary are assumed on Checkout.
- **Source:** Requirements: REQ-CPN-002 | Screenshots: `Screenshot 2026-11-26 211417.png` | Known defect: None
- **Preconditions:** Guest; Checkout has an item; record order summary and total.
- **Test data:** Coupon code `123` (confirmed invalid in Cart).
- **Steps:**
  1. Expand the coupon panel.
  2. Enter `123`.
  3. Click Apply coupon.
  4. Compare the notice and order summary with recorded values.
- **Expected result:**
  - After step 3: notice reads `Coupon "123" does not exist!`.
  - After step 4: order summary and Total are unchanged.
- **Notes:** If Checkout presents different wording or totals, record it for QA/spec review.

### TC-026 — Apply a valid coupon on Checkout

- **Priority:** High — discount calculation
- **Type:** Calculation
- **Status:** Needs data
- **Certainty:** Assumption — success and discount behavior are assumed; coupon rules are not supplied.
- **Source:** Requirements: REQ-CPN-003 | Screenshots: `Screenshot 2026-11-26 211417.png` | Known defect: None
- **Preconditions:** Guest; Checkout has an eligible item; a valid demo coupon and documented rule are available.
- **Test data:** `<VALID_COUPON>` (placeholder: obtain an active test coupon and its rule from the test owner).
- **Steps:**
  1. Record the order summary Subtotal and Total.
  2. Expand the coupon panel.
  3. Enter the approved coupon.
  4. Click Apply coupon.
  5. Compare the notice, discount row, and Total with the coupon rule.
- **Expected result:**
  - After step 4: notice reads `Coupon code applied successfully.` and a discount row appears.
  - After step 5: Total is reduced by the documented discount amount.
- **Notes:** Coupon value, eligibility, stacking, expiry, and calculation must come from the test owner; do not invent them.

### TC-027 — Submitting all blank required billing fields lists observed errors

- **Priority:** High — prevents incomplete orders
- **Type:** Negative
- **Status:** Ready – verify
- **Certainty:** Mixed — First name and Last name messages are confirmed; remaining required-field behavior is assumed.
- **Source:** Requirements: REQ-BIL-001, REQ-BIL-002, REQ-BIL-003 | Screenshots: `Screenshot 2026-11-26 211139.png` | Known defect: None
- **Preconditions:** Guest; Checkout contains an item; all required fields are blank.
- **Test data:** Blank First name, Last name, Street address, Town / City, State, ZIP Code, Phone, and Email address.
- **Steps:**
  1. Click Place order without entering billing data.
  2. Read the red notice at the top of Checkout.
  3. Check the labels of invalid fields.
- **Expected result:**
  - After step 2: notice includes `Billing First name is a required field.` and `Billing Last name is a required field.`
  - After step 2: each other blank required field is listed using `Billing <Field name> is a required field.` (assumption).
  - After step 3: labels for invalid fields turn red.
  - Final: no order is placed.
- **Notes:** Record exact behavior for fields beyond First name and Last name for confirmation.

### TC-028 — Each remaining required billing field is validated when blank

- **Priority:** Medium — field-level validation
- **Type:** Negative
- **Status:** Ready – verify
- **Certainty:** Assumption for the six field messages and red-label behavior
- **Source:** Requirements: REQ-BIL-001, REQ-BIL-003 | Screenshots: `Screenshot 2026-11-26 211139.png` | Known defect: None
- **Preconditions:** Guest; Checkout has an item; valid data is entered in all required fields except the field under test. Use US country and California for State.
- **Test data:**

  | Run | Field left blank | Expected notice (assumption) |
  |---|---|---|
  | 1 | Street address | `Billing Street address is a required field.` |
  | 2 | Town / City | `Billing Town / City is a required field.` |
  | 3 | State | `Billing State is a required field.` |
  | 4 | ZIP Code | `Billing ZIP Code is a required field.` |
  | 5 | Phone | `Billing Phone is a required field.` |
  | 6 | Email address | `Billing Email address is a required field.` |

- **Steps:**
  1. For each run in the data table, fill the other required fields with valid data.
  2. Leave only that run's listed field blank.
  3. Click Place order.
  4. Record the notice, invalid label styling, and whether an order was created.
- **Expected result:**
  - After step 4: the matching field is identified with the expected message; no order is placed.
- **Notes:** These messages are assumptions and must be confirmed during execution.

### TC-029 — Complete guest purchase and verify calculated order and empty Cart

- **Priority:** High — core end-to-end purchase and money
- **Type:** End-to-end
- **Status:** Ready – verify
- **Certainty:** Mixed — navigation and confirmation are observed; line arithmetic/price propagation are assumptions.
- **Source:** Requirements: REQ-ATC-001, REQ-ATC-005, REQ-CART-008, REQ-CHK-001, REQ-ORD-001, REQ-ORD-002, REQ-PAY-001, REQ-PAY-002, REQ-PAY-003, REQ-PLC-001, REQ-PLC-002, REQ-PLC-005, REQ-REC-001, REQ-REC-002, REQ-REC-003, REQ-REC-004, REQ-REC-005 | Screenshots: `Screenshot 2026-11-26 205948.png`, `Screenshot 2026-11-26 210009.png`, `Screenshot 2026-11-26 210231.png`, `Screenshot 2026-11-26 211045.png`, `Screenshot 2026-11-26 211539.png` | Known defect: OBS-01 is not used as the expected subtotal.
- **Preconditions:** Guest, not logged in; empty Cart; demo training site only. Do not use real personal data.
- **Test data:**
  - Midnight Bloom Crochet Dress × `1` at `$35.00` (from spec).
  - Floral Elegance Sun Hat × `1` at `$45.00` (from spec).
  - Expected subtotal/total without coupon, shipping, or tax: `$35.00 + $45.00 = $80.00`.
  - First name `Casey`, Last name `Tester`, Country `United States (US)`, Street address `123 Test Street`, Town / City `San Francisco`, State `California`, ZIP Code `94105`, Phone `4155550123`, Email `casey.tester@example.com` (tester-chosen).
  - Company, Apartment, account-creation checkbox, and Order notes: leave blank/unchecked (optional per source).
- **Steps:**

  | # | Step | Expected |
  |---|---|---|
  | 1 | Open the Shop page. | Shop page is displayed. |
  | 2 | Open Midnight Bloom Crochet Dress. | Product detail page is displayed. |
  | 3 | Click Add to cart. | Product is added. |
  | 4 | Return to Shop. | Shop page is displayed. |
  | 5 | Open Floral Elegance Sun Hat. | Product detail page is displayed. |
  | 6 | Click Add to cart. | Product is added. |
  | 7 | Open Cart. | Both products appear. |
  | 8 | Record the Cart line prices and totals. | Expected subtotal/total is `$80.00`; report any discrepancy. |
  | 9 | Click Proceed to checkout. | Checkout page is displayed. |
  | 10 | Enter `Casey` in First name. | First name field contains `Casey`. |
  | 11 | Enter `Tester` in Last name. | Last name field contains `Tester`. |
  | 12 | Select United States (US) in Country / Region. | Country is set to United States (US). |
  | 13 | Enter `123 Test Street` in Street address. | Street address field contains the test value. |
  | 14 | Enter `San Francisco` in Town / City. | Town / City field contains the test value. |
  | 15 | Select California in State. | State field contains California. |
  | 16 | Enter `94105` in ZIP Code. | ZIP Code field contains `94105`. |
  | 17 | Enter `4155550123` in Phone. | Phone field contains the test value. |
  | 18 | Enter `casey.tester@example.com` in Email address. | Email field contains the test value. |
  | 19 | Confirm Cash on Delivery (COD) is selected. | COD is the selected payment method. |
  | 20 | Click Place order. | Order received page is displayed. |
  | 21 | Compare order lines and totals with the values recorded at step 8. | Product quantities and totals match; expected total is `$80.00`. |
  | 22 | Open Cart after successful order. | Cart is empty, badge is `0`, and empty-cart message is displayed. |

- **Expected result:**
  - After step 20: page shows `Thank you. Your order has been received.`
  - After step 21: Order details show both products at quantity `1`, Subtotal and Total `$80.00`, and Cash on Delivery (COD).
  - After step 22: `Your cart is currently empty.` and badge `0`.
  - Final: order overview includes order number, date, total, and payment method; Billing address reflects the synthetic test details.
- **Notes:** This deliberately does not rely on a coupon or the mini-cart subtotal. If checkout or order total differs from the cart, record each value and raise it for QA review.

### TC-030 — Invalid email, phone, and US ZIP values are rejected

- **Priority:** Medium — billing data validation
- **Type:** Negative
- **Status:** Ready – verify
- **Certainty:** Assumption — invalid-value rejection is expected; exact validators/messages are TBD.
- **Source:** Requirements: REQ-BIL-004 | Screenshots: `Screenshot 2026-11-26 211045.png`, `Screenshot 2026-11-26 211139.png` | Known defect: None
- **Preconditions:** Guest; Checkout has an item; all other required fields are valid for United States (US).
- **Test data:**

  | Run | Field | Invalid value |
  |---|---|---|
  | 1 | Email address | `casey.example.com` |
  | 2 | Phone | `not-a-phone` |
  | 3 | ZIP Code | `ABCDE` |

- **Steps:**
  1. For each run, enter the listed invalid value in that field.
  2. Click Place order.
  3. Record the notice and whether the order is rejected.
- **Expected result:**
  - After step 3: the invalid value is rejected and no order is created.
  - Final: record exact notice wording; source examples are assumptions, not confirmed strings.
- **Notes:** Do not invent additional accepted formats or boundary lengths.

### TC-031 — Changing Country updates State and postcode presentation

- **Priority:** Medium — country-dependent billing rules
- **Type:** State/flow
- **Status:** Ready – verify
- **Certainty:** Assumption
- **Source:** Requirements: REQ-BIL-005, REQ-ORD-002 | Screenshots: `Screenshot 2026-11-26 211045.png`, `Screenshot 2026-11-26 211139.png` | Known defect: None
- **Preconditions:** Guest; Checkout open with one item; initial Country / Region is United States (US).
- **Test data:** Switch Country / Region from `United States (US)` to `Vietnam`; use test ZIP/postcode `550000` (tester-chosen, format acceptance is not asserted).
- **Steps:**
  1. Record the initial State field, postcode label, and order Total.
  2. Select Vietnam in Country / Region.
  3. Record the State field visibility/required marker and postcode label.
  4. Compare the order Total with the value recorded at step 1.
- **Expected result:**
  - After step 3: the state/province control changes for the selected country; for Vietnam, State is hidden or optional. The postcode label reads `Postcode / ZIP`.
  - After step 4: Total is unchanged; no shipping or tax row is added (assumption).
- **Notes:** Record the actual country-specific format validation; do not assert an unspecified postcode format.

### TC-032 — Explore inconsistent initial Country / Region default

- **Priority:** Low — reproducibility of initial form state
- **Type:** Exploratory
- **Status:** Blocked: clarification
- **Certainty:** Unknown — source saw US in one session and Vietnam in another.
- **Source:** Requirements: REQ-BIL-005, OBS-04 | Screenshots: `Screenshot 2026-11-26 211045.png`, `Screenshot 2026-11-26 211139.png` | Known defect: None
- **Preconditions:** Two clean guest browser sessions; no saved checkout/account data.
- **Test data:** None
- **Steps:**
  1. Open Checkout in the first clean session and record Country / Region.
  2. Open Checkout in the second clean session and record Country / Region.
  3. Record whether the sessions use different IP/location or persisted browser state if known.
- **Expected result:**
  - After step 3: record observed defaults and session conditions; no authoritative default is specified.
- **Notes:** Clarify whether the default is geo-detected, persisted, or fixed.

### TC-033 — Create an account during Checkout with a new email

- **Priority:** Medium — optional account creation
- **Type:** State/flow
- **Status:** Ready – verify
- **Certainty:** Assumption — account creation, password requirement, and automatic login are unconfirmed.
- **Source:** Requirements: REQ-BIL-006 | Screenshots: `Screenshot 2026-11-26 211139.png` | Known defect: None
- **Preconditions:** Guest; Checkout has an item; use a unique, tester-controlled email not registered on the demo site.
- **Test data:**
  - Email: `casey.newaccount@example.com` (tester-chosen; use a distinct alias for each run).
  - Account password: `QaTest!2026` (tester-chosen, only if the form requests it).
- **Steps:**
  1. Select Create an account?.
  2. Record whether an account password field appears and whether it is required.
  3. Enter valid billing data and the test email.
  4. Leave account password blank and click Place order.
  5. Record validation behavior.
  6. Enter the test password if required.
  7. Click Place order.
  8. Record the confirmation and login state.
- **Expected result:**
  - After step 2: account password field appears and is required (assumption).
  - After step 5: blank password is rejected (assumption).
  - After step 8: order is received, account is created, and user is logged in (assumption).
- **Notes:** Use only a demo account and report behavior that differs from these assumptions.

### TC-034 — Checkout account creation rejects an already-registered email

- **Priority:** Medium — duplicate account prevention
- **Type:** Negative
- **Status:** Needs data
- **Certainty:** Assumption — expected message is supplied but behavior is unverified.
- **Source:** Requirements: REQ-BIL-006 | Screenshots: `Screenshot 2026-11-26 211045.png` | Known defect: None
- **Preconditions:** Guest; Checkout has an item; have a QA-approved email already registered in the demo environment.
- **Test data:** `<EXISTING_TEST_EMAIL>` (placeholder: obtain from test owner).
- **Steps:**
  1. Select Create an account?.
  2. Enter valid billing details using the existing test email.
  3. Enter a value in the account password field if displayed.
  4. Click Place order.
- **Expected result:**
  - After step 4: notice reads `An account is already registered with your email address. Please log in.`
  - Final: no duplicate account is created.
- **Notes:** Confirm whether an order is also prevented when this validation occurs.

### TC-035 — Cash on Delivery is the only selected payment method

- **Priority:** High — payment selection
- **Type:** UI checklist
- **Status:** Ready
- **Certainty:** Confirmed
- **Source:** Requirements: REQ-PAY-001 | Screenshots: `Screenshot 2026-11-26 211045.png` | Known defect: None
- **Preconditions:** Guest; Checkout has an item.
- **Test data:** None
- **Steps:**
  1. Locate the payment-method section.
  2. Read the method label and its description.
- **Expected result:**
  - After step 1: Cash on Delivery (COD) is the only payment method and is selected by default.
  - After step 2: description reads `Pay for your order in cash when it is delivered to your doorstep. This convenient and secure payment method allows you to inspect the product before making the payment, ensuring peace of mind for your purchase.`
- **Notes:** None

### TC-036 — Privacy notice appears above Place order

- **Priority:** Low — informational notice
- **Type:** UI checklist
- **Status:** Ready
- **Certainty:** Confirmed
- **Source:** Requirements: REQ-PAY-002, REQ-PAY-003 | Screenshots: `Screenshot 2026-11-26 211045.png` | Known defect: None
- **Preconditions:** Guest; Checkout has an item.
- **Test data:** None
- **Steps:**
  1. Locate the privacy notice and Place order button.
- **Expected result:**
  - After step 1: notice reads `Your personal data will be used to process your order, support your experience throughout this website, and for other purposes described in our privacy policy.` and is above Place order.
- **Notes:** None

### TC-037 — Invalid Place order preserves entered billing values

- **Priority:** Medium — validation recovery and data retention
- **Type:** Negative
- **Status:** Ready – verify
- **Certainty:** Mixed — required-field validation is confirmed for First/Last name; value preservation is an assumption.
- **Source:** Requirements: REQ-PLC-003, REQ-BIL-002 | Screenshots: `Screenshot 2026-11-26 211139.png` | Known defect: None
- **Preconditions:** Guest; Checkout has an item.
- **Test data:** First name `Casey`, Street address `123 Test Street`, valid remaining values, Last name left blank.
- **Steps:**
  1. Enter `Casey` in First name.
  2. Enter `123 Test Street` in Street address.
  3. Leave Last name blank and complete the remaining required fields.
  4. Click Place order.
  5. Check the page, notice, and values entered in steps 1–3.
- **Expected result:**
  - After step 4: user remains on Checkout and sees `Billing Last name is a required field.`
  - After step 5: previously entered values remain populated (assumption); no order is placed.
- **Notes:** Record whether values are preserved and report any loss.

### TC-038 — Explore repeated Place order submission for duplicate orders

- **Priority:** High — duplicate order and financial integrity
- **Type:** Exploratory
- **Status:** Blocked: clarification
- **Certainty:** Unknown — prevention behavior and order-count verification method are unspecified.
- **Source:** Requirements: REQ-PLC-004 | Screenshots: `Screenshot 2026-11-26 211045.png`, `Screenshot 2026-11-26 211539.png` | Known defect: None
- **Preconditions:** Demo environment; approved synthetic billing data; QA-approved way to confirm how many orders were created.
- **Test data:** Use the synthetic test data in TC-029; do not use real personal data.
- **Steps:**
  1. Submit one valid order.
  2. If the interface allows a second submission during processing, repeat the user action once.
  3. Use the approved verification method to count resulting orders.
- **Expected result:**
  - After step 3: record actual order count; no duplicate is expected by the stated assumption, but the verification method and expected protection need confirmation.
- **Notes:** Do not use automation, rapid-fire requests, or any method beyond an ordinary UI action. Keep this within the demo site and approved test process.

### TC-039 — Order received page shows confirmation, overview, and matching line totals

- **Priority:** High — confirms successful purchase and amount
- **Type:** UI checklist
- **Status:** Ready – verify
- **Certainty:** Mixed — visible content is confirmed; matching calculated values are assumed for the test order.
- **Source:** Requirements: REQ-REC-001, REQ-REC-002, REQ-REC-003, REQ-REC-004 | Screenshots: `Screenshot 2026-11-26 211539.png` | Known defect: None
- **Preconditions:** A test order has just been placed using TC-029; retain its expected values.
- **Test data:** TC-029 products and total `$80.00`.
- **Steps:**
  1. Read the confirmation message.
  2. Read Order number, Date, Total, and Payment method.
  3. Read the Cash on Delivery instruction paragraph.
  4. Compare Order details line items and totals with TC-029.
- **Expected result:**
  - After step 1: page shows `Thank you. Your order has been received.`
  - After step 2: overview contains Order number, Date, Total `$80.00`, and Cash on Delivery (COD).
  - After step 3: Cash on Delivery instructions are displayed.
  - After step 4: both products, quantity `1`, Subtotal `$80.00`, Payment method, and Total `$80.00` match the placed order.
- **Notes:** Do not copy personal details from supplied screenshots into test data or evidence.

### TC-040 — Billing address on confirmation matches synthetic Checkout values

- **Priority:** Medium — billing data persistence
- **Type:** State/flow
- **Status:** Ready
- **Certainty:** Confirmed for listed fields; email display is unknown.
- **Source:** Requirements: REQ-REC-005 | Screenshots: `Screenshot 2026-11-26 211539.png` | Known defect: None
- **Preconditions:** Order placed in TC-029; Order received is open.
- **Test data:** Synthetic name, company, street, city, country, phone, and email from TC-029.
- **Steps:**
  1. Locate Billing address on Order received.
  2. Compare displayed name, company, street, city, country, and phone with TC-029.
  3. Record whether email is displayed.
- **Expected result:**
  - After step 2: displayed fields match the values entered at Checkout.
  - After step 3: record email visibility; the source marks email as TBD, so do not fail solely because it is absent.
- **Notes:** State/address-line presentation may be formatted across multiple lines; compare values, not line breaks.

### TC-041 — Explore uniqueness and ordering of successive order numbers

- **Priority:** Low — order reference integrity
- **Type:** Exploratory
- **Status:** Ready – verify
- **Certainty:** Assumption — numbers are expected to be unique and increase.
- **Source:** Requirements: REQ-REC-006 | Screenshots: `Screenshot 2026-11-26 211539.png` | Known defect: None
- **Preconditions:** Demo site; ability to place two authorized test orders.
- **Test data:** Use synthetic data from TC-029 for both orders.
- **Steps:**
  1. Place the first test order and record its order number.
  2. Place the second test order and record its order number.
  3. Compare the two order numbers.
- **Expected result:**
  - After step 3: numbers are distinct and the second is greater than the first (assumption).
- **Notes:** If numbering is non-sequential but unique, record actual behavior and ask QA to confirm the intended rule.

### TC-042 — Explore persistence and display location of Order notes

- **Priority:** Low — order-note persistence
- **Type:** Exploratory
- **Status:** Blocked: clarification
- **Certainty:** Unknown — persistence is TBD and the verification location is unspecified/out of scope.
- **Source:** Requirements: REQ-REC-007 | Screenshots: `Screenshot 2026-11-26 211045.png`, `Screenshot 2026-11-26 211539.png` | Known defect: None
- **Preconditions:** Demo site; authorized means to inspect saved order notes are identified.
- **Test data:** Unique non-sensitive note `QA delivery note 001` (tester-chosen).
- **Steps:**
  1. Enter the test note in Order notes.
  2. Place the order.
  3. Inspect the order through an authorized verification view.
- **Expected result:**
  - After step 3: record whether the note was saved and where; expected persistence is not confirmed.
- **Notes:** Admin order management is excluded from scope; obtain a non-admin verification approach or clarify scope before execution.

### TC-043 — Error notices and informational banners use observed styling

- **Priority:** Low — notice readability
- **Type:** UI checklist
- **Status:** Ready
- **Certainty:** Confirmed
- **Source:** Requirements: REQ-NFR-001 | Screenshots: `Screenshot 2026-11-26 210416.png`, `Screenshot 2026-11-26 210750.png`, `Screenshot 2026-11-26 211139.png`, `Screenshot 2026-11-26 211351.png`, `Screenshot 2026-11-26 211417.png` | Known defect: None
- **Preconditions:** Reproduce invalid coupon, required-field error, empty Cart, login panel, and coupon panel states as needed.
- **Test data:** Invalid coupon `123`; other data as specified in the corresponding cases.
- **Steps:**
  1. Trigger the invalid coupon notice.
  2. Trigger the required-field validation notice.
  3. Open the empty Cart state.
  4. Expand the login and coupon information panels.
- **Expected result:**
  - After steps 1–2: error notices are red and show an alert icon.
  - After steps 3–4: empty-cart and login/coupon informational banners use the observed dark styling.
- **Notes:** Styling is checked against the observed screenshots, not pixel-exact measurements.

### TC-044 — Application and Checkout are served over HTTPS

- **Priority:** Medium — transport security
- **Type:** UI checklist
- **Status:** Ready
- **Certainty:** Confirmed
- **Source:** Requirements: REQ-NFR-002 | Screenshots: `Screenshot 2026-11-26 205924.png`, `Screenshot 2026-11-26 211045.png` | Known defect: None
- **Preconditions:** Browser access to the application.
- **Test data:** Application URL `https://actp1.csc.edu.vn/`.
- **Steps:**
  1. Open the application URL.
  2. Navigate to Checkout using an item in Cart.
  3. Check the final browser URL scheme on both pages.
- **Expected result:**
  - After step 3: application and Checkout URLs use HTTPS.
- **Notes:** Report any HTTP final URL or insecure redirect.

### TC-045 — Checkout input sanitization needs an approved security test plan

- **Priority:** Medium — input handling requirement
- **Type:** Exploratory
- **Status:** Blocked: clarification
- **Certainty:** Assumption — sanitization is required, but safe test inputs and acceptance criteria are not supplied.
- **Source:** Requirements: REQ-NFR-003 | Screenshots: None | Known defect: None
- **Preconditions:** An approved security test plan for the non-production demo environment is available.
- **Test data:** None until the approved test plan defines safe inputs.
- **Steps:**
  1. Obtain QA/security approval for the test method and input set.
  2. Execute only the approved plan.
  3. Record how submitted values are stored and displayed using the authorized verification method.
- **Expected result:**
  - After step 3: behavior is assessed against approved criteria; no acceptance result can be asserted from the current source alone.
- **Notes:** No attack strings or security payloads are included in this functional test suite.

### TC-046 — Desktop and mobile Checkout usability requires criteria

- **Priority:** Medium — supported-device usability
- **Type:** Exploratory
- **Status:** Blocked: clarification
- **Certainty:** Unknown — only desktop Chrome was observed; supported devices and usability criteria are unspecified.
- **Source:** Requirements: REQ-NFR-004 | Screenshots: `Screenshot 2026-11-26 211045.png` | Known defect: None
- **Preconditions:** Approved device/browser matrix and usability criteria.
- **Test data:** None
- **Steps:**
  1. Open Checkout on each approved desktop and mobile configuration.
  2. Attempt to complete the agreed checkout actions.
  3. Record blocked controls, clipped content, and interaction issues against the approved criteria.
- **Expected result:**
  - After step 3: results are recorded per configuration; the source does not define measurable pass/fail criteria.
- **Notes:** Confirm supported browsers/devices and responsive acceptance criteria.

### TC-047 — Explore quantity boundaries and unsupported values

- **Priority:** Medium — quantity input robustness
- **Type:** Exploratory
- **Status:** Blocked: clarification
- **Certainty:** Unknown — minimum/maximum, stock limits, and invalid-value handling are unspecified.
- **Source:** Requirements: REQ-ATC-002 | Screenshots: `Screenshot 2026-11-26 210009.png` | Known defect: None
- **Preconditions:** Guest; product detail page open; quantity control is available.
- **Test data:** `0`, `-1`, `1`, `2`, `999`, and non-numeric text where the control permits entry.
- **Steps:**
  1. Enter each probe value separately.
  2. Attempt to add the product to Cart.
  3. Record the accepted value, message, and resulting Cart quantity.
- **Expected result:**
  - After step 3: record actual behavior only; no range or stock limit is asserted.
- **Notes:** Define permitted minimum, maximum, stock policy, and handling of non-numeric values before marking outcomes pass/fail.

### TC-048 — Sale price is used as the Cart unit price

- **Priority:** High — sale price affects order value
- **Type:** Calculation
- **Status:** Ready – verify
- **Certainty:** Assumption — sale-price use in Cart is assumed by the source.
- **Source:** Requirements: REQ-ATC-004 | Screenshots: `Screenshot 2026-11-26 205948.png`, `Screenshot 2026-11-26 210231.png` | Known defect: None
- **Preconditions:** Guest; empty Cart; Bold Statement Graphic Tee is available.
- **Test data:** Bold Statement Graphic Tee × `1`; regular price `$18.00`, sale price `$15.00` (from spec).
- **Steps:**
  1. Open Bold Statement Graphic Tee.
  2. Record the regular and sale prices.
  3. Click Add to cart.
  4. Open Cart.
  5. Compare the Cart unit price and line Subtotal with the product page sale price.
- **Expected result:**
  - After step 2: regular price `$18.00` is struck through and sale price is `$15.00`.
  - After step 5: Cart unit price and line Subtotal are `$15.00`.
- **Notes:** If Cart uses another price, record both values and report the assumption mismatch for QA review.

## Coverage matrix

Coverage denominator: **53 in-scope, testable requirement IDs**. REQ-BIL-007 reports unspecified field-length/character rules rather than an acceptance behavior, so it is recorded as a gap and excluded from the denominator. A requirement can be designed and mapped while still having no executable case.

| Source ID | Requirement | Certainty | Case IDs | Executable? | Gap |
|---|---|---|---|---|---|
| REQ-ATC-001 | Product detail displays name, price, description, category, quantity default, and Add to cart | Confirmed | TC-001 | Yes | None |
| REQ-ATC-002 | Quantity can be set; limits/invalid handling unspecified | Mixed | TC-003, TC-047 | Yes | Bounds/stock behavior needs clarification |
| REQ-ATC-003 | Cart badge shows product count; line-vs-unit meaning unspecified | Mixed | TC-004, TC-005 | Yes | Multi-item badge semantics unknown |
| REQ-ATC-004 | Sale display and sale price use | Mixed | TC-002, TC-048 | Yes | Cart pricing expectation is assumed |
| REQ-ATC-005 | Mini-cart contents and navigation | Confirmed | TC-006, TC-007, TC-008 | Yes | None |
| REQ-ATC-006 | Mini-cart Subtotal equals line-item sum; OBS-01 contrary value recorded | Assumption / known defect | TC-009 | Yes | Reproduce and report OBS-01 |
| REQ-CART-001 | Cart row fields and editable quantity | Confirmed | TC-010 | Yes | None |
| REQ-CART-002 | Remove item updates Cart and badge | Assumption | TC-011 | Yes | Verify assumption |
| REQ-CART-003 | Update cart changes quantity and totals; OBS-02 contrary behavior recorded | Confirmed requirement / known defect | TC-012 | Yes | Reproduce and report OBS-02 |
| REQ-CART-004 | Cart coupon controls | Confirmed | TC-013, TC-014 | Yes | None |
| REQ-CART-005 | Invalid cart coupon exact error; totals unchanged | Confirmed | TC-013 | Yes | None |
| REQ-CART-006 | Valid cart coupon applies discount | Assumption / TBD | TC-014 | Yes — Needs data | Valid code and discount rules |
| REQ-CART-007 | Cart totals show Subtotal and Total; no fee rows observed | Confirmed | TC-015 | Yes | Country/configuration scope open |
| REQ-CART-008 | Proceed to checkout navigates to `/checkout/` | Confirmed | TC-016 | Yes | None |
| REQ-CART-009 | Empty Cart message, Return to shop, badge 0 | Confirmed | TC-011, TC-017, TC-029 | Yes | Return button destination not specified |
| REQ-CHK-001 | Checkout title and Billing details / Your order sections | Confirmed | TC-019 | Yes | None |
| REQ-CHK-002 | Required and optional markers | Confirmed | TC-019 | Yes | None |
| REQ-CHK-003 | Empty Cart prevents order on direct Checkout | Assumption / TBD | TC-018 | Yes | Confirm exact empty-cart presentation |
| REQ-LOGIN-001 | Returning customer banner expands login text | Confirmed | TC-020 | Yes | None |
| REQ-LOGIN-002 | Login fields, eye icon, Remember me default, controls | Confirmed | TC-021 | Yes | None |
| REQ-LOGIN-003 | Valid login keeps Cart and prefills details | Assumption | TC-022 | Yes — Needs data | Registered account credentials/profile |
| REQ-LOGIN-004 | Invalid/empty login notice, stays on Checkout, Cart intact | Assumption / TBD | TC-023 | Yes | Exact wording is unspecified |
| REQ-CPN-001 | Checkout coupon panel and controls | Confirmed | TC-024 | Yes | None |
| REQ-CPN-002 | Invalid Checkout coupon notice; summary unchanged | Assumption | TC-025 | Yes | Verify Checkout-specific behavior |
| REQ-CPN-003 | Valid Checkout coupon applies discount | Assumption / TBD | TC-026 | Yes — Needs data | Valid code and discount rules |
| REQ-BIL-001 | Required fields must be populated | Confirmed | TC-027, TC-028 | Yes | None |
| REQ-BIL-002 | Missing First/Last name notice and red labels | Confirmed | TC-027, TC-028 | Yes | None |
| REQ-BIL-003 | Same required-field message for other fields | Assumption | TC-027, TC-028 | Yes | Verify exact messages |
| REQ-BIL-004 | Invalid email, phone, ZIP rejected | Assumption / TBD | TC-030 | Yes | Exact validation rules/messages |
| REQ-BIL-005 | Country updates state/postcode fields; totals unchanged | Assumption | TC-031, TC-032 | Yes | Country default and postcode rules |
| REQ-BIL-006 | Create-account behavior/password/existing-email case | Assumption / TBD | TC-033, TC-034 | Yes — Needs data for existing-email case | Verify registration behavior; existing account |
| REQ-BIL-007 | Maximum lengths and allowed characters unspecified | Unknown | None | No | Requirements needed; excluded from testable denominator |
| REQ-BIL-008 | No ship-to-different-address or Terms checkbox observed | Confirmed | TC-019 | Yes | None |
| REQ-ORD-001 | Checkout order lines, quantities, line subtotals | Confirmed | TC-029, TC-039 | Yes | Multi-item arithmetic also relies on assumed price propagation |
| REQ-ORD-002 | No shipping/tax observed; total is subtotal less discounts | Mixed | TC-015, TC-029, TC-031 | Yes | Other-country/configuration fee behavior open |
| REQ-PAY-001 | COD only, selected, with specified description | Confirmed | TC-029, TC-035 | Yes | None |
| REQ-PAY-002 | Privacy notice appears above button | Confirmed | TC-036 | Yes | None |
| REQ-PAY-003 | Place order button displayed below notice | Confirmed | TC-036 | Yes | None |
| REQ-PLC-001 | Valid order redirects to Order received | Confirmed | TC-029 | Yes | None |
| REQ-PLC-002 | Successful order empties Cart | Confirmed | TC-029 | Yes | None |
| REQ-PLC-003 | Invalid submission stays on Checkout, shows notice, preserves values | Mixed | TC-027, TC-037 | Yes | Preservation is assumed |
| REQ-PLC-004 | Repeated Place order does not create duplicates | Assumption / TBD | TC-038 | No | Duplicate verification access/expected behavior |
| REQ-PLC-005 | Order uses Cart prices/quantities/discounts | Assumption | TC-029, TC-039 | Yes | Discount path depends on valid coupon |
| REQ-REC-001 | Exact Order received confirmation | Confirmed | TC-029, TC-039 | Yes | None |
| REQ-REC-002 | Overview contains order number, date, total, payment method | Confirmed | TC-029, TC-039 | Yes | None |
| REQ-REC-003 | COD instructions displayed | Confirmed | TC-039 | Yes | None |
| REQ-REC-004 | Order details values match placed order | Confirmed / assumption for calculation | TC-029, TC-039 | Yes | None for no-coupon flow |
| REQ-REC-005 | Billing address reflects submitted data; email TBD | Mixed | TC-029, TC-040 | Yes | Email inclusion remains open |
| REQ-REC-006 | Order numbers unique and increasing | Assumption | TC-041 | Yes | Verify sequence expectation |
| REQ-REC-007 | Order notes saved; display location unknown | Unknown / TBD | TC-042 | No | Persistence criteria and authorized verification path |
| REQ-NFR-001 | Error/info notice styling | Confirmed | TC-043 | Yes | None |
| REQ-NFR-002 | HTTPS | Confirmed | TC-044 | Yes | None |
| REQ-NFR-003 | Inputs sanitized against script/SQL injection | Assumption | TC-045 | No | Approved safe test plan and criteria required |
| REQ-NFR-004 | Desktop/mobile usability | Unknown / TBD | TC-046 | No | Device matrix and measurable criteria required |

### Coverage numbers

- **Designed:** 53/53 (100%) testable requirements map to at least one case, including exploratory/blocked cases.
- **Executable:** 49/53 (92.5%) have at least one `Ready`, `Ready – verify`, or `Needs data` case. `Needs data` cases count as executable by the agreed status definition but cannot run until the named data is obtained.
- **Gaps:** 4 requirements have no executable case: REQ-PLC-004 (duplicate-order verification), REQ-REC-007 (order-note verification), REQ-NFR-003 (approved security test plan), and REQ-NFR-004 (device matrix/criteria). REQ-BIL-007 is separately excluded as non-testable until requirements define the limits/characters.

## Flow, depth, and quality checks

- **Happy path:** TC-029 exercises add-to-cart through Checkout, order confirmation, and empty Cart in one end-to-end flow.
- **Alternate entry points:** mini-cart Checkout (TC-008), cart icon/View cart (TC-007), and Cart Proceed to checkout (TC-016) are covered.
- **Depth:** multi-item arithmetic (TC-029), quantity update known defect (TC-012), invalid coupon on Cart and Checkout (TC-013, TC-025), empty and individual missing required fields (TC-027, TC-028), invalid formats (TC-030), country transition (TC-031), repeated order submit (TC-038), and post-order state (TC-029) are covered.
- **Known defects:** OBS-01 (TC-009) and OBS-02 (TC-012) retain the required behavior as expected results and identify the observed outcomes to report.
- **Quality:** 48 unique IDs; cases include preconditions, concrete or explicitly-placeholder test data, one user action per numbered step, observable expected results, and requirements/screenshot references where used. No personal data from screenshots is reused.
- **Limitations:** no live execution against the application was performed. Screenshots document existing observed states; they do not prove current runtime behavior. Test data for coupon/account-dependent cases and QA confirmation for assumptions remain outstanding.

## Gaps and open questions

1. What valid coupon and discount rules are available for the demo environment (eligibility, amount/type, expiry, stacking)?
2. What quantity minimum/maximum, stock limit, and invalid-value behavior are expected? Does the cart badge count lines or total units?
3. Are removal, sale-price propagation, Checkout coupon behavior, empty-Cart Checkout handling, login behavior, and field-preservation behavior still correct?
4. What validation formats/messages apply to email, phone, and each country's postcode?
5. Is Country / Region geo-detected or persisted, and which default should be expected?
6. What are account-creation password rules, and how should checkout behave for an already-registered email?
7. Can any country/configuration add shipping or tax?
8. What is the approved way to verify duplicate orders and saved Order notes without using out-of-scope admin access?
9. Should an email address appear in the Order received Billing address?
10. Are order numbers required to be sequential, or merely unique?
11. What security test plan and safe acceptance criteria apply to input sanitization?
12. Which mobile/desktop browsers and measurable responsive usability criteria are supported?
13. What field length and allowed-character rules apply (REQ-BIL-007)?

## Jira publication and verification

- Project: `APS`; issue type: `Task`; labels: `test-case`, `checkout`; priority follows each case.
- Published all 41 cases marked `Ready`, `Ready – verify`, or `Needs data`.
- Excluded blocked cases: TC-005, TC-032, TC-038, TC-042, TC-045, TC-046, TC-047.
- Read-back verification checked project, issue type, summary, and description content (case ID, source references, steps, and expected result). All 41 matched.

| Case | Jira issue | Verification |
|---|---|---|
| TC-001 | [APS-1](https://haigiang90-1797752151487.atlassian.net/browse/APS-1) | Verified |
| TC-002 | [APS-2](https://haigiang90-1797752151487.atlassian.net/browse/APS-2) | Verified |
| TC-003 | [APS-3](https://haigiang90-1797752151487.atlassian.net/browse/APS-3) | Verified |
| TC-004 | [APS-4](https://haigiang90-1797752151487.atlassian.net/browse/APS-4) | Verified |
| TC-006 | [APS-5](https://haigiang90-1797752151487.atlassian.net/browse/APS-5) | Verified |
| TC-007 | [APS-6](https://haigiang90-1797752151487.atlassian.net/browse/APS-6) | Verified |
| TC-008 | [APS-7](https://haigiang90-1797752151487.atlassian.net/browse/APS-7) | Verified |
| TC-009 | [APS-8](https://haigiang90-1797752151487.atlassian.net/browse/APS-8) | Verified |
| TC-010 | [APS-9](https://haigiang90-1797752151487.atlassian.net/browse/APS-9) | Verified |
| TC-011 | [APS-10](https://haigiang90-1797752151487.atlassian.net/browse/APS-10) | Verified |
| TC-012 | [APS-11](https://haigiang90-1797752151487.atlassian.net/browse/APS-11) | Verified |
| TC-013 | [APS-12](https://haigiang90-1797752151487.atlassian.net/browse/APS-12) | Verified |
| TC-014 | [APS-13](https://haigiang90-1797752151487.atlassian.net/browse/APS-13) | Verified |
| TC-015 | [APS-14](https://haigiang90-1797752151487.atlassian.net/browse/APS-14) | Verified |
| TC-016 | [APS-15](https://haigiang90-1797752151487.atlassian.net/browse/APS-15) | Verified |
| TC-017 | [APS-16](https://haigiang90-1797752151487.atlassian.net/browse/APS-16) | Verified |
| TC-018 | [APS-17](https://haigiang90-1797752151487.atlassian.net/browse/APS-17) | Verified |
| TC-019 | [APS-18](https://haigiang90-1797752151487.atlassian.net/browse/APS-18) | Verified |
| TC-020 | [APS-19](https://haigiang90-1797752151487.atlassian.net/browse/APS-19) | Verified |
| TC-021 | [APS-20](https://haigiang90-1797752151487.atlassian.net/browse/APS-20) | Verified |
| TC-022 | [APS-21](https://haigiang90-1797752151487.atlassian.net/browse/APS-21) | Verified |
| TC-023 | [APS-22](https://haigiang90-1797752151487.atlassian.net/browse/APS-22) | Verified |
| TC-024 | [APS-23](https://haigiang90-1797752151487.atlassian.net/browse/APS-23) | Verified |
| TC-025 | [APS-24](https://haigiang90-1797752151487.atlassian.net/browse/APS-24) | Verified |
| TC-026 | [APS-25](https://haigiang90-1797752151487.atlassian.net/browse/APS-25) | Verified |
| TC-027 | [APS-26](https://haigiang90-1797752151487.atlassian.net/browse/APS-26) | Verified |
| TC-028 | [APS-27](https://haigiang90-1797752151487.atlassian.net/browse/APS-27) | Verified |
| TC-029 | [APS-28](https://haigiang90-1797752151487.atlassian.net/browse/APS-28) | Verified |
| TC-030 | [APS-29](https://haigiang90-1797752151487.atlassian.net/browse/APS-29) | Verified |
| TC-031 | [APS-30](https://haigiang90-1797752151487.atlassian.net/browse/APS-30) | Verified |
| TC-033 | [APS-31](https://haigiang90-1797752151487.atlassian.net/browse/APS-31) | Verified |
| TC-034 | [APS-32](https://haigiang90-1797752151487.atlassian.net/browse/APS-32) | Verified |
| TC-035 | [APS-33](https://haigiang90-1797752151487.atlassian.net/browse/APS-33) | Verified |
| TC-036 | [APS-34](https://haigiang90-1797752151487.atlassian.net/browse/APS-34) | Verified |
| TC-037 | [APS-35](https://haigiang90-1797752151487.atlassian.net/browse/APS-35) | Verified |
| TC-039 | [APS-36](https://haigiang90-1797752151487.atlassian.net/browse/APS-36) | Verified |
| TC-040 | [APS-37](https://haigiang90-1797752151487.atlassian.net/browse/APS-37) | Verified |
| TC-041 | [APS-38](https://haigiang90-1797752151487.atlassian.net/browse/APS-38) | Verified |
| TC-043 | [APS-39](https://haigiang90-1797752151487.atlassian.net/browse/APS-39) | Verified |
| TC-044 | [APS-40](https://haigiang90-1797752151487.atlassian.net/browse/APS-40) | Verified |
| TC-048 | [APS-41](https://haigiang90-1797752151487.atlassian.net/browse/APS-41) | Verified |

**Approval state:** QA approved this exact case set and explicitly authorized creation of the listed Tasks in APS. No live application testing was performed.
