# UKIQC-2 (Subtask): TC1: Add two items and verify cart badge shows 2

Source: https://ibm-consulting-sandbox003.atlassian.net/browse/UKIQC-2
Parent story: UKIQC-1. Status when copied: To Do. Labels: playwright, saucedemo, test-case.

## Test case TC1 (covers UKIQC-1 acceptance criteria 1-3)
Application: https://www.saucedemo.com

## Preconditions
- Valid user: standard_user / secret_sauce
- Cart is empty

## Steps
1. Open https://www.saucedemo.com.
2. Log in as standard_user with password secret_sauce.
3. On the Products page, add "Sauce Labs Backpack" to the cart.
4. Add "Sauce Labs Bike Light" to the cart.

## Expected results
- After step 2, the Products page is displayed.
- After steps 3-4, both items show as added (button changes to "Remove").
- The shopping cart badge displays 2.
