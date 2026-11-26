# UKIQC-3 (Subtask): TC2: Checkout overview shows consistent Item Total, Tax and Total

Source: https://ibm-consulting-sandbox003.atlassian.net/browse/UKIQC-3
Parent story: UKIQC-1. Status when copied: To Do. Labels: playwright, saucedemo, test-case.

## Test case TC2 (covers UKIQC-1 acceptance criteria 4-5)
Application: https://www.saucedemo.com

## Preconditions
- Valid user: standard_user / secret_sauce
- Cart contains "Sauce Labs Backpack" and "Sauce Labs Bike Light" (see TC1)

## Steps
1. Open the shopping cart.
2. Verify both items are listed.
3. Select Checkout.
4. Enter First name = Alex, Last name = Taylor, Postal code = PR2 3AB.
5. Select Continue.

## Expected results
- Both items are listed in the cart.
- The Checkout Overview page is displayed.
- Item Total, Tax and Total are displayed.
- Item Total equals the sum of the individual item prices shown on the page.
- Total equals Item Total plus Tax.

## Open requirement
The tax rule and fixed expected values for Item Total, Tax and Total are not yet specified (to be confirmed by the Product Owner). This test must verify the relationships above only and must not assert fixed currency values.
