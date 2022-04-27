## Edit / Update Bitly Page
`GET /urls/:id` <br>
* URL for the given ID **does not exist** -> return a relevant error message
* URL for the given ID **exist** and user is logged in and
  * **owns** the URL for the given ID:
    * returns the corresponding long URL - bitly
    * Stretch Activities:
       - [ ] bitly created date
       - [ ] visited counter
       - [ ] unique visitors counter
    * and a form with an update button which makes a `POST /urls/:id` request to update the long URL 
  * **does not own** the URL with the given ID returns a relevant error message

### Update Button
if user is logged in and
* **owns** the URL for the given ID:
  * updates the URL: `POST /urls/:id` request
  * redirects to `/urls`
* **does not own** the URL for the given ID -> returns a relevant error message

<img src="https://github.com/tripleboba/Turn-Bitly/blob/fa9605ead8c0603b121c9e7eb01371e648bf9263/display/editPage.png" width="50%" alt="edit bitly page">