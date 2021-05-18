# User Stories
## Users
### Landing Page 
- As an unregistered and unauthorized user, I want to be able to log in, sign up, or become a guest user.
  * When I'm on the ```/``` page:
    + I would like to understand what the site is used for
      + ... via descriptive text
    + I would like to be able to create a new account or sign in as a demo user.
      + ... so that I can access the utility of the site
### Sign up
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the ```/signup``` page:
    + I would like to be able to enter my email, and preferred password on a clearly laid out form.
    + I would like the website to log me in upon successful completion of the sign-up form.
      + ... so that I can seamlessly access the site's functionality.
  * When I enter invalid data on the sign-up form:
    + I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      + ... so that I can try again without needing to refill the forms I entered valid data into.
### Log in
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm in the ```/login``` page:
    + I would like to be able to enter my email and password on a clearly laid out form.
    + I would like the website to log me in upon successful completion of the lob-up form.
      + ... so that I can seamlessly access the site's functionality.
  * When I enter invalid data on the log-in form:
    + I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      + ... so that I can try again without needing to refill the forms I entered valid data into.
### Guest User
- As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the ```/signup``` and ```/login``` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the ```/signup``` or ```/login``` pages:
    + I can click on a Guest User button to log me in and allow me access as a normal user.
      + so that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
- As a logged-in user, I want to log out via a log-out button in the account dropdown menu on the navigation bar.
  * While browsing for videos:
    + I can log out of my account and be redirected to the landing page.    
      + ... so that I can easily log out to keep my information secure.
      + Bonus: ... and receive a message that confirms I have been logged out.
## Cat Videos
### Viewing Videos
- As a logged-in user, I want to be able to view a selection of cat videos.
  * When I'm on the ```/browse``` page:
    + I can choose which profile I want to view as, from the profiles in my account.
    + I can view a list of videos.
      + ... so that I can choose what I want to watch.
    + I can hover over the video to get a video thumbnail.
      + ... so that I can view more information about a video I might be interested in watching.
      + Bonus: ... so that I can bookmark the video to watch later, or remove a previously placed bookmark.
- As a logged-in user, I want to be able to view a specific video.
  * When I'm on the ```/watch/:id``` page:
    + I can view the video, on an interactive player.














### Updating Products
- As a logged-in user, I want to be able to edit my Product Launches by clicking an Edit button associated with the Product Launch anywhere that product appears.
  * When I'm on the ```/products```, ```/products/:id```, or ```/users/:id/products``` pages:
    + I can click "Edit" to make permanent changes to the Product Launches I have posted.
      + ... so that I can fix any errors I make in my launched products.
### Deleting Products
- As a logged-in user, I want to be able to delete my Product Launches by clicking a Delete button associated with the product anywhere that product appears.
  * When I'm on the ```/products```, ```/products/:id```, or ```/users/:id/products``` pages:
    + I can click "Delete" to permanently delete a Product Launch I have posted.
      + ... so that when I launch a product by mistake, I can easily remove it.

## Comments
### Create Comments
- As a logged-in user, I want to be able to post new comments.
  * When I'm on the ```/products/:id``` page:
    + I can write and submit a new product comment.
      + ... so that I can share my thoughts with the product creator and fellow product hunters.
### Viewing Comments
- As a logged-in or logged-out user, I want to be able to view a selection of the most recent comments.
  * When I'm on the ```/products/:id``` page:
    + I can view all the associated product's comments.
      + ... so that I can read and interact with the thoughts/reviews of fellow users.
### Updating Comments
- As a logged-in user, I want to be able to edit my Comments by clicking an Edit button associated with the Comment anywhere that comment appears.
  * When I'm on the ```/products```, ```/products/:id```, or ```/users/:id/products``` pages:
    + I can click "Edit" to make permanent changes to the Product Launches I have posted.
      + ... so that I can fix any errors I make in my comments.
### Deleting Comments
- As a logged-in user, I want to be able to delete my comments by clicking a Delete button associated with the product anywhere that product appears.
  * When I'm on the ```/products```, ```/products/:id```, or ```/users/:id/products``` pages:
    + I can click "Delete" to permanently delete a comment I have posted.
      + ... so that when I realize I shouldn't have publicly said something, I can easily remove it.