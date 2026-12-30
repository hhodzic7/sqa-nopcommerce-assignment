# Login

## RT-03 - Login with valid data

Precondition: the shop is running, the user is logged out.

Step 1  
Action: Open http://localhost and click Log in in the header.  
Expected: The login form opens.

Step 2  
Action: Enter Email: tester1@test.com, Password: Test123!  
Expected: The fields accept the input, no error messages.

Step 3  
Action: Click the Log in button or press Enter.  
Expected: The home page opens again with the logged-in profile, and Log out is now visible in the header.

**Result: Pass**  
Date: 29.12.2026  
Bug: None


## RT-04 - Login with a wrong password (Negative test)

Precondition: the shop is running, the user is logged out.

Step 1  
Action: Open http://localhost and click Log in in the header.  
Expected: The login form opens.

Step 2  
Action: Enter Email: tester1@test.com, Password: Testtest  
Expected: The fields accept the input, no error messages.

Step 3  
Action: Click the Log in button or press Enter.  
Expected: A warning message is shown that the email or password is wrong, the entered data is cleared and the fields are empty for a new input.

**Result: Pass**  
Date: 29.12.2026  
Bug: None


## RT-07 - Logout and cart after logging in again

Precondition: the shop is running, the user has an account, Apple MacBook Pro and Beats Pill Wireless Speaker are available.

Step 1  
Action: Open http://localhost and click Log in in the header.  
Expected: The login form opens.

Step 2  
Action: Enter a valid email and password and log in.  
Expected: The home page opens again with the logged-in profile.

Step 3  
Action: Add Apple MacBook Pro and Beats Pill Wireless Speaker to the cart.  
Expected: The number on the shopping cart increases.

Step 4  
Action: Log out of the profile.  
Expected: The page keeps working, but without the profile information, with an empty cart and the login function available again.

Step 5  
Action: Log in to the profile again.  
Expected: The saved profile information is restored and the products that were added are back in the cart.

**Result: Pass**  
Date: 29.12.2026  
Bug: None