# Checkout

## RT-12 - Checkout with valid data

Precondition: the shop is running, the user is logged in, the shopping cart contains products.

Step 1  
Action: Open http://localhost and click Shopping cart in the header.  
Expected: The Shopping cart page opens.

Step 2  
Action: Scroll down, tick "I agree with the terms of service" and click Checkout.  
Expected: The checkout page opens.

Step 3  
Action: Select Country: Bosnia and Herzegovina and enter City: Sarajevo, Address 1: Malesicki put 127, Address 2: hotonj bb, Zip / postal code: 71380, Phone number: 060012212, Fax number: 555387.  
Expected: The fields accept the input, no error messages.

Step 4  
Action: Click Continue.  
Expected: The shipping method page opens.

Step 5  
Action: Select Shipping by land transport and click Continue.  
Expected: The payment information page opens.

Step 6  
Action: Click Continue.  
Expected: The order confirmation page opens.

Step 7  
Action: Click Confirm.  
Expected: A page confirming that the order is completed opens, a thank-you message is shown, together with the order number #6.

**Result: Pass**  
Date: 29.12.2026  
Bug: None


## RT-13 - Checkout with empty fields (Negative)

Precondition: the shop is running, the user is logged in, the shopping cart contains products.

Step 1  
Action: Open http://localhost and click Shopping cart in the header.  
Expected: The Shopping cart page opens.

Step 2  
Action: Scroll down, tick "I agree with the terms of service" and click Checkout.  
Expected: The checkout page opens.

Step 3  
Action: Select Country: United States of America, State: California, leave City, Address 1 and Address 2 empty, enter Zip / postal code: 90001, Phone number: 060012212, Fax number: 555387.  
Expected: The fields accept the input, no error messages.

Step 4  
Action: Click Continue.  
Expected: A warning message is shown that the City and Address fields are required.

**Result: Pass**  
Date: 29.12.2026  
Bug: None