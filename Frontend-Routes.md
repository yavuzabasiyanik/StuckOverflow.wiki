# User-facing routes

## **/**
### Log in page
This page displays a log in form with a link to sign up, and a navigation bar
  - GET /
  - POST /
#

## **/signup**
### Sign up page
This page displays a signup form with a navigation bar
  - GET /signup
  - POST /signup
#

## **/questions**
### Questions page
This page displays a list of all the questions with a navigation bar
  - GET /questions
  - POST /questions/ask
  - logged in: 
    - GET /profile/:id
#

## **/questions/:id**
### Individual question
This page displays an individual question with all of its answers/votes with a delete and update button if it belongs to the currently logged in user.  It has a navigation bar at the top that displays a log in/signup buttons or a logout button for the logged in user.  Logged in users and vote for answers on this page.
 
  - GET /profile/:id
  - GET /questions/:id
  - POST /questions/:id
  - POST /questions/:id/answer
  - POST /answers/:id
  - DELETE /answers/:id
  - DELETE /questions/:id
  - API Routes:
    - POST /answers/:id/upvote
    - POST /answers/:id/downvote
#

## **/profile/:id**
### Profile page that displays all of the user's questions and answers
This page displays all of the user's questions and answers in lists in two tables.  Clicking on a answer or question will redirect the user to that question page.
#

- GET /questions/:id






