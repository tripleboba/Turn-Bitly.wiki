## Create a New Bitly Page
`GET /urls/new`
* only member can create a bitly
* input form for entering long URL and handling valid input that
    * start with:
      - [x] https://
      - [x] https://www.
      - [ ] https://example.com
      - [x] www.
    * end with: - [ ] valid url ending (.com,...)
* submit button: make `POST /urls` request

### Submit button
`POST /urls` route
* generates a short URL
* saves and associates it with the user
* redirects to `/urls/:id` - [info page of the newly created bitly](https://github.com/tripleboba/Turn-Bitly/wiki/Edit-Bitly-Page)_ - also is the edit/update page_

<img src="https://github.com/tripleboba/Turn-Bitly/blob/master/display/createBitlyPage.png" width="50%" alt="new bitly shorten page">
