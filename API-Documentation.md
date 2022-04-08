# API Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Questions
* (Xiaowen) A logged-in user may update their own Questions, updating it on the list of visible Questions without causing a refresh/redirect. 

   `PUT /api/questions/:id`
* A logged-in user may delete one of their own Questions, removing it from the list of visible Questions without causing a refresh/redirect.

   `DELETE /api/questions/:id`

## Answers
* (Xiaowen) A logged-in user may update their own Answers, updating it on the list of visible Answers without causing a refresh/redirect. 

   `PUT /api/answers/:id`
* A logged-in user can delete one of their own Answers, removing it from the list of visible Answers without causing a refresh/redirect.

   `DELETE /api/answers/:id`

## BONUS: Comments
* A logged-in user can delete one of their own Comments, removing it from the list of visible Comments without causing a refresh/redirect.

   `DELETE /api/comments/:id`