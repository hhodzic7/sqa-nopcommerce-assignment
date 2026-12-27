Regression suite

I selected 15 tests that are repeated after every change in the nopCommerce application. They cover critical flows (user account, purchase, money) and the parts where something can easily break.

RT-01 - Registration with valid data

To make a purchase through the site, the user must register with valid data. If the user cannot register, they cannot buy anything, and that is the main function of the shop.

RT-02 - Registration with empty required fields (Negative test)

The shop must have enough information about the user. Without this check, accounts with incomplete data would be created, and the user could see an error or would not be able to register.

RT-03 - Login with valid data

The user wants to access their own profile. If login does not work, the user cannot reach orders, the profile or checkout.

RT-04 - Login with a wrong password (Negative test)

Wrong credentials must not give access to the profile, especially to the admin area. This prevents misuse and unauthorized access to other people's data.

RT-05 - Search for an existing product

If the product exists, it should be offered, and if it does not exist, a message that it does not exist should be shown. If search does not work, the customer cannot find the product, and therefore cannot buy it.

RT-06 - Adding a product to the cart

The basic step of a purchase. If it does not work, nobody can place an order, so it is a direct loss of sales.

RT-07 - Logout and cart after logging in again

After logging in again, the products in the cart must still be saved. Losing the cart means lost sales.

RT-08 - Changing the quantity in the cart (checking the total price)

If the quantity of a product increases, the total price of the whole order must increase too. A wrong total price means the customer pays more or less than they should.

RT-09 - Invalid quantity (decimal number) in the cart (Negative)

It is not possible to sell half a phone, so a quantity with a decimal number must not be allowed. If the application accepts such a quantity, the order will have an impossible quantity.

RT-10 - Removing a product from the cart

If the customer changes their mind and removes a product, the total price must decrease.

RT-11 - Registration with an already existing email (Negative)

If a user tries to register with an email that already has an account, the application must reject it. This prevents duplicate accounts and taking over someone else's account.

RT-12 - Checkout with valid data

For the purchase to be processed (ordered, approved, paid, shipped), valid customer information is essential. If it does not work, there are no orders at all.

RT-13 - Checkout with empty fields (Negative)

If the customer does not enter an address, we do not know where to ship the items.

RT-14 - Admin: price change, visibility in the shop

The customer must see the same price that the admin set, otherwise they pay the wrong amount.

RT-15 - The order is visible in the administration

For an order to be approved and tracked, it must be visible in the administration. If it is not visible, it cannot be processed or shipped.