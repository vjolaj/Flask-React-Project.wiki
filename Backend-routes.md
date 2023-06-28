# API Endpoints 

## Restaurants

* GET/api/restaurants - get all restaurants
* GET/api/restaurants/current - get restaurants of current user 
* GET/api/restaurants/:restId - get details of a restaurant 
* POST/api/restaurants - create a restaurant
* POST/api/restaurants/:restId/menu-items - add item to the menu
* PUT/api/restaurants/:restId - edit a restaurant
* DELETE/api/restaurants/:restId - delete a restaurant

## Reviews

* GET/api/reviews/current - get reviews of current user
* GET/api/restaurants/:restId/reviews
* POST/api/restaurants/:restId/reviews
* DELETE/api/reviews/:reviewId - delete a review

## Orders

* GET/api/orders/current - get all orders of current user as completed 
* POST/api/orders/current - place an order based on restaurant Id



