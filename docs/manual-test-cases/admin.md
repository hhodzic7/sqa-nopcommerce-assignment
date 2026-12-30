# Admin

## RT-14 - Admin: price change, visibility in the shop

Precondition: the shop and the admin panel are running, the admin is logged in.

Step 1  
Action: Open http://localhost/Admin and go to Catalog, then Products.  
Expected: The products page opens with filters for selecting products.

Step 2  
Action: Select the category Jewelry.  
Expected: All jewelry products are shown.

Step 3  
Action: Find Vintage Style Engagement Ring and click the Edit button.  
Expected: The page with all the information about the product opens.

Step 4  
Action: Find the Prices section and enter $1,999.00 in the Price field.  
Expected: The Price field accepts the entered price.

Step 5  
Action: Scroll to the top and click the Save button.  
Expected: The changes are saved and the product page is shown again.

Step 6  
Action: Open http://localhost and look at the price of Vintage Style Engagement Ring.  
Expected: The price is $1,999.00.

**Result: Pass**  
Date: 29.12.2026  
Bug: None


## RT-15 - The order is visible in the administration

Precondition: the shop and the admin panel are running, the admin is logged in, a product was ordered through the shop (order #6 from RT-12).

Step 1  
Action: Open http://localhost/Admin and go to Sales, then Orders.  
Expected: The orders page opens.

Step 2  
Action: Scroll down and look at the orders.  
Expected: Order #6, created in RT-12, is in the list.

**Result: Pass**  
Date: 29.12.2026  
Bug: None