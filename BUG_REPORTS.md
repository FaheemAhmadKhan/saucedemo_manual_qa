# Bug Reports — Sauce Demo

Defects found during manual testing. Each one includes steps to reproduce so a developer can confirm and fix it.

---

## BUG-01 — Product images are broken for problem_user

- **Module:** Products
- **Severity:** High (core content is wrong)
- **Priority:** High (every product is affected and clearly visible)
- **Environment:** Chrome, https://www.saucedemo.com
- **Login used:** `problem_user / secret_sauce`

**Steps to reproduce**
1. Log in as `problem_user`.
2. Open the Products page.
3. Look at the image for each product.

**Expected result:** Each product displays its own correct image.

**Actual result:** All products show the same (wrong) image instead of their own.

**Related test case:** TC_IMG_01

---

## BUG-02 — Products page loads very slowly for performance_glitch_user

- **Module:** Login / Products
- **Severity:** Medium (the page works, but is slow)
- **Priority:** Low (affects only this account; not blocking)
- **Environment:** Chrome, https://www.saucedemo.com
- **Login used:** `performance_glitch_user / secret_sauce`

**Steps to reproduce**
1. Log in as `performance_glitch_user`.
2. Observe the time taken to load the Products page.

**Expected result:** The Products page loads within an acceptable time (1–2 seconds).

**Actual result:** The Products page takes noticeably longer than normal to load.

**Related test case:** TC_PERF_01

---

## BUG-03 — Checkout can be started with an empty cart

- **Module:** Checkout
- **Severity:** Low (edge case, no data corruption)
- **Priority:** Medium (could let a user start an invalid order)
- **Environment:** Chrome, https://www.saucedemo.com
- **Login used:** `standard_user / secret_sauce`

**Steps to reproduce**
1. Log in as `standard_user`.
2. Without adding any item, open the cart.
3. Click **Checkout** and continue through the steps.

**Expected result:** The user should be prevented from checking out with an empty cart (e.g., a warning message).

**Actual result:** The checkout flow can be started even with no items in the cart.

**Related test case:** TC_CHK_03

**Note:** Confirm this behaviour yourself during testing — if it behaves differently in your run, update the report. A good tester always documents what they actually observed.
