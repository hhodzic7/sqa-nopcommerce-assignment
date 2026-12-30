# Cart

## RT-06 - Adding a product to the cart

Precondition: the shop is running.

Step 1  
Action: Open http://localhost and select the desired product.  
Expected: The product page opens.

Step 2  
Action: Click the Add to cart button under the Asus Laptop product.  
Expected: The product is added to the shopping cart, the number increases, and a green message in the header says "The product has been added to your shopping cart".

**Result: Pass**  
Date: 29.12.2026  
Bug: None


## RT-08 - Changing the quantity in the cart (checking the total price)

Precondition: the shop is running, Apple MacBook Pro and Beats Pill are in the cart.

Step 1  
Action: Open http://localhost and click Shopping cart in the header.  
Expected: The Shopping cart page opens.

Step 2  
Action: Increase the quantity to 2 with the arrow or type 2 into the quantity field.  
Expected: The fields accept the input, the application shows quantity 2 for Apple MacBook Pro and for Beats Pill, and the total price updates automatically.

**Result: Pass**  
Date: 29.12.2026  
Bug: None  
Note: Apple MacBook Pro has a minimum purchase quantity of 2. This is a product setting from the demo data, not a defect.


## RT-09 - Invalid quantity (decimal number) in the cart (Negative)

Precondition: the shop is running, the user has added a product to the cart.

Step 1  
Action: Open http://localhost and click Shopping cart in the header.  
Expected: The Shopping cart page opens.

Step 2  
Action: Enter the decimal number 3,4 in the quantity field and press Enter.  
Expected: The decimal quantity is not accepted and the previously set quantity is shown again.

**Result: Pass**  
Date: 29.12.2026  
Bug: None


## RT-10 - Removing a product from the cart

Precondition: the shop is running, the user has added Ray Ban Aviator Sunglasses and Asus Laptop to the cart.

Step 1  
Action: Open http://localhost and click Shopping cart in the header.  
Expected: The Shopping cart page opens.

Step 2  
Action: Click the red x in the Remove column for Ray Ban Aviator Sunglasses.  
Expected: Ray Ban Aviator Sunglasses is removed from the cart and the total price decreases from $1,525.00 to $1,500.00.

**Result: Pass**  
Date: 29.12.2026  
Bug: None