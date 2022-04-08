
# Navbar
A navbar is displayed across all pages of the app, and contains links to:
 
 `GET /`

 `GET /users/signup`

 `GET /users/login`

 `GET /users/logout`

 `GET /search`

 `GET /questions/new`

# /users/login
This page displays a log in form

* Route to page:

    `GET /users/login`

* Routes from page:

    `POST /users/login`

    `GET /users/signup`

# /users/signup
This page displays a sign up form

* Route to page:

    `GET /users/signup`
* Routes from page:

    `POST /users/signup`

    `GET /users/login`

# /questions
This page displays all questions

* Route to page:

    `GET /questions`
* Routes from page:

    `GET /questions/new`

    `GET /questions/:id`

    `POST /questions/:id/delete`

    `GET /questions/:id/edit`

# /questions/new
This page displays a form for creating a new question

* Route to page:

    `GET /questions/new`
* Routes from page:

    `POST /questions`

    `GET /questions` (cancel creating a new question and redirect to Questions page)

# /questions/:id
This page displays a specific question and all answers to the question
* Route to page:

    `GET /questions/:id`
* Routes from page:

    `GET /questions/:id/answers/new`

    `PUT /answers/:id`  (API route)

    `DELETE /answers/:id` (API route)

# /questions/:id/answers/new
This page displays a form to create a new answer to a question
* Route to page:

    `GET /questions/:id/answers/new`
* Routes from page:

    `POST /questions/:id/answers`

    `GET /questions/:id/`  (cancel creating a new answer)

# /search/results
This page displays results of a search
* Route to page:

    `GET /search/results`
* Routes from page:

    `GET /questions/:id`  (a list of questions)