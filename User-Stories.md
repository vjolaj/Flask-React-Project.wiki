# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, first name, last name, phone number and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email or username and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a landing page.
      * So that I can easily log out to keep my information secure.

## Restaurants

### Create Restaurant

* A logged in user can create a restaurant
  * When on the `/restaurants/current` form page:
    * I can click a button to submit information and populate a form to create a new restaurant.
      * So that other users can see and order from my restaurant
  * When I enter invalid data on the new restaurant form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.
      * So that I can try again without needing to refill forms I entered valid data into.

### Viewing user's owned restaurants

* A logged in user can view their owned restaurants at the `/restaurants/current` page.
  * While on this page I can view my restaurants and edit or delete them.
    * So that I can keep my restaurants up to date.
  * While on this page, I can click on any of my restaurants title/address and redirect to it's `/restaurants/:id` page.
    * So that I can see the details of my restaurant.

### Updating restaurants

* As a logged in user, I want to be able to edit my restaurants by clicking an Edit button associated with the restaurant
  * This will redirect me to the `/restaurants/:id/update` form page.
    * So that I can make permanent changes to my restaurant's detail or menu
  * When I enter invalid data on the edit restaurant form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.
      * So that I can try again without needing to refill forms I entered valid data into.
* A logged in user can edit their restaurants menu and add items by clicking the "Add Menu Item" button on the /restaurants/current page or the individual page of the restaurant they own.

### Deleting Restaurants

* As a logged in user, I want to be able to delete my restaurants by clicking a Delete button associated with the restaurant
  * When I'm on the `/restaurants/current` page:
    * I can click "Delete" to permanently delete a restaurant I have posted.
      * So that users are aware of restaurant closures
    * After clicking delete, I want a pop-up window to appear that asks me to confirm my deletion

### Viewing all restaurants

* As a logged in user or demo-user on the `/restaurants` page, I want to be able to see:
  * A nav bar at the top of every page when a user is logged in with:
    * The user menu dropdown button on the left that has:
      * A `Hello <user>` message
      * Restaurant management buttons
      * Past orders button
      * User log-out button
    * The logo to the right of the menu button that redirects to the home page
    * In the center, will be a search bar
    * On the top right corner, the shopping cart button that displays current order items in a side panel and a "Past Orders" button.
  * A category filter bar that shows restaurants in that category
  * Underneath, there is a list of all restaurants organized in tiles so that I can quickly glance at many different options
    * These tiles will have a preview image, restaurant name, star rating, and price range
    * To the left of restaurants, filters for price range.

  
### Viewing individual restaurants

* When on the `/restaurants/:id` page we see:
  * Image at the top with restaurant info underneath (name, rating, cuisine-type, price range)
  * Underneath is a list of item tiles categorized by item type
    *Each tile has an item image, name, price and a + button that opens a modal for adding to cart
      * The modal lets me adjust the quantity and add to cart
  * Underneath the menu is a list of reviews 

### Viewing cart

* A logged in user can open the cart located at the top right in the nav bar from any page
  * This shows:
    * The restaurant name
    * Checkout button with total price
    * List of items with their quantity, price and buttons to edit quantity or delete
* After clicking checkout, redirect to `/user/checkout` to add:
    * User info
    * Shipping details
    * Payment details
    * Delivery or pickup details
    * Tip details
    * Checkout button to complete order
  * When complete, a page appears notifying user of successful checkout. 

## Orders

* List of past orders in reverse-chronological order
  * Each order tile has:
    * Restaurant image
    * Restaurant name
    * Number of items
    * Order date
    * Total price of order
    * Button to visit individual restaurant page.
