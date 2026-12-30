# Registration

## RT-01 - Registration with valid data

Precondition: the shop is running, the user is logged out, the email tester1@test.com is not registered.

Step 1
Action: Open http://localhost and click Register in the header.  
Expected: The registration form opens.

Step 2
Action: Enter First name: Test, Last name: User, Email: tester1@test.com, Password: Test123!, Confirm password: Test123!  
Expected: The fields accept the input, no error messages.

Step 3
Action: Click the Register button.  
Expected: A message that the registration is completed is shown (Your registration completed).

Step 4
Action: Click Continue and look at the header.  
Expected: The user is logged in (the email and Log out are visible).

**Result: Pass**  
Date: 27.12.2026  
Bug: None


## RT-02 - Registration with an empty required field (Negative test)

Precondition: the shop is running, the user is logged out.

Step 1
Action: Open http://localhost and click Register in the header.  
Expected: The registration form opens.

Step 2
Action: Enter First name: Test, Last name: User, Email: leave empty, Password: Test123!, Confirm password: Test123!  
Expected: The filled fields accept the input, no error messages.

Step 3
Action: Click the Register button.  
Expected: A warning message is shown that the email field is required.

**Result: Pass**  
Date: 27.12.2026  
Bug: None


## RT-11 - Registration with an already existing email (Negative)

Precondition: the shop is running, the user is logged out, an account with the email tester1@test.com already exists (created in RT-01).

Step 1
Action: Open http://localhost and click Register in the header.  
Expected: The registration form opens.

Step 2
Action: Enter First name: Tester, Last name: Costumer, Email: tester1@test.com, Password: Tester123, Confirm password: Tester123  
Expected: The fields accept the input, no error messages.

Step 3
Action: Click the Register button.  
Expected: A warning message is shown that the email address already exists.

**Result: Pass**  
Date: 27.12.2026  
Bug: None