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
    * I would like the website to log me in upon successful completion of the log in form.
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent questions.
    * So that I can easily log out to keep my information secure.

## Questions
### Create Questions
- As a authorized user ( logged in ) I can create a new question.
  * I have access to a form to create a new question.
  * I can post up to 3 pictures for each individual question.
  * Upon form submission, I'm redirected to the question page, where the newest question created is listed first.
### Viewing Questions
- I can browse and view any questions as a user.
  * I can click on any questions on the question page
### Updating Questions
- I can update any questions I have created once I have logged in
  * There should be a button for any questions I have created that I can click to edit that question
  * I should be redirected to a form with all of the previous information is already prefilled out 
  * I should then be able to edit my question and hit a button to save my changes
  * If I do not want to edit anything I can hit a button to cancel
### Delete Questions
- I can delete any questions that I have created once I have logged in
  * For any questions that I have created there should be a delete button 
  * Once I click delete there should be a confirmation that pops up: 'Are you sure you want to delete this question?'
    - clicking the yes button will delete the post
    - clicking the no button will cancel the operation

## Answers

### Create Answers
- As an authorized user ( logged in ) I can create answers for questions.
  * I have access to a form to create a new answer.
  * I can post up to 3 pictures for each individual answer.
  * Upon form submission, I'm redirected to the individual question page, where the highest voted answer is listed first, followed by date ( oldest to newest)
### View Answers
- As a user, I can browse answers.
  * I can browse and view any answers.
### Update Answers
- As an authorized user ( logged in ) I can update any answers that I have created
  * There should be a button for any answers I have created that I can click to edit that question
  * I should be redirected to a form with all of the previous information is already prefilled out 
  * I should then be able to edit my answer and hit a button to save my changes
  * If I do not want to edit anything I can hit a button to cancel    
### Delete Answers
- As an authorized user ( logged in ) I can delete any answers that I have created
 * For any answers that I have created there should be a delete button 
 * Once I click delete there should be a confirmation that pops up: 'Are you sure you want to delete this question?'
    - clicking the yes button will delete the post
    - clicking the no button will cancel the operation
  
## Votes
### Create Vote
- As an authorized user ( logged in ) I can create an upvote or downvote on answers that are not my own.
  * By clicking an up arrow button I can create an upvote for the answer
  * By clicking an down arrow button I can create a downvote for the answer
### View Votes
- As a user I can see vote count for each answer.
### Update Vote
- As an authorized user I can update my vote.
  * If I have already voted for a question I can change my vote by clicking the opposing button which will destroy my other vote and update my vote to the opposing vote
### Delete Vote
- As an authorized user I can remove or delete my vote from an answer
  * By clicking the opposing button I can delete my vote. 

## Search
* As an unauthorized or authorized user, I can search for questions and answers by keyword.
* If no keywords match, the search returns "No results found."
    
