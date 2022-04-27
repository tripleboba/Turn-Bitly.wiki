## Edit / Update Bitly Page
`GET /urls/:id` - _bitly is used as its own id_<br>
* bitly **does not exist** -> return a relevant error message
* bitly **exist** and user is logged in and
  * **owns** the bitly:
    * returns the corresponding long URL and bitly that redirects to corresponding website of the long url: `GET /u/:id` route
    * Stretch Activities:
       - [ ] bitly created date
       - [ ] visited counter
       - [ ] unique visitors counter
    * and a form with an update button which makes a `POST /urls/:id` request to update the long URL 
  * **does not own** the bitly: returns a relevant error message

### Update Button
if user is logged in and
* **owns** the bitly:
  * updates the URL: `POST /urls/:id` request
  * redirects to `/urls`
* **does not own** the bitly -> returns a relevant error message

<img src="https://github.com/tripleboba/Turn-Bitly/blob/fa9605ead8c0603b121c9e7eb01371e648bf9263/display/editPage.png" width="50%" alt="edit bitly page">