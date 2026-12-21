# Checkout Requirement Specification

**Application:** ACTP Clothes Shop (AGEST) – https://actp1.csc.edu.vn/ | **Platform:** WooCommerce + Neve theme | **Version:** 1.1 (reverse-engineered; defects confirmed, assumptions agreed) | **Date:** 26 Nov 2026

**Source:** manual exploration of the demo site + 13 screenshots (home, shop, product detail, mini cart, cart, invalid coupon, update-cart error, empty cart, checkout, validation error, login panel, coupon panel, order received).

## 1. Purpose and scope

This document describes the expected behavior of the Checkout function, reconstructed from observation because the site has no official requirement. It is the input for test case design.

**In scope:** Add to cart (entry point), mini cart, Cart page, Checkout page (login, coupon, billing form, order summary, payment), Place order, Order received page.

**Out of scope:** product search/sorting, My account management, admin order management, email notifications, real payment gateways, performance and load.

**Source tags used below:**

- **\[OBS\]** – directly observed by the tester or visible in a screenshot.
- **\[ASSUMPTION\]** – agreed working assumption based on standard WooCommerce behavior; verify the actual result during test execution.
- **\[TBD\]** – unknown; needs clarification or exploration.

## 2. Actors and preconditions

| Actor | Description |
| --- | --- |
| Guest | Not logged in; can check out without an account \[OBS\] |
| Registered user | Logs in from the Checkout page or My account \[OBS: login panel exists\] |

**Environment notes \[OBS\]:** the site is a training demo – *no orders are fulfilled*, and data is reset weekly on Saturday at 01:00 AM. Payment is Cash on Delivery only.

## 3. Happy path (end-to-end flow)

1. On Home or Shop page, click a product. \[OBS\]
2. On the product detail page, select a quantity and click **Add to cart**. \[OBS\]
3. The cart icon badge shows the number of products in the cart. \[OBS\]
4. Click the cart icon: the user is redirected to the Cart page. Alternatively, hover over the cart icon to open the mini cart, then click **View cart** (redirects to the Cart page) or **Checkout** (redirects to the Checkout page). \[OBS – confirmed\]
5. On the Cart page, click **Proceed to checkout**. \[OBS\]
6. The Checkout page shows the Billing details form and the order summary. \[OBS\]
7. Enter valid data and click **Place order**; the user is redirected to the Order received page. \[OBS\]
8. The cart is emptied (badge 0, “Your cart is currently empty.”). \[OBS – screenshot sequence\]

## 4. Functional requirements

### 4.1 Product detail and Add to cart

| ID | Requirement | Source |
| --- | --- | --- |
| REQ-ATC-001 | The product detail page shows name, price, description, category, a quantity input (default 1) and an **Add to cart** button. | OBS |
| REQ-ATC-002 | The user can set the quantity before adding to cart. Allowed range (min/max/stock limit, non-numeric, 0, negative) is not specified. | OBS / TBD |
| REQ-ATC-003 | After adding, the cart icon badge shows the number of products in the cart. Whether it counts lines or total quantity is not specified. | OBS / TBD |
| REQ-ATC-004 | Products on sale display the regular price struck through and the sale price (e.g. Bold Statement Graphic Tee: $18.00 → $15.00); the sale price is used in the cart. | OBS / ASSUMPTION |
| REQ-ATC-005 | Hovering over the cart icon opens a mini cart showing product image, name, quantity × unit price, a remove (×) icon, **Subtotal**, and buttons **View cart** and **Checkout**. Clicking the cart icon redirects to the Cart page; **View cart** redirects to the Cart page; **Checkout** redirects to the Checkout page. | OBS |
| REQ-ATC-006 | The mini cart Subtotal equals the sum of the line items. Observed: it shows $30.00 for 1 × $35.00 – confirmed defect (OBS-01). | ASSUMPTION – violated, confirmed defect (OBS-01) |

### 4.2 Cart page (/cart/)

