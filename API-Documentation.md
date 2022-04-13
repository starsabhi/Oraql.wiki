# API Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.


## Answers
* A logged-in user may update their own Answers, updating it on the list of visible Answers without causing a refresh/redirect. 

   `PUT /questions/:id/answers/:id`
* A logged-in user can delete one of their own Answers, removing it from the list of visible Answers without causing a refresh/redirect.

   `DELETE /questions/:id/answers/:id`

## BONUS: Comments
* A logged-in user can delete one of their own Comments, removing it from the list of visible Comments without causing a refresh/redirect.

   `DELETE /api/comments/:id`