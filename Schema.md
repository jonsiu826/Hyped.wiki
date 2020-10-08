# `users`
| column name         |  data type  |   details                  |   
|---------------------|-------------|----------------------------|
| `id`                | integer     | not null, indexed, unique  |   
| `username`          | string      | not null, indexed, unique  |   
| `password_digest`   | string      | not null                   |   
| `session_token`     | string      | not null, indexed, unique  |   
| `created_at`        | datetime    | not null                   |   
| `updated_at`        | datetime    | not null                   | 

* `index on username, unique: true`
* `index on email, unique: true`
* `index on session_token, unique: true`


# `products`
| column name         | data type   |          details            |
|---------------------|-------------|:---------------------------:|
| `id`                | integer     | not null, indexed, unique   |
| `name`              | string      | not null, indexed, unique   |
| `brand`             | string      | not null                    |
| `release_date`      | date        | not null                    |  
| `colorway`          | string      | not null                    |  
| `technology`        | string      | not null                    | 
| `category`          | string      | not null                    |
| `silhouette`        | string      | not null                    |
| `main_color`        | string      | not null                    |
| `designer`          | string      | not null                    |
| `size`              | float       | not null                    |
| `create_at`         | datetime    | not null                    |
| `update_at`         | datetime    | not null                    |

* `index on name, unique: true`

# `reviews`
| column name   | data type |          details          |
|---------------|-----------|:-------------------------:|
| `id`          | integer   | not null, indexed, unique |
| `description` | text      | not null                  |
| `rating`     | integer   | not null                  |
| `user_id`     | integer   | not null, indexed, unique |
| `product_id`  | integer   | not null, indexed, unique |
| `create_at`   | datetime  | not null                  |
| `update_at`   | datetime  | not null                  |

* `user_id references users`
* `product_id references products`
* `index on [:user_id, :product_id], unique: true`

# `tags`
| column name   | data type |          details          |
|---------------|-----------|:-------------------------:|
| `id`          | integer   | not null, indexed, unique |
| `brand`       | string    | not null                  |
| `category`    | string    | not null                  |
| `silhouette`  | string    | not null                  |
| `main_color`  | string    | not null                  |
| `create_at`   | datetime  | not null                  |
| `update_at`   | datetime  | not null                  |

# `taggings`
| column name   | data type |          details          |
|---------------|-----------|:-------------------------:|
| `id`          | integer   | not null, indexed, unique |
| `tag_id`      | integer   | not null, indexed, unique |
| `product_id`  | integer   | not null, indexed, unique |
| `create_at`   | datetime  | not null                  |
| `update_at`   | datetime  | not null                  | 

* `tag_id references users`
* `product_id references products`
* `index on [:tag_id, :product_id], unique: true`