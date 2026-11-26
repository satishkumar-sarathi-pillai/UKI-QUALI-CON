# UKIQC-4 (Subtask): TC3: Blank Postal Code shows required error

Source: https://ibm-consulting-sandbox003.atlassian.net/browse/UKIQC-4
Parent story: UKIQC-1. Status when copied: To Do. Labels: negative, playwright, saucedemo, test-case.

## Test case TC3 (negative scenario - mid-sprint requirement change for UKIQC-1)
Application: https://www.saucedemo.com

## Requirement change
The product owner has added: leaving the Postal Code field blank during checkout must display the error message "Error: Postal Code is required".

## Preconditions
- Valid user: standard_user / secret_sauce
- Cart contains "Sauce Labs Backpack" and "Sauce Labs Bike Light" (see TC1)

## Steps
1. Open the shopping cart and select Checkout.
2. Enter First name = Alex and Last name = Taylor.
3. Leave Postal code blank.
4. Select Continue.

## Expected results
- The error message "Error: Postal Code is required" is displayed.
- The user remains on the checkout information page (does not reach the Checkout Overview).
