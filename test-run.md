# Manual test run

## Run information

- **Date:** 2026-12-03
- **Application:** [Sauce Labs Sample Application](https://www.saucedemo.com/)
- **Run type:** Manual desktop-browser smoke test
- **Browser / OS versions:** Not recorded
- **Test data:** Public `standard_user` demo account; synthetic checkout values `QA`, `Student`, `00000`
- **Result:** 6 passed, 0 failed

## Results

| Case | Result | Observed |
| --- | --- | --- |
| [TC-01 — Empty login validation](test-cases.md#tc-01--empty-login-validation) | Pass | Blank submission showed `Epic sadface: Username is required`. |
| [TC-02 — Standard user can open inventory](test-cases.md#tc-02--standard-user-can-open-inventory) | Pass | Login opened `/inventory.html`; six products were displayed. |
| [TC-03 — Sort inventory by price](test-cases.md#tc-03--sort-inventory-by-price-low-to-high) | Pass | Low-to-high prices were `$7.99, $9.99, $15.99, $15.99, $29.99, $49.99`. |
| [TC-04 — Add a product to the cart](test-cases.md#tc-04--add-a-product-to-the-cart) | Pass | The badge showed `1`; cart contained one Sauce Labs Backpack. |
| [TC-05 — Required checkout fields](test-cases.md#tc-05--checkout-requires-all-customer-fields) | Pass | Empty and partial submissions reported the missing fields in order: first name, last name, postal code. |
| [TC-06 — Complete the sample order](test-cases.md#tc-06--complete-the-sample-order) | Pass | Overview showed backpack `$29.99`, tax `$2.40`, total `$32.39`; Finish showed `Thank you for your order!` and the cart was empty afterward. |

## Notes and limits

No unexpected behavior was observed during these six checks. This is a single, narrow run against a public demo application, not evidence that the application is defect-free. Browser/OS versions and screenshots were not captured. The run did not cover other accounts, browsers, devices, accessibility, security, performance, or failure conditions beyond the cases above.
