# Exploration notes

No defects were found during testing, so this file describes how the application was explored and what was observed.

## Environment

Application: nopCommerce, run locally in Docker with PostgreSQL, http://localhost  
Sample data installed, one admin account and one customer account (tester1@test.com)  
Operating system: Windows  
Browsers: Google Chrome and Microsoft Edge

## What was explored

- **Registration:** valid data, empty required field, already registered email, mismatched passwords, email without @, special characters in the name fields.
- **Login and logout:** valid data, wrong password, nonexistent email, cart contents after logging out and in again.
- **Search:** existing product, nonexistent word, one character, very long text, special characters and a script tag (`<script>`).
- **Cart:** adding, removing, changing quantity, quantity 0, -1, 999999, a letter and a decimal number (1.5, 3.4), total price after each change.
- **Wishlist:** adding and removing a product.
- **Profile:** changing personal data, order history.
- **Checkout:** complete flow as a registered user, empty required address fields, Back button during checkout, double click on Confirm.
- **Admin:** changing a product price and checking it in the shop, viewing a new order, viewing customers.
- **Layout:** narrow browser window and mobile view in the browser developer tools.
- The main flows were repeated in both Chrome and Edge with the same results.

## Observations (not treated as defects)

1. **"Learn More" on the home page slider:** the whole slide image is clickable, but a click only scrolls the page so the image is centered and no page opens. This is most likely a link set to the same page in the demo data. 
2. **Apple MacBook Pro:** has a minimum purchase quantity of 2. This is a product setting in the demo data and the application behaves according to it.
3. **Decimal quantity in the cart:** the entered value is discarded and the previous quantity is shown again, without any message to the user. The behavior is correct, but a message would be more user friendly.
4. **Compare products:** the "Add to compare list" button works, but no link or page to the comparison.
5. **Community poll:** shows only the vote entered by the tester, because the other results are demo data.
6. **Special characters in name fields:** Characters such as + - & " are accepted which shouldnt be possible.

## Conclusion

The tested functions behaved as expected, and the 15 regression test cases passed. The exploratory testing focused on invalid input, boundary values and different flows, because defects are most likely there. Since no defect was reproducible, no bug report was created. If a defect is found later, for example during automation, it will be added to this folder as a separate report.