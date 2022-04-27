## `GET /urls` route
* user isn't logged in: prompt to login with `/login` redirect
* user is logged in:
   * a link to "Create New URL": `GET /urls/new` request
   * edit button: `GET /urls/:id` request
   * delete button: `POST /urls/:id/delete` request
   * Stretch Activities:
     - [ ] bitly created date
     - [ ] visited counter
     - [ ] unique visitors counter

<img src="https://github.com/tripleboba/Turn-Bitly/blob/master/display/1stAccLogin.png" width="50%" alt="user url page">