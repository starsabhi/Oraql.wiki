(https://github.com/Alec-Keeler/jan_demo_code/wiki/Front-End-Routes)

(https://github.com/appacademy-starters/express-project-planning-example/wiki/Frontend-Routes)


# Navbar
A navbar is displayed across all pages of the app, and contains links to:

 `GET /users`

 `GET /users/signup`

 `GET /users/login`

 `GET /users/logout`

 `GET /posts`

 `GET /posts/new`

# /users/login
This page displays a log in form

* Route to page:

    `GET /users/login`
* Routes from page:

    `POST /users/login`
# /users/signup
This page displays a sign up form

* Route to page:

    `GET /users/signup`
* Routes from page:

    `POST /users/signup`
# /users
This page displays a table of all users

* Route to page:

    `GET /users`
# /questions
This page displays all questions

* Route to page:

    `GET /questions`
* Routes from page:

    `DELETE /questions/:id`

    `PUT /questions/:id`

# /questions/new
This page displays a form for creating a new question

* Route to page:

    `GET /questions/new`
* Routes from page:

    `POST /questions`

# /questions/:id
This page displays a specific question and all answers to the question
* Route to page:

    `GET /questions/:id`
* Routes from page:

    `some route`
