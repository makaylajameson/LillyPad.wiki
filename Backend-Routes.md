# Backend Routes

## Users

GET /api/users
* Returns the information for all users

GET /api/users/:id
* Returns the information for one user

## Sessions

GET /api/auth
* Returns the information for the logged in user

POST /api/auth/signup
* Signs a new user up

POST /api/auth/login
* Logs in a user

DELETE /api/auth/
* Logs out a user

## Boards

GET /api/boards
* Returns the information for the boards of the current user

POST /api/boards
* Creates a new board for the current user

GET /api/boards/:id
* Returns the information for one board

PUT /api/boards/:id
* Edits the information for one board

DELETE /api/boards/:id
* Deletes a board

## Cards

GET /api/cards
* Returns the information for the cards of a project

POST /api/cards
* Creates a new card for a project

GET /api/cards/:id
* Returns the information for one card

PUT /api/cards/:id
* Edits the information for one card

DELETE /api/cards/:id
* Deletes a card
