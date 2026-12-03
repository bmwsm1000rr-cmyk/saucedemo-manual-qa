# SauceDemo manual QA practice

A small, manual QA learning exercise against the public [Sauce Labs Sample Application](https://www.saucedemo.com/). This repository records the test cases and one observed run so another learner can repeat the same flow.

> This is a learning exercise, not a professional audit or a claim of comprehensive product coverage.

## Run summary

- **Checks:** 6
- **Result:** 6 passed
- **Run date:** 2026-12-03
- **Test type:** Manual desktop-browser smoke test
- **Environment detail:** Browser and OS versions were not recorded

## Contents

- [Test cases](test-cases.md) — setup, steps, and expected results
- [Test run](test-run.md) — observed results, test data, and limitations
- [Finding report template](.github/ISSUE_TEMPLATE/saucedemo-finding.md) — environment, reproduction steps, expected and actual results, impact, and evidence

## Scope

The run covered login validation, inventory display, price sorting, adding an item to the cart, required checkout fields, and completing a sample order. No unexpected behavior was observed in these six checks. This result applies only to the recorded run and does not establish that the application has no defects.

The sample app and its public test credentials are provided by the [official Sauce Labs sample-app-web repository](https://github.com/saucelabs/sample-app-web). Use only the public demo and synthetic checkout data for this exercise.

## Reporting an unexpected behavior

Use the [GitHub finding template](.github/ISSUE_TEMPLATE/saucedemo-finding.md) for reproducible unexpected behavior observed against the public demo. Do not include passwords or real personal data in a report or attachment.
