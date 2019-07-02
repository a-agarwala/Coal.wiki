## `users`

|    column name   | data type |          details          |
|------------------|-----------|---------------------------|
| `id`             | integer   | not null, primary key     |
| `username`       | string    | not null, indexed, unique |
| `wallet`         | integer   | not null, default: 0      |
| `session_token`  | string    | not null, indexed, unique |
| `password_digest`| string    | not null                  |


## `games`

|  column name   | data type |            details            |
|----------------|-----------|-------------------------------|
| `id`           | integer   | not null, primary key         |
| `title`        | string    | not null, indexed, unique     |
| `price`        | integer   | not null, at least: 1 (cents) |
| `metascore`    | integer   | not null                      |
| `developer`    | string    | not null                      |
| `requirements` | text      | not null                      |
| `small_desc`   | text      | not null                      |
| `main_desc`    | text      | not null                      |


## `reviews`

|  column name | data type |        details        |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `recommended`| boolean   | not null              |
| `author_id`  | integer   | not null              |
| `game_id`    | integer   | not null              |
| `body`       | text      | not null              |
| `created_at` | timestamp | not null              |

## `users_owned_games`

|   column name   | data type | details  |
|-----------------|-----------|----------|
| `owner_id`      | integer   | not null |
| `game_id`       | integer   | not null |
| `purchase_date` | date      | not null |

* foreign keys: `owner_id`-`users` table; `game_id`-`games` table