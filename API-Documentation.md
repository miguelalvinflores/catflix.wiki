# API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.
## Profile
- A logged-in account may create, edit, and delete one of their own profiles, removing it from the list of visible profiles without causing a refresh/redirect. 
 
  + ```POST /api/profiles/:id```
  + ```PUT /api/profiles/:id```
  + ```DELETE /api/profiles/:id```
## Membership
- A logged-in account can change the type of membership with visible confirmation without causing a refresh/redirect.

  + ```POST /api/account/:id/membership```
  + ```PUT /api/account/:id/membership```
## Bookmarks
- A logged-in user profile can add or delete from their bookmarks with visible confirmation without causing a refresh/redirect.

  + ```POST /api/movies/:id/bookmarks/:profileId```
  + ```DELETE /api/movies/:id/bookmarks/:profileId```
## Likes
- A logged-in user profile can like/unlike a movie with visible confirmation without causing a refresh/redirect.

  + ```POST /api/movies/:id/likes/:profileId```
  + ```DELETE /api/movies/:id/likes/:profileId```