## `GET /urls/new` route

purpose: shortening long URL input

* text input field for the original (long) URL and handling valid inputs that
    * start with:
      - [x] https://
      - [x] https://www.
      - [ ] https://example.com
      - [x] www.
    * end with: - [ ] valid url ending (.com,...)
* submit button: make `POST /urls` request

<img src="https://github.com/tripleboba/Turn-Bitly/blob/master/display/createBitlyPage.png" width="50%" alt="new bitly shorten page">
