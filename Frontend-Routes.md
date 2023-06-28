# User-facing routes


## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`


## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`


## `/`

This page displays what visitors will first see. Buttons for logging in and signing up available. There are also links to either merchant side or customer side of the website.

### Landing Page

* `GET /`


## `/restaurants/new`

This page displays a form to populate information and create their restaurant.

### Restaurant form page

* `GET /restaurants/new`
* `POST /restaurants`


## `/restaurants/current`

This page displays a logged in user's owned restaurants. Restaurants can be clicked to redirect to its specific page `/restaurants/:id` to see its details and menu. Buttons to edit or delete restaurants while on this page.

### Current user's owned restaurants

* `GET /restaurants/current`


## `/restaurants/:id/edit`

Leads from edit buttons for restaurants and should display a form to edit a restaurant owned by the current user.

### Restaurant edit form page

* `GET /restaurants/:id/edit`
* `PUT /restaurants/:id`


## `/restaurants/:id/delete`

Delete button leads to modal that confirms deletion of a restaurant.

### Delete restaurant page

* `GET /restaurants/:id/delete`
* `DELETE /restaurants/:id`


## `/restaurants`

Page that displays all restaurants. Sort functions along the top and left hand side with a navigation bar that contains shopping cart in which to add food items. Clicking on a restaurant leads to its specific page `/restaurants/:id` to see details and menu.

### Restaurant list page

* `GET /restaurants`


## `/restaurants/:id`

Page that displays an individual restaurant's details and menu, as well as customer reviews. Menu items have add to cart button. Clicking on a menu item opens a modal to make adjustments.

### Restaurant details page

* `GET /restaurants/:id`


## `/user/checkout`

Checkout page where user enters info to complete their order.

### Checkout Page

* `GET /user/checkout`


## `/orders`

Page that displays past orders. Reorder button available that leads to checkout page.

### Orders Page

* `GET /orders`







This page displays the ten most recent FauxTweets and their FauxLikes, as well as a navigation bar with login/signup or logout buttons.  Each FauxTweet has an update and delete button _if it belongs to the currently logged in user_.  Logged in users can FauxLike the FauxTweets on this page.


* `POST /fauxtweets/:id/fauxlikes`
* `DELETE /fauxtweets/:id/fauxlikes`

## `/fauxtweets`

This page displays a form with which a logged in user can craft a new FauxTweet, as well as a navigation bar with login/signup or logout buttons.

* `POST /fauxtweets`

## `/fauxtweets/:id`

This page displays individual FauxTweets with associated FauxComments and FauxLikes, as well as a navigation bar with login/signup or logout buttons.  If the logged in user owns the FauxTweet, this page also displays an update and delete button.  Logged in users can FauxLike the FauxTweet and FauxComments on this page, and can post FauxComments.  The logged in owners of those FauxComments can update or delete them.

* `GET /fauxtweets/:id`
* `POST /fauxtweets/:id/fauxlikes`
* `DELETE /fauxtweets/:id/fauxlikes`
* `POST /fauxtweets/:id/fauxcomments`
* `DELETE /fauxtweets/:id/fauxcomments`