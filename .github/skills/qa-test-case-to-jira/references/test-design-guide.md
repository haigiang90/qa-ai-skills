# Test design guide

Read this before listing test conditions (workflow step 2) and again before writing steps (step 3).

## 1. Turn each requirement into conditions

Ask of every requirement: which inputs, states, numbers, messages and navigation does it involve? Then use the technique that fits.

| The requirement involves                                          | Technique                              | What to write                                                                                                                                                                                    |
| ----------------------------------------------------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| An input field or validation rule                                 | Equivalence partitions and boundaries  | One valid case, plus one case per _kind_ of invalid input the evidence supports (empty, wrong format, wrong type). Boundaries only where a limit is stated                                       |
| A calculation (totals, discounts, counts)                         | Calculation with non-trivial data      | Use quantity above 1, several items, sale prices and a discount. Work out the expected value from the stated prices and show the arithmetic. Compare the number on every screen where it appears |
| Rules that combine (guest or registered, valid or invalid coupon) | Decision table                         | One case per meaningful combination                                                                                                                                                              |
| A flow or state change (empty, has items, ordered, empty again)   | State transition and end-to-end        | A start-to-finish case, plus each alternate path and entry point the spec names                                                                                                                  |
| An exact message or label                                         | Verbatim check                         | Put the text in the expected result, in quotes                                                                                                                                                   |
| Something displayed                                               | UI checklist                           | One expected bullet per element, and a step that tells the tester where to look                                                                                                                  |
| The spec is silent (limits, repeated actions, unusual input)      | Error guessing, labelled `Exploratory` | Pick a probe value, write "record the actual behaviour" and raise a question. Never assert a limit nobody stated                                                                                 |

Conditions that are commonly missed. The examples come from a shopping flow; translate them to the domain at hand.

- More than one item, and the same item added twice
- A quantity other than 1, and the line and total arithmetic that follows
- Every route to the same result (mini cart and cart page, each entry point), and _using_ the controls the spec says exist (remove, return, links), not only checking they are displayed
- Removing the last item and reaching the empty state
- Each required field missing on its own, several missing together, all missing
- Concrete invalid values for each format rule (for an email: no `@`, no domain, a space)
- What is reset after success (cart emptied, form cleared); Back or refresh behaviour is usually unspecified, so label it `Exploratory`
- Repeating a submit
- Numbers that must agree across screens (mini cart, cart, checkout, confirmation)
- Guest versus signed-in, and each alternate branch of the happy path
- A country, role or locale switch that changes fields or labels

## 2. Write steps a stranger can run

A step is one thing the tester does. What the tester sees goes in the expected result. A tester who has never seen the application should be able to follow the case.

- **Start from a stated state.** Put the URL or menu path, login state and cart or data contents in Preconditions, so step 1 begins from a known place.
- **One action per step.** Navigate, click, type or select. Name the control exactly as it is labelled and give the value typed.
- **Tie observations to steps.** Write expected results as "After step 4: ..." and finish with the final outcome. When a flow has more than about five steps, use a `Step | Expected` table so every checkpoint is visible.
- **Length is a signal.** A functional case usually needs 4 to 10 steps. A one-step case is either a UI checklist, in which case list each element in the expected result, or the steps were compressed, so unfold them ("Complete the required fields" becomes one step per field with its value).
- **Say how to reset.** If later cases depend on state, say how to return to the starting state.

**Thin (avoid):**

```
Steps: 1. Inspect the coupon area.
Expected: Coupon code input and Apply coupon button are present.
```

**Executable:**

```
Preconditions: Guest. Cart contains "Bold Statement Graphic Tee" × 1.
Steps:
  1. Click the cart icon in the header.
  2. On the Cart page, scroll to the area below the item table.
  3. Find the coupon section.
Expected:
  - After step 3: a "Coupon code" field is displayed.
  - After step 3: an "Apply coupon" button is displayed next to it.
```

## 3. Split or parameterize

- One behaviour per case. A case whose steps say "repeat for each field" is a data table or several cases.
- Variants of the same behaviour with different data go in one case with a data table: one row per value, each with its own expected message.
- Different behaviours, or different expected outcomes, get separate cases. Combining "hover shows contents", "View cart navigates" and "Checkout navigates" in one case hides which part failed.

Data table example:

| #   | Email value        | Expected                                                       |
| --- | ------------------ | -------------------------------------------------------------- |
| 1   | `anna.example.com` | Order is not placed; an error about the email address is shown |
| 2   | `anna@`            | same                                                           |
| 3   | `anna@example`     | same                                                           |

When the spec gives an exact message, use it; when it only says "an error", describe the outcome and mark the wording as to be confirmed.

## 4. Assumptions and unknowns

- If the spec states an expected result and tags it as an agreed assumption, write that expected result and mark the case `Ready – verify`. Add to Notes what to do if the actual result differs.
- If nothing in the sources says what should happen, mark the case `Blocked: clarification`, write the steps as exploratory and add the question to the open-questions list.
- Never convert an observation into a rule the spec did not state.

## 5. Test data

- Take product names, prices, messages and limits from the spec's reference data.
- For data the spec leaves open (names, addresses, phone numbers, notes), choose plausible, clearly fake values, mark them _tester-chosen_, and use `example.com` addresses. Do not use real personal data.
- Name a placeholder only when the value depends on the environment (a valid coupon code, an existing account), and say how the tester obtains it. That case is `Needs data`.
- Use the spec's own examples as the first choice, so a failing case can be compared with what was observed.

## 6. Priority

Set priority by risk and add a few words of reasoning:

- **High:** money, totals, order creation, data loss, anything on the core flow.
- **Medium:** validation, error handling, secondary flows.
- **Low:** cosmetic or informational checks.

Use `Unspecified` only when there is truly no basis for a decision.

## 7. Sanity checks before you finish

- Cases are close to requirements one-for-one? Look for missed conditions (section 1).
- Most cases have one or two steps? Expand them (section 2).
- Does any core flow have no executable case? Define the data and write it.
- Does a "Blocked" case only lack data you could define? Define it and mark it `Ready` or `Needs data`.
- Is any case testing a screenshot instead of the application? Rewrite it so a tester can run it on the live system.
