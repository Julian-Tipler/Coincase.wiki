# Users
|   column name   | data type |          details          |
|:---------------:|:---------:|:-------------------------:|
| id              | integer   | not null                  |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| first_name      | string    | not null                  |
| last_name       | string    | not null,                 |

# Transactions
| column name | data type |      details      |
|:-----------:|:---------:|:-----------------:|
| id          | integer   | not null          |
| user_id     | string    | not null, indexed |
| coin_id     | string    | not null, indexed |
| price       | integer   | not null          |
| quantity    | integer   | not null          |
| order_type  | integer   | not null          |




