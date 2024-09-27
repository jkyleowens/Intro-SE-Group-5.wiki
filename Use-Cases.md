## Use Case 1: Admin Refunds Placed Order
### Precondition: User is logged in as an admin.
1. The user selects "Manage Orders" from the navigation bar.
2. The user selects the search bar and enters a valid order ID.
3. The user selects the desired order from the search results.
4. The user selects "Issue Refund" on the order's page.
6. The system will reverse the charge.
7. The user selects "Cancel Order" on the order's page.
8. The system will update the inventory quantity of ordered items and delete the order.
### Postcondition: The order has been deleted from the log and the charge has been reversed.

## Use Case 2: Customer Orders a Book
### Precondition: User is logged in as a customer with shipping and payment saved.
1. The user selects "Catalog" from the navigation bar.
2. The user selects the search bar and enters a title, ISBN, or author.
3. The system displays all items matching the search.
4. The user selects an item from the listings.
5. The user enters a quantity to purchase and selects "Place Order".
6. The system displays saved shipping/payment info and asks for confirmation.
7. The user selects "Confirm Order" at the bottom of the page.
8. The system charges the saved card and creates an order.
### Postcondition: A pending order for the item is stored in the database.
### Exceptions
If there is an error with payment at 8, the order is not created and the user is prompted to enter valid payment.

## Use Case 3: Admin Adds a Listing
### Precondition: User is logged in as an admin.
1. The user selects "Manage Books" from the navigation bar.
2. The user selects "Add a New Book".
3. The user enters the title, ISBN, author, price, and quantity stored.
4. The user selects "Confirm New Book".
5. The system creates a new item listing for the book.
6. The user selects "Edit Details".
7. The user enters a description for the book and selects "Update Listing".
8. The system updates the listing with the new description.
### Postcondition: A new listing is created with all entered details.

## Use Case 4: Customer Creates an Account
1. The user selects "Register" in the navigation bar.
2. The system displays the registration page.
3. The user enters an email address, name, and password and selects "Create Account".
4. The system creates a new user with the entered details.
5. The user selects "Log In" from the navigation bar.
6. The system displays the log in page.
7. The user enters an email address and password and selects "Log In".
8. The system logs the user in and redirects to the home page.
### Postcondition: The user account is created and logged in.
### Exceptions
If the user enters invalid information in either 3 or 7, the system will throw an error.

## Use Case 5: Guest Purchases a Book
1. The user selects "Catalog" on the navigation bar.
2. The user enters a title, author, or ISBN in the search bar and selects "Search".
3. The system displays any books matching the search term.
4. The user selects the desired book.
5. The system displays a page with the book's information.
6. The user enters a quantity to purchase and selects "Place Order".
7. The user enters their payment information and address and selects "Confirm Order".
8. The system charges the provided card and creates the order.
### Postcondition: A pending order for the item is created in the database.
### Exceptions
If the user enters invalid payment information at 7, the order is not placed and the user is prompted to enter valid payment.