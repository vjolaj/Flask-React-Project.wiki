# User-facing routes


## `/`

This page displays what visitors will first see. Buttons for logging in and signing up (opens modals) available. There are also links to either merchant side or customer side of the website.

### Landing Page

* `GET /`
* `POST /users`


## `restaurants/newrestaurant`

This page displays a form to populate information and create their restaurant.

### Restaurant form page

* `GET /restaurants/new`
* `POST /restaurants`


## `/restaurants/current`

This page displays a logged in user's owned restaurants. Restaurants can be clicked to redirect to its specific page `/restaurants/:id` to see its details and menu. Buttons to edit (`/restaurants/:id/edit) or delete (opens a modal) restaurants while on this page.

### Current user's owned restaurants

* `GET /restaurants/current`
* `DELETE /restaurants/:id`
* `DELETE /api/restaurants/:id/delete`

## `/restaurants/:id/update

This page displays the edit page for restaurant details

* `PUT /api/restaurants/:id

## `/restaurants`

Page that displays all restaurants. Categories along the top with a navigation bar that contains shopping cart in which to add food items. Clicking on a restaurant leads to its specific page `/restaurants/:id` to see details, menu and reviews.

### Restaurant list page

* `GET /restaurants`


## `/restaurants/:id`

Page that displays an individual restaurant's details and menu, as well as customer reviews. Menu items have add to cart button. Clicking on a menu item opens a modal to make adjustments to quantity.

### Restaurant details page

* `GET /restaurants/:id`


## `/user/checkout`

Checkout page where user enters info to complete their order.

### Checkout Page

* `GET /user/checkout`
* `PUT /orders


## `/orders`

Page that displays past orders if there are any to display.

### Orders Page

* `GET /orders/current`