| ID | Requirement | Source |
| --- | --- | --- |
| REQ-CART-001 | The cart table lists, per item: remove (×) icon, thumbnail, product name (link), Price, Quantity (editable input), Subtotal. | OBS |
| REQ-CART-002 | Clicking the remove (×) icon removes the item and updates the cart and badge. | ASSUMPTION |
| REQ-CART-003 | **Update cart** applies the changed quantity and recalculates Subtotal and Total. Observed: changing the quantity and clicking Update cart shows the error `Sorry, we are currently experiencing technical difficulties with our cart system. Please try again later.` and the quantity is not updated. This contradicts the expected behavior and is a confirmed defect (OBS-02). | OBS – confirmed defect (OBS-02) |
| REQ-CART-004 | The cart provides a **Coupon code** field and an **Apply coupon** button. | OBS |
| REQ-CART-005 | An invalid coupon shows the error `Coupon "123" does not exist!` (the entered code is echoed) and totals remain unchanged. | OBS |
| REQ-CART-006 | A valid coupon shows “Coupon code applied successfully.”, adds a coupon row with the discount amount to Cart totals and reduces Total by that amount. Test data: \<VALID\_COUPON> (to be provided by the tester). | ASSUMPTION / TBD |
| REQ-CART-007 | **Cart totals** shows Subtotal and Total. No shipping or tax rows are displayed. | OBS |
| REQ-CART-008 | **Proceed to checkout** navigates to /checkout/. | OBS |
| REQ-CART-009 | With an empty cart the page shows `Your cart is currently empty.` and a **Return to shop** button; the badge shows 0. | OBS |

### 4.3 Checkout page – general (/checkout/)

| ID | Requirement | Source |
| --- | --- | --- |
| REQ-CHK-001 | The page is titled CHECKOUT and has two sections: **Billing details** (left) and **Your order** (right). | OBS |
| REQ-CHK-002 | Required fields are marked with a red asterisk (\*); optional fields are labelled “(optional)”. | OBS |
| REQ-CHK-003 | Opening /checkout/ with an empty cart does not allow an order to be placed (redirect to cart or empty-cart message). | ASSUMPTION / TBD |

### 4.4 Returning customer login

| ID | Requirement | Source |
| --- | --- | --- |
| REQ-LOGIN-001 | A banner “Returning customer? **Click here to login**” expands a login panel with the text “If you have shopped with us before, please enter your details below. If you are a new customer, please proceed to the Billing section.” | OBS |
| REQ-LOGIN-002 | The login panel contains **Username or email**\* , **Password**\* (with show/hide eye icon), **Remember me** checkbox (unchecked by default), **Login** button and **Lost your password?** link. | OBS |
| REQ-LOGIN-003 | A valid login keeps the cart, returns to Checkout and pre-fills saved billing details. | ASSUMPTION |
| REQ-LOGIN-004 | Invalid or empty credentials show an error notice and the user stays on Checkout with the cart intact. Exact wording to be confirmed during execution. | ASSUMPTION / TBD |

### 4.5 Coupon on Checkout

| ID | Requirement | Source |
| --- | --- | --- |
| REQ-CPN-001 | A banner “Have a coupon? **Click here to enter your code**” expands a panel with the text “If you have a coupon code, please apply it below.”, a **Coupon code** field and an **Apply coupon** button. | OBS |
| REQ-CPN-002 | An invalid coupon shows the error Coupon "\<code>" does not exist! and the order summary stays unchanged (same wording as the Cart page). | ASSUMPTION |
| REQ-CPN-003 | A valid coupon shows “Coupon code applied successfully.”, adds a discount row to Your order and reduces Total by that amount. | ASSUMPTION / TBD |

### 4.6 Billing details form

