# Frontend Routes

## `/` page

## Landing Page
If user logged in then they are redirected to here, otherwise to the login page.
## `/`
Displays a search form
* `GET /drinks/search`

### Log in
Displays a log in form
* `GET /users/login`
* `POST /users/login`

## `/signup`
### Sign up page
Displays a sign up form
* `GET /users/signup`
* `POST /users/signup`

## `/user/username` page
### User Profile page
This page displays the users profile
* `GET /user/:id`
* `PUT /user/:id`
* `DELETE /user/:id`

## `/drinks/:id` page
## Drinks Info Page
This page displays the selected drink information and review(s) 
* `GET /drinks/:id`
* `GET /drinks/reviews/:id`
* `PUT /reviews/:id`
* `DELETE /reviews/:id`
* `POST /reviews/:id`

## `/user/collections` page
## Drinks Collections page
This page displays the users' saved Drinks
* `GET /collections/:id`
* `DELETE /collections/:id`
* `PUT /collections/:id`
* `POST /collections/:id`

## `/user/reviews` page
## User Reviews page
This page displays all the users' reviews
* `GET /reviews/:id`
* `PUT /reviews/:id`
* `DELETE /reviews/:id`

## Page Not Found
This page displays on an invalid URL/route path
### `/404-not-found`








