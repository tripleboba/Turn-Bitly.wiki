`GET /urls` <br>
* user isn't logged in: prompt to login with `/login` redirect
* user is logged in:
  * header with option redirects to `GET /urls/new` to [create a new bitly](https://github.com/tripleboba/Turn-Bitly/wiki/Create-New-Bitly-Page)
  * short url that redirects to corresponding website of the long url it is associated with: `GET /u/:id` route
  * edit button: `GET /urls/:id` to redirect to [edit/update bitly page](https://github.com/tripleboba/Turn-Bitly/wiki/Edit-Bitly-Page)
  * delete button: `POST /urls/:id/delete` to delete bitly
  * Stretch Activities:
    - [ ] bitly created date
    - [ ] visited counter
    - [ ] unique visitors counter

### Short URL
makes `GET /u/:id` route to redirect to long URL's website<br>
if URL for the given ID
* **exists** -> redirects to the corresponding long URL's site
* **does not exist** -> returns a relevant error message

### Edit Button
makes `GET /urls/:id` to redirect to [edit/update bitly page](https://github.com/tripleboba/Turn-Bitly/wiki/Edit-Bitly-Page) <br>
if user is logged in and 
* **owns** the URL for the given ID -> redirects to `/urls`
* **does not own** the URL for the given ID -> returns a relevant error message

### Delete Button
makes `POST /urls/:id/delete` <br>
if user is logged in and 
* **owns** the URL for the given ID:
  * deletes the URL: `POST /urls/:id/delete` route
  * redirects to `/urls`
* **does not own** the URL for the given ID -> returns a relevant error message

<img src="https://github.com/tripleboba/Turn-Bitly/blob/master/display/1stAccLogin.png" width="50%" alt="user url page">