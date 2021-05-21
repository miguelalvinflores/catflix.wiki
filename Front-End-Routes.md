# User-facing routes
## ```/login```
### Log in page
This page displays a log in form
+ ```GET /login```
+ ```POST /login```

## ```/signup```
### Sign up page
This page displays a signup form.
+ ```GET /signup```
+ ```POST /signup```

## ```/```
### Homepage(Splash Page)
This page displays the splash page with an option to either sign-in or login an account. Moreover, the splash page would contain additional information regarding what the site could offer to its members. Logged-in users will be redirected to ```/browse`` page.
+ ```GET /```

## ```/account/:id/profiles```
### Profile Page
This page displays the account's identifying information that was collected during account creation, and allows logged in accounts to delete the profiles associated with their account.
+ ```GET /account/:id/profiles```
+ ```DELETE /account/:id/profiles/:id```
+ ```PUT /account/:id/profiles/:id```


## ```/browse```
### Browse Page
This page displays the list of available movies with which a logged-in user can watch, as well as a navigation bar with logout buttons and user settings, and a search bar. Movies are filtered by their genres.
+ ```GET /browse```


## ```/search-page```
### Search Page
This page displays movies matching what the user has typed into the search bar. They could then update the list of movies via changing the their search terms. 
+ ```POST /search-page```


## ```/watch/movies/:id```
### Watch Movie Page
This page displays movie player that runs the selected movie. They could bookmark, like/unlike the specific movie, as well as controlling the movie player. 
+ ```GET /watch/movies/:id```

