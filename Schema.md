``* 1. * **``**``# Users
|   column name   | data type |          details          |
|:---------------:|:---------:|:-------------------------:|
| id              | integer   | not null                  |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| portfolio_worth | integer   | not null, indexed, unique |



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
| name        | string    | not null |
| price       | integer   | not null |

# Sample State
{
	entities: {
		users: {
            1: {
                id: 1,
                username: 'Julian',
            },
            2: {
                id: 2,
                username: 'Bradley'
            }
        },
        transactions: {
            1: {
                id: 1
                user_id: 1
            },
            2: {
                id: 1
                user_id: 1
            }
        },
        coins: {
            1: {
                id: 1
                name: 'Bitcoin'
            }
            2: {
                id: 2
                name: 'Etherium'
            }
        }
	},
	session: {
		currentUser: 1
	},
	ui: {
		modalOpen: true
	},
	errors: {
		userErrors: [],
		sessionErrors: [],
		postErrors: []
	}
}

