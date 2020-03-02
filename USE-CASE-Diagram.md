1.

Use Case Name : Login

Actor: User, System

Scenario:
1. Input user ID and password.
2. Check user id.
3. Save ID and password.

Exception:
1. Required page not found.
2. No database connection.

Pre-condition:
1. URL from login page from web browser.

Post-condition:
1. Successful login- logging into the system.
2. Unsuccessful login- stay in the same page showing error message.
3. Exception- stay in the same page if possible.


2.

Use Case Name: Register 

Actor: User

Scenario:
1. Input name,email,contact number,delivery address.
2. Check emnail address is unique or not.
3.Store new user account into the database.

Exception:
1. Required page not found.
2. No database found.

Pre-condition:
1. URL of "NEW USER" hyperlink page.

Post-condition:
1. Successful: Create user account successfully.
2. Unsuccessful: Stay in the same page, don't create any user showing failure message/correction message.
3. Exception : Stay in the same page if possible.

3.
Actor: Profile

Scenario:
1. User can change their information.
2. User  can see their own information.
3. User cannot keep empty any required field.

Exception:
1. Required page not found.
2. No database found.

Pre-condition:
1. URL of "Profile" hyperlink page.

Post-condition:
1. Successful: Information changed successfully.



4.
Use case name: Product.

Actor: User, System.

Scenario:
1. User can add their product to the shopping list.
2. System can add or remove any product from the Product list.

Exception:
1. Required page not found.
2. No database found.

Pre-condition:
1. URL of "Product" hyperlink page.

Post-condition:
1. Successful: a. User: Successfully product added to shopping list.
      
2. Unsuccessful: Stay in the same page, don't create any user showing failure message/correction message.
3. Exception : Stay in the same page if possible.