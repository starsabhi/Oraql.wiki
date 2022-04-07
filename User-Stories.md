# Users

## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

Acceptance Criteria
  * 




## Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
   * When I'm on the `/login` page:
      * I would like to be able to enter my email and password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the log-in form.
         * So that I can seamlessly access the site's functionality
   * When I enter invalid data on the log-in form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.

## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
     * I can click on a Demo User button to log me in and allow me access as a normal user.
        * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
   * While on any page of the site:
      * I can log out of my account and be redirected to a page displaying recent Questions.
          * So that I can easily log out to keep my information secure.

# Questions

## Create Questions
* As a logged in user, I want to be able to post new Questions.
  * When I'm on the `/new-question` page:
    * I can write and submit a new Question.
      * So that I can ask questions about supernatural encounters and phenomena.
    * I can add one or more relevant tags to my question to help others searching for related topics.

## Viewing Questions
* As a logged in or logged out user, I want to be able to view a selection of the most recent Questions.
   * When I'm on the `/questions` page:
      * I can view the ten most recently posted Questions.
         * So that I can read and interact with the questions of other users.

* As a logged in or logged out user, I want to be able to view a specific Question and its associated Answers and comments on Answers.
  * When I'm on the `/questions/:id` page:
     * I can view the content of the Question, as well as the associated Answers and comments on Answers.
  
* As a logged in user, I want to be able to contribute to the Question discussion.
  * When I'm on the `/questions/:id` page:
     * I can add my own Answers and comments to Answers posted by other users.

## Updating Questions
* As a logged in user, I want to be able to edit my Questions by clicking an Edit button associated with the Question anywhere that Question appears.
  * When I'm on the `/questions`, `/questions/:id`, or `/users/:id/questions` pages:
    * I can click "Edit" to make permanent changes to Questions I have posted.
       * So that I can fix any errors I make in my Question.

## Deleting Questions
* As a logged in user, I want to be able to delete my Questions by clicking a Delete button associated with the Question anywhere that Question appears.
  * When I'm on the `/questions`, `/questions/:id`, or `/users/:id/questions` pages:
    * I can click "Delete" to permanently delete a Question I have posted.
       * So that when I realize I shouldn't have publicly said something, I can easily remove it.

# Answers

## Create Answers
* As a logged in user, I want to be able to submit a new Answer to a Question.
  * When I'm on the `/questions/:id/new-answer` page:
    * I can write and submit a new Answer to that Question.
      * So that I can give an answer based on my personal experience and knowledge.

## Update Answers
* As a logged in user, I want to be able to edit any Answers I have posted.
  * When I'm on the `/questions/:id` page:
    * I can click "Edit" next to the answer to go to the page `/answers/:id/edit`.
       * Where my previous answer is already populated.
         * So I can make changes to it.

## Deleting Answers
* As a logged in user, I want to be able to delete my Answers by clicking a Delete button associated with the Answer anywhere that Answer appears.
  * When I'm on the `/questions/:id` pages:
    * I can click "Delete" next to the Answer to permanently delete an Answer I have posted.
       * So that when I realize I shouldn't have publicly said something, I can easily remove it.


# Search Questions

## Search Interface
* As a logged in or logged out user I want to be able to use a search bar in the nav bar to search for Questions.
  * When I type a keyword or phrase into the search bar and submit the search on any page:
    * I will be shown a page with results that contain my search at `/search`.
      * So that I can click on and navigate to `/questions/:id` for that Question.
    * If there are no relevant results found, I will be shown a page that says there are no results found.





# Bonus
## Comments

## Create Comments
* As a logged in user, I want to be able to submit a new Comment to an Answer.
  * When I'm on the `/answers/:id/new-comment` page:
    * I can write and submit a new comment to that Answer.
      * So that I can contribute to the discussion based on my personal experience and knowledge.

## Update Comments
* As a logged in user, I want to be able to edit any Comments I have posted.
  * When I'm on the `/questions/:id` page:
    * I can click "Edit" next to the Comment to go to the page `/comments/:id/edit`.
       * Where my previous comment is already populated.
         * So I can make changes to it.

## Deleting Comment
* As a logged in user, I want to be able to delete my Comments by clicking a Delete button associated with the Comment.
  * When I'm on the `/questions/:id` pages:
    * I can click "Delete" next to the Comment to permanently delete a Comment I have posted.
       * So that when I realize I shouldn't have publicly said something, I can easily remove it.

