# Manual QA Testing Project — Sauce Demo

A manual software testing project for the [Sauce Demo](https://www.saucedemo.com) web application — a practice e-commerce site. This repo documents how I planned, designed, and executed manual test cases, and how I reported the defects I found.

## What this project demonstrates

- Writing a **test plan** (scope, objectives, environment)
- Designing **test cases** with clear steps, test data, and expected results
- **Positive and negative testing** (valid flows *and* error handling)
- Writing professional **bug reports** with severity and priority
- Thinking through **edge cases** (empty fields, locked accounts, empty cart)

## Application under test

Sauce Demo is a demo e-commerce site used for QA practice. It has a login, a product catalogue, a cart, and a checkout flow. It also includes several test accounts that behave differently (for example `problem_user` and `performance_glitch_user`), which are useful for finding defects.

| Username | Password | Notes |
|---|---|---|
| `standard_user` | `secret_sauce` | Normal, working account |
| `locked_out_user` | `secret_sauce` | Account is locked |
| `problem_user` | `secret_sauce` | Has intentional UI defects |
| `performance_glitch_user` | `secret_sauce` | Loads slowly |

## Repo structure

| File | What's inside |
|---|---|
| `TEST_PLAN.md` | Scope, objectives, what's in and out of scope, environment |
| `Test_Cases.xlsx` | 15 detailed test cases across Login, Products, Cart, and Checkout |
| `BUG_REPORTS.md` | Defects found during testing, with steps to reproduce |

## Summary of results

- **15 test cases executed** across 4 modules
- **3 defects found** (see `BUG_REPORTS.md`)
- Coverage: login, product listing, cart, checkout — both happy paths and error cases

## Tools used

- **Test case management:** spreadsheet (Excel)
- **Defect tracking:** documented here (also tracked in Jira during testing)
- **Test execution:** manual, in-browser

---
*Created by Faheem Ahmad Khan as part of building a QA portfolio.*