| Field | Type | Required | Default / placeholder | Source |
| --- | --- | --- | --- | --- |
| First name | Text | Yes | Empty | OBS |
| Last name | Text | Yes | Empty | OBS |
| Company name | Text | No | Empty | OBS |
| Country / Region | Dropdown | Yes | United States (US) (a Vietnam default was also seen in another session) | OBS |
| Street address | Text | Yes | Placeholder: House number and street name | OBS |
| Apartment, suite, unit | Text | No | Placeholder: Apartment, suite, unit, etc. (optional) | OBS |
| Town / City | Text | Yes | Empty | OBS |
| State | Dropdown | Yes | California (when Country = US). For other countries the list changes to that country’s states/provinces; for countries without states (e.g. Vietnam, whose order confirmation shows no state) the field is hidden or optional. | OBS / ASSUMPTION |
| ZIP Code | Text | Yes | Empty; label “ZIP Code” for US and “Postcode / ZIP” for other countries; format validated per country | OBS / ASSUMPTION |
| Phone | Text | Yes | Empty | OBS |
| Email address | Text | Yes | Empty | OBS |
| Create an account? | Checkbox | No | Unchecked | OBS |
| Order notes | Textarea | No | Placeholder: Notes about your order, e.g. special notes for delivery. | OBS |

| ID | Requirement | Source |
| --- | --- | --- |
| REQ-BIL-001 | All fields marked required must be filled before an order can be placed. | OBS |
| REQ-BIL-002 | Leaving required fields blank and clicking **Place order** shows a red notice at the top of the page listing one message per missing field, in the format `Billing <Field name> is a required field.` (observed: `Billing First name is a required field.` and `Billing Last name is a required field.`); the label of each invalid field turns red. | OBS |
| REQ-BIL-003 | The same message format applies to the other required fields (Street address, Town / City, State, ZIP Code, Phone, Email address). | ASSUMPTION |
| REQ-BIL-004 | Invalid values are rejected with an error notice. Assumed messages: “Billing Email address is not a valid email address.”, “Billing Phone is not a valid phone number.”, “Billing ZIP Code is not a valid postcode / ZIP.” (US ZIP: 5 digits or ZIP+4). Exact wording to be confirmed during execution. | ASSUMPTION / TBD |
| REQ-BIL-005 | Changing Country reloads the State list (US: required State dropdown; countries without states: no State field), switches the ZIP label to “Postcode / ZIP” for non-US countries and applies that country’s postcode validation. Totals do not change (no shipping or tax). | ASSUMPTION |
| REQ-BIL-006 | Ticking **Create an account?** shows a required account password field. On Place order an account is created with the order email and the user is logged in. A blank password shows an error; an already-registered email shows “An account is already registered with your email address. Please log in.” | ASSUMPTION / TBD |
| REQ-BIL-007 | Maximum field lengths and allowed characters (special characters, HTML/script input) are not specified. | TBD |
| REQ-BIL-008 | No “Ship to a different address” option and no Terms & Conditions checkbox were observed. | OBS |

### 4.7 Order summary and payment

| ID | Requirement | Source |
| --- | --- | --- |
| REQ-ORD-001 | **Your order** lists each product as `<name> × <qty>` with its line Subtotal, followed by **Subtotal** and **Total**. | OBS |
| REQ-ORD-002 | No shipping fee or tax rows are displayed; Total equals Subtotal minus any discount. | OBS / ASSUMPTION |
| REQ-PAY-001 | The only payment method is **Cash on Delivery (COD)**, selected by default, with a description: “Pay for your order in cash when it is delivered to your doorstep. This convenient and secure payment method allows you to inspect the product before making the payment, ensuring peace of mind for your purchase.” | OBS |
| REQ-PAY-002 | A privacy notice is shown above the button: “Your personal data will be used to process your order, support your experience throughout this website, and for other purposes described in our privacy policy.” | OBS |
| REQ-PAY-003 | A **Place order** button is displayed below the notice. | OBS |

### 4.8 Place order

| ID | Requirement | Source |
| --- | --- | --- |
| REQ-PLC-001 | With valid data, **Place order** creates the order and redirects to the Order received page. | OBS |
| REQ-PLC-002 | After a successful order the cart is emptied. | OBS |
| REQ-PLC-003 | With invalid data the user stays on Checkout, sees the error notice (REQ-BIL-002), and entered values are preserved. | OBS / ASSUMPTION |
| REQ-PLC-004 | Clicking **Place order** repeatedly must not create duplicate orders. | ASSUMPTION / TBD |
| REQ-PLC-005 | The order uses the prices and quantities from the cart, including discounts. | ASSUMPTION |

