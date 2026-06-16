# Test Plan — Sauce Demo

## 1. Objective
To verify that the core features of the Sauce Demo e-commerce site work as expected, and to identify any defects in login, product browsing, cart, and checkout.

## 2. Scope

**In scope**
- Login (valid, invalid, empty fields, locked-out user)
- Product listing (add to cart, sorting, images)
- Cart (add, remove, continue shopping)
- Checkout (full flow, missing details, empty cart)

**Out of scope**
- Backend / database testing
- Load and stress testing
- Security penetration testing
- Mobile-specific testing

## 3. Test approach
Manual, black-box testing performed in the browser. Each test case has clear steps, test data, and an expected result. Both **positive** cases (correct input) and **negative** cases (wrong or missing input) are covered, since error handling is where most defects appear.

## 4. Test environment
- **Application:** https://www.saucedemo.com
- **Browser:** Google Chrome (latest)
- **OS:** Windows
- **Test data:** the demo accounts listed in the README

## 5. Entry criteria
- The application is accessible.
- Test cases are written and reviewed.

## 6. Exit criteria
- All planned test cases have been executed.
- All defects found are logged with steps to reproduce.

## 7. Deliverables
- Test cases (`Test_Cases.xlsx`)
- Bug reports (`BUG_REPORTS.md`)
- This test plan
