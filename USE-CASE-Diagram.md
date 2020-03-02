1.


Use Case Name : Login

Actor: User, System

Scenario:

a. Input user ID and password.

b. Check user id.

c. Save ID and password.

Exception:

a. Required page not found.

b. No database connection.

Pre-condition:

a. URL from login page from web browser.

Post-condition:

a. Successful login- logging into the system.

b. Unsuccessful login- stay in the same page showing error message.

c. Exception- stay in the same page if possible.




2.

Use Case Name: Register 

Actor: User

Scenario:

a. Input name,email,contact number,delivery address.

b. Check emnail address is unique or not.

c.Store new user account into the database.

Exception:

a. Required page not found.

b. No database found.

Pre-condition:

a. URL of "NEW USER" hyperlink page.

Post-condition:

a. Successful: Create user account successfully.

b. Unsuccessful: Stay in the same page, don't create any user showing failure message/correction message.

c. Exception : Stay in the same page if possible.




3.
Actor: Profile

Scenario:

a. User can change their information.

b. User  can see their own information.

c. User cannot keep empty any required field.

Exception:

a. Required page not found.

b. No database found.

Pre-condition:

a. URL of "Profile" hyperlink page.

Post-condition:

b. Successful: Information changed successfully.





4.

Use case name: Product.

Actor: User, System.

Scenario:

a. User can add their product to the shopping list.

b. System can add or remove any product from the Product list.

Exception:

a. Required page not found.

b. No database found.

Pre-condition:

a. URL of "Product" hyperlink page.

Post-condition:

a. Successful: a. User: Successfully product added to shopping list.
               
               b. System: Successfully Product add/remove from the product list.
      
b. Unsuccessful: Stay in the same page, don't create any user showing failure message/correction message.

c. Exception : Stay in the same page if possible.





5.
Use case name:  Cart.

Actor: User.

Scenario:

a. User can add/remove their chosen product from the cart list. 

b. User Can order their chosen product.

Exception:

a. product cannot added properly.

b. No database found.

Pre-condition:

a. URL of "Cart" hyperlink page.

Post-condition:

a. Successful:  a. Product added/removed successfully.

                b. Product ordered Successfully.

b. Unsuccessful: Stay in the same page, don't create any user showing failure message/correction message.

c. Exception : Stay in the same page if possible.






6.
Use case name:Payment.

Actor: User.

Scenario:

a. User can confirm their order payment. 

b. User can select different types of payment system(Bkash or COD).

c. User can change their delivery address.

Exception:

a. Payment cannot be proceed.

b. No database found.

Pre-condition:

a. URL of "Payment" hyperlink page.

Post-condition:

a.	Successful: Product added/removed successfully

b.	Unsuccessful : Product added/removed unsuccessfully

c.	Exception : Stay in the same page if possible.





7.

Use case name:  Confirmation.

Actor: User.

Scenario:

a.  

b. 

Exception:

a. Confirmation wiil not execute properly.

b. No database found.

Pre-condition:

a. URL of "Confirmation" hyperlink page.

Post-condition:

a.	Successful:  a. 
         
                      b. 

b. Unsuccessful: Stay in the same page, don't create any user showing failure message/correction message.

c. Exception : Stay in the same page if possible.





8.

Use case name:  History

Actor: User.

Scenario:

a. User can add see their shopping history. 

b. User Can order their product from the history.


Exception:

a. product history cannot added properly.

b. No database found.


Pre-condition:

a. URL of "Cart" hyperlink page.

Post-condition:

a. Successful:  a.User can see the order history successfully.

                b. User can order Product from the history list successfully.

b. Unsuccessful: Stay in the same page, don't create any user showing failure message/correction                                                                            message.

c. Exception : Stay in the same page if possible.





9.

Use case name:  Promo code

Actor: User.

Scenario:

a.User can use the valid promo code while order any product for a specific time. 

Exception:

a. Invalid promo code.

b. No database found.

Pre-condition:

a. URL of "Promo Code" hyperlink page.

Post-condition:

a. Successful: User can apply the valid promo code successfully.
                       
b. Unsuccessful: Stay in the same page, don't create any user showing failure message/correction                                                 
   message.

c. Exception : Stay in the same page if possible.





10.

Use case name:  Advance calculator 

Actor: User.

Scenario:

a.User can calculate the total  price of the chosen product list within their budget.

Exception:

a. Cannot select any product. 

b. No database found.


Pre-condition:

a. URL of "ADVANCE CALCULATOR" hyperlink page.

Post-condition:

a.Successful:  User can calculate their desires successfully.
                       
b. Unsuccessful: Stay in the same page, don't create any user showing failure message/correction                                                                                       message.

c. Exception : Stay in the same page if possible.





11.

Use case name:  Database

Actor:  System.


Scenario:

a.System can store all the user information  and their order history.

b.System also can store product details including the product prices.


Exception:

a. User information and product details cannot store properly.


Pre-condition:

a. URL of "DATABASE" hyperlink page.

Post-condition:

a. Successful:  User information  and product details added in the database successfully.
                       
b. Unsuccessful: Stay in the same page, don't create any user showing failure message/correction                                                                                       message.

c. Exception : Stay in the same page if possible.



12.

Use Case Name : Logout

Actor: User, System


Scenario:

a. User and system can logout from their accounts.


Exception:

a. Cannot logout from the system..


Pre-condition:

a. URL from login page from web browser.


Post-condition:

a. Successful logout- logout from the system successfully.

b. Unsuccessful logout- stay in the same page showing error message.

c. Exception- stay in the same page if possible.
