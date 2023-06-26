```
Flask React Project Clone: UberEats
UberEats is a website in which merchants can upload their restaurants and menu items, and customers can order from these restaurants. 

1. New account creation, log in, log out, and guest/demo login - for customer
Users can sign up, log in, and log out.
Users can use a demo log in to try the site.
Users can't use certain features without logging in (like adding to cart/ordering and leaving reviews for restaurants).
Logged in users are directed to the home page which displays all restaurants.
Logged out users are directed to the landing page which also displays all restaurants.

2. New account creation, log in, log out - for merchant
Merchants can sign up, log in, and log out.
Merchants can't use certain features like ordering and leaving reviews (these are solely for the customers).
Logged in merchants are directed to the home page which displays their restaurants.
Logged out merchants are directed to the landing page which also displays all restaurants, where they have the option to log in as a user.

3. Shopping cart - adding items, updating order, submitting order
Feature only available for logged in users.
Logged in users are able to add items to order (which shows at the right of the page). When they hit "Finalize Order", they are redirected to a confirmation page for the order. Upon clicking "Submit", they are redirected to a "Thank you page, you order will be there soon"
Logged in users are limited to only ordering from one restaurant.
Editing order: minus (-) and plus (+) buttons on each item to adjust quantity. 

4. Reviews - leaving reviews for restaurants, deleting them
Logged in users are able to leave reviews for restaurants from which they have ordered (no more than one review). 
Reviews are sorted in chronological order at the bottom of the restaurant page.
Logged in users are able to delete their reviews.
Reviews consist of star rating and text.

5. Past Orders
Logged in users are able to access a page where they can view their past orders.
Logged in users are able to access the "Leave a Review" button from this page. 

6. Restaurant management - add restaurant, edit, delete restaurant
Logged in merchants are redirected to a page where they can view their restaurants and manage them.
"Add Restaurant" button will redirect users to a page where they can upload details of their restaurant, including location, name, type of cuisine, and a menu consisting of at least 5 items with associated images. 
Merchants have the ability to delete their restaurants. 
```