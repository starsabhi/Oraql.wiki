(copied from https://github.com/Alec-Keeler/jan_demo_code/wiki/Front-End-Routes)

(another template: https://github.com/appacademy-starters/express-project-planning-example/wiki/Frontend-Routes)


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
# /posts
This page displays all posts

* Route to page:

    `GET /posts`
* Routes from page:

    `DELETE /posts/:id`

    `PUT /posts/:id`

# /posts/new
This page displays a form for creating a new post

* Route to page:

    `GET /posts/new`
* Routes from page:

    `POST /posts`
