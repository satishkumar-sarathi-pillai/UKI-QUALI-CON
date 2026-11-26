# UKIQC-1 (Story): Shopping Cart – Add Items and Verify Checkout Calculation

Source: https://ibm-consulting-sandbox003.atlassian.net/browse/UKIQC-1
Status when copied: In Progress. Priority: Medium. Labels: playwright, saucedemo, workshop.

## User story
As a standard logged-in shopper on SauceDemo, I want to add multiple items to my shopping cart and proceed to the checkout overview, so that I can verify the item total and tax calculation before completing my purchase.

## Application under test
https://www.saucedemo.com

## Test data
- Username / password: standard_user / secret_sauce
- Items: Sauce Labs Backpack, Sauce Labs Bike Light
- Checkout details: First name = Alex, Last name = Taylor, Postal code = PR2 3AB

## Acceptance criteria
1. **Login:** Given I am on the login page, when I log in as standard_user with password secret_sauce, then I am taken to the Products page.
2. **Add items:** When I add Sauce Labs Backpack and Sauce Labs Bike Light to the cart, then both items show as added.
3. **Cart badge:** The shopping cart badge displays 2.
4. **Cart and checkout:** When I open the cart, both items are listed. When I select Checkout and enter First name Alex, Last name Taylor and Postal code PR2 3AB, then I can continue to the Checkout Overview page.
5. **Price breakdown:** On the Checkout Overview page, the Item Total, Tax and Total are displayed and satisfy these rules:
   - Item Total equals the sum of the individual item prices shown on the page.
   - Total equals Item Total plus Tax.
   - Tax equals [OPEN - tax rule to be confirmed by Product Owner].

## Open requirement (flagged)
The expected Item Total, Tax and Total values, and the tax rule, have not been specified and will be confirmed by the Product Owner. Until then, automated tests should verify the relationships in criterion 5 and must not assert fixed currency values.
