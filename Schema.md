# `user`
| `column name`     | `data type` | `details`                  |   
|-------------------|-------------|----------------------------|
| id                | integer     | not null, indexed, unique  |   
| username          | string      | not null, indexed, unique  |   
| password_digest   | string      | not null                   |   
| session_token     | string      | not null, indexed, unique  |   
| created_at        | datetime    | not null                   |   
| updated_at        | datetime    | not null                   | 

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true


# `products`
| `column name`     | `data type` |          `details`          |
|-------------------|-------------|:---------------------------:|
| id                | integer     | not null, indexed, unique   |
| name              | string      | not null, indexed, unique   |
| brand             | string      | not null                    |
| release_date      | date        | not null                    |  
| colorway          | string      | not null                    |  
| technology        | string      | not null                    | 
| category          | string      | not null                    |
| type/silhouette   | string      | not null                    |
| seller_id         | integer     | not null                    |
| main_color        | string      | not null                    |
| price             | integer     | not null                    |
| size              | float       | not null                    |
| create_at         | datetime    | not null                    |
| update_at         | datetime    | not null                    |

* seller_id references users
* index on name, unique: true

# `listings`
| `column name` | `data type` |          `details`        |
|---------------|-------------|---------------------------|
| id            | integer     | not null, indexed, unique |
| product_id    | string      | not null, indexed, unique |
| price         | integer     | not null                  |
| size          | float       | not null                  |
| create_at     | datetime    | not null                  |
| update_at     | datetime    | not null                  |

* product_id references products

# `shopping_cart`
| `column name` | `data type` | `details`                 |   
|---------------|-------------|---------------------------|
| id            | integer     | not null, indexed, unique |   
| user_id       | string      | not null, indexed, unique |   
| product_id    | integer     | not null, indexed, unique |   
| created_at    | datetime    | not null                  |   
| updated_at    | datetime    | not null                  |   

* user_id references users
* product_id references product
* index on [:user_id, :product_id], unique: true