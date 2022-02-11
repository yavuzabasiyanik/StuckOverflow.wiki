# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Stuck Overflow Answers
* A logged in user can upvote or downvote an answer with visible confirmation without causing a refresh/redirect.
  - POST /api/answers/:id/upvote/
  - POST /api/answers/:id/downvote
  - DELETE /api/answers/:id/upvote/:id
  - DELETE /api/answers/:id/downvote/:id