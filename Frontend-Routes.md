# User-facing routes


## `/`

This page displays what visitors will first see. Buttons for logging in and signing up (opens modals) available. There are also links to either merchant side or customer side of the website.

### Landing Page

* `GET /`
* `POST /users`


## `/restaurants/new`

This page displays a form to populate information and create their restaurant.

### Restaurant form page

* `GET /restaurants/new`
* `POST /restaurants`


## `/restaurants/current`

This page displays a logged in user's owned restaurants. Restaurants can be clicked to redirect to its specific page `/restaurants/:id` to see its details and menu. Buttons to edit (`/restaurants/:id/edit) or delete (opens a modal) restaurants while on this page.

### Current user's owned restaurants

* `GET /restaurants/current`
* `DELETE /restaurants/:id`


## `/restaurants/:id/edit`

Leads from edit buttons for restaurants and should display a form to edit a restaurant owned by the current user.

### Restaurant edit form page

* `GET /restaurants/:id/edit`
* `PUT /restaurants/:id`



## `/restaurants`

Page that displays all restaurants. Categories along the top with a navigation bar that contains shopping cart in which to add food items. Clicking on a restaurant leads to its specific page `/restaurants/:id` to see details and menu.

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
* `PUT /orders


## `/orders`

Page that displays past orders. Reorder button available that leads to checkout page.

### Orders Page

* `GET /orders`
