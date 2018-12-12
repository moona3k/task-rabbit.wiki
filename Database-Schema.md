# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `fname`           | string    | not null                  |
| `lname`           | string    | not null                  |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `session_token, unique: true`
  
## `taskers`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `hourly_rate`        | float     | not null                       |
| `bio_long`           | text      | not null                       |
| `bio_short`          | text      | not null                       |
| `type`               | string    | not null                       |
| `user_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`
+ index on `user_id`
  
## `tasks`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `category`        | string    | not null                       |
| `interest`        | string    | not null                       |
| `location`        | string    | not null                       |
| `size`            | string    | not null                       |
| `vehicle`         | string    | not null                       |
| `detail`          | text      | not null                       |
| `user_id`         | integer   | not null, indexed, foreign key |
| `tasker_id`       | integer   | not null, indexed, foreign key |       
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `tasker_id` references `taskers`
+ index on `[:user_id, :tasker_id], unique: true`
+ index on `:user_id, unique: true`

## `reviews`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `title`           | string    | not null                       |
| `body`            | string    | not null                       |
| `rating`          | integer   | not null                       |
| `author_id`       | integer   | not null, indexed, foreign key |
| `tasker_id`       | integer   | not null, indexed, foreign key |       
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `author_id` references `users`  
+ `tasker_id` references `taskers`
+ index on `[:user_id, :tasker_id], unique: true`
+ index on `:user_id, unique: true`