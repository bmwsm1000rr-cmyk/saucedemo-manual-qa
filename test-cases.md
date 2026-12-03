# Manual test cases

## Environment and test data

- **Application:** [Sauce Labs Sample Application](https://www.saucedemo.com/)
- **Test type:** Manual desktop-browser smoke testing
- **Account:** Use the public standard user credentials displayed on the demo login page. The official [sample-app-web repository](https://github.com/saucelabs/sample-app-web) documents the demo test accounts.
- **Checkout data:** Use synthetic values only (for example, first name `QA`, last name `Student`, postal code `00000`).

These cases cover a short happy path and required-field validation. They are not exhaustive functional, accessibility, compatibility, security, or performance tests.

## TC-01 — Empty login validation

**Precondition:** The login page is open.

1. Leave username and password blank.
2. Select **Login**.

**Expected:** Login is blocked and the message says `Epic sadface: Username is required`.

## TC-02 — Standard user can open inventory

**Precondition:** The login page is open.

1. Enter the public standard-user credentials shown on the page.
2. Select **Login**.

**Expected:** The inventory page opens and displays six products.

## TC-03 — Sort inventory by price, low to high

**Precondition:** The inventory page is open.

1. Open the sort selector.
2. Choose **Price (low to high)**.

**Expected:** Product prices are in ascending order: `$7.99, $9.99, $15.99, $15.99, $29.99, $49.99`.

## TC-04 — Add a product to the cart

**Precondition:** The inventory page is open.

1. Select **Add to cart** for **Sauce Labs Backpack**.
2. Open the cart.

**Expected:** The cart badge shows `1`; the cart contains Sauce Labs Backpack with quantity `1`.

## TC-05 — Checkout requires all customer fields

**Precondition:** The cart contains Sauce Labs Backpack.

1. Start checkout and continue with all fields blank.
2. Enter only first name `QA` and continue.
3. Enter last name `Student`, leave postal code blank, and continue.

**Expected:** The form blocks each attempt and reports the first missing field in order: `First Name is required`, `Last Name is required`, then `Postal Code is required`.

## TC-06 — Complete the sample order

**Precondition:** The cart contains Sauce Labs Backpack and checkout information is available.

1. Enter synthetic customer details: first name `QA`, last name `Student`, postal code `00000`.
2. Continue to the overview.
3. Check the item and totals, then select **Finish**.

**Expected:** The overview contains Sauce Labs Backpack at `$29.99`, tax `$2.40`, and total `$32.39`. The confirmation page says `Thank you for your order!` and the cart is empty afterward.
