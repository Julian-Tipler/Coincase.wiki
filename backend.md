## HTML

* GET /  StaticPagesController#root

## API Endpoints

## users
* GET /api/users/:user_id - show - retrieves the user's auth data
* POST /api/users - sign up - signs up a new user

## transactions
  #current_user used on the backend to get the current user's id
* GET /api/transactions - index - user's transactions
  #includes total portfolio worth too
  #includes each coin quantity and total worth
  #performs a fetch for each coin
* POST /api/transactions - post a buy/sell transaction to the database

## session
* POST /api/session - login
* DELETE /api/session - logout