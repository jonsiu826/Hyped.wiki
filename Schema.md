# User

| column name     | data type | details                   |   |   |
|-----------------|-----------|---------------------------|---|---|
| id              | integer   | not null, indexed, unique |   |   |
| username        | string    | not null, indexed, unique |   |   |
| password_digest | string    | not null                  |   |   |
| session_token   | string    | not null, indexed, unique |   |   |
| created_at      | datetime  | not null                  |   |   |
| updated_at      | datetime  | not null                  |   |   |


# Product
| column name | data type | details                   |   |   |
|-------------|-----------|---------------------------|---|---|
| id          | integer   | not null, indexed, unique |   |   |
| name        | string    | not null, indexed, unique |   |   |
| seller_id   | integer   | not null                  |   |   |
| price       | integer   | not null                  |   |   |
| description | text      | not null                  |   |   |
| size        | float     | not null                  |   |   |
| brand       | string    | not null                  |   |   |
| colorway    | string    | not null                  |   |   |
| image_url   | string    | not null                  |   |   |
| create_at   | datetime  | not null                  |   |   |
| update_at   | datetime  | not null                  |   |   |


# Shopping Cart
| column name | data type | details                   |   |   |
|-------------|-----------|---------------------------|---|---|
| id          | integer   | not null, indexed, unique |   |   |
| user_id     | string    | not null, indexed, unique |   |   |
| product_id  | integer   | not null                  |   |   |
| created_at  | datetime  | not null                  |   |   |
| updated_at  | datetime  | not null                  |   |   |