## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.
I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
So that I can try again without needing to refill forms I entered valid data into.

***

## Pins

### Create Pins

* As a logged in user, I want to be able to post new Pins.
  * When I'm on the `/new-pin` page:
    * I can add an image and submit a new Pin.
     
### View Pins

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Pins.
  * When I'm on the `/pins` page:
    * I can view the ten most recently posted Pins.
      * So that I can add them to my board if I would like.

* As a logged in _or_ logged out user, I want to be able to view a specific Pin.
  * When I'm on the `/pins/:id` page:
    * I can view the content of the Pin.
      
### Updating Pins

* As a logged in user, I want to be able to edit my Pins by clicking an Edit button associated with the Pin anywhere that Pin appears.
  * When I'm on the `/pins`, `/pins/:id`, or `/users/:id/pins` pages:
    * I can click "Edit" to make permanent changes to Pins I have posted.
      * So that I can fix any errors I make in my Pins.

### Deleting Pins

* As a logged in user, I want to be able to delete my Pins by clicking a Delete button associated with the Pin anywhere that Pin appears.
  * When I'm on the `/pins`, `/pins/:id`, or `/users/:id/pins` pages:
    * I can click "Delete" to permanently delete a Pin I have posted.
      * So that when I realize I shouldn't have publicly pinned something, I can easily remove it.


***

## Boards

### Create Boards

* As a logged in user, I want to be able to post new Boards.
  * When I'm on the `/new-board` page:
    * I can submit a new Board.
     
### View Boards

* As a logged in user, I want to be able to view my Boards.
  * When I'm on the `/users/:id/boards` page:
    * I can view all of my Boards and their Pins.

* As a logged in user, I want to be able to view a specific Board.
  * When I'm on the `/boards/:id` page:
    * I can view the content of the Board.
      
### Updating Boards

* As a logged in user, I want to be able to edit my Boards by clicking an Edit button associated with the Board anywhere that Board appears.
  * When I'm on the `/boards`, `/boards/:id`, or `/users/:id/boards` pages:
    * I can click "Edit" to make permanent changes to Boards I have posted.
      * So that I can fix any errors I make in my Boards.

### Deleting Boards

* As a logged in user, I want to be able to delete my Boards by clicking a Delete button associated with the Board anywhere that Board appears.
  * When I'm on the `/boards`, `/boards/:id`, or `/users/:id/boards` pages:
    * I can click "Delete" to permanently delete a Pin I have posted.
      
