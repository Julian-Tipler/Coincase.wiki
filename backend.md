## HTML
* GET /  StaticPagesController#root

## API Endpoints

## users
* GET /api/users/:user_id - show - retrieves the user's auth data
* POST /api/users - sign up - signs up a new user

## session
* POST /api/session - login
* DELETE /api/session - logout

## transactions
* GET /api/transactions/:user_id - get a history of the user’s transactions
* POST /api/transactions - post a sale to the database

## coins
* GET /api/coins - get all coins data
* GET /api/coins/:id - view coin price