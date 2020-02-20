## Users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, pimary key      |
| name            | string    | not null                  |
| email           | string    | not null, unique, indexed |
| password_digest | string    | not null                  |
| session_token   | string    | not null, unique, indexed |
| cash_balance    | float     | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## Stock
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, pimary key      |
| name            | string    | not null, unique, indexed |
| value           | integer   | not null                  |
| high            | float     | not null                  |
| low             | float     | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## Transactions
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, pimary key      |
| stock_id        | integer   | not null, unique, indexed |
| user_id         | integer   | not null, unique, indexed |
| transaction_type| string    | not null                  |
| price           | integer   | not null                  |
| quantity        | integer   | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## MyPortfolio
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, pimary key      |
| stock_name      | string    | not null, unique, indexed |
| quantity        | integer   | not null                  |
| current_value   | integer   | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

