
# Navbar
A navbar is displayed across all pages of the app, and contains links to:
 
 `GET /`

 `GET /users/signup`

 `GET /users/login`

 `POST /users/logout`

 `GET /questions/new`

 `POST /search/results`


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

# /
This page displays all questions

* Route to page:

    `GET /`
* Routes from page:

    `GET /questions/:id`


# /questions/new
This page displays a form for creating a new question

* Route to page:

    `GET /questions/new`
* Routes from page:

    `POST /questions`

    `GET /` (cancel creating a new question and redirect to the home page displaying all questions)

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

    `GET /questions/:id/`  (cancel creating a new answer and redirect to the question page)

# /search/results
This page displays results of a search
* Route to page:

    `POST /search/results`
* Routes from page:

    `GET /questions/:id`  (a list of questions)
# /tags/:id
This page displays a list of questions with a specific tag
* Route to page:

    `GET /tags/:id`
* Routes from page:

    `GET /questions/:id`  (a list of questions)