### 4.9 Order received page

| ID | Requirement | Source |
| --- | --- | --- |
| REQ-REC-001 | The page shows `Thank you. Your order has been received.` | OBS |
| REQ-REC-002 | An order overview shows **Order number** (e.g. 888), **Date** (e.g. November 26, 2026), **Total** and **Payment method** (Cash on Delivery (COD)). | OBS |
| REQ-REC-003 | A Cash on Delivery instruction paragraph is displayed. | OBS |
| REQ-REC-004 | **Order details** lists `<product> × <qty>` with line total, **Subtotal**, **Payment method** and **Total**; the values match the order placed. | OBS |
| REQ-REC-005 | **Billing address** shows the entered name, company, street, city, country and phone; email is expected as well. | OBS / TBD |
| REQ-REC-006 | Order numbers are unique and increase with each new order. | ASSUMPTION |
| REQ-REC-007 | Order notes entered at checkout are saved with the order (display location unknown). | TBD |

## 5. Non-functional and UI requirements

| ID | Requirement | Source |
| --- | --- | --- |
| REQ-NFR-001 | Error notices are red with an alert icon; info banners (login, coupon, empty cart) are dark. | OBS |
| REQ-NFR-002 | The site is served over HTTPS. | OBS |
| REQ-NFR-003 | Checkout inputs must be sanitized against script/SQL injection. | ASSUMPTION |
| REQ-NFR-004 | Layout is usable on desktop and mobile browsers; only desktop Chrome was observed. | TBD |

## 6. Reference data

**Products seen (9 total):**

| Product | Price |
| --- | --- |
| Bold Statement Graphic Tee | $18.00 → $15.00 (sale) |
| Classic Striped Knit Blouse | $45.00 |
| Floral Elegance Sun Hat | $45.00 |
| Golden Glow Ribbed Knit Dress | $15.00 → $12.00 (sale) |
| Midnight Bloom Crochet Dress | $35.00 |
| Radiant One-Shoulder T-Shirt | $335.00 |
| Sophisticated Ribbed Turtleneck Tee | $15.00 → $12.00 (sale) |
| Sophisticated Striped Midi Dress | $400.00 |
| Sunset Glow Utility Dress | $135.00 |

**Coupons:** a valid code is to be provided by the tester as test data (placeholder \<VALID\_COUPON>); `123` is confirmed invalid.

## 7. Confirmed defects and observations

| ID | Observation | Impact |
| --- | --- | --- |
| OBS-01 | Mini cart shows `1 × $35.00` but **Subtotal: $30.00**, while the Cart page shows Subtotal $35.00. | Confirmed defect: price inconsistency (mini cart $30.00 vs Cart page $35.00) |
| OBS-02 | Changing quantity then clicking **Update cart** shows a technical-difficulties error; quantity cannot be updated. | Confirmed defect: cart quantity cannot be changed |
| OBS-03 | Navigation confirmed: clicking the cart icon redirects to the Cart page; hovering opens the mini cart, where Checkout redirects to the Checkout page and **View cart** redirects to the Cart page. | Resolved – no defect |
| OBS-04 | Country defaults to United States in one session and Vietnam in another. | Check whether it is remembered or geo-detected |
| OBS-05 | Shop page text typos: “Defult sorting”, “Showwing 1–8 of 9 results”. | Out of scope, cosmetic |

## 8. Open questions

1. Valid coupon codes and rules (percentage/fixed, expiry, usage limit, minimum spend, stacking): a test code is needed; behavior assumed as in REQ-CART-006.
2. Field length limits and exact validation messages: assumed as in REQ-BIL-004 and REQ-BIL-005; verify during execution.
3. Is a quantity limit or stock limit enforced? What happens above it?
4. Create an account?: behavior assumed as in REQ-BIL-006; verify during execution.
5. Resolved: the Update cart error is a confirmed defect (OBS-02).
6. Is shipping or tax ever calculated for any country?
7. Is a confirmation email sent after the order?
8. How does the system prevent duplicate submissions?
