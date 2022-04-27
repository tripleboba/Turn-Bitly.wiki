## `GET /urls/:id` route

* if user is logged in and
  * **owns** the URL for the given ID:
    * returns the corresponding long URL - bitly
    * Stretch Activities:
       - [ ] bitly created date
       - [ ] visited counter
       - [ ] unique visitors counter
    * and a form with an update button which makes a `POST /urls/:id` request to edit the long URL 
  * **does not own** the URL with the given ID returns a relevant error message
* if a URL for the given ID does not exist returns a relevant error message

<img src="https://github.com/tripleboba/Turn-Bitly/blob/fa9605ead8c0603b121c9e7eb01371e648bf9263/display/editPage.png" width="50%" alt="edit bitly page">
