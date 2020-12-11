## # HTML
* GET /  StaticPagesController#root

## API Endpoints

## Users
* GET /api/users/:user_id - show - retrieves the user's auth data
* POST /api/users - sign up - signs up a new user

## Session
* POST /api/session - login
* DELETE /api/session - logout

## Transactions
* GET /api/transactions/:user_id - get a history of the user’s transactions
* POST /api/transactions - post a sale to the database

## Coins
* GET /api/coins - get all coins data
* GET /api/coins/:id - view coin price