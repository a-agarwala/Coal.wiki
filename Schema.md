## `users`

|    column name   | data type |          details          |
|------------------|-----------|---------------------------|
| `id`             | integer   | not null, primary key     |
| `username`       | string    | not null, indexed, unique |
| `email address`  | string    | not null, indexed, unique |
| `first_name`     | string    | not null                  |
| `last_name`      | string    | not null                  |
| `wallet`         | integer   | not null, default: 0      |
| `session_token`  | string    | not null, indexed, unique |
| `password_digest`| string    | not null                  |
| `created_at`     | datetime  | not null                  |

* associations: has_many owned_games ; has_one shopping_cart

## `games`

|  column name   | data type |            details            |
|----------------|-----------|-------------------------------|
| `id`           | integer   | not null, primary key         |
| `title`        | string    | not null, indexed, unique     |
| `price`        | integer   | not null, at least: 1 (cents) |
| `metascore`    | integer   | not null                      |
| `developer`    | string    | not null                      |
| `publisher`    | string    | not null                      |
| `requirements` | text      | not null                      |
| `small_desc`   | text      | not null                      |
| `main_desc`    | text      | not null                      |


## `reviews`

|  column name | data type |        details        |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `recommended`| boolean   | not null              |
| `votes`      | integer   | not null              |
| `author_id`  | integer   | not null              |
| `game_id`    | integer   | not null              |
| `body`       | text      | not null              |
| `created_at` | datetime  | not null              |

* foreign keys: `author_id`-`users` table; `game_id`-`games` table


## `users_owned_games`

|   column name   | data type |        details        |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `owner_id`      | integer   | not null              |
| `game_id`       | integer   | not null              |
| `purchase_date` | datetime  | not null              |

* foreign keys: `owner_id`-`users` table; `game_id`-`games` table


## `shopping_carts`

|   column name   | data type |        details        |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `user_id`       | integer   | not null              | 
| `created_at`    | datetime  | not null              |

* foreign key: `user_id`-`users` table


## `shopping_cart_games`

|   column name   | data type |        details        |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `cart_id`       | integer   | not null              |
| `game_id`       | integer   | not null              |  

* foreign keys: `cart_id`-`shopping_carts` table; `game_id`-`games` table


## `tags`

|   column name   | data type |        details        |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `name`          | string    | not null              |


## `game_tags`

|   column name   | data type |        details        |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `tag_id`        | integer   | not null              |
| `game_id`       | integer   | not null              |

* foreign keys: `tag_id`-`tags` table; `game_id`-`games` table