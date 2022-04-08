# Users

## Navbar
* As a logged in or logged out user, I want to have access to login/logout, sign up, home page, search bar, ask-a-question button and our mystery icon.
 * When I'm on any page:
   * I can get to log in, sign up, home page, search bar, ask-a-question button and our mystery icon.

**Acceptance Criteria**
- [ ] when clicking on any button, users will be taken to corresponding page.
- [ ] when clicking on ask-a-question button, logged out users will be taken to log in page, while logged in users will be taken to the create a question page.


## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.


As a User, I want to create an account so I can use the website. 

**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Sign Up (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a sign up form.
- [ ] After filling out the form and clicking a Submit button an account is created. 
- [ ] A message is displayed to the user indicating that the account has been created. (optional)
- [ ] The user is redirected to the home page.
- [ ] On navbar, username is displayed that indicates that the user is now logged in. 

Error handling:
- [ ] If the username/email already exists, the signup form fails, error message appears
- [ ] A message is displayed to the end user indicating which fields are invalid. A user must have username(string; 20 characters), email (string; 255 characters) and password (string; 30 characters). 



## Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
   * When I'm on the `/login` page:
      * I would like to be able to enter my email and password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the log-in form.
         * So that I can seamlessly access the site's functionality
   * When I enter invalid data on the log-in form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.


As a User, I want to login with my previously created account so I can use the website. 

**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log In (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a login form. 
- [ ] After filling out the form with username and password and clicking a Login button the user is logged in.  
- [ ] A message is displayed to the user indicating that the user has successfully logged in (optional) 
- [ ] The user is redirected to the home page.
- [ ] The user can visually identify they’ve been logged in by having their username displayed in the navigation bar. 
- [ ] A logout button will be displayed in nav bar.

Error handling:
- [ ] If the username/password combination is wrong, or the user does not exist the login fails. 
- [ ] A message is displayed to the end user indicating which fields are invalid. 


## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on nav bar to allow me to visit the site as a guest without signing up or logging in.
     * I can click on a Demo User button to log me in and allow me access as a normal user.
        * So that I can test the site's features and functionality without needing to stop and enter credentials.


As a Project Manager, I can use a Demo Account so that I can use the application without having to use the signup form.  

**Acceptance Criteria**
- [ ] A link/button titled “Demo Login” in the nav bar (only when logged out)
- [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form. 
- [ ] The user is redirected as if they successfully completed the Log In form.
- [ ] The demo user can visually identify they’ve been logged in by having their username displayed in the navigation bar. 



## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
   * While on any page of the site:
      * I can log out of my account and be redirected to a page displaying recent Questions.
          * So that I can easily log out to keep my information secure.


As a Logged In User, I can log out of my account so I can ensure it isn’t used without my permission. 

**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log Out (only when logged in)
- [ ] When clicking this button/link the session ends and the user is logged out. 
- [ ] When refreshing the page or traveling to other pages the user does not appear to be logged in 
- [ ] The logged out user can log in with a separate account without issue. 


# Questions

## Create Questions
* As a logged in user, I want to be able to post new Questions.
  * When I'm on the `/questions/new` page:
    * I can write and submit a new Question.
      * So that I can ask questions about supernatural encounters and phenomena.
    * I can add one or more relevant tags to my question to help others searching for related topics.

**Acceptance Criteria**
- [ ] The form has an input area for the question
- [ ] The form has a select area for a dropdown menu of a list of tags
- [ ] The form has a submit button to post the question. When clicking the button the user is redirected to that newly created question's page.
- [ ] The form has a cancel button to cancel creating the question. When clicking the button the user is redirected to the page displaying all questions.

Error handling
- [ ] Input cannot be empty. If input is empty, submission will fail and an error message will be displayed.
- [ ] If a question does not have a tag, submission will fail and an error message will be displayed.

## Viewing Questions
* As a logged in or logged out user, I want to be able to view a selection of the most recent Questions.
   * When I'm on the `/` page:
      * I can view all recently posted Questions.
         * So that I can read and interact with the questions of other users.

**Acceptance Criteria**
- [ ] Displays all recently posted Questions ordered by created date. 
- [ ] Each question has its own link on the text.
- [ ] Each question has tags.
- [ ] When clicking on a question, users will be taken to the page of that specific Question and its associated Answers.

## Viewing A Question
* As a logged in or logged out user, I want to be able to view a specific Question and its associated Answers.
  * When I'm on the `/questions/:id` page:
     * I can view the content of the Question, as well as the associated Answers.
  
* As a logged in user, I want to be able to contribute to the Question discussion.
  * When I'm on the `/questions/:id` page:
     * I can add my own Answers.

* As a logged in user that created the question, I want to be able to delete the question.
  * When I'm on the `/questions/:id` page:
    * I can delete my own question, including all associated Answers.

**Acceptance Criteria**
- [ ] Displays the Question and its associated Answers and Tags.
- [ ] A edit button (question that the logged in user created). When clicking on the button, users will be taken to a page with a form to edit the question.
- [ ] A delete button (question that the logged in user created). When clicking on the button, users will be taken to the home page.
- [ ] A button to create new answer for that question (for logged in users). When clicking on the button, users will be taken to the page to create a new answer for that question.
- [ ] For logged out users, when clicking on the button to create an answer, users will be redirected to the log in page.
- [ ] A button to edit an answer that the logged in user created (see updating questions user story).
- [ ] A button to delete an answer that the logged in user created. When clicking on the delete button, the answer that the logged in user created will disappear.



## Updating Questions
* As a logged in user, I want to be able to edit my Questions by clicking an Edit button associated with the Question anywhere that Question appears.
  * When I'm on the `/questions/:id` page:
    * I can click "Edit" to make permanent changes to Questions I have posted.
       * So that I can fix any errors I make in my Question.

**Acceptance Criteria**
- [ ] Displays content of the current question
- [ ] Displays a form to edit the current question (for the user that created the question)
- [ ] Has a submit button. When clicking on the button, user will be redirected to the page of that question.
- [ ] Has a cancel button. When clicking on the button, user will be redirected to the page of that question without any change of the question.

Error handling
- [ ] Input cannot be empty. If input is empty, submission will fail and an error message will be displayed.
- [ ] If a question does not have a tag, submission will fail and an error message will be displayed.


# Answers

## Create Answers
* As a logged in user, I want to be able to submit a new Answer to a Question.
  * When I'm on the `/questions/:id/answers/new` page:
    * I can write and submit a new Answer to that Question.
      * So that I can give an answer based on my personal experience and knowledge.

**Acceptance Criteria**
- [ ] Displays content of the current question.
- [ ] Displays a form to add a new answer to the question.
- [ ] Has a text area.
- [ ] Has a submit button. When clicking on the button, user will be redirected to the page of that question.
- [ ] Has a cancel button. When clicking on the button, user will be redirected to the page of that question without creating a new answer.

Error handling
- [ ] Text area cannot be empty. If text area is empty, submission will fail and an error message will be displayed.



## Update Answers
* As a logged in user, I want to be able to edit any Answers I have posted.
  * When I'm on the `/questions/:id` page:
    * I can click "Edit" next to the answer to get a form in the same page.
       * Where my previous answer is already populated.
         * So I can make changes to it.

**Acceptance Criteria**
- [ ] Displays content of the current question.
- [ ] Displays all the other answers.
- [ ] The current question disappears.
- [ ] Displays a form that contains the current answer in the text area to edit the current answer.
- [ ] Has a submit button. When clicking on the button, the form will disappear and user will see the updated answer.
- [ ] Has a cancel button. When clicking on the button, the form will disappear and user will see the original answer.

Error handling
- [ ] Text area cannot be empty. If text area is empty, submission will fail and an error message will be displayed.


# Search Questions

## Search Interface
* As a logged in or logged out user I want to be able to use a search bar in the nav bar to search for Questions.
  * When I type a keyword or phrase into the search bar and submit the search on any page:
    * I will be shown a page with results that contain my search at `/search/results`.
      * So that I can click on and navigate to `/questions/:id` for that Question.
    * If there are no relevant results found, I will be shown a page that says there are no results found.

**Acceptance Criteria**
- [ ] Displays all related Questions ordered by created date. 
- [ ] Each question has its own link on the text.
- [ ] Each question has tags.
- [ ] When clicking on a question, users will be taken to the page of that specific Question and its associated Answers.
- [ ] If there are no relevant results found, display a message that says there are no results found.

Error handling
- [ ] Input cannot be empty. If input is empty, submission will fail.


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

