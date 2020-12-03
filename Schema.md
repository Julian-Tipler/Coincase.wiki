# Users
|   column name   | data type |          details          |
|:---------------:|:---------:|:-------------------------:|
| id              | integer   | not null                  |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| current_portfolio_balance | integer   | not null        |
| cash            | integer   | not null |



# Transactions
| column name | data type |      details      |
|:-----------:|:---------:|:-----------------:|
| id          | integer   | not null          |
| user_id     | string    | not null, indexed |
| coin_id     | string    | not null, indexed |
| sale_price  | integer   | not null          |
| quantity    | integer   | not null          |



# Coins
| column name | data type |  details |
|:-----------:|:---------:|:--------:|
| id          | integer   | not null |
| symbol      | integer   | not null |
| name        | string    | not null |
| price       | integer   | not null |


# Portfolio Slices
| column name | data type |  details          |
|:-----------:|:---------:|:--------:         |
| id          | integer   | not null          |
| user_id     | integer   | not null          |
| portfolio_balance| integer| not null        |
| date_time   | datetime  |not null, indexed  |



