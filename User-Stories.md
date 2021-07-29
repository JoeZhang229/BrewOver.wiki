# User Stories

## Users

### Signup
* As an unregistered and unauthorized user, I want to be able to sign up for the website through a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on clearly laid out form fields.
    * The website will log me in upon successful completion of the sign-up form.
      * The website should redirect me to a landing page upon successful sign-up.
  * When I enter invalid data on the sign-up form:
    * The sign-up form will to visually inform me of the validations I failed to pass
        * and repopulate the form with my valid entries (except my password).
        * and prompt me on which required fields I need to fill out.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website through a login form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on clearly laid out form fields.
    * The website will log me in upon successful completion of the login form.
      * The website should redirect me to a landing page upon successful login.
  * When I enter invalid data on the login form:
    * The login form should visually inform me of the validations I failed to pass. 
      * and repopulate the form with my valid entries (except password).

### Demo User
* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can easily test the site's features and functionality locked behind login status.

### Log out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
      * So that I can easily log out to keep my information secure.

### Profile
* As a logged in user, I want to go to a page that shows all of my saved drinks and reviews.
  * While on the user profile page:
    * I can update my avatar.
    * I can see all the drinks I have bookmarked/saved.
    * I can delete or update my drinks.
    * I can update or delete my reviews. 

### Drinks
* As a user, I would like to search and save drinks for future reference.
  * While searching:
    * I can search and order drinks by criteria (type of drink, ingredient(s), etc)
    * I can see drink information that list important details:
      * Ingredient(s)
      * Name
      * Spirit(s)

### Reviews
* As a user, I want to be able to comment and rate drinks.
  * Reviews contain my own rating and comment on my opinions on the drink. 
  * While on a specific drink page:
    * I can create, edit, and delete my reviews/comments.

### Errors
* As a user, when there is an invalid URL/route path, I want to be taken to a error page
  * While on the error page:
    * I can click on a button that takes me back to my home page. 
