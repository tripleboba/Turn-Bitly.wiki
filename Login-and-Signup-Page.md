## Home page
`GET /` route <br>
* user is logged in? -> redirect to `/urls`
* else redirect to `/login`

<img src="https://github.com/tripleboba/Turn-Bitly/blob/master/display/loginPage.png" width="50%" alt="login page">

## User Login
`GET /login` route
a form which contains:
* input fields for email and password
* Login button: makes a `POST /login` request
### Login button
`POST /login` route
* if email and password params match an existing user:
  * sets a cookie
  * redirects to `/urls`
* if email and password params don't match an existing user:
  * returns a relevant error message

## User Signup
`GET /register` route
a form which contains:
* input fields for email and password
* register button: makes a `POST /register` request
### Register button
`POST /register` route
* if email or password are empty: returns a relevant error message
* if email already exists: returns a relevant error message
* otherwise:
  * creates a new user
  * encrypts the new user's password with bcrypt
  * sets a cookie
  * redirects to `/urls`

***
## Logout
`POST /logout` route
deletes cookie -> redirects to `/urls`