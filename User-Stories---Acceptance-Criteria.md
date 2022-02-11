# User Stories

## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my username, first name, last name, password, and email on a form.
    * I would like the website to log me in upon successful completion of the sign-up form.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

## Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my username and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent questions.
    * So that I can easily log out to keep my information secure.

## Questions
* As an authorized or unauthorized user, I can browse questions.
* As a authorized user ( logged in ) I can create a new question.
  * I have access to a form to create a new question.
  * I can post up to 3 pictures for each individual question.
  * Upon form submission, I'm redirected to the question page, where the newest question created is listed first.
  * I can browse and view any questions.
    * For questions I created, I can update and delete.

## Answers
* As an authorized or unauthorized user, I can browse answers.
* As an authorized user ( logged in ) I can create answers for questions.
  * I have access to a form to create a new answer.
  * I can post up to 3 pictures for each individual answer.
  * Upon form submission, I'm redirected to the individual question page, where the highest voted answer is listed first, followed by date ( oldest to newest)
  * I can browse and view any answers.
    * For answers I created, I can update and delete.
  
## Votes
* As an authorized and unauthorized user, I can see vote count for each answer.
* As an authorized user ( logged in ) I can upvote/downvote on answers that are not my own.
* As an authorized user I can remove/change my vote.

## Search
* As an unauthorized or authorized user, I can search for questions and answers by keyword.
* If no keywords match, the search returns "No results found."
    
